# Skill — Spring Boot Project Bootstrap

**Scaffold a production-ready Spring Boot project from zero, following all backend standards.**

Run this skill when starting a new Java/Spring Boot backend project.

---

## Phase 1 — Input Collection

Collect before generating anything:

1. **Project name:** (becomes the artifact ID and base package name)
2. **Company/org name:** (becomes the group ID)
3. **Domain entities:** List the main nouns of the business (e.g. User, Product, Order, Payment)
4. **Auth required?** Yes / No
5. **Integrations needed:**
   - File storage: Cloudinary / S3 / None
   - Email: SendGrid / SES / None
   - Payments: Razorpay / Stripe / None
   - Cache: Redis / None
   - Search: Elasticsearch / None
6. **Java version:** 17 or 21
7. **Spring Boot version:** (default to latest stable)

---

## Phase 2 — `pom.xml` Scaffold

Generate `pom.xml` with these dependencies based on Phase 1 inputs:

**Always include:**
```xml
<!-- Core -->
<dependency>spring-boot-starter-web</dependency>
<dependency>spring-boot-starter-validation</dependency>
<dependency>spring-boot-starter-data-jpa</dependency>
<dependency>mysql-connector-j</dependency>

<!-- Lombok -->
<dependency>lombok</dependency>
<dependency>lombok (annotationProcessorPaths)</dependency>

<!-- JWT (if auth = yes) -->
<dependency>jjwt-api</dependency>
<dependency>jjwt-impl</dependency>
<dependency>jjwt-jackson</dependency>
<dependency>spring-boot-starter-security</dependency>
```

**Add based on integrations:**
```xml
<!-- Redis -->
<dependency>spring-boot-starter-data-redis</dependency>

<!-- Elasticsearch -->
<dependency>spring-boot-starter-data-elasticsearch</dependency>

<!-- SendGrid -->
<dependency>sendgrid-java</dependency>

<!-- Cloudinary -->
<dependency>cloudinary-http5</dependency>
```

---

## Phase 3 — Common Layer

Generate the shared infrastructure that all modules depend on.

**Files to create:**

`common/response/ApiResponse.java`:
```java
@Getter
@JsonInclude(JsonInclude.Include.NON_NULL)
public class ApiResponse<T> {
    private final boolean success;
    private final String message;
    private final T data;
    private final List<ApiError> errors;
    private final Instant timestamp;

    private ApiResponse(boolean success, String message, T data, List<ApiError> errors) {
        this.success   = success;
        this.message   = message;
        this.data      = data;
        this.errors    = errors;
        this.timestamp = Instant.now();
    }

    public static <T> ApiResponse<T> success(String message, T data) { ... }
    public static <T> ApiResponse<T> success(T data) { ... }
    public static <T> ApiResponse<T> success(String message) { ... }
    public static <T> ApiResponse<T> error(String message, List<ApiError> errors) { ... }
    public static <T> ApiResponse<T> error(String message) { ... }
}
```

`common/response/ApiError.java`, `common/exception/BaseAppException.java` (with HttpStatus), and all standard subclasses: `AuthException`, `ResourceNotFoundException`, `ConflictException`, `BusinessRuleViolationException`.

`common/exception/GlobalExceptionHandler.java` handling at minimum:
- `MethodArgumentNotValidException` → 400 with `errors[]`
- `BaseAppException` subclasses → their `.getStatus()`
- `InvalidDataAccessApiUsageException` → 400 (bad sort params)
- `Exception` catch-all → 500 (log full trace, mask message from client)

---

## Phase 4 — Config Layer

Generate `application.properties` with ALL values as env var placeholders + `:default` fallbacks:

```properties
# Server
server.port=${PORT:8080}

# Database (Docker Compose compatible)
spring.datasource.url=jdbc:mysql://${DB_HOST:localhost}:${DB_PORT:3306}/${DB_NAME:appdb}
spring.datasource.username=${DB_USER:root}
spring.datasource.password=${DB_PASSWORD:root}
spring.jpa.hibernate.ddl-auto=${DDL_AUTO:validate}
spring.jpa.show-sql=${SHOW_SQL:false}

# JWT (if auth = yes)
spring.jwt.secret=${JWT_SECRET:dev-secret-change-in-production}
spring.jwt.access-token-expiry-ms=${JWT_AT_EXPIRY_MS:900000}
spring.jwt.refresh-token-expiry-days=${JWT_RT_EXPIRY_DAYS:30}

# Redis (if Redis = yes)
spring.data.redis.host=${REDIS_HOST:localhost}
spring.data.redis.port=${REDIS_PORT:6379}

# CORS
cors.allowed-origins=${CORS_ORIGINS:http://localhost:5173}
```

Generate `docker-compose.yml` with all required services.
Generate `.env.example` with every variable listed above, with a comment on each.

---

## Phase 5 — Security Layer (If Auth = Yes)

Generate in this order (dependency order):

1. `auth/entity/User.java` — with `passwordChangedAt` field for JWT invalidation guard
2. `auth/entity/RefreshToken.java` — with `familyId` UUID for family revocation
3. `auth/repository/UserRepository.java`, `RefreshTokenRepository.java`
4. `auth/security/JwtService.java` — sign, verify, extract claims
5. `auth/security/JwtAuthenticationFilter.java` — password-changed guard inside
6. `auth/security/SecurityConfig.java` — STATELESS, PUBLIC_MATCHERS (specific paths only)
7. `auth/service/RefreshTokenService.java` — rotation + family revocation logic
8. `auth/dto/request/`, `auth/dto/response/`
9. `auth/controller/AuthController.java`

---

## Phase 6 — First Module Scaffold

Generate one complete feature module as a working template (use the simplest domain entity from Phase 1):

```
{module}/
├── entity/          ← JPA entity with @Id, @CreationTimestamp, @UpdateTimestamp
├── repository/      ← extends JpaRepository, one example @Query
├── service/         ← interface + implementation, @Transactional on mutations
├── controller/      ← @RestController, @RequiredArgsConstructor, one GET + one POST
├── dto/
│   ├── request/     ← one request DTO with @Valid annotations
│   └── response/    ← one response DTO with @Builder
└── enums/           ← one status enum if applicable
```

---

## Phase 7 — Verification

Before handing off, verify:

```bash
./mvnw compile
```

**Must produce:** `BUILD SUCCESS` with 0 errors, 0 warnings.

Then verify:
- [ ] `POST /api/v1/auth/login` returns `ApiResponse<AuthResponse>` with valid JWT (if auth)
- [ ] `GET /api/v1/{first-module}` returns `ApiResponse<Page<Response>>`
- [ ] Invalid request body returns `400` with `errors[]` array
- [ ] Unauthenticated request to protected endpoint returns `401`
- [ ] Unknown route returns `404` (not Spring's default white-label error)
