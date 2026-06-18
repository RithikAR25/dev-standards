# Frontend Standards — Zustand

Client-side state management, store division, and the token storage security architecture.

---

## 1. The Core Rule

**Zustand is for client-side synchronous state only. TanStack Query is for all server data.**

```ts
// ✅ Zustand — local UI state, auth state
const { isAuthenticated, user } = useAuthStore();

// ✅ TanStack Query — anything that came from the backend
const { data: products } = useProducts(page);

// ✗ Never — server data in Zustand
const productStore = create(() => ({ products: [], fetch: async () => { ... } }));
```

---

## 2. Standard Store Division

| Store | Owns | Example state |
|---|---|---|
| `authStore` | Auth tokens + user profile | `accessToken`, `user`, `isAuthenticated` |
| `uiStore` | UI control state | `toast queue`, `mobileMenuOpen`, `drawerOpen` |
| `cartStore` | Cart badge count + session | `itemCount`, `sessionId` |

**Do not merge stores.** Keep them focused and small.

---

## 3. Token Storage Architecture (Security)

This is a deliberate security decision — see `decisions/ADR-003-jwt-rotation-strategy.md`.

| Token | Where it's stored | Why |
|---|---|---|
| Access Token (AT, 15 min TTL) | Zustand in-memory **only** | XSS scripts cannot read in-memory JS variables across browser contexts. Eliminates the main JWT theft vector. |
| Refresh Token (RT, 30 day TTL) | `localStorage` | Must survive page refresh. The RT alone is useless without an AT — it only exchanges for a new pair via `/auth/refresh`. |

```ts
// authStore.ts — the exact architecture
export const RT_STORAGE_KEY = 'ego_rt'; // or project-specific name

export const useAuthStore = create<AuthState>()((set) => ({
  accessToken: null,       // ← NEVER written to localStorage
  user: null,
  isAuthenticated: false,

  setTokens: (accessToken, refreshToken) => {
    localStorage.setItem(RT_STORAGE_KEY, refreshToken); // RT → localStorage
    set({ accessToken, isAuthenticated: true });         // AT → memory only
  },

  setUser: (user) => set({ user }),

  clearAuth: () => {
    localStorage.removeItem(RT_STORAGE_KEY); // Wipe RT from localStorage
    set({ accessToken: null, user: null, isAuthenticated: false });
  },
}));
```

---

## 4. User Profile in Zustand (Not TanStack Query)

```ts
// ✅ User in Zustand — synchronous read at route guard time
function AdminRoute() {
  const { isAuthenticated, user } = useAuthStore(); // synchronous
  if (!isAuthenticated) return <Navigate to="/login" />;
  if (user?.role !== 'ROLE_ADMIN') return <Navigate to="/403" />;
  return <Outlet />;
}

// ✗ If user were in TanStack Query, this would be async:
function AdminRoute() {
  const { data: user, isLoading } = useCurrentUser(); // async — guard can't work
  if (isLoading) return null; // route flickers, middleware can't be synchronous
}
```

**Why:** Route guards execute synchronously. `useAuthStore()` returns the current value immediately. TanStack Query data requires an async round-trip (even when cached) and would cause route flicker.

---

## 5. Store Action Patterns

```ts
// ✅ All state mutations go through store actions
const { setUser } = useAuthStore();
setUser(profileData); // clean, traceable, debuggable

// ✗ Never mutate state outside of a store action
useAuthStore.setState({ user: profileData }); // bypasses action encapsulation
```

Expose named actions from each store (`setTokens`, `clearAuth`, `setUser`). Components call actions — they never call `setState` directly.

---

## 6. The `uiStore` Pattern

```ts
// uiStore.ts — toast queue and UI state
interface UiState {
  toasts: Toast[];
  mobileMenuOpen: boolean;
  addToast: (toast: Toast) => void;
  removeToast: (id: string) => void;
  setMobileMenuOpen: (open: boolean) => void;
}

// Convenience helpers (colocate with uiStore.ts)
export const toast = {
  success: (message: string) => useUiStore.getState().addToast({ type: 'success', message }),
  error:   (message: string) => useUiStore.getState().addToast({ type: 'error', message }),
  info:    (message: string) => useUiStore.getState().addToast({ type: 'info', message }),
};

// Usage anywhere in the app (no hook needed — works in Axios interceptors too)
toast.error('Something went wrong. Please try again.');
```

**The key insight:** `useUiStore.getState()` works outside React components (e.g. inside Axios interceptors). This is why toast helpers are exported as plain functions, not hooks.

---

## 7. Accessing Zustand Outside React

Zustand stores expose `getState()` for use outside React components:

```ts
// In Axios interceptor (not a React component)
const { accessToken } = useAuthStore.getState();
const { clearAuth } = useAuthStore.getState();
```

This is a key advantage over React Context — context can only be consumed inside the React tree.
