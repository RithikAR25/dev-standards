# Skill — React + MUI Design System Foundation

**A complete playbook for establishing or auditing a React + MUI design system from scratch.**

Run this skill when:
- Starting a new React + MUI project (greenfield)
- Auditing and fixing design debt in an existing project
- Standardizing a project that has inconsistent styling

---

## Phase 1 — Input Questions

Before generating any code, collect answers to these questions:

1. **Brand personality:** Editorial/luxury? Minimal/utility? Bold/energetic? Corporate/professional? (This determines font and color direction)
2. **Existing brand colors:** Does a palette already exist? (hex values, Figma link, brand guidelines, logo)
3. **Color mode:** Dark only? Light only? Both with toggle?
4. **Font preferences:** Specific Google Fonts requested? Or should the agent suggest based on brand personality?
5. **Project type:** Greenfield (generate full theme) or existing codebase (audit + migrate)?
6. **MUI version:** v5 or v6? (Module augmentation syntax differs)

**Do not generate any files until all 6 questions are answered.**

---

## Phase 2 — Color Palette Collection

### If brand colors exist:
1. Extract all brand colors from the provided source
2. Map each color to a semantic token name (`brand.primary`, `surface.primary`, etc.)
3. Generate HSL variants if only hex is provided (for better tonal range)

### If brand colors do NOT exist:
Generate a harmonious palette from the brand personality description:
- **Editorial/luxury:** Obsidian background (`#121212`), off-white text (`#FBF9F4`), muted bronze accent (`#8C8375`)
- **Minimal/utility:** Cool whites, charcoal grays, single accent color
- **Bold/energetic:** High contrast, vibrant accent, dark mode default
- **Corporate:** Navy/slate primaries, neutral grays, conservative accent

### Output: `src/theme/palette.ts`

Must include all required token namespaces with MUI module augmentation:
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

---

## Phase 3 — Typography Collection

### Font Selection
Recommend fonts from three roles based on brand personality:

| Role | Purpose | EGO Example | Alternative |
|---|---|---|---|
| **Display** (serif) | Hero headings, editorial titles | Playfair Display | Cormorant Garamond, Libre Baskerville |
| **Editorial** (serif) | Body text, article content | Source Serif 4 | Lora, Merriweather |
| **Utility** (sans-serif) | UI, buttons, metadata, data | Work Sans | Inter, DM Sans, Plus Jakarta Sans |

### Output: `src/theme/typography.ts`

Generate the complete semantic scale with MUI module augmentation. Required variants:
- **Display layer:** `hero`, `pageTitle`, `sectionTitle`
- **Content layer:** `productTitle`, `bodyLarge`, `body1`, `body2`
- **UI layer:** `navigationLabel`, `buttonLabel`, `badge`, `metadata`, `caption`, `tableHeader`

Disable default MUI variants (`h1`–`h6`, `subtitle1/2`, `button`, `overline`) by setting to `undefined`.

---

## Phase 4 — Token Generation

Generate all theme files:

### `src/theme/spacing.ts` (if not yet defined)
```ts
// Base unit: 8px (MUI default). Named semantic sizes:
export const spacing = {
  xs: 4,   // 4px
  sm: 8,   // 8px (base unit)
  md: 16,  // 16px
  lg: 24,  // 24px
  xl: 32,  // 32px
  xxl: 48, // 48px
};
```

### `src/theme/components.ts` (or inside `theme.ts`)
Generate overrides for all required components:
`MuiButton`, `MuiCard`, `MuiPaper`, `MuiOutlinedInput`, `MuiInputLabel`, `MuiAppBar`, `MuiChip`, `MuiDialog`, `MuiDrawer`

Every value inside overrides must reference `baseTheme.palette.*` or `baseTheme.typography.*`.

### `src/theme/theme.ts`
Assemble palette + typography + components via `createTheme()`. Support `PaletteMode` parameter for dark/light switching.

### `src/theme/index.ts`
```ts
export { default as getTheme } from './theme';
export { darkPalette, lightPalette } from './palette';
export { typography } from './typography';
```

### Load fonts
Add Google Fonts `@import` to the global CSS file (not an npm package):
```css
@import url('https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;600;700&family=Source+Serif+4:wght@400;600&family=Work+Sans:wght@400;500;600;700&display=swap');
```

---

## Phase 5 — Design Debt Audit (Existing Codebases)

Run the five audits and produce a `design-debt.md` report:

```
## Design Debt Report — [Project Name] — [Date]

### Color Violations (found: N)
| File | Line | Violation | Fix |
|---|---|---|---|
| ProductCard.tsx | 42 | color: '#FF0000' | theme.palette.state.error |

### Typography Violations (found: N)
...

### Spacing Violations (found: N)
...

### Radius Violations (found: N)
...

### Shadow Violations (found: N)
...

### Priority Order
1. Colors (most visible impact)
2. Font families
3. Spacing
4. Border radius
5. Shadows
```

**Audit commands (PowerShell):**
```powershell
# Color audit
Select-String -Path "src\**\*.tsx","src\**\*.ts" -Pattern "#[0-9a-fA-F]{3,6}|rgba?\(" -Recurse

# Font family audit
Select-String -Path "src\**\*.tsx","src\**\*.ts" -Pattern "fontFamily:" -Recurse

# Hardcoded px spacing audit
Select-String -Path "src\**\*.tsx","src\**\*.ts" -Pattern "(margin|padding|gap):\s*['"]\d+px" -Recurse
```

---

## Phase 6 — Migration Strategy

1. Fix violations by priority order (colors first, shadows last)
2. One file at a time — verify no visual regression before moving to the next
3. Replace each hardcoded value with the correct `theme.*` reference
4. Re-run the audit after each batch to track progress
5. When all audits return zero violations: the design system is clean

**Final verification:**
- [ ] All 5 audits return zero violations
- [ ] Dark/light mode toggle works correctly (if applicable)
- [ ] No visual regressions on key pages (landing, product list, product detail, cart, checkout)
- [ ] All MUI component overrides rendering as expected
