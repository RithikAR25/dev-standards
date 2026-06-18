# Frontend Standards — React + TypeScript

TypeScript conventions, component patterns, route guards, and the logout sequence.

---

## 1. TypeScript Rules

### No `any`
```ts
// ✅ Explicit interface
interface ProductCardProps {
  product: ProductSummary;
  onAddToCart: (variantId: number) => void;
}

// ✗ Never — defeats the entire point of TypeScript
const ProductCard = (props: any) => { ... };
```

### Null Safety
```ts
// ✅ Optional chaining and nullish coalescing
const price = product?.variants?.[0]?.price ?? 0;
const label = variant?.attributeValues?.map(v => v.value).join(' / ') ?? 'Unknown';

// ✗ Unsafe assumption
const price = product.variants[0].price; // throws if variants is empty
```

### Strict Mode
`tsconfig.json` must have `"strict": true`. Never disable individual strict checks to work around type errors — fix the types instead.

---

## 2. Component Declaration

**Prefer explicit function declarations** over `React.FC<Props>`.

```tsx
// ✅ Preferred — modern React + TypeScript standard
function ProductCard({ product, onAddToCart }: ProductCardProps) {
  return ( ... );
}

// ✅ Also acceptable for arrow function components
const ProductCard = ({ product, onAddToCart }: ProductCardProps) => {
  return ( ... );
};

// ✗ Avoid React.FC
const ProductCard: React.FC<ProductCardProps> = ({ product }) => { ... };
```

**Why avoid `React.FC`:**
- Implicitly adds `children` to props even when the component doesn't accept children
- Makes generic components (`<List<T>>`) awkward
- Not recommended by the React TypeScript community as of React 18+
- Explicit function declarations give better TypeScript inference

---

## 3. Props Interfaces

Define an explicit interface for every component's props. Colocate with the component file.

```tsx
// ProductCard.tsx
interface ProductCardProps {
  product: ProductSummary;
  onAddToCart?: (variantId: number) => void;
  className?: string;
}

function ProductCard({ product, onAddToCart, className }: ProductCardProps) { ... }

export default ProductCard;
```

---

## 4. Custom Hooks

All business logic lives in custom hooks, not components.

```ts
// ✅ Logic in hook
function useProductDetail(slug: string) {
  return useQuery({
    queryKey: productKeys.detail(slug),
    queryFn: () => catalogApi.getProduct(slug),
  });
}

// ✅ Component is a thin renderer
function ProductDetailPage() {
  const { slug } = useParams();
  const { data, isLoading, error } = useProductDetail(slug!);
  if (isLoading) return <PageLoader />;
  if (error) return <ErrorState />;
  return <ProductDetailView product={data} />;
}
```

---

## 5. Route Guards

```tsx
// ProtectedRoute.tsx — synchronous Zustand read
function ProtectedRoute() {
  const { isAuthenticated } = useAuthStore();
  return isAuthenticated ? <Outlet /> : <Navigate to="/login" replace />;
}

// AdminRoute.tsx — checks role synchronously
function AdminRoute() {
  const { isAuthenticated, user } = useAuthStore();
  if (!isAuthenticated) return <Navigate to="/login" replace />;
  if (user?.role !== 'ROLE_ADMIN') return <Navigate to="/403" replace />;
  return <Outlet />;
}
```

**Why Zustand (not TanStack Query) for auth guards:** Route guards execute before TanStack Query hydrates. Zustand's `getState()` is synchronous — it returns the current value immediately without waiting for any async operation.

---

## 6. The Logout Sequence

The order of operations is mandatory. Skipping or reordering any step causes bugs.

```tsx
async function handleLogout() {
  // Step 1: Invalidate ALL server-side cache first
  // Prevents stale data from leaking to the next session
  queryClient.clear();

  // Step 2: Clear auth state (AT from memory, RT from localStorage)
  clearAuth();

  // Step 3: Navigate after state is cleared
  navigate('/');
}
```

**Why this order:**
- `queryClient.clear()` before `clearAuth()` — if cache is cleared after navigation, the new page may briefly render with the previous user's data
- `navigate()` last — ensures auth state is fully cleared before the next page renders and potentially triggers `useAuthStore()`

---

## 7. Forms

Use React Hook Form + Zod for all forms.

```tsx
// schema.ts — mirrors backend validation constraints
const loginSchema = z.object({
  email: z.string().email('Enter a valid email'),
  password: z.string().min(8, 'Password must be at least 8 characters'),
});

// LoginForm.tsx
const { register, handleSubmit, formState: { errors } } = useForm<LoginInput>({
  resolver: zodResolver(loginSchema),
});
```

Zod schemas in `src/schemas/` should match the backend's Jakarta validation constraints exactly — same field lengths, same required fields.

---

## 8. Forbidden Patterns

| Pattern | Why Forbidden |
|---|---|
| `axios.get(...)` inside `useEffect` | Bypasses TanStack Query's caching, loading, and error handling |
| `fetch(...)` anywhere | Use `apiClient` (Axios instance with interceptors) |
| `localStorage.setItem('token', at)` | Access tokens must stay in-memory only |
| `useEffect` for data fetching | Use `useQuery` from TanStack Query |
| `any` type | Defeats TypeScript's purpose |
| Hardcoded hex/rgba in JSX/TSX | Use `theme.palette.*` |
