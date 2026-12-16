# Payment Gateway - Design Document

A distributed payment gateway with saga pattern orchestration, exactly-once semantics, and double-entry ledger built in Go.

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           CLIENT LAYER                                       │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐                      │
│  │ Merchant SDK │  │ Admin Portal │  │ Webhook      │                      │
│  │ (REST API)   │  │ (Dashboard)  │  │ Receiver     │                      │
│  └──────────────┘  └──────────────┘  └──────────────┘                      │
└─────────────────────────────────────────────────────────────────────────────┘
                                    │
                              REST / gRPC
                                    │
┌─────────────────────────────────────────────────────────────────────────────┐
│                           API GATEWAY                                        │
│  • Idempotency key validation (Redis)                                        │
│  • Rate limiting (token bucket)                                              │
│  • JWT authentication / API key validation                                   │
│  • Request tracing (OpenTelemetry)                                           │
└─────────────────────────────────────────────────────────────────────────────┘
                                    │
        ┌───────────────────────────┼───────────────────────────┐
        ▼                           ▼                           ▼
┌──────────────────┐      ┌──────────────────┐      ┌──────────────────┐
│   Payment        │      │     Ledger       │      │   Settlement     │
│   Service        │◄────►│     Service      │◄────►│   Service        │
│                  │      │                  │      │                  │
│ • PaymentIntent  │      │ • Double-entry   │      │ • Bank transfers │
│ • Transaction    │      │ • Account mgmt   │      │ • ACH processing │
│   state machine  │      │ • Balance calc   │      │ • Wire transfers │
│ • Fraud checks   │      • • Audit trail    │      │ • Payouts        │
└──────────────────┘      └──────────────────┘      └──────────────────┘
        │                           │                           │
        └───────────────────────────┼───────────────────────────┘
                                    │
┌─────────────────────────────────────────────────────────────────────────────┐
│                           EVENT BUS (Kafka / NATS)                           │
│                                                                              │
│  Topics: payment.created, payment.captured, ledger.posted,                  │
│          settlement.initiated, settlement.completed, saga.compensated        │
└─────────────────────────────────────────────────────────────────────────────┘

> **Future Enhancement:** DMQ could be used for async notification delivery
> (email, SMS, webhooks) separate from the core payment event bus.
                                    │
        ┌───────────────────────────┼───────────────────────────┐
        ▼                           ▼                           ▼
┌──────────────────┐      ┌──────────────────┐      ┌──────────────────┐
│   Saga           │      │    Outbox        │      │    DLQ           │
│   Orchestrator   │      │    Worker        │      │    Handler       │
│                  │      │                  │      │                  │
│ • Step execution │      │ • Poll outbox    │      │ • Retry logic    │
│ • Compensation   │      │ • Publish events │      │ • Alerting       │
│ • State recovery │      │ • Mark processed │      │ • Manual replay  │
└──────────────────┘      └──────────────────┘      └──────────────────┘
                                    │
┌─────────────────────────────────────────────────────────────────────────────┐
│                           DATA LAYER                                         │
│                                                                              │
│   PostgreSQL (CockroachDB)              Redis                               │
│   ├── payments                          ├── idempotency_keys                │
│   ├── ledger_accounts                  ├── distributed_locks               │
│   ├── ledger_entries                   ├── rate_limit_counters              │
│   ├── saga_state                       └── cache                            │
│   └── outbox                                                               │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Core Components

### 1. Payment Service (`/services/payment`)

| File | Purpose |
|------|---------|
| `service.go` | Main service, dependency injection |
| `payment_intent.go` | PaymentIntent CRUD, state transitions |
| `transaction.go` | Transaction lifecycle, authorization |
| `fraud.go` | Fraud detection rules, risk scoring |
| `webhook.go` | Webhook delivery with retries |

**Payment State Machine:**
```
                    ┌──────────────┐
                    │   CREATED    │
                    └──────┬───────┘
                           │ authorize
                           ▼
                    ┌──────────────┐
          ┌────────│ AUTHORIZED   │────────┐
          │        └──────────────┘        │
          │ capture                     │ cancel
          ▼                              ▼
   ┌──────────────┐               ┌──────────────┐
   │   CAPTURED   │               │   CANCELLED  │
   └──────┬───────┘               └──────────────┘
          │ refund
          ▼
   ┌──────────────┐
   │   REFUNDED   │
   └──────────────┘
```

### 2. Ledger Service (`/services/ledger`)

| File | Purpose |
|------|---------|
| `service.go` | Main service, dependency injection |
| `account.go` | Chart of accounts, account CRUD |
| `entry.go` | Double-entry posting, balance updates |
| `reconciliation.go` | Daily reconciliation, discrepancy detection |
| `audit.go` | Immutable audit trail, query interface |

**Double-Entry Model:**
```
Every transaction creates 2+ entries that MUST balance:

Payment Capture ($100):
┌─────────────────────┬───────────────────┐
│      DEBIT          │      CREDIT       │
├─────────────────────┼───────────────────┤
│ Cash Account    $100│ Revenue       $100│
└─────────────────────┴───────────────────┘

Refund ($100):
┌─────────────────────┬───────────────────┐
│      DEBIT          │      CREDIT       │
├─────────────────────┼───────────────────┤
│ Refunds         $100│ Cash Account   $100│
└─────────────────────┴───────────────────┘

SET debit_total = credit_total (enforced by DB constraint)
```

### 3. Settlement Service (`/services/settlement`)

| File | Purpose |
|------|---------|
| `service.go` | Main service, dependency injection |
| `batch.go` | Settlement batch creation, scheduling |
| `ach.go` | ACH file generation (NACHA format) |
| `wire.go` | Wire transfer initiation |
| `reconciliation.go` | Bank statement reconciliation |

### 4. Saga Orchestrator (`/services/saga`)

| File | Purpose |
|------|---------|
| `orchestrator.go` | Saga execution engine |
| `definition.go` | Saga step definitions, compensation |
| `state.go` | Persistence, recovery, timeouts |
| `compensation.go` | Rollback execution, failure handling |

**Saga Example - Payment Capture:**
```
Step 1: ValidatePayment
    └── Compensate: No-op

Step 2: ReserveFunds (Ledger)
    └── Compensate: ReleaseFunds

Step 3: AuthorizeWithBank
    └── Compensate: VoidAuthorization

Step 4: PostToLedger
    └── Compensate: ReverseEntry

Step 5: ConfirmPayment
    └── Compensate: MarkAsFailed

If any step fails:
  1. Stop forward progress
  2. Execute compensations in reverse order
  3. Mark saga as COMPENSATED
```

### 5. Outbox Pattern (`/internal/outbox`)

| File | Purpose |
|------|---------|
| `outbox.go` | Outbox table operations |
| `worker.go` | Background poller, event publisher |
| `dedup.go` | Ensure exactly-once delivery |

**Outbox Flow:**
```
1. Begin transaction
2. Insert business entity (payment, ledger entry)
3. Insert event to outbox table (same transaction)
4. Commit transaction

Background Worker:
5. Poll outbox for unpublished events
6. Publish to Kafka
7. Mark as published (idempotent)
```

### 6. Idempotency Layer (`/internal/idempotency`)

| File | Purpose |
|------|---------|
| `middleware.go` | HTTP middleware for idempotency |
| `store.go` | Redis-backed key storage |
| `response.go` | Cached response retrieval |

**Idempotency Flow:**
```
Client sends: X-Idempotency-Key: <UUID>

1. Check Redis for existing key
   ├── Key exists: Return cached response (200/201)
   └── Key not exists: Proceed

2. Execute request handler

3. Store response in Redis with TTL (24h default)

4. Return response to client

Race condition: Use SETNX (SET if Not eXists)
```

---

## Project Structure

```
payment-gateway/
├── cmd/
│   ├── api/                    # API Gateway binary
│   │   └── main.go
│   ├── payment/                # Payment service binary
│   │   └── main.go
│   ├── ledger/                 # Ledger service binary
│   │   └── main.go
│   ├── settlement/             # Settlement service binary
│   │   └── main.go
│   ├── saga/                   # Saga orchestrator binary
│   │   └── main.go
│   └── migrate/                # DB migrations runner
│       └── main.go
├── api/
│   ├── proto/                  # Protobuf definitions
│   │   └── payment/v1/
│   │       └── payment.proto
│   └── openapi/                # OpenAPI specs
│       └── openapi.yaml
├── internal/
│   ├── idempotency/            # Idempotency middleware
│   │   ├── middleware.go
│   │   ├── store.go
│   │   └── response.go
│   ├── outbox/                 # Outbox pattern
│   │   ├── outbox.go
│   │   ├── worker.go
│   │   └── dedup.go
│   ├── circuitbreaker/         # Circuit breaker
│   │   └── circuitbreaker.go
│   ├── ratelimit/              # Rate limiting
│   │   └── ratelimit.go
│   ├── tracing/                # OpenTelemetry setup
│   │   └── tracing.go
│   └── messaging/              # Kafka/NATS abstraction
│       ├── producer.go
│       └── consumer.go
├── services/
│   ├── payment/
│   │   ├── service.go
│   │   ├── payment_intent.go
│   │   ├── transaction.go
│   │   ├── fraud.go
│   │   └── webhook.go
│   ├── ledger/
│   │   ├── service.go
│   │   ├── account.go
│   │   ├── entry.go
│   │   ├── reconciliation.go
│   │   └── audit.go
│   ├── settlement/
│   │   ├── service.go
│   │   ├── batch.go
│   │   ├── ach.go
│   │   ├── wire.go
│   │   └── reconciliation.go
│   └── saga/
│       ├── orchestrator.go
│       ├── definition.go
│       ├── state.go
│       └── compensation.go
├── migrations/
│   ├── 001_create_ledger.up.sql
│   ├── 001_create_ledger.down.sql
│   ├── 002_create_payments.up.sql
│   ├── 002_create_payments.down.sql
│   ├── 003_create_saga_state.up.sql
│   ├── 003_create_saga_state.down.sql
│   ├── 004_create_outbox.up.sql
│   └── 004_create_outbox.down.sql
├── pkg/
│   ├── money/                  # Money handling (no float!)
│   │   └── money.go
│   └── bank/                   # Bank integrations
│       ├── client.go
│       ├── ach.go
│       └── wire.go
├── configs/
│   ├── docker-compose.yaml
│   └── config.yaml
├── scripts/
│   └── start-dev.sh
├── go.mod
├── Makefile
└── README.md
```

---

## Database Schema

### Ledger Tables

```sql
-- Chart of accounts
CREATE TABLE accounts (
    id UUID PRIMARY KEY,
    code VARCHAR(20) UNIQUE NOT NULL,      -- e.g., '1000', '2000'
    name VARCHAR(100) NOT NULL,            -- e.g., 'Cash', 'Revenue'
    type VARCHAR(20) NOT NULL,             -- ASSET, LIABILITY, EQUITY, REVENUE, EXPENSE
    currency CHAR(3) NOT NULL,             -- ISO 4217
    normal_balance VARCHAR(10) NOT NULL,   -- DEBIT or CREDIT
    parent_id UUID REFERENCES accounts(id),
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Journal entry header (groups all lines for a transaction)
CREATE TABLE journals (
    id UUID PRIMARY KEY,
    reference_type VARCHAR(50) NOT NULL,   -- PAYMENT, REFUND, SETTLEMENT, TRANSFER
    reference_id UUID NOT NULL,
    description TEXT,
    posted_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Journal lines (individual debit/credit entries)
-- Immutable: append-only, never updated or deleted
CREATE TABLE journal_lines (
    id UUID PRIMARY KEY,
    journal_id UUID NOT NULL REFERENCES journals(id),
    account_id UUID NOT NULL REFERENCES accounts(id),
    amount BIGINT NOT NULL,                -- In smallest currency unit (cents)
    direction VARCHAR(10) NOT NULL,        -- DEBIT or CREDIT
    currency CHAR(3) NOT NULL,
    memo TEXT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Enforce double-entry: all lines in a journal must balance
CREATE OR REPLACE FUNCTION check_double_entry()
RETURNS TRIGGER AS $$
DECLARE
    debit_total BIGINT;
    credit_total BIGINT;
BEGIN
    SELECT 
        COALESCE(SUM(CASE WHEN direction = 'DEBIT' THEN amount ELSE 0 END), 0),
        COALESCE(SUM(CASE WHEN direction = 'CREDIT' THEN amount ELSE 0 END), 0)
    INTO debit_total, credit_total
    FROM journal_lines
    WHERE journal_id = NEW.journal_id;
    
    IF debit_total != credit_total THEN
        RAISE EXCEPTION 'Double-entry violation: debits (%) != credits (%)', 
            debit_total, credit_total;
    END IF;
    
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER double_entry_trigger
    AFTER INSERT ON journal_lines
    FOR EACH ROW EXECUTE FUNCTION check_double_entry();
```

### Payment Tables

```sql
-- Core payment record (intent + lifecycle states)
CREATE TABLE payments (
    id UUID PRIMARY KEY,
    merchant_id UUID NOT NULL,
    amount BIGINT NOT NULL,                -- Cents
    currency CHAR(3) NOT NULL,
    status VARCHAR(20) NOT NULL,           -- PENDING, AUTHORIZED, CAPTURED, CANCELLED, REFUNDED
    capture_method VARCHAR(20) NOT NULL,   -- AUTOMATIC, MANUAL
    metadata JSONB,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Charge attempts (auth, capture, refund, void operations)
CREATE TABLE charges (
    id UUID PRIMARY KEY,
    payment_id UUID NOT NULL REFERENCES payments(id),
    kind VARCHAR(20) NOT NULL,             -- AUTHORIZATION, CAPTURE, REFUND, VOID
    amount BIGINT NOT NULL,
    currency CHAR(3) NOT NULL,
    status VARCHAR(20) NOT NULL,           -- PENDING, SUCCEEDED, FAILED
    processor_ref VARCHAR(100),            -- External processor reference
    failure_code VARCHAR(50),
    failure_message TEXT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    completed_at TIMESTAMPTZ
);
```

### Saga Tables

```sql
-- Saga execution instance
CREATE TABLE sagas (
    id UUID PRIMARY KEY,
    kind VARCHAR(50) NOT NULL,             -- PAYMENT_CAPTURE, REFUND, SETTLEMENT
    status VARCHAR(20) NOT NULL,           -- RUNNING, COMPLETED, COMPENSATING, COMPENSATED, FAILED
    current_step INT NOT NULL DEFAULT 0,
    input JSONB NOT NULL,                  -- Original input
    output JSONB,                          -- Final output
    compensation_state JSONB,              -- State for compensation
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    completed_at TIMESTAMPTZ
);

-- Individual saga step execution records
CREATE TABLE saga_steps (
    id UUID PRIMARY KEY,
    saga_id UUID NOT NULL REFERENCES sagas(id),
    name VARCHAR(100) NOT NULL,
    seq INT NOT NULL,                      -- Step sequence number
    status VARCHAR(20) NOT NULL,           -- PENDING, RUNNING, COMPLETED, COMPENSATED, FAILED
    input JSONB,
    output JSONB,
    error TEXT,
    started_at TIMESTAMPTZ,
    completed_at TIMESTAMPTZ
);
```

### Outbox Table

```sql
-- Event outbox for reliable event publishing
CREATE TABLE outbox_events (
    id UUID PRIMARY KEY,
    aggregate_type VARCHAR(50) NOT NULL,   -- PAYMENT, JOURNAL, SETTLEMENT
    aggregate_id UUID NOT NULL,
    kind VARCHAR(50) NOT NULL,             -- payment.created, journal.posted
    payload JSONB NOT NULL,
    published_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_outbox_pending ON outbox_events (created_at) 
    WHERE published_at IS NULL;
```

---

## API Endpoints

### Payment Service

| Method | Path | Description |
|--------|------|-------------|
| POST | `/v1/payments` | Create payment |
| GET | `/v1/payments/:id` | Get payment |
| POST | `/v1/payments/:id/authorize` | Authorize payment |
| POST | `/v1/payments/:id/capture` | Capture authorized payment |
| POST | `/v1/payments/:id/cancel` | Cancel payment |
| POST | `/v1/payments/:id/refund` | Refund payment |

### Ledger Service

| Method | Path | Description |
|--------|------|-------------|
| GET | `/v1/accounts` | List accounts |
| POST | `/v1/accounts` | Create account |
| GET | `/v1/accounts/:id/balance` | Get account balance |
| GET | `/v1/journals` | Query journals (paginated) |
| GET | `/v1/journals/:id` | Get journal with lines |
| POST | `/v1/journals` | Post journal (internal) |

### Settlement Service

| Method | Path | Description |
|--------|------|-------------|
| POST | `/v1/settlements` | Create settlement batch |
| GET | `/v1/settlements/:id` | Get settlement status |
| GET | `/v1/settlements/:id/ach-file` | Download ACH file |

---

## Implementation Phases

| Phase | Scope | Complexity | Est. Time |
|-------|-------|------------|-----------|
| **1. Core Ledger** | Double-entry, accounts, journals, balance calc | High | 3-4 days |
| **2. Payment Service** | Payments, charges, state machine | Medium | 2-3 days |
| **3. Idempotency** | Middleware, Redis store, response caching | Medium | 1-2 days |
| **4. Outbox Pattern** | outbox_events, worker, Kafka integration | Medium-High | 2-3 days |
| **5. Saga Orchestrator** | State machine, step execution, compensation | Very High | 3-4 days |
| **6. Settlement** | ACH file generation, batch processing | Medium | 2-3 days |
| **7. Observability** | OpenTelemetry, Jaeger, metrics, logging | Medium | 2 days |
| **8. Resilience** | Circuit breakers, retries, DLQ | Medium | 1-2 days |

---

## Key Technical Decisions

### 1. Money Handling

```go
// NEVER use float for money!
// Use int64 (cents) or a dedicated Money type

type Money struct {
    Amount   int64  // In smallest currency unit
    Currency string // ISO 4217
}

func (m Money) Add(other Money) (Money, error) {
    if m.Currency != other.Currency {
        return Money{}, ErrCurrencyMismatch
    }
    return Money{Amount: m.Amount + other.Amount, Currency: m.Currency}, nil
}
```

### 2. Exactly-Once Semantics

```
Problem: Producer sends event → DB write succeeds → Kafka publish fails → Retry → Duplicate

Solution: Outbox Pattern
1. Write entity + event in same DB transaction
2. Background worker reads outbox, publishes to Kafka
3. Mark event as published (idempotent)

Consumer: Use idempotency key in event for deduplication
```

### 3. Distributed Locking

```go
// For critical operations (e.g., settlement batch creation)
func (s *Service) CreateBatch(ctx context.Context) error {
    lock := s.redisLock.Obtain(ctx, "settlement:batch:create", 30*time.Second)
    defer lock.Release(ctx)
    
    // Only one instance can create a batch at a time
    return s.batchRepo.Create(ctx, batch)
}
```

### 4. Circuit Breaker Pattern

```go
// For external service calls (bank APIs)
func (c *BankClient) Authorize(ctx context.Context, req *AuthRequest) error {
    return c.circuitBreaker.Execute(ctx, func() error {
        resp, err := c.httpClient.Post(...)
        if err != nil || resp.StatusCode >= 500 {
            return err // Circuit breaker tracks failures
        }
        return nil
    })
}
```

### 5. Saga Recovery

```
Saga instance persists state after each step.

On service restart:
1. Query saga_instances WHERE status = 'RUNNING'
2. For each: determine current step from saga_steps
3. Resume from current step or start compensation if timeout exceeded
```

---

## Configuration

```yaml
# configs/config.yaml

server:
  http_port: 8080
  grpc_port: 9090
  shutdown_timeout: 30s

database:
  url: "postgres://user:pass@localhost:5432/payments?sslmode=disable"
  max_connections: 50
  max_idle: 10

redis:
  url: "localhost:6379"
  pool_size: 50

kafka:
  brokers:
    - "localhost:9092"
  consumer_group: "payment-gateway"

idempotency:
  ttl: 24h
  key_prefix: "idempotency:"

saga:
  step_timeout: 30s
  max_retries: 3
  retry_backoff: "exponential"

observability:
  tracing:
    enabled: true
    endpoint: "localhost:4317"
    sample_rate: 0.1
  metrics:
    enabled: true
    endpoint: ":9091"
  logging:
    level: "info"
    format: "json"
```

---

## Performance Targets

| Metric | Target |
|--------|--------|
| Payment authorization latency (p99) | < 500ms |
| Payment capture latency (p99) | < 200ms |
| Ledger posting throughput | > 10k entries/sec |
| Saga step execution latency | < 100ms |
| End-to-end payment flow | < 2s |

---

## Getting Started (After Implementation)

```bash
# Start infrastructure
docker-compose up -d

# Run migrations
./bin/migrate up

# Start all services
./scripts/start-dev.sh

# Create payment intent
curl -X POST http://localhost:8080/v1/payment-intents \
  -H "Content-Type: application/json" \
  -H "X-Idempotency-Key: $(uuidgen)" \
  -d '{
    "merchant_id": "merch_123",
    "amount": 10000,
    "currency": "USD",
    "capture_method": "AUTOMATIC"
  }'

# Check ledger balance
curl http://localhost:8080/v1/accounts/cash/balance
```

---

## Testing Strategy

### Unit Tests
- Money arithmetic (no rounding errors)
- Saga state transitions
- Double-entry constraint validation

### Integration Tests
- Full payment flow (intent → authorize → capture → ledger)
- Saga compensation scenarios
- Outbox delivery guarantees

### Chaos Testing
- Kill saga orchestrator mid-execution → verify recovery
- Network partition between services → verify circuit breaker
- Kafka outage → verify DLQ and retry

---

## References

- [Saga Pattern](https://microservices.io/patterns/data/saga.html)
- [Outbox Pattern](https://debezium.io/blog/2019/02/19/reliable-microservices-data-exchange-with-the-outbox-pattern/)
- [Double-Entry Bookkeeping](https://en.wikipedia.org/wiki/Double-entry_bookkeeping)
- [Stripe API Design](https://stripe.com/docs/api)
- [ACH File Format (NACHA)](https://www.nacha.org/)
