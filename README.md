<div align="center">

# TopChoice

**An Arabic e-commerce platform built as microservices and designed for Google Cloud from the ground up**

Ten independent services · Distributed Saga with compensation · Arabic RTL Next.js storefront · Complete admin dashboard

</div>

---

## 1. At a glance

| | |
|---|---|
| **Services** | 10 microservices in three languages — Java 21 · Node 22 · Python 3.12 |
| **Cloud** | Google Cloud — GKE · Cloud SQL · Memorystore · Managed Kafka · Firestore |
| **Storage** | PostgreSQL · MongoDB · Redis · OpenSearch · Cloud Storage |
| **Consistency** | Orchestrated Saga + Transactional Outbox + idempotency keys |
| **Tests** | 271 unit tests · 9 contention tests on real PostgreSQL · 40 storefront cases · 28 admin-dashboard cases |
| **Local development** | `make up` — twenty containers, no Java or Python installed on your machine |

```bash
make up && make seed
```

Then open <http://localhost:3000>.

---

## 2. System architecture

A request enters at the edge, passes through a single BFF that assembles what the page needs, and ends at the service that solely owns its data. No service reads another service's database — communication is either a synchronous call through the gateway or an asynchronous event over Kafka.

```mermaid
flowchart TB
    subgraph client["Client"]
        BR["Browser / app"]
    end

    subgraph edge["Edge — Google Cloud"]
        DNS["Cloud DNS"]
        LB["Global External<br/>Application LB"]
        CDN["Cloud CDN"]
        ARMOR["Cloud Armor<br/>WAF + DDoS"]
    end

    subgraph gke["GKE — private regional cluster"]
        WEB["web<br/>Next.js 15 SSR"]
        GW["api-gateway<br/>Node · Fastify · BFF"]

        subgraph svc["Domain services"]
            IDN["identity"]
            CAT["catalog"]
            INV["inventory"]
            ORD["order<br/>Saga orchestrator"]
            PAY["payment"]
            CRT["cart"]
            SRCH["search"]
            REC["recommendation"]
            NOTIF["notification"]
        end
    end

    subgraph data["Data layer"]
        SQL["Cloud SQL<br/>PostgreSQL · regional HA"]
        MONGO["MongoDB Atlas<br/>via PSC"]
        REDIS["Memorystore<br/>Redis Cluster"]
        OS["OpenSearch<br/>StatefulSet on GKE"]
        FS["Firestore<br/>sessions · idempotency"]
        GCS["Cloud Storage<br/>media"]
    end

    subgraph async["Events"]
        KAFKA["Managed Service<br/>for Apache Kafka"]
        PS["Pub/Sub"]
    end

    subgraph ai["AI"]
        RETAIL["Vertex AI Search<br/>for commerce"]
    end

    BR --> DNS --> LB
    LB --> ARMOR
    ARMOR --> CDN
    CDN --> WEB
    CDN --> GW

    WEB -.->|SSR| GW
    GW --> IDN & CAT & INV & ORD & PAY & CRT & SRCH & REC

    IDN & ORD & PAY & INV --> SQL
    CAT --> MONGO
    CRT & GW & REC --> REDIS
    SRCH --> OS
    GW --> FS
    CAT --> GCS
    REC --> RETAIL

    ORD <--> KAFKA
    PAY <--> KAFKA
    INV <--> KAFKA
    CAT --> KAFKA
    KAFKA --> SRCH
    KAFKA --> NOTIF
    NOTIF --> PS

    classDef gcp fill:#0c4a54,stroke:#07333b,color:#fff
    classDef app fill:#f5a524,stroke:#c97f0a,color:#10242b
    classDef store fill:#0e9f6e,stroke:#075e43,color:#fff
    class DNS,LB,CDN,ARMOR,PS,RETAIL,KAFKA gcp
    class WEB,GW,IDN,CAT,INV,ORD,PAY,CRT,SRCH,REC,NOTIF app
    class SQL,MONGO,REDIS,OS,FS,GCS store
```

### Order creation path — orchestrated Saga

The problem: creating an order touches three databases across three services. Distributed transactions (2PC) lock resources across the network and turn one service's failure into everyone's failure. The alternative adopted here: every step is a local transaction, and `order-service` coordinates and compensates on failure.

```mermaid
sequenceDiagram
    autonumber
    participant C as Customer
    participant G as api-gateway
    participant O as order-service
    participant K as Kafka
    participant I as inventory-service
    participant P as payment-service
    participant N as notification

    C->>G: POST /orders + Idempotency-Key
    G->>O: Create order
    Note over O: Single transaction:<br/>persist PENDING order<br/>+ outbox row
    O-->>C: 202 — order number

    O->>K: order.created
    K->>I: Reserve stock
    alt Stock available
        I->>K: inventory.reserved
        K->>O: ← state AWAITING_PAYMENT
        O->>K: payment.requested
        K->>P: Capture payment
        alt Payment succeeded
            P->>K: payment.captured
            K->>O: ← state CONFIRMED
            O->>K: notification.command
            K->>N: Send order confirmation
        else Payment failed
            P->>K: payment.failed
            K->>O: Compensate
            O->>K: inventory.release
            K->>I: Release held quantity
            Note over O: State CANCELLED
        end
    else Out of stock
        I->>K: inventory.rejected
        K->>O: State CANCELLED
    end
```

**Three mechanisms protect this path:**

| Mechanism | The problem it solves |
|---|---|
| **Transactional Outbox** | Writing to the database and publishing the event cannot be one transaction. We write the event to an `outbox` table inside the same order transaction, then a relay reads and publishes it. Either both happen or neither does. |
| **`processed_events`** | Kafka guarantees at-least-once delivery, so duplicates are inevitable. Every consumer records `(event_id, consumer)` with a unique key, so a duplicate event is ignored with no effect. |
| **`Idempotency-Key`** | A double-click on "Pay" or a network retry must not produce two orders. The key is stored and linked to the resulting order. |

---

## 3. Database architecture

The governing rule: **one database per service**. No cross-boundary foreign keys — the relationship between one service and another is represented by an abstract ID resolved via API or event. The price is that some data is duplicated (product title and price inside `order_items`); the payoff is that changing a price in the catalog does not alter an invoice issued last month.

```mermaid
erDiagram
    USERS ||--o{ USER_ROLES : "has"
    USERS ||--o{ ADDRESSES : "owns"
    USERS ||--o{ REFRESH_TOKENS : "issues"

    USERS {
        uuid id PK
        citext email UK "case-insensitive"
        varchar phone UK
        text password_hash "BCrypt"
        varchar full_name
        varchar status "ACTIVE | SUSPENDED"
        timestamptz created_at
    }
    USER_ROLES {
        uuid user_id FK
        varchar role "CUSTOMER | ADMIN"
    }
    ADDRESSES {
        uuid id PK
        uuid user_id FK
        varchar city
        numeric lat
        numeric lng
        boolean is_default
    }
    REFRESH_TOKENS {
        uuid id PK
        uuid user_id FK
        varchar token_hash UK "SHA-256 — we never store the token"
        uuid family_id "for reuse detection"
        timestamptz revoked_at
    }

    ORDERS ||--|{ ORDER_ITEMS : "contains"
    ORDERS {
        uuid id PK
        varchar order_number UK
        uuid user_id "no FK — service boundary"
        varchar status "state machine"
        bigint subtotal_minor "piasters, not decimals"
        bigint tax_minor
        bigint total_minor
        jsonb shipping_address "snapshot at order time"
        uuid payment_id
        bigint version "optimistic lock"
    }
    ORDER_ITEMS {
        uuid id PK
        uuid order_id FK
        varchar sku "no FK — service boundary"
        varchar title "snapshot: unaffected by catalog changes"
        bigint unit_price_minor
        integer quantity
    }
    OUTBOX {
        uuid id PK
        varchar aggregate_id
        varchar event_type
        varchar topic
        jsonb payload
        integer attempts
        timestamptz published_at "NULL = not published"
    }
    IDEMPOTENCY_KEYS {
        varchar key PK
        uuid user_id
        uuid order_id
    }

    PAYMENTS ||--o{ REFUNDS : "refunded through"
    PAYMENTS ||--o{ PAYMENT_AUDIT : "records"
    PAYMENTS {
        uuid id PK
        uuid order_id UK "one-to-one with order"
        bigint amount_minor
        varchar status "REQUIRES_AUTH → CAPTURED"
        varchar provider_ref "gateway reference"
    }
    REFUNDS {
        uuid id PK
        uuid payment_id FK
        bigint amount_minor
        varchar status
    }
    PAYMENT_AUDIT {
        bigserial id PK
        uuid payment_id
        varchar from_status
        varchar to_status
        timestamptz created_at
    }

    STOCK_ITEMS ||--o{ RESERVATIONS : "reserved from"
    STOCK_ITEMS {
        varchar sku PK
        varchar warehouse_id
        integer on_hand "CHECK >= 0"
        integer reserved "CHECK >= 0"
        bigint version "optimistic lock"
    }
    RESERVATIONS {
        uuid id PK
        uuid order_id
        varchar sku FK
        integer quantity
        varchar status "HELD | COMMITTED | RELEASED"
        timestamptz expires_at "expired holds are auto-released"
    }

    PROCESSED_EVENTS {
        uuid event_id PK "with consumer"
        varchar consumer PK
        timestamptz processed_at
    }
```

> `PROCESSED_EVENTS` is not a single table — there is a copy in every consuming service
> (order · payment · inventory), because duplicate suppression is the consumer's responsibility, not the producer's.

### Store distribution and why

| Store | Service | What it holds | Why this store specifically |
|---|---|---|---|
| **Cloud SQL** PostgreSQL | identity · order · payment · inventory | Users, orders, payments, inventory | Money and inventory: we need ACID, row locks under contention, and an accounting audit trail. No substitute. |
| **MongoDB Atlas** | catalog | Product and category documents | Every category has a completely different shape: a shoe size is not a camera resolution. A rigid schema here means dozens of empty columns or an EAV table. |
| **Memorystore** Redis | cart · gateway · recommendation | Cart, cache, rate limits | The cart is high-frequency ephemeral data. Losing it is annoying, not catastrophic, and making it transactional costs more than it is worth. |
| **OpenSearch** | search | Product index | Arabic search with morphological analysis, facets, and relevance ranking. PostgreSQL can do `LIKE`, not this. |
| **Firestore** | gateway | Sessions and idempotency keys | Key/value with native TTL and automatic scaling. It was DynamoDB on AWS. |
| **Cloud Storage** | catalog | Product images | Large objects behind a CDN. |

### Product document shape

```jsonc
{
  "sku": "TC-APL-IP15-128-BLK",
  "slug": "apple-iphone-15-128gb-black",
  "title":       { "ar": "…", "en": "iPhone 15" },          // multilingual text
  "description": { "ar": "…", "en": "…" },
  "brand":       { "id": "apple", "name": "Apple" },
  "categoryPath": ["electronics", "mobiles", "smartphones"],
  "price":  { "currency": "EGP", "amountMinor": 4499900, "wasMinor": 5299900 },
  "images": ["https://…"],
  "attributes": { "storage": "128GB", "color": "Black" },   // free-form schema per category
  "variants":   [{ "sku": "…", "attributes": { … } }],
  "rating": { "average": 4.6, "count": 1284 },
  "tags": ["express", "bestseller"],
  "status": "ACTIVE",                                        // archive, don't delete
  "version": 7
}
```

### The money rule

All amounts are `BIGINT` in minor units (piasters), never `FLOAT` or `DOUBLE` anywhere.
`0.1 + 0.2 ≠ 0.3` in floating point, and a one-millieme difference across a million orders is an accounting scandal.
Conversion happens once at the presentation boundary: the admin enters `1250.50`, we store `125050`.

---

## 4. Services

| # | Service | Language | Store | Responsibility |
|---|---|---|---|---|
| 1 | `api-gateway` | Node · Fastify | Redis | BFF, routing, JWT, rate limiting, response caching |
| 2 | `identity-service` | Java · Spring Boot | PostgreSQL | Registration, login, refresh rotation, addresses |
| 3 | `catalog-service` | Java · Spring Boot | MongoDB | Products, categories, brands, pricing |
| 4 | `inventory-service` | Java · Spring Boot | PostgreSQL | Stock, reservation and release |
| 5 | `order-service` | Java · Spring Boot | PostgreSQL | Orders + **Saga orchestrator** + Outbox |
| 6 | `payment-service` | Java · Spring Boot | PostgreSQL | Authorization, capture, refunds |
| 7 | `cart-service` | Node · Fastify | Redis | Cart (guest + user) and merge on login |
| 8 | `notification-service` | Node | Pub/Sub | Email / SMS / Web-Push from Kafka events |
| 9 | `search-service` | Python · FastAPI | OpenSearch | Search, filters, facets, autocomplete |
| 10 | `recommendation-service` | Python · FastAPI | Vertex AI + Redis | "Recommended for you" and "Bought together" |

### Kafka topics

| Topic | Producer | Consumers |
|---|---|---|
| `order.events.v1` | order | inventory · payment |
| `inventory.events.v1` | inventory | order |
| `payment.events.v1` | payment | order |
| `catalog.product.v1` | catalog | search |
| `notification.commands.v1` | order | notification |

---

## 5. Infrastructure on Google Cloud

```mermaid
flowchart LR
    subgraph vpc["VPC — me-central1"]
        subgraph sub["Subnetwork + secondary ranges"]
            NODES["GKE nodes<br/>private, no public IP"]
            PODS["Pod range"]
            SVCS["Service range"]
        end
        NAT["Cloud NAT<br/>+ Cloud Router"]
        PSA["Private Service Access"]
        PSC["Private Service Connect"]
    end

    subgraph managed["Managed services"]
        CSQL["Cloud SQL"]
        MEM["Memorystore"]
        MK["Managed Kafka"]
        FSTORE["Firestore"]
    end

    ATLAS["MongoDB Atlas"]

    subgraph platform["Platform"]
        AR["Artifact Registry"]
        SM["Secret Manager"]
        KMS["Cloud KMS"]
        LOG["Cloud Logging<br/>Monitoring · Trace"]
    end

    NODES --> NAT
    NODES --> PSA --> CSQL & MEM & MK
    NODES --> PSC --> ATLAS
    NODES --> FSTORE
    NODES -.->|Workload Identity| SM & KMS
    AR -->|images| NODES
    NODES --> LOG

    classDef net fill:#0c4a54,stroke:#07333b,color:#fff
    classDef mgd fill:#0e9f6e,stroke:#075e43,color:#fff
    classDef plat fill:#f5a524,stroke:#c97f0a,color:#10242b
    class NODES,PODS,SVCS,NAT,PSA,PSC net
    class CSQL,MEM,MK,FSTORE,ATLAS mgd
    class AR,SM,KMS,LOG plat
```

**No static keys anywhere.** Pods authenticate with **Workload Identity**, and the GitHub Actions deployment pipeline authenticates with **Workload Identity Federation** — no service-account JSON file stored as a repository secret.

| Category | Service |
|---|---|
| Orchestration | Private regional GKE · Node auto-provisioning · HPA · KEDA |
| Databases | Cloud SQL PostgreSQL (HA + PITR) · MongoDB Atlas · Memorystore Redis Cluster · Firestore |
| Events | Managed Service for Apache Kafka · Pub/Sub |
| Edge | Global External ALB · Cloud CDN · Cloud Armor · Cloud DNS · Certificate Manager |
| Platform | Artifact Registry · Secret Manager · Cloud KMS · Cloud Storage |
| AI | Vertex AI Search for commerce |
| Observability | Cloud Logging · Managed Service for Prometheus (Micrometer metrics + PodMonitoring + alerting rules) |

> **To be candid:** Google Cloud has no managed OpenSearch service and no native email service.
> We run OpenSearch as a StatefulSet on GKE and use SendGrid for email. The details
> and the cost of this decision are in [docs/02-gcp-services.md](docs/02-gcp-services.md).

---

## 6. Local development

Requirements: Docker and Docker Compose only. No Java, Maven, or Python on your machine —
every build happens inside a container.

```bash
make up      # twenty containers: databases + Kafka + OpenSearch + mocks + services
make seed    # sample data
make smoke        # 40 integration cases on the storefront
make admin-test   # 28 integration cases on the admin dashboard
make test         # unit tests for all services + architecture checks
make integration  # inventory contention on real PostgreSQL
make down    # stop
```

| Interface | URL |
|---|---|
| Storefront | <http://localhost:3000> |
| Admin dashboard | <http://localhost:3000/admin> |
| API Gateway | <http://localhost:8080> |
| OpenSearch Dashboards | <http://localhost:5601> |
| Kafka UI | <http://localhost:8090> |
| Mailpit (email testing) | <http://localhost:8025> |

| Account | Email | Password |
|---|---|---|
| Customer | `demo@topchoice.local` | `Passw0rd!` |
| Admin | `admin@topchoice.local` | `Admin@123` |

### Unit tests

271 tests on domain logic, with no containers or database — they run in seconds:

| Service | What it guards |
|---|---|
| `order-service` | Order state machine: terminal states absorb, no going backwards, `CONFIRMED → DELIVERED` is rejected, and every pre-shipment state has a path to cancellation. Money math: tax after discount, discount capped by cart value, and no floating-point fractions |
| `inventory-service` | The invariant `available = onHand − reserved` across a full lifecycle, rejecting reservations above availability, and duplicate releases never driving reserved negative |
| `identity-service` | Rejecting well-known keys despite sufficient length, and the token revocation timestamp staying unchanged on repetition |
| `payment-service` | Capturing without a reference preserves the authorization reference, and re-authorization clears the previous failure code |
| `catalog-service` | The discount percentage is computed from the old price and rounded, not truncated — the same cases are tested in the TypeScript version to guarantee both numbers match |
| `api-gateway` | Blocking admin routes at the edge: 40 different encodings of the same word (percent, double, array parameters, path traversal) after a vulnerability allowed full admin access without authentication |
| `cart-service` | Merging at login takes the maximum, not the sum — summing gives the customer double what they wanted when they add the same product on two devices |
| `notification-service` | HTML escaping in every field controlled by the user or the shipping company: the template passes through no other sanitization before sending |
| `search-service` | Pagination rounds up (21 results = two pages), price ranges are contiguous with no gaps, and aggregation is on the field defined in the mapping |
| `recommendation-service` | The fallback engine: excludes seen items, no duplicates, and a Redis outage empties the section rather than dropping the page |
| `frontend` | Division by 100 happens only at render time, and the formatter cache does not conflate a version with currency and one without it. Card badge selection: only one, in a fixed priority order, and urgency is a minority — otherwise the color loses its meaning |

### Integration tests

Unit tests check in-memory logic; some of the most dangerous behavior does not live there at all.
`make integration` runs nine tests against real PostgreSQL:

**Overselling.** Thirty threads race for twenty units from a single starting gun. The
`StockItem.reserve` logic is perfectly correct in memory, but two concurrent requests read the
same row before either writes, so both see "available" and reserve together. What prevents this is
`SELECT … FOR UPDATE` at the engine level — behavior that does not exist in an in-memory database.

**Schema constraints.** `CHECK (on_hand >= 0)` lives in the database, not the code,
and is the last net if a write path bypasses domain logic.

**Outbox and optimistic locking.** Eight "instances" poll the queue together so no row
is claimed twice, and a lost write to the order is rejected by optimistic lock instead of
erasing a payment confirmation that arrived at the same moment.

> **We verified the tests weren't vacuously green** by removing the mechanism under test and
> confirming failure. This exposed a real flaw in a test we wrote: "no duplicates in the outbox"
> passed even after removing `SKIP LOCKED`, because `FOR UPDATE` alone also prevents duplication —
> it blocks the second poller until the first commits. What distinguishes `SKIP LOCKED` is
> **not blocking**, not safety. The test was rewritten: one transaction holds an open lock while
> another polls, and it fails with a timeout when `SKIP LOCKED` is removed.

The name ends with `IT` so `mvn test` does not pick it up; failsafe runs it only in
`mvn verify`. A unit test that fails on a machine that hasn't started the stack gets its
result ignored quickly — and that is the fastest way for a test suite to die.

**What the smoke test covers:** health · catalog and categories · assembled product page ·
Arabic and English search and autocomplete · recommendations · inventory · login and wrong-password
rejection · cart and server-computed total · **the full Saga**
(`PENDING → AWAITING_PAYMENT → CONFIRMED` within seconds) · pricing from its source · duplicate
order prevention · blocking internal and admin routes at the edge.

---

## 7. Deployment to Google Cloud

```bash
make tf-init
make tf-plan
make tf-apply
make kubeconfig
make deploy-gke
```

The step-by-step guide is in [docs/06-deployment-gke.md](docs/06-deployment-gke.md).

---

## 8. Documentation

| Document | Contents |
|---|---|
| [01-architecture.md](docs/01-architecture.md) | Architecture, diagrams, order flow, the Saga |
| [02-gcp-services.md](docs/02-gcp-services.md) | Every GCP service used and why — and the alternatives rejected |
| [03-data-model.md](docs/03-data-model.md) | SQL/NoSQL data models and Kafka events |
| [04-scalability.md](docs/04-scalability.md) | Scaling, load balancing, caching, resilience |
| [05-local-development.md](docs/05-local-development.md) | Local development guide |
| [06-deployment-gke.md](docs/06-deployment-gke.md) | Deploying to GKE step by step |
| [07-security.md](docs/07-security.md) | Security and compliance |
| [08-admin-dashboard.md](docs/08-admin-dashboard.md) | Admin dashboard: screens, permissions, and server rules |
| [09-production-readiness.md](docs/09-production-readiness.md) | **What is ready and what is not** — and what must be closed before the first customer |

### Architecture decisions (ADRs)

| # | Decision | Summary |
|---|---|---|
| [0001](docs/adr/0001-microservices-boundaries.md) | Service boundaries | Split by context boundaries, not technical layers |
| [0002](docs/adr/0002-saga-over-2pc.md) | Saga instead of 2PC | No distributed transactions — central coordination with compensation |
| [0003](docs/adr/0003-polyglot-persistence.md) | Polyglot persistence | The store follows the data shape and consistency requirements |
| [0004](docs/adr/0004-bff-gateway.md) | BFF gateway | One network round trip instead of four, and centralized graceful degradation |
| [0005](docs/adr/0005-gke-over-alternatives.md) | GKE instead of Cloud Run | Long-lived workloads + portability — while acknowledging the complexity cost |

---

## 9. Visual identity

**"Petrol & Saffron"** — derived from the market itself rather than a generic palette: petroleum blue
from Islamic ceramic glaze, saffron from the spice market, and pomegranate from the fruit.

| Role | Value | Usage |
|---|---|---|
| Brand | `#0C4A54` | Header, footer, structural surfaces — white text at 11:1 contrast |
| Action | `#F5A524` | One primary button per screen, badges, focus ring |
| Discount | `#D81E5B` | Strikethrough price, wishlist, urgency |
| Savings | `#0E9F6E` | Discount percentage, availability, rating |
| Ink | `#10242B` | Text — with a petrol tint that harmonizes with the brand |

The governing rule that keeps the page from turning into a carnival: **petrol owns the chrome,
saffron owns action, and the rest is purely semantic.** No decorative color — if it carries no
meaning, gray is more correct.

**Fonts:** `Cairo` for Arabic and all UI text, and `Bricolage Grotesque` for Latin —
the logo and numerals. Division by role, not by mood.

**Logo:** a square stamp with rounded corners and a checkmark whose long arm extends beyond the
stamp's boundary upward — ✓ and ↑ in one form: Choice and Top. It is the only element in the UI
allowed to break its container.

---

## 10. Repository structure

```
.
├── frontend/web/                  Next.js 15 · storefront and admin dashboard
├── services/                      ten services
│   ├── api-gateway/               Node · Fastify · BFF
│   ├── identity-service/          Java · Spring Boot
│   ├── catalog-service/           Java · Spring Boot
│   ├── inventory-service/         Java · Spring Boot
│   ├── order-service/             Java · Spring Boot · Saga
│   ├── payment-service/           Java · Spring Boot
│   ├── cart-service/              Node · Fastify
│   ├── notification-service/      Node
│   ├── search-service/            Python · FastAPI
│   └── recommendation-service/    Python · FastAPI
├── infra/
│   ├── terraform/                 Google Cloud infrastructure as code
│   └── k8s/                       Kustomize: base + overlays (dev/prod)
├── deploy/docker-compose.yml      complete local environment
├── scripts/                       seed · smoke test · dashboard test
└── docs/                          architecture documentation and ADRs
```

---

## 11. License

[MIT](LICENSE).
