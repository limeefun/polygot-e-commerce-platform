# Catalog service - entity relationship diagram

## ERD

```
categories {
    uuid id PK
    uuid parent_id FK "nullable - null = root"
    varchar name
    varchar slug UK "immutable"
    varchar path "materialized path e.g. clothing.mens"
    smallint depth "0-3"
    timestamptz created_at
    timestamptz updated_at
}

 products {
    uuid id PK
    uuid category_id FK
    varchar name
    varchar slug UK "immutable after creation"
    text description
    varchar status "DRAFT|ACTIVE|ARCHIVED"
    timestamptz created_at
    timestamptz updated_at
    timestamptz deleted_at "soft delete — null = not deleted"
  }

  product_variants {
    uuid id PK
    uuid product_id FK
    varchar sku UK "globally unique"
    bigint price_amount "smallest currency unit e.g. pence"
    varchar price_currency "ISO 4217 e.g. GBP"
    bigint compare_at_price_amount "nullable"
    jsonb options "e.g. {size: L, colour: red}"
    int weight_grams "nullable"
    boolean is_active
    timestamptz created_at
    timestamptz updated_at
  }

  product_images {
    uuid id PK
    uuid product_id FK
    varchar url
    varchar alt_text
    smallint position "display order"
    boolean is_primary
    timestamptz created_at
  }

  product_attributes {
    uuid id PK
    uuid product_id FK
    varchar key
    varchar value
  }

  inventory {
    uuid id PK
    uuid variant_id FK UK "1-to-1 with product_variants"
    int quantity_on_hand
    int quantity_reserved
    int reorder_point "default 10"
    varchar warehouse_location "nullable"
    timestamptz updated_at
  }

  inventory_reservations {
    uuid id PK
    uuid variant_id FK
    uuid order_id "idempotency key"
    int quantity
    varchar status "PENDING|CONFIRMED|RELEASED|EXPIRED"
    timestamptz expires_at
    timestamptz created_at
    timestamptz updated_at
  }

  outbox_events {
    uuid id PK
    uuid aggregate_id "product/variant/inventory id"
    varchar aggregate_type "Product|Inventory"
    varchar event_type "e.g. InventoryReserved"
    jsonb payload
    boolean published "false = pending relay"
    timestamptz created_at
    timestamptz published_at "nullable"
  }

  categories     ||--o{ categories         : "parent"
  categories     ||--o{ products            : "contains"
  products       ||--|{ product_variants    : "has"
  products       ||--o{ product_images      : "has"
  products       ||--o{ product_attributes  : "has"
  product_variants ||--|| inventory         : "tracked by"
  inventory      ||--o{ inventory_reservations : "has"
```

## Index strategy

Every index must justify its cost (slower writes, more storage). Listed here with rationale.
| Table | Index | Type | Justification |
| --------- | --------- | --------- | ----------------- |
| `products`| `slug` | btree unique | Storefront URL lookups by slug on every page view |
| `products`| `category_id, status, created_at DESC` | btree composite | Paginated product listing filtered by category and active status |
| `products`| `status, deleted_at` | btree partial (`WHERE deleted_at IS NULL`) | All active product queries exclude soft-deleted rows - partial index is smaller and faster |
| `categories` | `slug` | btree unique | Category URL lookups |
| `categories` | `path` | btree | subtree queries: `WHERE path LIKE 'clothing.%'` - requires btree on varchar for LIKE with left-anchored prefix |
| `product_variants` | `sku` | btree unique | SkU lookup at checkout and during reservation |
| `product_variants` | `product_id` | btree | Join from products to variants |
| `inventory` | `variant_id` | btree unique | FK integrity +1:1 lookup during reservation |
| `inventory_reservations` | `order_id, variant_id` | btree unique | Idempotency check: "has this order already reserved this variant?" - must be fast and unique |
| `inventory_reservations` | `status, expires_at` | btee partial (`WHERE status = 'PENDING'`) | Background job queries pending reservations to expire them |
| `outbox_events` | `published, created_at` | btree partial (`WHERE published = false`) | Outbox relay worker queries unpublished events only

## Constraints

constraints that are enforced at the database level (not just application level)

```sql
-- Zero-stock guard: database check ensures reserved never exceeds on-hand
ALTER TABLE inventory
  ADD CONSTRAINT chk_reserved_lte_on_hand
  CHECK (quantity_reserved <= quantity_on_hand);

-- Availability is always non-negative (redundant with above but explicit)
ALTER TABLE inventory
  ADD CONSTRAINT chk_on_hand_non_negative
  CHECK (quantity_on_hand >= 0);

-- Reservation quantity must be positive
ALTER TABLE inventory_reservations
  ADD CONSTRAINT chk_reservation_qty_positive
  CHECK (quantity > 0);

-- Category depth capped at 3 (0-indexed)
ALTER TABLE categories
  ADD CONSTRAINT chk_max_depth
  CHECK (depth BETWEEN 0 AND 3);

-- Price must be positive
ALTER TABLE product_variants
  ADD CONSTRAINT chk_price_positive
  CHECK (price_amount > 0);

-- Compare-at price, if set, must be greater than sale price
ALTER TABLE product_variants
  ADD CONSTRAINT chk_compare_at_gte_price
  CHECK (compare_at_price_amount IS NULL OR compare_at_price_amount > price_amount);

-- Status must be one of the allowed values
ALTER TABLE products
  ADD CONSTRAINT chk_product_status
  CHECK (status IN ('DRAFT', 'ACTIVE', 'ARCHIVED'));

-- Reservation status must be one of the allowed values
ALTER TABLE inventory_reservations
  ADD CONSTRAINT chk_reservation_status
  CHECK (status IN ('PENDING', 'CONFIRMED', 'RELEASED', 'EXPIRED'));
```

## Migration conventions

- Every migration is a numbered SQL file: `V001__create_categories.sql, V002__create_products.sql`, etc. run by Flyway or golang-migrate.
- Migrations are append-only. Never edit a migration that has already run in any environment - create a new one.
- Every migration runs in a single transaction. if any statement fails, the entire migration rolls-back.
- Column additions are always nullable or have a default - never add a NOT NULL column without a default to an existing table (it locks the table on Postgres < 14).
- Destructive operations (DROP COLUMN, DROP TABLE) require a three-phasse migration
  - Stop writing to the column (deploy)
  - Drop the column (deploy)
  - Clean up any application references (deploy)
