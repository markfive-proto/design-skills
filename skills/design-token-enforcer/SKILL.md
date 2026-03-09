---
name: design-token-enforcer
description: This skill should be used when the user asks to "generate design tokens", "create our design system", "standardize our UI values", "token system for the project", "create CSS variables", "fix design inconsistencies", or wants to produce a unified token system from an audited codebase. Generates tokens.css, tailwind.config.js theme extensions, and migration guides for Next.js + Tailwind + shadcn/ui projects.
---

# Design Token Enforcer

## Purpose

After the design-consistency-auditor identifies inconsistencies across a codebase, this skill generates the fix: a complete, production-ready design token system. Rather than leaving developers to manually reconcile dozens of hardcoded color values, arbitrary spacing numbers, and inconsistent typography scales, this skill produces a unified token system that can be dropped into any Next.js + Tailwind CSS + shadcn/ui project.

The output is not theoretical. Every generated file is ready to commit. The tokens.css file defines CSS custom properties. The tailwind.config.js theme extension maps those properties to Tailwind utilities. The component spec sheet standardizes every variant of buttons, inputs, and cards. The migration guide provides exact search-and-replace patterns to update existing code from hardcoded values to token references.

## What It Produces

### 1. tokens.css — CSS Custom Properties

A single CSS file containing all design tokens as custom properties, organized by category:

- **Colors** — Primary, secondary, destructive, muted, accent, and their hover/active/disabled states. Background and foreground pairs for every semantic color. Full HSL values for composability.
- **Spacing** — A consistent spacing scale from `--space-1` (4px) through `--space-12` (48px), following a 4px base grid.
- **Typography** — Font sizes from `--font-size-xs` through `--font-size-4xl`, line heights, font weights, and letter spacing values.
- **Border Radii** — From `--radius-sm` through `--radius-full`, covering every rounding need.
- **Shadows** — Elevation levels from subtle (`--shadow-sm`) to dramatic (`--shadow-2xl`), plus ring and focus shadows.

### 2. tailwind.config.js Theme Extension

A theme extension block that maps every CSS custom property to a Tailwind utility class. This enables usage like `bg-primary`, `text-destructive`, `p-space-4`, and `rounded-radius-md` throughout the codebase while keeping the single source of truth in tokens.css.

### 3. Component Spec Sheet

A unified specification for the most common UI components:

- **Buttons** — default, secondary, destructive, outline, and ghost variants with exact token references for background, text, border, hover state, padding, border-radius, and font properties.
- **Inputs** — sm, md, and lg sizes with exact dimensions, padding, font sizes, border styles, and focus ring tokens.
- **Cards** — default, interactive, and elevated variants with background, border, shadow, padding, and border-radius tokens.

### 4. Migration Guide

File-by-file search-and-replace patterns mapping every hardcoded value found during the audit to its corresponding token. Organized by category so teams can migrate incrementally — colors first, then spacing, then typography.

## Workflow

### Step 1: Analyze Audit Results

Read the output from design-consistency-auditor. If no audit results exist, run a fresh scan of the codebase to catalog all unique design values. Extract every hardcoded color (hex, rgb, hsl), spacing value (px, rem), font size, border radius, and box shadow found in component files, global CSS, and Tailwind class usage.

### Step 2: Cluster Similar Values

Group similar values together to reduce redundancy. For example, if the audit found `#3b82f6`, `#2563eb`, `#1d4ed8`, `#60a5fa`, and `#93c5fd`, cluster these as the primary blue family and assign semantic roles:

- `#2563eb` → `--color-primary` (the most frequently used)
- `#1d4ed8` → `--color-primary-hover` (the darker variant)
- `#60a5fa` → `--color-primary-muted` (the lighter variant)
- `#93c5fd` → `--color-primary-light` (the lightest, for backgrounds)
- `#3b82f6` → merge into `--color-primary` (too close to justify a separate token)

Apply the same clustering logic to spacing (round to the nearest 4px grid point), font sizes (snap to a typographic scale), and radii (consolidate to 3-5 distinct values).

### Step 3: Generate Semantic Token Names

Follow the naming convention `--{category}-{element}-{modifier}`:

- **Colors**: `--color-primary`, `--color-primary-hover`, `--color-primary-foreground`, `--color-destructive`, `--color-destructive-hover`, `--color-muted`, `--color-muted-foreground`, `--color-accent`, `--color-accent-foreground`, `--color-border`, `--color-input`, `--color-ring`, `--color-background`, `--color-foreground`
- **Spacing**: `--space-1` through `--space-12`, following a 4px base unit (space-1 = 4px, space-2 = 8px, space-3 = 12px, etc.)
- **Radii**: `--radius-sm` (0.25rem), `--radius-md` (0.375rem), `--radius-lg` (0.5rem), `--radius-xl` (0.75rem), `--radius-full` (9999px)
- **Typography**: `--font-size-xs` (0.75rem), `--font-size-sm` (0.875rem), `--font-size-base` (1rem), `--font-size-lg` (1.125rem), `--font-size-xl` (1.25rem), `--font-size-2xl` (1.5rem), `--font-size-3xl` (1.875rem), `--font-size-4xl` (2.25rem)
- **Shadows**: `--shadow-sm`, `--shadow-md`, `--shadow-lg`, `--shadow-xl`, `--shadow-2xl`

### Step 4: Output tokens.css

Generate the tokens.css file with all custom properties defined in `:root` for light mode and a `[data-theme="dark"]` or `.dark` selector for dark mode. Group properties by category with comment headers.

```css
:root {
  /* Colors - Primary */
  --color-primary: 221.2 83.2% 53.3%;
  --color-primary-hover: 221.2 83.2% 46%;
  --color-primary-foreground: 210 40% 98%;

  /* Spacing */
  --space-1: 0.25rem;
  --space-2: 0.5rem;
  /* ... */
}
```

### Step 5: Output tailwind.config.js Theme Extension

Generate the `theme.extend` block that references CSS custom properties using `hsl(var(--token))` for colors and `var(--token)` for other values. This keeps Tailwind in sync with the token file without duplicating values.

```js
theme: {
  extend: {
    colors: {
      primary: {
        DEFAULT: "hsl(var(--color-primary))",
        hover: "hsl(var(--color-primary-hover))",
        foreground: "hsl(var(--color-primary-foreground))",
      },
    },
  },
}
```

### Step 6: Generate Component Spec Sheet

For each component type, list every variant with its exact token references. This serves as the single source of truth for how components should look. Include the Tailwind class string that implements each variant.

### Step 7: Create Migration Guide

For every hardcoded value found in the audit, produce a search-and-replace entry:

- **Before**: `className="bg-[#2563eb] hover:bg-[#1d4ed8]"`
- **After**: `className="bg-primary hover:bg-primary-hover"`

Organize by file path so developers can work through the migration one file at a time. Flag any values that could not be cleanly mapped to a token and require manual review.

## Token Naming Conventions

All tokens follow the pattern `--{category}-{element}-{modifier}`. This ensures predictability — any developer can guess a token name without looking it up.

### Colors

| Token | Purpose |
|---|---|
| `--color-primary` | Main brand action color |
| `--color-primary-hover` | Hover state for primary |
| `--color-primary-foreground` | Text on primary backgrounds |
| `--color-secondary` | Secondary actions |
| `--color-secondary-hover` | Hover state for secondary |
| `--color-secondary-foreground` | Text on secondary backgrounds |
| `--color-destructive` | Dangerous/delete actions |
| `--color-destructive-hover` | Hover state for destructive |
| `--color-destructive-foreground` | Text on destructive backgrounds |
| `--color-muted` | Subdued backgrounds |
| `--color-muted-foreground` | Subdued text |
| `--color-accent` | Highlights and accents |
| `--color-accent-foreground` | Text on accent backgrounds |
| `--color-background` | Page background |
| `--color-foreground` | Default text |
| `--color-border` | Default borders |
| `--color-input` | Input borders |
| `--color-ring` | Focus rings |

### Spacing

Base unit: 4px (0.25rem). Scale: `--space-1` (4px) to `--space-12` (48px). Use `--space-0` (0) and `--space-px` (1px) for edge cases.

### Radii

| Token | Value | Use Case |
|---|---|---|
| `--radius-sm` | 0.25rem | Small elements, badges |
| `--radius-md` | 0.375rem | Buttons, inputs |
| `--radius-lg` | 0.5rem | Cards, dialogs |
| `--radius-xl` | 0.75rem | Large containers |
| `--radius-full` | 9999px | Avatars, pills |

### Typography

Follow a modular scale with ratio ~1.25. Define `--font-size-xs` through `--font-size-4xl`, plus corresponding line heights (`--leading-xs` through `--leading-4xl`) and tracking values (`--tracking-tight`, `--tracking-normal`, `--tracking-wide`).

## shadcn/ui Integration

Map generated tokens to shadcn's expected CSS variable system. shadcn/ui expects variables like `--primary`, `--secondary`, `--destructive`, etc. defined as HSL channel values (without the `hsl()` wrapper). The generated tokens.css must include shadcn-compatible aliases:

```css
:root {
  /* shadcn/ui compatibility layer */
  --primary: var(--color-primary);
  --primary-foreground: var(--color-primary-foreground);
  --secondary: var(--color-secondary);
  --secondary-foreground: var(--color-secondary-foreground);
  --destructive: var(--color-destructive);
  --destructive-foreground: var(--color-destructive-foreground);
  --muted: var(--color-muted);
  --muted-foreground: var(--color-muted-foreground);
  --accent: var(--color-accent);
  --accent-foreground: var(--color-accent-foreground);
  --background: var(--color-background);
  --foreground: var(--color-foreground);
  --border: var(--color-border);
  --input: var(--color-input);
  --ring: var(--color-ring);
}
```

This dual-layer approach lets the project use the more descriptive `--color-*` tokens in custom CSS while shadcn components continue to reference their expected variable names without modification.

## Output Format

### tokens.css

```css
@layer base {
  :root {
    --color-background: 0 0% 100%;
    --color-foreground: 222.2 84% 4.9%;
    --color-primary: 221.2 83.2% 53.3%;
    /* ... full token set ... */

    --space-1: 0.25rem;
    --space-2: 0.5rem;
    /* ... full spacing scale ... */

    --radius-sm: 0.25rem;
    --radius-md: 0.375rem;
    /* ... full radii set ... */
  }

  .dark {
    --color-background: 222.2 84% 4.9%;
    --color-foreground: 210 40% 98%;
    /* ... dark mode overrides ... */
  }
}
```

### tailwind.config.js

```js
/** @type {import('tailwindcss').Config} */
module.exports = {
  theme: {
    extend: {
      colors: {
        background: "hsl(var(--color-background))",
        foreground: "hsl(var(--color-foreground))",
        primary: {
          DEFAULT: "hsl(var(--color-primary))",
          hover: "hsl(var(--color-primary-hover))",
          foreground: "hsl(var(--color-primary-foreground))",
        },
        // ... remaining color tokens
      },
      spacing: {
        "space-1": "var(--space-1)",
        "space-2": "var(--space-2)",
        // ... remaining spacing tokens
      },
      borderRadius: {
        sm: "var(--radius-sm)",
        md: "var(--radius-md)",
        lg: "var(--radius-lg)",
      },
    },
  },
};
```

### Migration Guide Entry

```
File: src/components/Button.tsx
Line 12: bg-[#2563eb] → bg-primary
Line 12: hover:bg-[#1d4ed8] → hover:bg-primary-hover
Line 13: text-white → text-primary-foreground
Line 14: rounded-[6px] → rounded-md
Line 14: px-[16px] py-[8px] → px-space-4 py-space-2
```

Each migration entry includes the file path, line number, the current value, and the replacement value. Flag entries where the mapping is ambiguous with a `[REVIEW]` marker so developers can make a judgment call.
