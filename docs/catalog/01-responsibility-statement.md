# Catalog Service - Responsiblity statement

## What this service owns

The catalog service is the single source of truth for three things:

1. Product data - the definition of every sellable item such as
   - name
   - description
   - slug
   - status
   - attributes
   - images
   - the variants (SKU, price, options) that represents each purchasable configuration of a product
2. Category taxonomy - the hierarchy of categories products are organised into. The catalog service owns the tree structure and is the only service that writes to it.
3. Inventory state - how many units of each variant are on hand, how many are reserved against open orders and how many are available for new orders. The catalog service is the only service that writes to inventory numbers. No other service touches these figures directly - they communicate intent via the event bus, and the catalog service decides what the numbers become.

## What this service explicitly doesn't own

| Concept                                     | Owned by                                             |
| ------------------------------------------- | ---------------------------------------------------- |
| Order records and order status              | Orders service (Spring Boot)                         |
| User identity, authentication, profiles     | Auth Service (NestJS)                                |
| Payment state, charge records               | Orders service                                       |
| Semantic search embeddings and vector index | Search service (FastAPI)                             |
| Cart state                                  | (Client-side or a dedicated Cart service - deferred) |
| Promotions and discounts                    | Deferred                                             |
| Product reviews and ratings                 | Deferred                                             |

The Catalog service may read a subset of order data (e.g to answer "how many times has this product been ordered" for sorting), but it does so by consuming events from the Orders service - never by querying the Orders database directly.

## Invariants - rules that must never be violated

These are enforced in the service layer and backed by database constraints. Violating any of them is a bug, not a business decision.

1. Zero-stock invariant. `quantity_available` (= `quantity_on_hand` - `quantity_reserved`) must never go negative. A reservation request that would push availability below zero must be rejected with HTTP 409 Conflict before any write occurs.
2. SKU uniqueness. A `sku` (Stock Keeping Unit) on a `ProductVariant` must be globally unique across all variants of all products. Enforced by a unique constraint on the `product_variants` table.
3. Category membership. A `Product` must always belong to exactly one `Category`. Archiving a category is only permitted if it has no active products. The category field on a product is non-nullable and non-removable.
4. Slug uniqueness. Every `Product` and every `Category` has a URL slug that is unique within its type. Slugs are immutable once set - changing a slug breaks external links and SEO. A rename operation updates only the display name, never the slug, unless explicitly and deliberately requested with a redirect configured.
5. Soft-delete only. Products are never hard-deleted. They transition to `ARCHIVED` status. Historical order data, embedded analytics and the search index reference product IDs - destroying a row would corrupt those references.
6. Outbox atomicity. Every write that changes inventory state must also write a corresponding event to the outbox_events table in the same database transaction. An inventory change with no corresponding outbox event is an invalid state. This is the mechanism that guarantees event delivery.

## What 'done' means for this service

The Catalog service is complete when:

- Any consumer can discover all products, their variants, categories, and real-time availability through the public API.
- The Orders service can reserve, confirm and release inventory through the internal API with idempotency guarantees.
- Every inventory mutation is observable downstream via the event bus.
- The service returns correct results under concurrent reservation requests (load test target: 100 concurrent checkout attempts againt 1-unit inventory results in exactly 1 successful reservation and 99 `409` rejections)
