# ADR-004 — Modular Monolith over Microservices

**Date:** 2026-06-18
**Status:** Accepted
**Applies to:** All projects with a single development team (1–3 developers)

---

## Context

The EGO E-Commerce Platform has approximately 15 distinct domain areas: auth, catalog, cart, orders, payments, search, notifications, returns, admin, etc. When designing the backend architecture, the choice was whether to build these as independent microservices or as a single cohesive application.

The microservices pattern is widely promoted as a scalability and team-independence solution. However, it comes with significant operational overhead.

---

## Decision

**Modular Monolith** — a single deployable JAR file with strict domain-based package boundaries enforced by code structure rather than network boundaries.

---

## Rationale

### Microservices are an organizational pattern, not a technical one
Microservices shine when **independent teams** need to deploy, scale, and own different services without coordinating with other teams. For a single developer (or small team), there is no team-independence problem to solve.

### The operational cost of microservices is front-loaded
Microservices require — from day one:
- Service discovery (how does Order service find Catalog service?)
- Distributed tracing (how do you trace a request across 5 services?)
- Network latency management (every inter-service call is an HTTP round-trip)
- Independent CI/CD pipelines (15 services = 15 deploy configurations)
- Inter-service contract testing (OpenAPI versioning, breaking change detection)
- API gateway or service mesh
- Health check + load balancer configuration per service

For a solo developer, this overhead consumes engineering time that should go toward features.

### A modular monolith enforces the same boundaries
By organizing code into strict domain packages (`auth/`, `catalog/`, `cart/`, etc.) and enforcing that:
- Module A never imports Module B's `Repository` directly
- Cross-module communication goes through service interfaces or `ApplicationEvent`

...the codebase achieves the same logical separation as microservices — without the operational overhead.

### The package structure is microservice-ready
Each domain package maps 1:1 to what would be a separate microservice:
```
com.ego.raw_ego.catalog/   → could become catalog-service
com.ego.raw_ego.order/     → could become order-service
com.ego.raw_ego.payment/   → could become payment-service
```

Extraction requires: moving the package to a new project, replacing `ApplicationEvent` communication with a message broker (e.g. Kafka), and updating the `@FeignClient` / REST calls. The domain boundaries are already there.

### A Spring Boot monolith is already distributed where it matters
The EGO monolith uses:
- **Redis** for distributed caching and locks (separate process)
- **Elasticsearch** for search (separate process)
- **MySQL** for primary data (separate process)
- **Async event listeners** for non-blocking side effects

This is not a big ball of mud — it is a well-structured monolith with clear separation of concerns.

---

## Consequences

**Easier:**
- Single deployment unit → one Docker image, one CI/CD pipeline
- In-process method calls between modules → no network latency, no serialization overhead
- Single transaction boundary → cross-module operations can be atomic
- Debugging: one log stream, one JVM process, one Spring context
- New developer onboarding: clone one repo, run one `docker-compose up`

**Harder:**
- Cannot scale individual modules independently (e.g. scale only the search service during peak)
- A bug in one module can potentially affect all modules (process isolation is weaker)
- Module boundary enforcement relies on code discipline, not network boundaries
- As team size grows beyond ~5 developers, coordination overhead increases

---

## When to Revisit This Decision

Consider extracting microservices when:
1. A specific module needs to scale independently and cannot be optimized further within the monolith
2. A separate team takes ownership of a specific domain
3. A module needs a different runtime (e.g. ML service in Python)
4. Deployment frequency for one domain outpaces the others significantly

---

## Alternatives Considered

| Alternative | Why Rejected |
|---|---|
| **Full microservices from day one** | Operational overhead (service discovery, distributed tracing, inter-service contracts) far exceeds the benefit for a solo developer project |
| **Feature-based monolith without boundaries** | No module boundary enforcement → grows into a "big ball of mud" where any class can import any other class → impossible to extract later |
| **Serverless functions** | Cold starts are problematic for a storefront with consistent traffic; local development complexity is high; JPA + connection pooling doesn't map well to stateless functions |
