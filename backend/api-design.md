# Backend Standards — API Design

Standards for REST API design, response envelopes, and HTTP conventions.

---

## 1. The `ApiResponse<T>` Envelope

**Every** controller endpoint returns `ResponseEntity<ApiResponse<T>>`. No exceptions.

### Shape

```json
{
  "success": true,
  "message": "Product created successfully.",
  "data": { ... },
  "errors": null,
  "timestamp": "2026-06-18T09:00:00Z"
}
```

- `errors` is omitted when `null` (`@JsonInclude(NON_NULL)`)
- `data` is omitted when `null` (e.g. delete operations)

### Validation Error Shape (400 Bad Request)

```json
{
  "success": false,
  "message": "Validation failed. Please check the request and try again.",
  "data": null,
  "errors": [
    { "field": "price", "message": "Price must be greater than 0" },
    { "field": "categoryId", "message": "Category ID is required" }
  ],
  "timestamp": "2026-06-18T09:00:00Z"
}
```

### Static Factory Methods

```java
// Success with data
return ResponseEntity.ok(ApiResponse.success("Product created.", productResponse));

// Success with data only (message defaults to "Success")
return ResponseEntity.ok(ApiResponse.success(productResponse));

// Success with message only (e.g. delete)
return ResponseEntity.ok(ApiResponse.success("Product deleted."));

// Error
return ResponseEntity.status(409).body(ApiResponse.error("SKU already exists."));
```

**Never** return raw entities, raw `Page<>` objects, or raw strings from controllers.

---

## 2. URL Structure

```
Public (no auth):    /api/v1/{resource}
Customer (JWT):      /api/v1/{resource}
Admin (JWT + ADMIN): /api/v1/admin/{resource}
Webhooks (HMAC):     /api/v1/webhooks/{provider}
```

### Examples

```
GET    /api/v1/products               ← public product listing
GET    /api/v1/products/{slug}        ← public product detail (use slug, not ID)
POST   /api/v1/orders/checkout        ← customer authenticated
GET    /api/v1/admin/orders           ← admin only
PUT    /api/v1/admin/orders/{id}/status ← admin state transition
POST   /api/v1/webhooks/razorpay      ← public, HMAC-secured
```

**Public storefront routes always use slugs, not database primary keys.** IDs are internal.

---

## 3. HTTP Verb Semantics

| Verb | Use | Response code |
|---|---|---|
| `GET` | Read (single or list) | `200 OK` |
| `POST` | Create new resource | `201 Created` |
| `PUT` | Full update of existing resource | `200 OK` |
| `PATCH` | Partial update / single-field state transition | `200 OK` |
| `DELETE` | Remove resource | `200 OK` (with message) |

**`PATCH` is for state transitions** (e.g. order status, product status). Never `PUT` a status field alone.

---

## 4. Pagination

Paginated responses use Spring Data `Page<T>` inside the `ApiResponse<T>` `data` field:

```json
{
  "success": true,
  "data": {
    "content": [ ... ],
    "totalElements": 42,
    "totalPages": 2,
    "number": 0,
    "size": 24,
    "first": true,
    "last": false
  }
}
```

**Default page sizes:** 24 for storefront product listings, 20 for admin panels.

**Sort field validation:** Invalid sort field names (e.g. Swagger default `["string"]`) must return `400 Bad Request`, not `500`. Catch `InvalidDataAccessApiUsageException` in `GlobalExceptionHandler`.

---

## 5. Exception → HTTP Status Mapping

| Exception | HTTP Status | When to throw |
|---|---|---|
| `MethodArgumentNotValidException` | `400` | Auto-thrown by Spring on `@Valid` failure |
| `IllegalArgumentException` | `400` | Violated business rule |
| `InvalidDataAccessApiUsageException` | `400` | Bad sort/query param |
| `AuthException` | `401` | Invalid credentials, expired token |
| `AccessDeniedException` | `403` | Valid JWT but insufficient role |
| `ResourceNotFoundException` | `404` | Entity not found by ID or slug |
| `ConflictException` | `409` | Duplicate SKU, duplicate slug, state conflict |
| `WebhookSignatureException` | `400` | Invalid HMAC — Razorpay retries on 5xx, not 4xx |
| `Exception` (catch-all) | `500` | Unexpected error — log full trace, mask from client |

**500 responses must never include stack traces in the response body.** Log internally, return only `"An unexpected error occurred."`.
