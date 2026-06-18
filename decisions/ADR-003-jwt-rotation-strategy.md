# ADR-003 — JWT Rotation + Family Revocation Auth Strategy

**Date:** 2026-06-18
**Status:** Accepted
**Applies to:** All projects with user authentication + long-lived sessions

---

## Context

The EGO application required user authentication with long-lived sessions (users should not be logged out after 15 minutes) but with strong security guarantees. Standard JWTs have a fundamental problem: they cannot be revoked. If a JWT is stolen, the attacker has access until the token expires.

The options were:
1. Server-side sessions (stateful)
2. Standard JWT with long TTL (e.g. 7-day access token)
3. Standard JWT with short TTL + separate long-lived refresh token
4. JWT rotation with token family revocation

---

## Decision

**Short-lived Access Tokens (AT, 15 min, in-memory) + Long-lived Refresh Tokens (RT, 30 days, SHA-256 hashed in DB) with Token Rotation and Token Family Revocation.**

Token storage:
- AT → Zustand in-memory only (never localStorage or cookies)
- RT → `localStorage` (survives page refresh; useless without AT)

---

## Rationale

### Why stateless JWT (not sessions)
Sessions require server-side storage that must be replicated across multiple server instances (sticky sessions or a shared session store like Redis). JWT is self-contained — any server can verify it without shared state. Stateless backends scale horizontally without coordination.

### Why short-lived AT (15 min)
If an AT is stolen (e.g. via XSS), the attacker's window is bounded to 15 minutes. The AT cannot be used after that without a valid RT.

### Why AT in-memory only (not localStorage)
XSS (Cross-Site Scripting) is the primary threat vector for token theft. A malicious script can read `localStorage` via `localStorage.getItem('token')`, but it cannot read in-memory JavaScript variables that live in a different execution context. Storing the AT in Zustand (in-memory) eliminates this attack vector for the most sensitive token.

### Why RT in localStorage (not in-memory)
The RT must survive page refreshes. An in-memory RT would be lost on every page reload, forcing the user to log in again. Since the RT alone cannot authenticate (it only exchanges for a new AT+RT pair), storing it in localStorage is a calculated tradeoff — exposure of the RT alone gives an attacker a narrow window (until the next rotation) rather than direct access.

### Why Token Rotation
Each `POST /auth/refresh` call:
1. Validates the presented RT against the SHA-256 hash in the DB
2. Deletes the old RT record immediately
3. Issues a new AT + RT pair

A stolen RT is only useful until the legitimate user triggers a refresh — after which the stolen RT is dead.

### Why Family Revocation (Theft Detection)
All refresh tokens in a session share a `family_id` UUID. If an already-rotated (spent) RT is presented:
- Someone is using a previously valid token → indicates potential theft
- The system revokes **all** RT records with that `family_id`
- Both the attacker and the legitimate user are logged out

This means a stolen RT can be used **at most once** before automatic detection. The attacker gets one refresh, but the moment the legitimate user tries to refresh (which they will, since their RT is now invalid), the entire family is wiped.

### Why SHA-256 hash in DB (not raw RT)
If the database is compromised, the attacker gets the hashed RT values. Without the raw UUIDs (which only exist in the client's localStorage), these hashes are useless — they cannot be presented to `/auth/refresh`.

### Why the Queued Axios Interceptor
If 5 API calls fire simultaneously when the AT expires, all 5 hit the `/auth/refresh` endpoint at once. If the same RT is used twice simultaneously, the second call presents a "spent" RT → family revocation → forced logout. The `isRefreshing` flag + `failedQueue` array ensures only ONE refresh happens at a time — all other concurrent 401s wait in the queue and get the new AT when the refresh completes.

---

## Consequences

**Easier:**
- AT theft window bounded to 15 minutes
- RT theft detectable within one refresh cycle
- Backend is fully stateless — scales horizontally
- No session store required

**Harder:**
- Silent refresh logic on the frontend is non-trivial (queued interceptor pattern is required)
- Backend must maintain a `refresh_tokens` table (not fully stateless)
- More complex than a simple long-TTL JWT, but the security properties justify it

---

## Alternatives Considered

| Alternative | Why Rejected |
|---|---|
| **Opaque session tokens** | Requires shared session storage (Redis); complicates horizontal scaling |
| **Long-lived AT (7 days)** | A stolen AT gives 7 days of undetectable access — unacceptable |
| **Redis JWT denylist** | Every authenticated request hits Redis to check the denylist — adds latency and a required infrastructure dependency to the critical auth path |
| **HTTP-only cookies** | Secure against XSS but vulnerable to CSRF; requires CSRF token management; complicates cross-origin API setups |
| **Standard RT without rotation** | A stolen RT can be used indefinitely until the user changes their password — no automatic expiry of the stolen token |
