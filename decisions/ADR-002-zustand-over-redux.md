# ADR-002 — Zustand + TanStack Query over Redux

**Date:** 2026-06-18
**Status:** Accepted
**Applies to:** All React projects with server data fetching + client-side auth state

---

## Context

React applications need two distinct types of state management:
1. **Server state** — data that originates from the backend, needs caching, synchronization, and background refresh (products, orders, cart contents)
2. **Client state** — local UI state and auth state that doesn't need server synchronization (access token, user profile, toast messages, drawer open/closed)

The industry default for years was Redux (or Redux Toolkit) for all state. The question was whether Redux is the right tool for both categories in a React + Spring Boot application.

---

## Decision

Use **TanStack Query (React Query)** for all server state. Use **Zustand** for all client-side synchronous state. Do not use Redux.

---

## Rationale

### Redux solves a problem that TanStack Query already solves better
The primary reason to reach for Redux in 2020 was managing async data (fetch → loading → success → error). TanStack Query handles this declaratively with caching, background refresh, retry, optimistic updates, and cache invalidation — all with zero Redux boilerplate.

```ts
// TanStack Query — replaces the entire Redux async slice
const { data, isLoading, error } = useQuery({
  queryKey: productKeys.detail(slug),
  queryFn: () => catalogApi.getProduct(slug),
  staleTime: 2 * 60 * 1000,
});
```

### Redux requires significant boilerplate for simple client state
For simple client state like `{ accessToken, user, isAuthenticated }`, Redux requires: an action creator, a reducer, a selector, and often middleware (redux-thunk or redux-saga). Zustand achieves the same result in one file with 20 lines.

```ts
// Zustand — auth store in 20 lines with full TypeScript
export const useAuthStore = create<AuthState>()((set) => ({
  accessToken: null,
  user: null,
  isAuthenticated: false,
  setTokens: (at, rt) => { localStorage.setItem(RT_KEY, rt); set({ accessToken: at, isAuthenticated: true }); },
  clearAuth: () => { localStorage.removeItem(RT_KEY); set({ accessToken: null, user: null, isAuthenticated: false }); },
}));
```

### Route guards require synchronous state access
Zustand stores expose `getState()` — a synchronous method that returns the current value without waiting for any render cycle. This is essential for route guards, which must evaluate before the component tree renders.

TanStack Query data is fundamentally asynchronous — even when cached, reading it in a non-React context requires extra machinery. Redux is similarly tied to the React render cycle via `useSelector`.

### Zustand works outside React components
The Axios interceptor (in `client.ts`) needs to read the access token and call `clearAuth()` on refresh failure. `useAuthStore.getState()` works in any JavaScript context — not just inside React components. This is architecturally necessary for the queued silent refresh pattern.

---

## Consequences

**Easier:**
- Server data: caching, background refresh, retry, optimistic updates — all declarative, zero boilerplate
- Client state: minimal, focused, co-located with its types
- `useAuthStore.getState()` available anywhere (interceptors, event listeners, outside React)
- Logout and token refresh logic live in plain functions, not Redux sagas

**Harder:**
- Two different state libraries to learn (though both have minimal APIs)
- Clear discipline required to keep server data in TanStack Query and client data in Zustand — mixing them creates confusion
- Redux DevTools not available (Zustand has its own devtools middleware)

---

## Alternatives Considered

| Alternative | Why Rejected |
|---|---|
| **Redux Toolkit** | Too much boilerplate for the simple client state this app needs; TanStack Query already handles server state better |
| **React Context** | Re-renders entire subtree on any state change — unacceptable for frequently-updating auth state on route guards |
| **Jotai** | Atom-based model works well but Zustand's store-level action pattern is a better fit for auth state |
| **MobX** | Observable/reactive model adds complexity not needed for this use case |
| **Single global Redux store** | Mixing server and client state in one store obscures their fundamentally different lifecycles and invalidation requirements |
