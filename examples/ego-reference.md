# EGO Reference — Pattern File Map

Specific file paths in the EGO E-Commerce Platform for each reusable pattern.

> **Pull on demand.** Read only the file relevant to the pattern you need — not the whole repo.
>
> **Repo:** [github.com/RithikAR25/Ego-Commerce-Platform](https://github.com/RithikAR25/Ego-Commerce-Platform)
>
> **Agent onboarding:** Start with `docs/AGENT_CONTEXT/AGENT_INSTRUCTIONS.md`

---

## Backend Patterns

| Pattern | EGO File Path |
|---|---|
| `ApiResponse<T>` envelope | `raw-ego/src/main/java/com/ego/raw_ego/common/response/ApiResponse.java` |
| `ApiError` (validation error shape) | `raw-ego/src/main/java/com/ego/raw_ego/common/response/ApiError.java` |
| Base exception class | `raw-ego/src/main/java/com/ego/raw_ego/common/exception/EgoException.java` |
| Full exception hierarchy | `raw-ego/src/main/java/com/ego/raw_ego/common/exception/` |
| `GlobalExceptionHandler` | `raw-ego/src/main/java/com/ego/raw_ego/common/exception/GlobalExceptionHandler.java` |
| `SecurityConfig` (RBAC + JWT filter chain) | `raw-ego/src/main/java/com/ego/raw_ego/auth/security/SecurityConfig.java` |
| JWT service (sign + verify + claims) | `raw-ego/src/main/java/com/ego/raw_ego/auth/security/JwtService.java` |
| JWT authentication filter | `raw-ego/src/main/java/com/ego/raw_ego/auth/security/JwtAuthenticationFilter.java` |
| Refresh token entity (rotation model) | `raw-ego/src/main/java/com/ego/raw_ego/auth/entity/RefreshToken.java` |
| Token rotation + family revocation | `raw-ego/src/main/java/com/ego/raw_ego/auth/service/RefreshTokenService.java` |
| HMAC webhook verification | `raw-ego/src/main/java/com/ego/raw_ego/payment/service/WebhookVerificationService.java` |
| `@Modifying(clearAutomatically=true)` example | `raw-ego/src/main/java/com/ego/raw_ego/cart/repository/InventoryRecordRepository.java` |
| Optimistic lock retry loop | `raw-ego/src/main/java/com/ego/raw_ego/cart/service/InventoryReservationService.java` |
| Redis SETNX distributed lock | `raw-ego/src/main/java/com/ego/raw_ego/cart/service/CheckoutService.java` |
| Transactional outbox records | `raw-ego/src/main/java/com/ego/raw_ego/search/entity/SearchOutboxRecord.java` |
| Outbox poller | `raw-ego/src/main/java/com/ego/raw_ego/search/service/SearchSyncService.java` |
| Async event listener | `raw-ego/src/main/java/com/ego/raw_ego/notification/` |
| Price + data snapshot on orders | `raw-ego/src/main/java/com/ego/raw_ego/order/entity/OrderItem.java` |
| Full module structure (7 directories) | `raw-ego/src/main/java/com/ego/raw_ego/catalog/` |

---

## Frontend Patterns

| Pattern | EGO File Path |
|---|---|
| Queued silent refresh Axios interceptor | `raw-ego-frontend/src/api/client.ts` |
| Auth store (AT in-memory, RT in localStorage) | `raw-ego-frontend/src/store/authStore.ts` |
| UI store (toast pattern, `getState()` usage) | `raw-ego-frontend/src/store/uiStore.ts` |
| Cart store (badge count) | `raw-ego-frontend/src/store/cartStore.ts` |
| MUI palette tokens (all namespaces) | `raw-ego-frontend/src/theme/palette.ts` |
| Typography scale (all semantic variants) | `raw-ego-frontend/src/theme/typography.ts` |
| MUI component overrides | `raw-ego-frontend/src/theme/theme.ts` |
| Theme assembly + `getEgoTheme()` | `raw-ego-frontend/src/theme/theme.ts` |
| Query key factory example | `raw-ego-frontend/src/api/` (per domain API file) |
| Feature-based hook example | `raw-ego-frontend/src/features/` |

---

## Documentation

| Document | Path |
|---|---|
| Agent onboarding instructions | `docs/AGENT_CONTEXT/AGENT_INSTRUCTIONS.md` |
| Tech stack decisions | `docs/AGENT_CONTEXT/TECH_STACK.md` |
| Architecture rules | `docs/AGENT_CONTEXT/ARCHITECTURE_RULES.md` |
| Implementation rules | `docs/AGENT_CONTEXT/IMPLEMENTATION_RULES.md` |
| Backend context | `docs/AGENT_CONTEXT/BACKEND_CONTEXT.md` |
| Frontend context | `docs/AGENT_CONTEXT/FRONTEND_CONTEXT.md` |
| Current status | `docs/AGENT_CONTEXT/CURRENT_STATUS.md` |
| Local development setup | `docs/01-getting-started/local-development.md` |
| Database schema | `docs/06-database/schema_v2.sql` |
| Database seed data | `docs/06-database/seed_data.sql` |
