# Frontend Architecture — React + TypeScript

Folder structure, feature-based architecture, routing, error boundaries, and code splitting.

> This is the structural blueprint for every React project. It answers: *"Where do I put this?"*

---

## 1. Folder Structure

All source under `src/` organized by **technical responsibility**:

```
src/
├── api/                ← One file per backend resource domain
│   ├── client.ts       ← The single shared Axios instance (interceptors live here)
│   ├── auth.api.ts
│   ├── catalog.api.ts
│   ├── order.api.ts
│   └── cart.api.ts
│
├── components/         ← Reusable, domain-agnostic UI atoms
│   ├── Button/
│   ├── Modal/
│   ├── Badge/
│   └── ErrorBoundary/
│
├── features/           ← Feature-specific code (hooks + components per domain)
│   ├── auth/
│   │   ├── components/ ← LoginForm, RegisterForm
│   │   └── hooks/      ← useAuth.ts (TanStack Query mutations)
│   ├── catalog/
│   │   ├── components/ ← ProductCard, VariantSelector, ImageGallery
│   │   └── hooks/      ← useProducts.ts, useProduct.ts
│   ├── cart/
│   │   ├── components/
│   │   └── hooks/      ← useCart.ts
│   └── orders/
│       ├── components/
│       └── hooks/      ← useOrders.ts, useCheckout.ts
│
├── hooks/              ← Shared hooks used across 2+ features
│   ├── useDebounce.ts
│   └── useMediaQuery.ts
│
├── pages/              ← Page-level components — thin orchestrators
│   ├── storefront/
│   │   ├── LandingPage.tsx
│   │   ├── ProductListPage.tsx
│   │   └── ProductDetailPage.tsx
│   └── admin/
│       ├── DashboardPage.tsx
│       └── OrdersPage.tsx
│
├── providers/          ← App-level providers (assembled in one place)
│   └── AppProviders.tsx ← ThemeProvider, QueryClientProvider, RouterProvider
│
├── router/             ← Route definitions and guards
│   ├── index.tsx
│   ├── ProtectedRoute.tsx
│   └── AdminRoute.tsx
│
├── schemas/            ← Zod validation schemas (mirror backend constraints)
│   ├── auth.schemas.ts
│   └── product.schemas.ts
│
├── store/              ← Zustand stores only
│   ├── authStore.ts
│   ├── uiStore.ts
│   └── cartStore.ts
│
├── theme/              ← MUI theme system
│   ├── palette.ts
│   ├── typography.ts
│   ├── theme.ts
│   └── index.ts
│
├── types/              ← Shared TypeScript interfaces (cross-feature)
│   ├── auth.types.ts
│   ├── catalog.types.ts
│   └── order.types.ts
│
└── utils/              ← Pure helper functions (no side effects)
    ├── formatCurrency.ts
    ├── slugify.ts
    └── dateFormat.ts
```

---

## 2. The Rules

### Pages are thin orchestrators
```tsx
// ✅ Correct — page imports from features, contains no business logic
function ProductDetailPage() {
  const { slug } = useParams();
  const { data: product, isLoading } = useProduct(slug!);
  return <ProductDetailView product={product} isLoading={isLoading} />;
}

// ✗ Wrong — page contains API calls directly
function ProductDetailPage() {
  const [product, setProduct] = useState(null);
  useEffect(() => { axios.get(`/api/v1/products/${slug}`).then(...) }, []); // ← never
}
```

### `components/` are domain-agnostic
A component in `components/` must make sense in any feature context. If it only makes sense for products (e.g. `ProductCard`), it belongs in `features/catalog/components/`.

### `types/` contains only cross-feature types
Feature-local types (only used inside one feature) live inside that feature folder. `types/` is for types imported by 2+ features.

### Cross-feature communication
Features talk to each other only through:
- Zustand stores (for client-side state)
- Shared `hooks/` directory
- Never via direct imports between feature folders

---

## 3. Feature Folder Pattern

Each feature is self-contained:

```
features/{feature}/
├── components/    ← UI components specific to this feature
├── hooks/         ← TanStack Query hooks for this feature's API calls
└── types.ts       ← Optional: types only used inside this feature
```

Hook naming: `use{Resource}s()` for lists, `use{Resource}(id)` for single, `useCreate{Resource}()` for mutations.

---

## 4. Route Organization

```
router/
├── index.tsx           ← All route definitions in one place
├── ProtectedRoute.tsx  ← Checks isAuthenticated from authStore (synchronous)
└── AdminRoute.tsx      ← Checks user.role from authStore (synchronous)
```

### Guard Implementation

```tsx
// ✅ Correct — synchronous Zustand read, no async
function ProtectedRoute() {
  const { isAuthenticated } = useAuthStore();
  return isAuthenticated ? <Outlet /> : <Navigate to="/login" replace />;
}

function AdminRoute() {
  const { isAuthenticated, user } = useAuthStore();
  if (!isAuthenticated) return <Navigate to="/login" replace />;
  if (user?.role !== 'ROLE_ADMIN') return <Navigate to="/403" replace />;
  return <Outlet />;
}
```

### Standard Route Structure

```
/                       → public (Landing)
/products               → public (PLP)
/products/:slug         → public (PDP)
/search                 → public (Search results)
/login, /register       → public (Auth)
/cart                   → protected customer
/checkout               → protected customer
/account/orders         → protected customer
/account/orders/:id     → protected customer
/admin                  → admin only (redirect to /admin/dashboard)
/admin/dashboard        → admin only
/admin/products         → admin only
/admin/orders           → admin only
/403                    → public (Forbidden fallback)
/404                    → public (Not found fallback)
```

---

## 5. Error Boundaries

```
App
├── <ErrorBoundary fallback={<AppErrorFallback />}>   ← Top-level: catches anything
│   └── <RouterProvider>
│       ├── <ErrorBoundary fallback={<PageErrorFallback />}>  ← Per-page
│       │   └── <ProductDetailPage />
│       └── ...
```

- **Never** catch errors silently — every boundary shows a visible fallback with a recovery action (retry button, navigate home)
- Top-level boundary prevents a single component error from crashing the entire app
- Per-page boundary prevents one bad page from affecting navigation

---

## 6. Code Splitting

```tsx
// ✅ Admin pages — lazy loaded (not in the main bundle)
const DashboardPage  = React.lazy(() => import('@/pages/admin/DashboardPage'));
const OrdersPage     = React.lazy(() => import('@/pages/admin/OrdersPage'));

// ✅ Wrap lazy routes in Suspense
<Suspense fallback={<PageLoader />}>
  <AdminRoute>
    <DashboardPage />
  </AdminRoute>
</Suspense>

// ✅ Storefront pages — eagerly loaded (critical path, no splitting)
import ProductDetailPage from '@/pages/storefront/ProductDetailPage';

// ✅ Large third-party SDKs — dynamic import on demand
// e.g. Razorpay Checkout.js loaded only when payment modal opens
const script = document.createElement('script');
script.src = 'https://checkout.razorpay.com/v1/checkout.js';
```

**Rule:** Admin bundle never ships to storefront users. Split at the route level, not the component level.
