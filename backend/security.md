# Backend Standards — Security

JWT architecture, token lifecycle, RBAC, and webhook security.

---

## 1. Core Security Principle

**Stateless only.** No server-side sessions, ever.

```java
// SecurityConfig.java — mandatory
http.sessionManagement(sm ->
    sm.sessionCreationPolicy(SessionCreationPolicy.STATELESS)
);
```

Every request is authenticated via its JWT. No cookies. No session IDs.

---

## 2. JWT Architecture

### Token Types

| Token | TTL | Storage (client) | Storage (server) |
|---|---|---|---|
| Access Token (AT) | 15 minutes | Zustand in-memory only | Not stored — verified via signature |
| Refresh Token (RT) | 30 days | `localStorage` | SHA-256 hash in DB only |

**AT in-memory rationale:** XSS scripts cannot read in-memory JavaScript variables across browser contexts. This eliminates the main JWT theft attack vector.

**RT hashed in DB rationale:** Even if the database is compromised, raw refresh tokens are not exposed.

### JWT Filter Chain (per request)

1. Extract `Authorization: Bearer <token>` header
2. Verify HMAC-SHA256 signature against `spring.jwt.secret`
3. **Password-changed guard:** extract `iat` (issued-at) claim, compare to `user.password_changed_at`. If the password was changed after the token was issued → reject immediately → `401`
4. Load `UserDetails`, populate `SecurityContextHolder`

---

## 3. Token Rotation & Family Revocation

### Token Rotation
Every call to `POST /auth/refresh`:
1. Validates the presented RT against the SHA-256 hash in the DB
2. **Deletes** the old RT record
3. Issues a new AT + RT pair
4. Returns both to the client

The old RT is immediately dead after one use.

### Family Revocation (Theft Detection)
All RTs in a session share a `family_id` UUID.

If a client presents an **already-rotated** (spent) RT:
- The system detects an anomaly (potential token theft)
- It **deletes all RT records** sharing that `family_id`
- Both the legitimate user and the attacker are instantly logged out

```
Normal flow:     RT-1 → [rotate] → RT-2 → [rotate] → RT-3
Theft detected:  RT-2 (spent) presented again → revoke entire family → logout
```

---

## 4. Route Authorization (RBAC)

```java
// SecurityConfig — PUBLIC_MATCHERS
private static final String[] PUBLIC_MATCHERS = {
    "/api/v1/products",
    "/api/v1/products/**",
    "/api/v1/categories/**",
    "/api/v1/search/**",
    "/api/v1/auth/login",
    "/api/v1/auth/register",
    "/api/v1/auth/refresh",
    "/api/v1/webhooks/**",
};
```

**Rules:**
- List **specific paths** — never `/**` wildcards over auth or admin controllers
- Admin paths (`/api/v1/admin/**`) always require `hasRole('ADMIN')`
- All other paths default to `.anyRequest().authenticated()`

---

## 5. Security Absolutes

| Rule | Reason |
|---|---|
| `cost_price` (COGS) is **never** in any public or customer-facing DTO | Internal financial data must not be exposed |
| Only call `clearAuth()` when the **refresh token** itself is invalid | Never clear auth on a generic 5xx — that logs users out unnecessarily |
| Never store AT in `localStorage` or cookies | XSS can read localStorage; AT in-memory is the only safe option |
| Never use `@Autowired` in security-critical classes | Constructor injection makes the dependency graph explicit and auditable |

---

## 6. Webhook Security (HMAC)

Webhook endpoints are public (no JWT) but secured via HMAC-SHA256 signature verification.

**Critical:** Always use `StandardCharsets.UTF_8` explicitly when computing HMAC. Never rely on JVM or OS default charset — on Windows, the JVM default is `windows-1252` (CP1252), which produces different bytes than UTF-8, causing signature mismatches.

```java
// ✅ Correct — explicit UTF-8
Mac mac = Mac.getInstance("HmacSHA256");
mac.init(new SecretKeySpec(secret.getBytes(StandardCharsets.UTF_8), "HmacSHA256"));
byte[] hash = mac.doFinal(payload.getBytes(StandardCharsets.UTF_8));

// ✗ Wrong — platform-dependent charset
mac.init(new SecretKeySpec(secret.getBytes(), "HmacSHA256")); // JVM default charset!
```

**Raw body reading:** Read webhook body via `HttpServletRequest.getInputStream().readAllBytes()` — never `@RequestBody String`. Spring's `StringHttpMessageConverter` can silently transcode the body when no explicit `charset=` is in the Content-Type header, corrupting the HMAC computation.

**Webhook response codes:** Return `200 OK` on success and `400 Bad Request` on invalid signatures. Never `500` — Razorpay and other providers retry on 5xx, but stop on 4xx. An invalid signature is a client error, not a server error.
