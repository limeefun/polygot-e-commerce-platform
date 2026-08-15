# Catalog Service - domain model

This document describes the business concepts the service reasons about. No database terminology, no framework types, Just the domain. The ERD (Artifact 3) is a direct translation of this document into tables.

## Aggregate boundaries

An aggregate is a cluster of domain objects treated as a single unit for the purposes of data consistency. Wrties to an aggregate go through its aggregate root - the entry point that enforces all invariants. This is the most important design decision in this document: get the aggregate boundaries wrong and you get either a God object that's impossible to scale, or so many tiny aggregates that keeping them consistent requires distributed transactions everywhere.

### Aggregate 1: Product

#### Aggregate root: `Product`

#### Entities inside this aggregate:

- `ProductVariant` - a specific purchasable configuration of a product (e.g "T-shirt, size L, red").
- `ProductImage` - a display image attached to a product. Position and primary-image designation are invariants managed by the Product.
- `ProductAttribute` - an unstructured key-value pair describing a product property (e.g. `material: "100% cotton", country_of_origin: "Nigeria"`). Freeform because attribute schemas vary widely across product types.

#### What the Product aggregate controls

- Adding, removing and updating variants (and validating SKU uniqueness before write)
- Setting product status (only valid transitions: DRAFT -> ACTIVE, ACTIVE -> ARCHIVED, ARCHIVED -> ACTIVE)
- Maintaining at least one image when the product is ACTIVE
- Ensuring the product always belongs to one category

#### What the Product aggregate doesn't control

- Inventory numbers. A `ProductVariant` inside this aggregate carries a `sku` and a `price`. It does not carry `quantity`. That is intentional - inventory changes at a completely different rate and lifecycle to product descriptions, and coupling them into one aggregate would force a product description write every time stock moved. Inventory is its own aggregate.

```
Product (root)
 ├── id: UUID
 ├── name: string
 ├── slug: string          (immutable after creation)
 ├── description: string
 ├── status: ProductStatus (DRAFT | ACTIVE | ARCHIVED)
 ├── categoryId: UUID      (FK reference to Category — non-nullable)
 ├── createdAt: timestamp
 ├── updatedAt: timestamp
 ├── deletedAt: timestamp? (soft delete)
 │
 ├── variants: ProductVariant[]
 │    ├── id: UUID
 │    ├── sku: string       (globally unique)
 │    ├── price: Money      (currency + amount — see note below)
 │    ├── compareAtPrice: Money?  (original price for "was/now" display)
 │    ├── options: Map<string, string>  (e.g. {size:"L", colour:"red"})
 │    ├── weightGrams: int?
 │    └── isActive: bool
 │
 ├── images: ProductImage[]
 │    ├── id: UUID
 │    ├── url: string
 │    ├── altText: string
 │    ├── position: int     (display order)
 │    └── isPrimary: bool   (exactly one per product must be true)
 │
 └── attributes: ProductAttribute[]
      ├── id: UUID
      ├── key: string
      └── value: string
```

**Note on Money:** Price is stored as an integer number of the smallest currency unit (e.g. kobo, cents) alongside a currency code - never as a flot. `10000` + `"NGN"` = #100.00. This avoids floating point rounding errors on price arrithmentic and is the industry standard for monetary values in storage.

### Aggregate 2: Category

#### Aggregate root: `Category`

Categories form a tree (not a DAG - each cateogry has at most one parent). The depth is capped at 4 levels (e.g Clothing -> Men's -> Tops -> T-shirts) to keep query complexity manageable. the full ancestry path is stored alongside the category (materialized path pattern) so that "all products in Clothing including subcategories" is a single indexed query rather than recursive CTE.

```
Category (root)
 ├── id: UUID
 ├── name: string
 ├── slug: string         (immutable, unique across all categories)
 ├── parentId: UUID?      (null = root category)
 ├── path: string         (e.g. "electronics.phones.android" — materialized path)
 ├── depth: int           (0 = root, max 3)
 ├── createdAt: timestamp
 └── updatedAt: timestamp
```

Why `path` (materialized path) and not adjacency list only? With adjacency list alone (`parentId`), finding all products in a cateogry subtree requires a recursive CTE that re-executes on every request. With a materialized path, `WHERE path like 'electronics.%'` with a btree index resolves the whole subtree in one index scan. The tradeoff is that moving a category (changing its parent) must also update the `path` of every descendant - acceptable because category restructuring is an infrequent admin operation.

### Aggregate 3: Inventory

#### Aggregate root: `Inventory` (one per `ProductVariant`)

Inventory is its own aggregate - deliberately separated from `Product` - because

- It changes far more frequently (every order event)
- It has its own consistency requirements (the zeor-stock invariant)
- It needs pessimistic locking during reservation, which should not block product needs
- The event bus routes order events directly to inventory logic, not through the product aggregate

```
Inventory (root)
 ├── id: UUID
 ├── variantId: UUID       (1:1 with ProductVariant — unique FK)
 ├── quantityOnHand: int   (physical units in warehouse)
 ├── quantityReserved: int (units locked against open orders)
 ├── reorderPoint: int     (alert threshold — default 10)
 ├── warehouseLocation: string?  (bin/shelf reference)
 └── updatedAt: timestamp
```

Derived value: `quantityAvailable = quantityOnHand - quantityReserved`. This is always computed, never stored. Storing it would create a redundancy that could become inconsistent.

##### Reservation entity (within the inventory aggregate)

```
InventoryReservation
 ├── id: UUID
 ├── variantId: UUID       (FK to Inventory)
 ├── orderId: UUID         (the order this reservation belongs to — idempotency key)
 ├── quantity: int
 ├── status: ReservationStatus (PENDING | CONFIRMED | RELEASED | EXPIRED)
 ├── expiresAt: timestamp  (reservations auto-expire after 30 min if not confirmed)
 └── createdAt: timestamp
```

**Why store reservations as explicit rows?** The saga pattern requires conpensating actions. If the Order service calls `reserve`, then payment fails, it calls `release`. Without a reservation row, the service has no way to identify which quantity was reserved for which order. The row is the compensation handle. The orderId is the idempotency key - a second reserve call with the same orderId must return the existing reservation, not create a new one.

## Domain events (what changes trigger)

These are the business facts this domain produces when state changes. They are the source material for Artifact 5 (Event Catlog)

| Trigger                                        | Domain event                 |
| ---------------------------------------------- | ---------------------------- |
| Product created                                | `ProductCreated`             |
| Product updated (name/description/price)       | `ProductUpdated`             |
| Product status -> ARCHIVED                     | `ProductArchived`            |
| Inventory reserved                             | `InventoryReserved`          |
| Reservation attempt failed (no stock)          | `InventoryReservationFailed` |
| Reservation released (order fialed/cancelled)  | `InventoryReleased`          |
| Reservation confirmed (order paid)             | `InventoryDecremented`       |
| `quantityAvailable` falls below `reorderPoint` | `LowStockAlertTriggered`     |

## Design decisions recored here

### Decision 1

Inventory is a separate aggregate from Product
**Rationale:** different write rates, different locking strategies, different lifecycle.

### Decision 2

Price lives on `ProductVariant`, not on `Product`.
**Rationale:** Products with multiple variants (sizes, colours) can have different prices per variant. A signle-variant product is still a product with one variant - the model is consistent across all cases.

### Decision 3

`Category.path` uses materialized path, not nested sets or closure table.
**Rationale:** nested sets require rebalancing the entire tree on inserts; closure tables double the storage and join complexity. Materialized path is the pragmatic middle ground for a tree of max depth 4 with infrequent restructuring.

### Decision 4

`ProductAttribute` is freeform key-value, not a typed schema.
**Rationale:** attribute requirements differe completely accross product types(a t-shirt has material/care-instructions; a laptop has RAM/storage/processor). A typed schema would require a migration for every new product type. The freeform approach is correct for a catalog that sells heterogeneous products.
