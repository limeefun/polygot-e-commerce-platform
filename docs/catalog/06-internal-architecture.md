# Catalog service — internal architecture

## Layered architecture overview

The Catalog service follows a strict four-layer architecture. Every piece of code
belongs to exactly one layer. The dependency rule is absolute:
**layers only depend inward** (handler → service → repository → domain).
No layer may import from a layer outside it.

```
┌──────────────────────────────────────────────────────┐
│  Handler layer (HTTP + Event consumer)               │
│  Responsibility: decode requests, validate input,    │
│  call service layer, encode responses                │
│  Knows about: HTTP, Fiber, SQS message format        │
│  Does NOT know about: DB, business rules             │
├──────────────────────────────────────────────────────┤
│  Service layer                                       │
│  Responsibility: business logic, orchestration,      │
│  invariant enforcement, outbox writes                │
│  Knows about: domain model, repository interfaces    │
│  Does NOT know about: HTTP, Fiber, Postgres          │
├──────────────────────────────────────────────────────┤
│  Repository layer                                    │
│  Responsibility: data access only — SQL queries,     │
│  transactions, outbox writes                         │
│  Knows about: Postgres, pgx, SQL                     │
│  Does NOT know about: HTTP, business rules           │
├──────────────────────────────────────────────────────┤
│  Domain layer                                        │
│  Responsibility: entity structs, value objects,      │
│  domain errors, business constants                   │
│  Knows about: nothing outside itself                 │
│  Pure Go structs — zero framework dependencies       │
└──────────────────────────────────────────────────────┘
```

The **ports** package (interfaces) sits between the service and repository layers.
The service layer depends only on the interface — never on the Postgres
implementation directly. This makes the service layer independently testable
without a database.

---

## Folder structure

```
services/catalog/
├── cmd/
│   └── server/
│       └── main.go                  # Entry point: wire dependencies, start server
│
├── internal/
│   │
│   ├── domain/                      # Layer 4 — pure domain types
│   │   ├── product.go               # Product, ProductVariant, ProductImage, ProductAttribute structs
│   │   ├── category.go              # Category struct + path helpers
│   │   ├── inventory.go             # Inventory + InventoryReservation structs
│   │   ├── money.go                 # Money value object (amount + currency)
│   │   ├── status.go                # ProductStatus, ReservationStatus enums
│   │   └── errors.go                # Domain-specific sentinel errors
│   │
│   ├── ports/                       # Interfaces (dependency inversion boundary)
│   │   ├── product_repository.go    # ProductRepository interface
│   │   ├── category_repository.go   # CategoryRepository interface
│   │   ├── inventory_repository.go  # InventoryRepository interface
│   │   ├── outbox_repository.go     # OutboxRepository interface
│   │   └── event_publisher.go       # EventPublisher interface (SNS abstraction)
│   │
│   ├── service/                     # Layer 3 — business logic
│   │   ├── product_service.go       # CreateProduct, UpdateProduct, ArchiveProduct
│   │   ├── category_service.go      # CreateCategory, UpdateCategory, ListCategories
│   │   ├── inventory_service.go     # ReserveInventory, ReleaseInventory, ConfirmReservation, Restock
│   │   └── search_service.go        # Full-text keyword search (Postgres fallback)
│   │
│   ├── repository/                  # Layer 2 — data access
│   │   ├── postgres/
│   │   │   ├── product_repo.go      # Implements ports.ProductRepository
│   │   │   ├── category_repo.go     # Implements ports.CategoryRepository
│   │   │   ├── inventory_repo.go    # Implements ports.InventoryRepository
│   │   │   └── outbox_repo.go       # Implements ports.OutboxRepository
│   │   └── migrations/
│   │       ├── V001__create_categories.sql
│   │       ├── V002__create_products.sql
│   │       ├── V003__create_product_variants.sql
│   │       ├── V004__create_product_images.sql
│   │       ├── V005__create_product_attributes.sql
│   │       ├── V006__create_inventory.sql
│   │       ├── V007__create_inventory_reservations.sql
│   │       └── V008__create_outbox_events.sql
│   │
│   ├── handler/                     # Layer 1 — entry points
│   │   ├── http/
│   │   │   ├── router.go            # Fiber app setup, route registration
│   │   │   ├── product_handler.go   # HTTP handlers for product endpoints
│   │   │   ├── category_handler.go  # HTTP handlers for category endpoints
│   │   │   ├── inventory_handler.go # HTTP handlers for admin inventory endpoints
│   │   │   └── internal_handler.go  # HTTP handlers for /internal/* endpoints
│   │   └── consumer/
│   │       └── order_event_consumer.go  # SQS consumer — processes order events
│   │
│   ├── middleware/
│   │   ├── auth.go                  # JWT validation middleware
│   │   ├── trace.go                 # Extract/generate trace ID, set in context
│   │   ├── logger.go                # Structured request logging (zerolog)
│   │   └── error.go                 # Global error handler → problem+json
│   │
│   └── config/
│       └── config.go                # Env var loading + validation (fail fast on startup)
│
├── pkg/                             # Reusable code with no business logic
│   ├── pagination/
│   │   └── cursor.go                # Cursor encode/decode for pagination
│   └── slug/
│       └── slug.go                  # Slug generation from product name
│
├── Dockerfile
├── .env.example
├── go.mod
└── go.sum
```

---

## Key implementation patterns

### Pattern 1: Dependency injection in main.go

All dependencies are wired in `main.go` — nowhere else. No global variables,
no `init()` side effects. This makes the dependency graph explicit and every
component independently testable.

```go
// cmd/server/main.go

func main() {
    cfg := config.Load() // fails fast if required env vars are missing

    db, err := postgres.Connect(cfg.DatabaseURL)
    if err != nil { log.Fatal().Err(err).Msg("failed to connect to database") }

    // Repositories (implement port interfaces)
    productRepo  := postgresrepo.NewProductRepository(db)
    categoryRepo := postgresrepo.NewCategoryRepository(db)
    inventoryRepo := postgresrepo.NewInventoryRepository(db)
    outboxRepo   := postgresrepo.NewOutboxRepository(db)

    // Services depend only on interfaces — not on concrete implementations
    productSvc  := service.NewProductService(productRepo, categoryRepo, outboxRepo)
    categorySvc := service.NewCategoryService(categoryRepo)
    inventorySvc := service.NewInventoryService(inventoryRepo, outboxRepo)

    // HTTP handlers
    router := http.NewRouter(cfg, productSvc, categorySvc, inventorySvc)

    // SQS consumer (runs in a goroutine)
    consumer := consumer.NewOrderEventConsumer(cfg.SQSQueueURL, inventorySvc)
    go consumer.Start(ctx)

    // Outbox relay (runs in a goroutine)
    publisher := sns.NewPublisher(cfg.SNSTopicARN)
    relay := outbox.NewRelay(outboxRepo, publisher)
    go relay.Start(ctx)

    log.Fatal().Err(router.Listen(cfg.Port)).Msg("server stopped")
}
```

### Pattern 2: Repository interface (ports layer)

```go
// internal/ports/inventory_repository.go

type InventoryRepository interface {
    // GetByVariantID returns inventory for a variant. Returns ErrNotFound if absent.
    GetByVariantID(ctx context.Context, variantID uuid.UUID) (*domain.Inventory, error)

    // ReserveWithLock atomically checks availability and creates a reservation.
    // Uses SELECT FOR UPDATE to prevent concurrent oversell.
    // Returns ErrInsufficientStock if quantityAvailable < quantity.
    // Returns existing reservation if orderId already has one (idempotency).
    ReserveWithLock(ctx context.Context, req domain.ReservationRequest) (*domain.InventoryReservation, error)

    // Release transitions a PENDING reservation to RELEASED and increments
    // quantity_reserved back. Idempotent — releasing an already-RELEASED
    // reservation is a no-op returning the existing reservation.
    Release(ctx context.Context, orderID, variantID uuid.UUID) (*domain.InventoryReservation, error)

    // Confirm transitions a PENDING reservation to CONFIRMED and decrements
    // quantity_on_hand. Atomic with the outbox write via transaction.
    Confirm(ctx context.Context, orderID, variantID uuid.UUID) (*domain.InventoryReservation, error)

    // Restock sets quantity_on_hand to the provided value.
    // Fails if the new value is less than quantity_reserved.
    Restock(ctx context.Context, variantID uuid.UUID, quantity int, location *string) (*domain.Inventory, error)
}
```

### Pattern 3: Service layer — invariant enforcement before repository call

```go
// internal/service/inventory_service.go

type InventoryService struct {
    repo     ports.InventoryRepository
    outboxRepo ports.OutboxRepository
}

func (s *InventoryService) ReserveInventory(
    ctx context.Context,
    req domain.ReservationRequest,
) (*domain.InventoryReservation, error) {

    // 1. Delegate to repo — it handles the lock and idempotency check
    reservation, err := s.repo.ReserveWithLock(ctx, req)
    if err != nil {
        // Domain errors (ErrInsufficientStock) surface directly to the handler
        // which maps them to the correct HTTP status and problem type
        return nil, err
    }

    // 2. Outbox write is handled inside ReserveWithLock's transaction.
    //    If the outbox write fails, the reservation is rolled back.
    //    The service layer does not need to know about this detail —
    //    it is the repository's responsibility to maintain atomicity.

    return reservation, nil
}
```

### Pattern 4: Atomic inventory + outbox write in repository

This is the most critical pattern in the service — it guarantees the
zero-stock invariant and event delivery atomicity in one transaction:

```go
// internal/repository/postgres/inventory_repo.go (excerpt)

func (r *InventoryRepository) ReserveWithLock(
    ctx context.Context,
    req domain.ReservationRequest,
) (*domain.InventoryReservation, error) {

    return withTx(ctx, r.db, func(tx pgx.Tx) (*domain.InventoryReservation, error) {

        // 1. Idempotency check — return existing reservation if orderId seen
        existing, err := findExistingReservation(ctx, tx, req.OrderID, req.VariantID)
        if err == nil {
            return existing, nil // idempotent — already reserved
        }
        if !errors.Is(err, domain.ErrNotFound) {
            return nil, err
        }

        // 2. Lock the inventory row for this variant (prevents concurrent oversell)
        //    SELECT FOR UPDATE — blocks concurrent writes to this row
        inv, err := lockInventoryRow(ctx, tx, req.VariantID)
        if err != nil {
            return nil, err
        }

        // 3. Check availability (enforced in Go AND by DB constraint)
        available := inv.QuantityOnHand - inv.QuantityReserved
        if available < req.Quantity {
            return nil, domain.ErrInsufficientStock{
                Requested: req.Quantity,
                Available: available,
            }
        }

        // 4. Increment reserved count
        if err := incrementReserved(ctx, tx, req.VariantID, req.Quantity); err != nil {
            return nil, err
        }

        // 5. Create reservation row
        reservation, err := insertReservation(ctx, tx, req)
        if err != nil {
            return nil, err
        }

        // 6. Write outbox event IN THE SAME TRANSACTION
        //    If this fails, the entire tx rolls back — no orphaned inventory change
        if err := writeOutboxEvent(ctx, tx, domain.OutboxEvent{
            AggregateID:   req.VariantID,
            AggregateType: "Inventory",
            EventType:     "catalog.inventory.reserved",
            Payload:       buildReservedPayload(reservation, inv),
        }); err != nil {
            return nil, err
        }

        // Check and write low-stock event if below reorder point
        newAvailable := available - req.Quantity
        if newAvailable <= inv.ReorderPoint {
            _ = writeOutboxEvent(ctx, tx, buildLowStockEvent(inv, newAvailable))
        }

        return reservation, nil
        // tx.Commit() called by withTx helper on nil error return
    })
}
```

### Pattern 5: Error mapping in handler layer

The handler layer is the only place that knows about HTTP. It maps domain
errors to the shared problem+json shape:

```go
// internal/handler/http/inventory_handler.go (excerpt)

func (h *InventoryHandler) ReserveInventory(c *fiber.Ctx) error {
    var req dto.ReserveInventoryRequest
    if err := c.BodyParser(&req); err != nil {
        return errors.New(400, "/bad-request", "Bad request", "Invalid JSON body")
    }
    if err := h.validator.Struct(req); err != nil {
        return mapValidationError(err)
    }

    reservation, err := h.inventorySvc.ReserveInventory(c.Context(), req.ToDomain())
    if err != nil {
        // Map domain errors to HTTP problem responses
        var insufficientStock domain.ErrInsufficientStock
        switch {
        case errors.As(err, &insufficientStock):
            return errors.New(409,
                "/catalog/inventory/insufficient-stock",
                "Insufficient stock",
                fmt.Sprintf("Only %d unit(s) available, %d requested.",
                    insufficientStock.Available, insufficientStock.Requested),
            )
        case errors.Is(err, domain.ErrNotFound):
            return errors.New(404, "/not-found", "Not found",
                "Variant not found.")
        default:
            // Unknown error — log it (with trace ID), return generic 500
            zerolog.Ctx(c.Context()).Error().Err(err).Msg("unexpected error in ReserveInventory")
            return errors.New(500, "/internal-error", "Internal server error",
                "An unexpected error occurred.")
        }
    }

    return c.Status(200).JSON(dto.ReservationFromDomain(reservation))
}
```

---

## Configuration (fail-fast on startup)

Every required env var is validated before the server starts. A misconfigured
service fails at boot with a clear error, not at runtime with a confusing nil
pointer panic:

```go
// internal/config/config.go

type Config struct {
    Port           string `env:"PORT,required"`
    DatabaseURL    string `env:"DATABASE_URL,required"`
    SNSTopicARN    string `env:"SNS_TOPIC_ARN,required"`
    SQSQueueURLs   SQSQueues
    JWTPublicKey   string `env:"JWT_PUBLIC_KEY,required"`
    ServiceJWTKey  string `env:"SERVICE_JWT_KEY,required"`
    LogLevel       string `env:"LOG_LEVEL" envDefault:"info"`
    OutboxInterval int    `env:"OUTBOX_RELAY_INTERVAL_MS" envDefault:"500"`
}

type SQSQueues struct {
    OrderConfirmed string `env:"SQS_ORDER_CONFIRMED_URL,required"`
    OrderFailed    string `env:"SQS_ORDER_FAILED_URL,required"`
    OrderCancelled string `env:"SQS_ORDER_CANCELLED_URL,required"`
}

func Load() *Config {
    cfg := &Config{}
    if err := env.Parse(cfg); err != nil {
        log.Fatal().Err(err).Msg("invalid configuration — cannot start")
    }
    return cfg
}
```

---

## Test strategy

| Layer      | Test type   | Tool                                         | What it covers                                                              |
| ---------- | ----------- | -------------------------------------------- | --------------------------------------------------------------------------- |
| Domain     | Unit        | `go test`                                    | Value objects, status transitions, money arithmetic                         |
| Service    | Unit        | `go test` + mock repositories (testify/mock) | Business rules, invariant enforcement, error mapping                        |
| Repository | Integration | `go test` + Testcontainers (real Postgres)   | SQL correctness, index usage, constraint enforcement, transaction atomicity |
| Handler    | Integration | `go test` + `httptest`                       | Request parsing, response shape, error mapping, auth middleware             |
| Consumer   | Integration | `go test` + Testcontainers (LocalStack SQS)  | Message parsing, idempotency, DLQ routing                                   |
| End-to-end | E2E         | k6 or httptest                               | Full reservation saga, concurrent checkout, load profile                    |

**Test coverage targets:**

- Service layer: 90%+ (this is where the money lives)
- Repository layer: 80%+ (integration tests count)
- Handler layer: 70%+ (focus on error cases and auth)

**Concurrency test (mandatory before shipping inventory service):**
Spin up the service against a test DB, create a variant with `quantity_on_hand = 1`,
fire 100 concurrent `POST /internal/inventory/reserve` requests for the same variant
with different `orderId`s, and assert exactly 1 succeeds (HTTP 200) and exactly 99
fail (HTTP 409). This is the test that proves the `SELECT FOR UPDATE` is doing its
job.
