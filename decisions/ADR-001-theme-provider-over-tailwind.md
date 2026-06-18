# ADR-001 — ThemeProvider over TailwindCSS

**Date:** 2026-06-18
**Status:** Accepted
**Applies to:** All React + MUI projects

---

## Context

When building React applications with Material UI (MUI), a choice must be made about the primary styling mechanism. TailwindCSS is a widely adopted utility-first CSS framework. MUI provides its own `ThemeProvider` system for centralized design token management. The question was whether to use Tailwind alongside MUI, replace MUI's styling system with Tailwind, or rely exclusively on `ThemeProvider`.

This question arose during the EGO E-Commerce Platform frontend build, where the initial inclination was to use Tailwind for quick layout work alongside MUI components.

---

## Decision

Use MUI `ThemeProvider` as the **single and exclusive source of design values**. Do not use TailwindCSS in any MUI-based project.

---

## Rationale

### Two style authorities create conflicts
MUI components receive styling through its theme system and `sx` prop. TailwindCSS applies styles via utility class names that generate plain CSS. When both are present on the same element:
- MUI's specificity rules may override Tailwind classes unpredictably
- Tailwind's JIT-generated utilities may be purged incorrectly
- Dark mode requires coordination across two separate systems
- The result is unpredictable and difficult to debug

### ThemeProvider provides type safety
Theme tokens are TypeScript-typed:
```ts
// ✅ TypeScript validates this
sx={{ color: theme.palette.surface.primary }}

// ✗ No validation — typo is a silent runtime bug
className="text-surface-primary"
```

### Single source of truth for design changes
A brand color change requires editing **one file** (`palette.ts`) with ThemeProvider. With Tailwind, you must find and update every `text-[#hex]` utility or extend the Tailwind config — and any hardcoded utility classes remain.

### Design debt compounds with utility classes
One `text-[#FF0000]` in a component becomes a precedent. Within weeks, every developer is hardcoding colors as utilities, and there is no mechanism to enforce consistency.

---

## Consequences

**Easier:**
- Global design changes (brand refresh, dark/light mode) affect one file
- All colors, typography, and spacing are type-safe and refactorable
- Consistent look across all components without per-component style hunting
- New developers see all design decisions in `src/theme/` — no searching

**Harder:**
- Cannot use Tailwind's rapid prototyping utility classes
- All component overrides must go through MUI's `sx` prop or `createTheme()` — more verbose for one-off layouts
- Developers familiar only with Tailwind face a learning curve

---

## Alternatives Considered

| Alternative | Why Rejected |
|---|---|
| **TailwindCSS + MUI** | Two competing style authorities — unpredictable specificity, no single source of truth |
| **Tailwind only, no MUI** | Loses MUI's component library (complex accessible components require significant custom implementation) |
| **CSS Modules** | No token system — each module manages its own values, no global consistency mechanism |
| **Plain `sx` prop with hardcoded values** | No single source of truth — values scattered across all component files |
