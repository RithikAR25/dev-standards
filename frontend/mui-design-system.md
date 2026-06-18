# Frontend Standards — MUI Design System

ThemeProvider architecture, design tokens, typography scale, and design debt audits.

> **Reference implementation:** `raw-ego-frontend/src/theme/` in the EGO project.

---

## Rule Zero — ThemeProvider is the Single Source of Truth

```
╔══════════════════════════════════════════════════════════════╗
║  ThemeProvider is the ONLY source of design values.         ║
║                                                              ║
║  FORBIDDEN in any component file:                           ║
║    ✗  Hex values          (#121212, #FBF9F4)                ║
║    ✗  RGBA values         (rgba(0, 0, 0, 0.5))              ║
║    ✗  Font family strings ("Playfair Display", sans-serif)  ║
║    ✗  Font sizes          (1.25rem, 14px, clamp(...))        ║
║    ✗  Spacing values      (24px, margin: '16px 0')          ║
║    ✗  Border radius       (12px, 0px, '50%')                ║
║    ✗  Shadow strings      (box-shadow: 0 2px 8px ...)       ║
║                                                              ║
║  ALLOWED in component files:                                ║
║    ✓  theme.palette.*                                        ║
║    ✓  theme.typography.*                                     ║
║    ✓  theme.spacing()                                        ║
║    ✓  theme.shape.*                                          ║
║    ✓  theme.shadows[]                                        ║
║    ✓  <Typography variant="hero"> (semantic variants)       ║
╚══════════════════════════════════════════════════════════════╝
```

**Why this is Rule Zero:** One hardcoded value becomes a precedent. Within weeks the theme is bypassed everywhere and there is no single source of truth. Design audits catch violations early before they compound.

---

## 1. Theme File Architecture

```
src/theme/
├── palette.ts       ← All color tokens with MUI module augmentation
├── typography.ts    ← Full type scale with MUI module augmentation
├── spacing.ts       ← Spacing scale (base unit + named sizes)
├── shadows.ts       ← Elevation shadow definitions
├── components.ts    ← All MUI component overrides (extracted from theme.ts)
├── theme.ts         ← Assembles everything via createTheme()
└── index.ts         ← Clean exports: getTheme(), palette, typography
```

> **EGO current state:** `spacing.ts`, `shadows.ts`, and `components.ts` are not yet split out — they remain inside `theme.ts`. **Future projects should start with the full split structure from day one.**

---

## 2. Palette Token System (`palette.ts`)

Declare custom token namespaces via MUI module augmentation. All namespaces below are required:

```ts
declare module '@mui/material/styles' {
  interface Palette {
    surface:      { primary: string; secondary: string; tertiary: string; };
    border:       { default: string; subtle: string; strong: string; };
    brand:        { primary: string; secondary: string; };
    state:        { success: string; warning: string; error: string; info: string; };
    overlay:      { light: string; main: string; dark: string; };
    statusColors: Record<string, string>;
  }
}
```

| Namespace | Keys | Purpose |
|---|---|---|
| `surface` | `primary`, `secondary`, `tertiary` | Background layers: page → card → elevated element |
| `border` | `default`, `subtle`, `strong` | Dividers and outlines at different emphasis |
| `brand` | `primary`, `secondary` | Brand identity accent colors |
| `state` | `success`, `warning`, `error`, `info` | Muted semantic colors (NOT MUI's neon defaults) |
| `overlay` | `light`, `main`, `dark` | Transparent overlays for modals, drawers, backdrops |
| `statusColors` | per-status-name | Maps backend enum values to display colors |

**`statusColors` rule:** Every backend status enum value (`PENDING_PAYMENT`, `SHIPPED`, `CANCELLED`, etc.) must have an entry in `statusColors`. Never hardcode a status color inline in a component.

```ts
// ✅ In palette.ts
statusColors: {
  PENDING_PAYMENT: '#A68A56',
  CONFIRMED:       '#5C7285',
  SHIPPED:         '#5C8A8A',
  DELIVERED:       '#6B8E6B',
  CANCELLED:       '#A85C5C',
}

// ✅ In component
<Chip sx={{ color: theme.palette.statusColors[order.status] }} />

// ✗ Never
<Chip sx={{ color: order.status === 'CANCELLED' ? '#A85C5C' : '#6B8E6B' }} />
```

---

## 3. Typography Token System (`typography.ts`)

Declare all custom variants via MUI module augmentation. This makes `<Typography variant="hero">` type-safe.

```ts
declare module '@mui/material/styles' {
  interface TypographyVariants {
    hero: React.CSSProperties;
    pageTitle: React.CSSProperties;
    sectionTitle: React.CSSProperties;
    productTitle: React.CSSProperties;
    bodyLarge: React.CSSProperties;
    metadata: React.CSSProperties;
    tableHeader: React.CSSProperties;
    badge: React.CSSProperties;
    buttonLabel: React.CSSProperties;
    navigationLabel: React.CSSProperties;
  }
}
declare module '@mui/material/Typography' {
  interface TypographyPropsVariantOverrides {
    hero: true; pageTitle: true; sectionTitle: true; productTitle: true;
    bodyLarge: true; metadata: true; tableHeader: true;
    badge: true; buttonLabel: true; navigationLabel: true;
  }
}
```

### The Semantic Scale

**Display Layer** — Playfair Display (serif) for editorial headings:

| Variant | Use | Size | Weight |
|---|---|---|---|
| `hero` | Landing page hero, full-page headlines | `clamp(2.5rem, 5vw, 4rem)` | 700 |
| `pageTitle` | Page `<h1>` equivalent | `2rem` | 700 |
| `sectionTitle` | Section headings within a page | `1.5rem` | 700 |

**Content Layer** — Work Sans (products), Source Serif 4 (body):

| Variant | Use | Size | Weight |
|---|---|---|---|
| `productTitle` | Product cards, PDP name | `1.25rem`, Work Sans | 700 |
| `bodyLarge` | Lead paragraph, editorial intro | `1.25rem`, Source Serif 4 | 400 |
| `body1` | Standard body copy | `1rem`, Source Serif 4 | 400 |
| `body2` | Secondary body copy | `0.875rem`, Source Serif 4 | 400 |

**UI Layer** — Work Sans (sans-serif) for all interactive and data UI:

| Variant | Use | Size | Notable |
|---|---|---|---|
| `navigationLabel` | Nav links, menu items | `0.875rem` | weight 600 |
| `buttonLabel` | Button text, CTAs | `0.75rem` | uppercase, `0.1em` spacing |
| `badge` | Status chips, tags | `0.65rem` | uppercase, `0.2em` spacing |
| `metadata` | Prices, SKU, secondary data | `0.85rem` | weight 600 |
| `caption` | Helper text, timestamps | `0.75rem` | weight 500 |
| `tableHeader` | Admin table column headers | `0.875rem` | uppercase, weight 600 |

**Disabled MUI defaults:** `h1`–`h6`, `subtitle1/2`, `button`, `overline` are all set to `undefined`. Use the semantic variants above instead.

---

## 4. Font Stack Convention

Use three named font families as theme-level tokens:

```ts
fontFamilyDisplay:   '"Playfair Display", serif',  // editorial headings
fontFamilyEditorial: '"Source Serif 4", serif',    // body text, stories
fontFamilyUtility:   '"Work Sans", sans-serif',    // UI, buttons, data
```

Load via Google Fonts `@import` in the global CSS — never as an npm package.

---

## 5. MUI Component Overrides

All overrides live in `components.ts` (or inside `theme.ts` until extracted). Every value inside an override must reference `baseTheme.palette.*` or `baseTheme.typography.*` — never a hardcoded value.

Required overrides for any new project:

| Component | Override Purpose |
|---|---|
| `MuiButton` | Remove elevation, set padding, letterSpacing, textTransform |
| `MuiCard` | Flat design, no shadow, themed hover transition |
| `MuiPaper` | No shadow, no elevation, no background image |
| `MuiOutlinedInput` | Bottom-border-only style (editorial inputs, not boxes) |
| `MuiInputLabel` | Uppercase, small, utility font |
| `MuiAppBar` | Theme background, bottom border only, no shadow |
| `MuiChip` | Utility font, uppercase, border-only style |
| `MuiDialog` | Sharp corners, border, themed background |
| `MuiDrawer` | Themed background, side border only |

---

## 6. Design Debt Audits

**Run before any significant UI work.** Document violations in `design-debt.md` before fixing.

| Audit | Grep for | Fail condition |
|---|---|---|
| **Color Audit** | `color:`, `backgroundColor:`, `borderColor:` | Any literal `#`, `rgb`, `hsl` value |
| **Typography Audit** | `fontSize:`, `fontFamily:`, `fontWeight:` | Any hardcoded value — use `<Typography variant="...">` |
| **Spacing Audit** | `margin:`, `padding:`, `gap:` | Any magic number — use `theme.spacing(n)` |
| **Radius Audit** | `borderRadius:` | Any value not from `theme.shape` |
| **Shadow Audit** | `boxShadow:` | Any raw shadow string |

```powershell
# Quick color audit (PowerShell)
Select-String -Path "src\**\*.tsx","src\**\*.ts" -Pattern "#[0-9a-fA-F]{3,6}|rgba?\(" -Recurse
```

**Why this matters — lesson from EGO:** Design debt in a theme system compounds. One `#121212` hardcoded in a component becomes a precedent. Without audits, the theme is bypassed within weeks and global design changes (dark/light mode, brand refresh) require hunting down hundreds of individual values instead of editing one file.
