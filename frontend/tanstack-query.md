# Frontend Standards — TanStack Query (React Query)

Server-state management, query keys, retry configuration, and optimistic updates.

---

## 1. The Core Rule

**All backend calls live in custom hooks using `useQuery` or `useMutation`. Never raw axios inside `useEffect`.**

```ts
// ✅ Correct — all server state via TanStack Query
function useProducts(page: number) {
  return useQuery({
    queryKey: productKeys.lists(page),
    queryFn: () => catalogApi.listProducts(page),
  });
}

// ✗ Wrong — raw fetch in useEffect bypasses caching, loading state, retries
function ProductListPage() {
  const [products, setProducts] = useState([]);
  useEffect(() => {
    axios.get('/api/v1/products').then(res => setProducts(res.data.data.content));
  }, []);
}
```

---

## 2. Query Key Factory Pattern

Use hierarchical key factories for predictable, consistent cache invalidation.

```ts
// productKeys.ts — colocate with the feature's hooks
export const productKeys = {
  all:    ()                    => ['products']                        as const,
  lists:  (page?: number)       => [...productKeys.all(), 'list', page] as const,
  detail: (slug: string)        => [...productKeys.all(), 'detail', slug] as const,
  admin:  ()                    => [...productKeys.all(), 'admin']     as const,
};

// Usage
useQuery({ queryKey: productKeys.detail(slug), queryFn: ... });

// Invalidate ALL product queries (list + detail + admin)
queryClient.invalidateQueries({ queryKey: productKeys.all() });

// Invalidate only the detail cache
queryClient.invalidateQueries({ queryKey: productKeys.detail(slug) });
```

**Every feature that makes API calls must have a keys factory.**

---

## 3. Retry Configuration

```ts
// QueryClient setup (in providers/AppProviders.tsx)
const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      retry: (failureCount, error) => {
        // Retry up to 3 times for server errors (transient network issues)
        if (error?.response?.status >= 500) return failureCount < 3;
        // Never retry client errors — bad params won't fix themselves
        return false;
      },
      staleTime: 5 * 60 * 1000, // 5 minutes default for stable lists
    },
  },
});
```

**Retry rules:**
- `5xx` → retry up to 3 times (transient server/network error)
- `4xx` → never retry (client error — retrying won't change the outcome)
- `401` → handled by Axios interceptor (silent refresh), not by TanStack Query retry

---

## 4. `staleTime` Tuning

| Data Type | `staleTime` | Rationale |
|---|---|---|
| Category trees | 5 minutes | Rarely changes |
| Product lists | 2–5 minutes | Stable between page visits |
| Product detail | 2 minutes | Variant stock can change |
| Cart contents | 0 (always fresh) | Live inventory data |
| User profile | Session lifetime | Loaded once on login |

---

## 5. Optimistic Updates — `setQueryData`

Use `setQueryData` for instant UI feedback on mutations — no loading flash.

```ts
// ✅ Instant UI update + background sync
const { mutate: removeFromCart } = useMutation({
  mutationFn: (variantId: number) => cartApi.removeItem(variantId),
  onSuccess: (_, variantId) => {
    // Immediately update the cache — UI responds in 0ms
    queryClient.setQueryData(cartKeys.active(), (old: CartResponse) => ({
      ...old,
      items: old.items.filter(item => item.variantId !== variantId),
    }));
    // Invalidate to sync with server truth in the background
    queryClient.invalidateQueries({ queryKey: cartKeys.active() });
  },
});
```

---

## 6. Mutation Patterns

```ts
// Standard mutation hook structure
export function useCreateProduct() {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: (request: CreateProductRequest) => adminCatalogApi.createProduct(request),
    onSuccess: (newProduct) => {
      // Update list caches
      queryClient.invalidateQueries({ queryKey: productKeys.lists() });
      // Pre-populate the detail cache (saves a network request)
      queryClient.setQueryData(productKeys.detail(newProduct.slug), newProduct);
    },
    onError: (error) => {
      // Errors are handled globally by the Axios interceptor toast
      // Only add onError if you need feature-specific handling
    },
  });
}
```

---

## 7. Query vs Server State Division

| Data | Goes in | Why |
|---|---|---|
| Products list, product detail | TanStack Query | Server data, needs caching + sync |
| Cart contents | TanStack Query | Server data (Redis-backed) |
| Auth tokens | Zustand | Must be synchronous for route guards |
| User profile | Zustand | Must be synchronous for role checks |
| Toast messages | Zustand | UI state, no server sync needed |
| Cart badge count | Zustand | Derived from cart, fast update needed |

**Rule:** If the data comes from the backend, it belongs in TanStack Query. If it's local UI state or auth state, it belongs in Zustand. Never store server data in Zustand.
