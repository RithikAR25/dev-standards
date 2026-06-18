# Backend Standards — Spring Boot (Java)

Standards for all Java / Spring Boot backend projects.

> These patterns are proven in the [EGO E-Commerce Platform](https://github.com/RithikAR25/Ego-Commerce-Platform). See `examples/ego-reference.md` for specific file paths.

---

## 1. Module Package Structure

Every feature module **must** follow this exact layout. No exceptions.

```
com.{company}.{app}.{module}/
├── entity/        ← JPA entity models only. Never escape to controller layer.
├── repository/    ← Spring Data JPA interfaces only. No business logic.
├── service/       ← Business logic. Interface + Impl split if needed.
├── controller/    ← REST layer. Consumes Request DTOs. Returns Response DTOs.
├── dto/
│   ├── request/   ← Input payloads. Validated with Jakarta annotations.
│   └── response/  ← Output payloads. Never raw JPA entities.
├── enums/         ← Module-specific enums.
└── event/         ← Spring ApplicationEvents (if this module publishes events).
```

**Why this matters:** Flat packaging makes the codebase unmaintainable at scale. Domain-based modules create natural boundaries that allow independent reasoning and potential future extraction.

---

## 2. Dependency Injection

**Rule:** Constructor injection only. Never field injection.

```java
// ✅ Correct — Lombok generates the constructor for all final fields
@Service
@RequiredArgsConstructor
public class OrderService {
    private final OrderRepository orderRepository;
    private final CartService cartService;
    private final InventoryReservationService reservationService;
}

// ✗ Wrong — field injection hides dependencies and breaks testability
@Service
public class OrderService {
    @Autowired
    private OrderRepository orderRepository;
}
```

**Why:** Constructor injection makes dependencies explicit, enables immutability (`final`), and is required for proper unit testing without Spring context.

---

## 3. Lombok Usage

| Annotation | Use | Notes |
|---|---|---|
| `@RequiredArgsConstructor` | All service/component classes | Generates constructor for `final` fields |
| `@Getter` | JPA entities, DTOs | Safe on entities |
| `@Setter` | DTOs only | Do NOT use on JPA entities |
| `@Builder` | Request/Response DTOs | Clean construction at call sites |
| `@Slf4j` | Any class that logs | Generates `log` field |
| `@Data` | **NEVER on JPA entities** | Generates `hashCode()`/`toString()` that recurse through lazy collections → `StackOverflowError` |

---

## 4. Logging Conventions

```java
// ✅ Correct — parameterized, @Slf4j
@Slf4j
public class PaymentService {
    public void confirmOrder(Long orderId) {
        log.info("Confirming order: {}", orderId);          // INFO: business milestone
        log.warn("Duplicate webhook received: {}", orderId); // WARN: non-critical anomaly
        log.error("Payment gateway timeout: {}", orderId);  // ERROR: needs attention
    }
}

// ✗ Wrong — string concatenation wastes memory even when log level is off
log.info("Confirming order: " + orderId);

// ✗ Wrong — never use these
System.out.println("Confirming order: " + orderId);
ex.printStackTrace();
```

**Log level guide:**
- `INFO` — critical business events (order placed, payment confirmed, user registered)
- `WARN` — non-critical anomalies (duplicate webhooks, retry attempts, validation edge cases)
- `ERROR` — system failures requiring developer attention (external service down, DB error)
- `DEBUG` — verbose detail for local development only (never leave in production paths)

---

## 5. Input Validation

All request DTOs use Jakarta validation annotations. Controllers activate them with `@Valid`.

```java
// ✅ DTO with explicit constraints
public record CreateProductRequest(
    @NotBlank(message = "Product name is required")
    @Size(max = 255, message = "Name must not exceed 255 characters")
    String name,

    @NotNull(message = "Category ID is required")
    Long categoryId,

    @DecimalMin(value = "0.01", message = "Price must be greater than 0")
    BigDecimal price
) {}

// ✅ Controller activates validation
@PostMapping
public ResponseEntity<ApiResponse<ProductResponse>> create(
        @Valid @RequestBody CreateProductRequest request) { ... }
```

Validation failures are caught automatically by `GlobalExceptionHandler` and returned as `400 Bad Request` with a structured `errors[]` array. Never write manual validation checks in controllers.

---

## 6. Exception Handling

**Never** throw raw `RuntimeException`. **Never** write try-catch in controllers.

```
BaseAppException (extends RuntimeException, carries HttpStatus)
├── AuthException          → 401 Unauthorized
├── ResourceNotFoundException → 404 Not Found
├── ConflictException      → 409 Conflict
├── BusinessRuleViolationException → 400 Bad Request
└── WebhookSignatureException → 400 Bad Request
```

All exceptions are caught by a single `@RestControllerAdvice` `GlobalExceptionHandler` that maps them to the `ApiResponse<T>` error envelope.

```java
// ✅ Correct — throw domain exception, let the handler map it
if (order == null) {
    throw new ResourceNotFoundException("Order not found: " + orderId);
}

// ✗ Wrong — raw exception bypasses GlobalExceptionHandler
throw new RuntimeException("Order not found");
```
