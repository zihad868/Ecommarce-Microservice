# Ecommerce Microservices

## Project overview

An e-commerce backend organized as a TypeScript monorepo. It combines an API
gateway, domain services, shared libraries, versioned Protobuf/gRPC and event
contracts, and deployment infrastructure. npm workspaces and Turborepo manage
the applications and packages.

The identity, catalog, and order services contain the implemented core flows,
using PostgreSQL/Prisma, Redis, gRPC, and a transactional outbox. The gateway
provides authenticated REST endpoints and delegates to those services. The
inventory, payment, cart, search, notification, and media services are buildable
foundations; their full domain workflows and persistence are not yet implemented.

## Project structure

```mermaid
flowchart TD
    client["Web / mobile clients"] --> gateway["edge/api-gateway<br/>REST API"]
    gateway -->|"gRPC: register, login, refresh, user APIs"| identity["services/identity-service<br/>Users, credentials, tokens"]
    gateway --> catalog["services/catalog-service<br/>Products and current stock owner"]
    gateway --> order["services/order-service<br/>Orders and order state"]
    order -->|"gRPC: product lookup and stock reservation"| catalog
    order -->|"writes order + event atomically"| orderDb[("Order PostgreSQL")]
    orderDb -->|"transactional outbox"| kafka[["Kafka<br/>versioned event topics"]]
    kafka -->|"OrderCreated / StockReleaseRequested"| catalog
    catalog -->|"StockReservationFailed"| kafka
    kafka -->|"reservation failure"| order
    identity --> identityDb[("Identity PostgreSQL")]
    catalog --> catalogDb[("Catalog PostgreSQL<br/>products, stock, reservations")]
    gateway -. "rate limits + token revocation lookup" .-> redis[("Redis")]
    inventory["inventory-service<br/>Foundation; not active in this flow"] -.-> catalog
    payment["payment-service<br/>Foundation; not active in this flow"] -.-> order

    classDef entry fill:#243b65,color:#fff,stroke:#243b65
    classDef active fill:#e7f2ff,color:#172033,stroke:#5579a8
    classDef infra fill:#f0f3f7,color:#172033,stroke:#8793a5
    classDef foundation fill:#fff6e6,color:#55411e,stroke:#d9aa55
    class gateway entry
    class identity,catalog,order active
    class orderDb,kafka,identityDb,catalogDb,redis infra
    class inventory,payment foundation
```

The diagram shows the implemented core path. Inventory and payment have
contracts or workspace foundations, but are not yet the owners of live stock or
payment processing.

```text
.
├── contracts/                  # Protobuf gRPC APIs and Kafka event schemas
│   ├── proto/                  # Versioned synchronous service contracts
│   └── events/                 # Versioned asynchronous event payloads
├── edge/
│   ├── api-gateway/            # Public REST API; calls backend services
│   ├── bff-web/                # Optional web-specific boundary
│   └── bff-mobile/             # Optional mobile-specific boundary
├── services/
│   ├── identity-service/       # Authentication, users, token/session logic
│   ├── catalog-service/        # Product APIs, stock, reservations, Kafka consumer
│   ├── order-service/          # Order APIs, state, outbox, Kafka producer/consumer
│   ├── inventory-service/      # Planned stock ownership; foundation only
│   ├── payment-service/        # Planned payment workflows; foundation only
│   ├── cart-service/           # Cart service foundation
│   ├── search-service/         # Search service foundation
│   ├── notification-service/   # Notification service foundation
│   └── media-service/          # Media service foundation
├── packages/
│   ├── proto-gen/              # Generated gRPC types and event codecs
│   ├── grpc-kit/               # gRPC server/client helpers and health
│   ├── messaging-kit/          # Kafka, outbox, event and consumer helpers
│   ├── cache-kit/              # Shared cache helpers
│   ├── observability/          # Logging, correlation IDs, metrics, tracing
│   ├── config/                 # Shared environment validation
│   └── errors/                 # Shared domain, HTTP and gRPC errors
├── platform/
│   ├── docker/                 # Shared container build assets
│   ├── k8s/                    # Kubernetes base, services and overlays
│   ├── terraform/              # Infrastructure definitions
│   └── observability/          # Prometheus, Grafana and OpenTelemetry config
├── tools/                      # Codegen, contract checks, helpers and tests
├── docs/                       # API, architecture, ADRs and runbooks
├── docker-compose.yml          # Local development stack
├── package.json                # npm workspaces and root scripts
└── turbo.json                  # Monorepo task pipeline
```

### How services communicate

| Caller | Receiver | Communication | Purpose |
| --- | --- | --- | --- |
| Web/mobile client | API gateway | HTTP/JSON REST | Single public API boundary; validates input, applies limits and propagates request context. |
| API gateway | Identity service | gRPC, versioned Protobuf | Register/login/refresh and user APIs. For protected requests, the gateway validates JWTs locally with its configured public key and checks revocation state in Redis. |
| API gateway | Catalog service | gRPC, versioned Protobuf | List/get products and perform admin product operations. |
| API gateway | Order service | gRPC, versioned Protobuf | Create, retrieve, list and update orders. |
| Order service | Catalog service | gRPC, versioned Protobuf | Read current product/price, reserve stock, and release stock. These calls use deadlines and resilient retry handling. |
| Order service | Its PostgreSQL database | Prisma transactions | Persist orders, items, idempotency records, and outbox events atomically. |
| Order service | Kafka | Protobuf events via transactional outbox | Publish committed order and stock-release events asynchronously. |
| Catalog service | Kafka | Protobuf event consumer/producer | Consume order/release events; report reservation failures and release reserved stock. |
| Catalog service | Order service | gRPC | Reconcile aged reservations against order state, preventing an expired reservation from releasing stock for a paid order. |
| Gateway | Redis | Redis client | Store rate-limit state. Redis is not a service-to-service message bus. |

Synchronous calls are appropriate when the caller needs an immediate answer
(for example, whether a product exists or stock can be reserved). Kafka is used
for work that must follow a committed change without making the HTTP request wait
for every downstream consumer. gRPC messages and Kafka payloads come from
versioned contracts under `contracts/`; services do not share another service's
database tables or Prisma client.

### Example scenario: customer places an order

Suppose a signed-in customer submits `POST /api/orders` with two units of
product `p-100` and an `Idempotency-Key`.

1. **The gateway accepts and authenticates the request.** (The customer obtained
   the bearer token earlier through login with Identity.) The gateway verifies
   the token locally and checks revocation state in Redis, validates item IDs
   and quantities, enforces request limits, and
   forwards the correlation ID, authenticated user context and idempotency key.
2. **The order service checks for a replay.** The idempotency key is scoped to
   the customer. Repeating the same request returns the saved response; reusing
   the key with a different item payload is rejected.
3. **The order service gets authoritative product data.** It calls the catalog
   service over gRPC for each product and uses the returned current price to
   calculate the order total. A missing product or unavailable catalog produces
   an error rather than accepting an order with guessed product data.
4. **The order service reserves stock synchronously.** It calls the catalog
   service's `ReserveStock` RPC. Catalog atomically checks and decrements stock
   in its own database and records a reservation. If stock is insufficient, the
   request fails and no order is created.
5. **The order is persisted with an event.** In one order-database transaction,
   the service creates the `PENDING` order, its line items, an idempotency record,
   and an `OrderCreated` outbox row. The HTTP response can then return the new
   order without waiting for Kafka consumers.
6. **The outbox publishes asynchronously.** The order worker publishes the
   committed event to `order.created.v1`. Catalog consumes it idempotently and
   verifies that the reservation exists. If it does not, catalog emits
   `inventory.stock-reservation-failed.v1`; the order service consumes that
   event and cancels an order that is still eligible for cancellation.
7. **A cancellation releases stock.** If the customer cancels an eligible order,
   the order service changes its state and writes `StockReleaseRequested` to its
   outbox in the same transaction. Catalog consumes the event, restores stock,
   and marks the reservation released. If order creation fails after reservation,
   the order service attempts an immediate compensating release.
8. **An abandoned reservation is reconciled.** Catalog periodically asks order
   service about reservations older than 15 minutes. Order service atomically
   cancels an expired pending order before allowing stock release; if the order
   is paid/shipped/completed, reconciliation keeps the reservation committed.

```mermaid
sequenceDiagram
    autonumber
    actor Customer
    participant Gateway as API Gateway
    participant Identity as Identity Service
    participant Order as Order Service
    participant OrderDB as Order PostgreSQL
    participant Catalog as Catalog Service
    participant CatalogDB as Catalog PostgreSQL
    participant Kafka

    Customer->>Gateway: POST /api/orders + bearer token + idempotency key
    Note over Customer,Identity: Login/register obtain tokens through Identity before checkout
    Gateway->>Gateway: Verify JWT and check Redis revocation state
    Gateway->>Gateway: Validate request and attach user context
    Gateway->>Order: gRPC CreateOrder(items, user, key)
    Order->>Catalog: gRPC GetProduct(p-100)
    Catalog-->>Order: product name and current price
    Order->>Catalog: gRPC ReserveStock(orderId, items)
    Catalog->>CatalogDB: Transaction: decrement stock + create reservation
    CatalogDB-->>Catalog: reservation committed
    Catalog-->>Order: reservation accepted
    Order->>OrderDB: Transaction: order + items + idempotency + outbox
    OrderDB-->>Order: order persisted as PENDING
    Order-->>Gateway: order response
    Gateway-->>Customer: 201 Created
    Order->>Kafka: Outbox publishes OrderCreated
    Kafka-->>Catalog: order.created.v1
    Catalog->>CatalogDB: Idempotently verify reservation
```

**Current scope:** the reservation and order-created flow above is implemented
with catalog still owning stock. Inventory and payment are not yet active
participants in checkout: inventory ownership/reservations require a migration
and completed handlers, and payment provider processing is not implemented.
Likewise, cart, search, notification and media workspaces are foundations rather
than completed workflows.

## Getting started

Requires Node.js 22 and npm 10 or later.

```sh
npm ci
npm run db:generate
npm run contracts:check
npm run build
npm run check
```

For the local stack, copy `.env.example` to `.env`, configure its values, and
start the services:

```sh
docker compose up --build -d
curl http://localhost:8081/health/ready
```

See the [local development guide](docs/runbooks/local-development.md),
[API reference](docs/API.md), [architecture](docs/architecture.md), and
[migration notes](docs/migration.md).
