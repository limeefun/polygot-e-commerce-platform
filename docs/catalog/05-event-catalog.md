# Catalog service — event catalog

## Conventions applying to every event

**Delivery mechanism:** AWS SNS topic (`catalog-events`) → per-consumer SQS queues.
All consumers get their own queue — never share a queue between consumers.

**Envelope schema:** Every event is wrapped in a standard envelope. The payload
differs per event type; the envelope is always identical.

```json
{
  "id": "uuid-v4",
  "type": "catalog.inventory.reserved",
  "version": 1,
  "aggregateId": "uuid-of-the-primary-entity",
  "aggregateType": "Inventory",
  "occurredAt": "2026-07-03T10:22:11.000Z",
  "traceId": "4bf92f3577b34da6a3ce929d0e0e4736",
  "payload": {}
}
```

| Field           | Description                                                                               |
| --------------- | ----------------------------------------------------------------------------------------- |
| `id`            | UUID v4, unique per event. Used for deduplication by consumers.                           |
| `type`          | Namespaced string: `{service}.{aggregate}.{verb}`. Never changes for a given event class. |
| `version`       | Schema version integer. Starts at 1. Increment only on breaking changes.                  |
| `aggregateId`   | The primary entity ID (product ID, variant ID, etc.).                                     |
| `aggregateType` | The aggregate class name.                                                                 |
| `occurredAt`    | UTC ISO 8601 timestamp of when the state change happened.                                 |
| `traceId`       | OpenTelemetry trace ID propagated from the originating request.                           |
| `payload`       | Event-specific data. Schema versioned and documented below.                               |

**Idempotency rule for all consumers:** Before processing, check whether `id` has
been seen before (using a processed-events table or a Redis SET with TTL). If seen,
acknowledge the message and skip processing. This is mandatory — SQS provides
at-least-once delivery and duplicates will arrive.

**Version compatibility rule:** Consumers must ignore unknown fields in `payload`
(additive changes are backwards-compatible). If `version` increments on a breaking
change, consumers must handle both the old and new version until all instances are
upgraded, then drop the old version handler.

**Outbox pattern:** Events are never published directly from service code.
They are written to the `outbox_events` table inside the same database transaction
as the state change, then a background relay process reads unpublished rows and
publishes to SNS, then marks them published. This guarantees an event is never
lost even if the process crashes between the DB write and the SNS publish.

---

## Events published by the Catalog service

---

### `catalog.product.created`

Fired when a new product is successfully persisted (status: DRAFT or ACTIVE).

**Consumers:** Search service (index new product), any future analytics pipeline.

```json
{
  "id": "...",
  "type": "catalog.product.created",
  "version": 1,
  "aggregateId": "product-uuid",
  "aggregateType": "Product",
  "occurredAt": "...",
  "traceId": "...",
  "payload": {
    "productId": "uuid",
    "name": "Classic Cotton T-Shirt",
    "slug": "classic-cotton-t-shirt",
    "status": "DRAFT",
    "categoryId": "uuid",
    "variantSkus": ["TSHIRT-S-BLK", "TSHIRT-M-BLK", "TSHIRT-L-BLK"]
  }
}
```

---

### `catalog.product.updated`

Fired when any mutable field on a product changes (name, description, status,
category, attributes, images). Not fired for inventory changes — those have
their own events.

**Consumers:** Search service (re-embed and re-index the updated product).

```json
{
  "payload": {
    "productId": "uuid",
    "changedFields": ["name", "description"],
    "name": "Classic Cotton T-Shirt — Organic",
    "description": "Now made from 100% organic cotton...",
    "status": "ACTIVE",
    "categoryId": "uuid"
  }
}
```

**Note on `changedFields`:** Consumers use this to decide whether re-indexing is
necessary. If `changedFields` contains only `status`, for example, the Search
service may update the document's active flag without re-embedding.

---

### `catalog.product.archived`

Fired when a product transitions to ARCHIVED status.

**Consumers:** Search service (remove from index or mark inactive).

```json
{
  "payload": {
    "productId": "uuid",
    "archivedAt": "2026-07-03T10:22:11.000Z"
  }
}
```

---

### `catalog.inventory.reserved`

Fired after a successful inventory reservation (via `POST /internal/inventory/reserve`).

**Consumers:** Orders service (confirmation that stock is held for this order).

```json
{
  "payload": {
    "reservationId": "uuid",
    "orderId": "uuid",
    "variantId": "uuid",
    "sku": "TSHIRT-L-BLK",
    "quantityReserved": 2,
    "quantityAvailable": 8,
    "expiresAt": "2026-07-03T10:52:11.000Z"
  }
}
```

---

### `catalog.inventory.reservation-failed`

Fired when a reservation is rejected due to insufficient stock.

**Consumers:** Orders service (saga compensation — abort checkout, notify user).

```json
{
  "payload": {
    "orderId": "uuid",
    "variantId": "uuid",
    "sku": "TSHIRT-L-BLK",
    "requestedQuantity": 2,
    "quantityAvailable": 1,
    "reason": "insufficient_stock"
  }
}
```

---

### `catalog.inventory.released`

Fired when a reservation is released (order failed, order cancelled, or
reservation expired).

**Consumers:** Orders service (confirms saga compensation completed).

```json
{
  "payload": {
    "reservationId": "uuid",
    "orderId": "uuid",
    "variantId": "uuid",
    "quantityReleased": 2,
    "reason": "order_payment_failed",
    "quantityAvailable": 10
  }
}
```

`reason` values: `order_payment_failed` | `order_cancelled` | `reservation_expired`

---

### `catalog.inventory.decremented`

Fired when a reservation is confirmed and `quantity_on_hand` is decremented
(i.e. the order is paid and the stock is committed). This is the final step
in the saga — inventory is now permanently reduced.

**Consumers:** Any future warehouse/fulfillment service.

```json
{
  "payload": {
    "reservationId": "uuid",
    "orderId": "uuid",
    "variantId": "uuid",
    "sku": "TSHIRT-L-BLK",
    "quantityDecremented": 2,
    "quantityOnHand": 8,
    "quantityAvailable": 8
  }
}
```

---

### `catalog.inventory.low-stock`

Fired when `quantity_available` falls at or below `reorder_point` after any
inventory mutation. Intended to trigger a reorder alert.

**Consumers:** Notification service (send alert to ops/purchasing team).

```json
{
  "payload": {
    "variantId": "uuid",
    "sku": "TSHIRT-L-BLK",
    "quantityAvailable": 3,
    "reorderPoint": 10,
    "warehouseLocation": "BIN-A4-S12"
  }
}
```

---

## Events consumed by the Catalog service

---

### `orders.order.confirmed` → confirm reservation + decrement inventory

**Source:** Orders service (Spring Boot)
**Queue:** `catalog-order-confirmed` (SQS, subscribed to the `orders-events` SNS topic)
**Filter:** SNS subscription filter: `{ "type": ["orders.order.confirmed"] }`

**Processing:**

1. Check idempotency: has `event.id` been processed? If yes, ack and skip.
2. For each item in `order.items`: call `confirmReservation(orderId, variantId)`.
3. Each confirmation is atomic: decrement `quantity_on_hand`, update reservation
   status to CONFIRMED, write `catalog.inventory.decremented` event to outbox.
4. If any item fails (e.g. reservation not found): write to DLQ, alert on-call.
   Do not partially confirm — this is a data integrity risk.
5. Ack the SQS message only after all items confirmed successfully.

**Expected payload:**

```json
{
  "type": "orders.order.confirmed",
  "payload": {
    "orderId": "uuid",
    "items": [{ "variantId": "uuid", "sku": "TSHIRT-L-BLK", "quantity": 2 }]
  }
}
```

---

### `orders.order.failed` → release reservation

**Source:** Orders service
**Queue:** `catalog-order-failed`
**Filter:** `{ "type": ["orders.order.failed"] }`

**Processing:**

1. Idempotency check.
2. For each item: call `releaseReservation(orderId, variantId)`.
3. Write `catalog.inventory.released` to outbox with `reason: order_payment_failed`.
4. Ack only after all releases successful.

---

### `orders.order.cancelled` → release reservation (if within window)

**Source:** Orders service
**Queue:** `catalog-order-cancelled`
**Filter:** `{ "type": ["orders.order.cancelled"] }`

**Processing:**

1. Idempotency check.
2. For each item: release only if reservation status is PENDING or CONFIRMED.
   If RELEASED or EXPIRED, skip silently — already released.
   If CONFIRMED: increment `quantity_on_hand` back (reversal), update to RELEASED.
3. Write `catalog.inventory.released` to outbox with `reason: order_cancelled`.

---

## Dead letter queue policy

Every SQS consumer queue has a corresponding DLQ (`catalog-order-confirmed-dlq`, etc.).

| Setting                      | Value                                                          |
| ---------------------------- | -------------------------------------------------------------- |
| Max receive count before DLQ | 3                                                              |
| DLQ message retention        | 14 days                                                        |
| Alert threshold              | `ApproximateNumberOfMessagesVisible > 0` for 2 minutes         |
| Remediation                  | Manual investigation + replay via SQS console or replay Lambda |

**A message in the DLQ means a bug exists in the consumer code or an upstream
event has an unexpected schema.** Alert must page on-call. Never silently drop
DLQ messages — they represent state that did not get applied.
