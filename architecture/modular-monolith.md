# Architecture — Modular Monolith

Domain-based packaging, module boundaries, and cross-module communication.

---

## 1. What Is a Modular Monolith?

A single deployable unit where code is organized strictly by **domain** (feature), not by technical layer. It enforces the same boundaries as microservices — without the operational overhead.

```
✗ Layered (anti-pattern for large apps):
src/
├── controllers/   ← all controllers mixed together
├── services/      ← all services mixed together
└── repositories/  ← all repositories mixed together

✅ Modular (domain-based):
src/
├── auth/           ← complete auth domain (entity, repo, service, controller, dto)
├── catalog/        ← complete catalog domain
├── cart/           ← complete cart domain
├── orders/         ← complete orders domain
└── common/         ← shared infrastructure (ApiResponse, exceptions, security)
```

---

## 2. Module Boundaries

Each module **owns** its data. Other modules must not:
- Directly call another module's `Repository`
- Import another module's `Entity` to do JPA joins
- Import another module's `Service` implementation (only interfaces)

```java
// ✗ Wrong — OrderService directly reads from ProductRepository
@Service
public class OrderService {
    private final ProductRepository productRepository; // ← crosses module boundary!

    public void checkout(Long productId) {
        Product product = productRepository.findById(productId).orElseThrow(...);
    }
}

// ✅ Correct — OrderService uses CatalogService interface
@Service
public class OrderService {
    private final CatalogService catalogService; // ← interface, not repository

    public void checkout(Long productId) {
        ProductSnapshot snapshot = catalogService.getProductSnapshot(productId);
    }
}
```

---

## 3. Cross-Module Communication

Three allowed mechanisms, in order of preference:

### Option A — Service Interface
When Module B needs a synchronous read from Module A:
```java
// CatalogService.java (interface in catalog module)
public interface CatalogService {
    ProductSnapshot getProductSnapshot(Long variantId);
}
// OrderService injects CatalogService — it gets the impl via Spring DI
```

### Option B — Spring ApplicationEvent
When Module A needs to notify Module B of something that happened, without knowing who listens:
```java
// ProductUpdatedEvent.java (in catalog module)
public class ProductUpdatedEvent {
    private final Long productId;
    // ...
}

// CatalogService publishes
applicationEventPublisher.publishEvent(new ProductUpdatedEvent(product.getId()));

// SearchIndexListener (in search module) handles it asynchronously
@Async
@EventListener
public void onProductUpdated(ProductUpdatedEvent event) {
    searchIndexService.reindexProduct(event.getProductId());
}
```

### Option C — Shared DTO/Response Object
When Module A's response needs to be consumed by Module B, define a shared DTO in `common/` — never share entities.

---

## 4. The `common/` Module

Shared infrastructure that all modules depend on — but which depends on nothing else:

```
common/
├── exception/
│   ├── BaseAppException.java
│   ├── AuthException.java
│   ├── ResourceNotFoundException.java
│   ├── ConflictException.java
│   └── GlobalExceptionHandler.java
├── response/
│   ├── ApiResponse.java
│   └── ApiError.java
└── security/
    ├── SecurityConfig.java
    ├── JwtService.java
    └── JwtAuthenticationFilter.java
```

**Rule:** `common/` has no imports from any feature module. Feature modules import from `common/`. This is a one-way dependency.

---

## 5. Why Not Microservices?

See `decisions/ADR-004-modular-monolith.md` for the full decision record.

Short answer: microservices require distributed tracing, service discovery, network latency management, independent CI/CD pipelines, and inter-service contract testing. For a single-developer project, this operational overhead exceeds the architectural benefit. A modular monolith with clean boundaries achieves the same separation with none of that overhead.

**The key payoff:** when the project outgrows a monolith, the modules can be extracted into microservices without a full rewrite. The domain boundaries are already there.
