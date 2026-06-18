# Skill — Backend Production Readiness Audit

**Pre-deployment checklist for Spring Boot backends before going live.**

Run this skill before deploying to any environment that real users will access. A failed check is a blocker.

---

## Phase 1 — Security Audit

### Secrets
- [ ] No hardcoded credentials in any `.properties`, `.yml`, or Java file
- [ ] All secrets loaded from environment variables
- [ ] JWT secret is at least 256 bits (32 random bytes), not a dictionary word
- [ ] Production `.env` is NOT the same as development `.env`

### Endpoints
- [ ] `SecurityConfig.PUBLIC_MATCHERS` lists specific paths — no `/**` wildcard over auth or admin routes
- [ ] Admin endpoints (`/api/v1/admin/**`) all require `ROLE_ADMIN`
- [ ] No controller method is publicly accessible when it should require auth
- [ ] `cost_price` (COGS/internal pricing) is absent from every public and customer-facing DTO response

### Transport
- [ ] HTTPS enforced in production (HTTP → HTTPS redirect at reverse proxy/load balancer level)
- [ ] CORS `allowed-origins` is restricted to known domains — not `*`

### HMAC Webhooks
- [ ] Webhook endpoints use `StandardCharsets.UTF_8` explicitly
- [ ] Raw body read via `HttpServletRequest.getInputStream().readAllBytes()`, not `@RequestBody String`
- [ ] Invalid signatures return `400 Bad Request` (not `500`)

---

## Phase 2 — Error Handling Audit

- [ ] All custom exception types extend the base exception class and carry `HttpStatus`
- [ ] `GlobalExceptionHandler` covers all exception subclasses
- [ ] No controller has a bare try/catch block
- [ ] `500` responses return only `"An unexpected error occurred."` — no stack traces in response body
- [ ] `500` errors are logged with full stack trace internally: `log.error("...", e)`
- [ ] No `ex.printStackTrace()` anywhere in the codebase
- [ ] Webhook invalid signatures return `400`, not `500` (see Phase 1)

---

## Phase 3 — Performance Audit

### Transactions
- [ ] Every read-only service method has `@Transactional(readOnly = true)`
- [ ] No external HTTP calls (Cloudinary, Razorpay, SendGrid, Elasticsearch) inside `@Transactional`
- [ ] Long-running operations are async (`@Async @EventListener`) — not blocking the request thread

### N+1 Queries
Enable Hibernate SQL logging temporarily and check for N+1 patterns:
```properties
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true
logging.level.org.hibernate.SQL=DEBUG
```
Look for repeated SELECT statements in a loop. Fix with `JOIN FETCH` or `@EntityGraph`.

### Connection Pool
- [ ] `spring.datasource.hikari.maximum-pool-size` is configured (default 10 — tune for load)
- [ ] Pool size is not larger than the database's `max_connections` setting

---

## Phase 4 — Resilience Audit

- [ ] All Cloudinary/Razorpay/SendGrid calls are wrapped in try/catch with fallback or logging
- [ ] Elasticsearch sync failures do not crash the main request path (MySQL is the source of truth)
- [ ] Redis failures do not crash the app (cache miss = fall through to DB, not 500)
- [ ] Outbox poller: each record processed independently — one failure does not stop the rest
- [ ] `@Version` optimistic lock retry: max 3 attempts before throwing `409 Conflict`
- [ ] No infinite retry loops — all retry logic has a maximum attempt count

---

## Phase 5 — Observability Audit

- [ ] `@Slf4j` on every class that logs — no `System.out.println`
- [ ] All parameterized log statements — no string concatenation in log calls
- [ ] Business milestones logged at `INFO` (order placed, payment confirmed, user registered)
- [ ] `WARN` used for non-critical anomalies (duplicate webhook, retry attempt)
- [ ] `ERROR` used only for system failures requiring attention
- [ ] `DEBUG` log statements are present in hot paths for local debugging
- [ ] Health endpoint available: `GET /actuator/health` returns `{"status": "UP"}`

---

## Phase 6 — Build & Correctness Audit

```bash
./mvnw clean compile
```
**Must produce:** `BUILD SUCCESS` with 0 errors.

```bash
./mvnw test
```
**Must produce:** All tests pass (no skipped tests hiding failures).

- [ ] `spring.jpa.hibernate.ddl-auto` is set to `validate` (not `create` or `create-drop`) in production
- [ ] All required tables exist in the production database (schema matches entities)
- [ ] `@Modifying(clearAutomatically = true)` present on all bulk UPDATE `@Query` methods
- [ ] `saveAndFlush()` used wherever the same method reads back generated values

---

## Final Checklist

- [ ] Phase 1: Security — secrets, endpoints, CORS, HTTPS, webhooks
- [ ] Phase 2: Error handling — no stack traces in responses, all exceptions covered
- [ ] Phase 3: Performance — readOnly transactions, no N+1s, connection pool sized
- [ ] Phase 4: Resilience — external failures caught, retry loops bounded
- [ ] Phase 5: Observability — structured logging, health endpoint
- [ ] Phase 6: Build — `BUILD SUCCESS`, tests pass, `ddl-auto=validate`

**All 6 must pass before deploying to production.**
