# shadcn/ui Variable Map

Reference for mapping between the design-token-enforcer's CSS custom properties and the variable system expected by shadcn/ui. Use this guide to ensure generated tokens integrate seamlessly with shadcn/ui components without breaking defaults.

## How shadcn/ui Uses CSS Variables

shadcn/ui defines its theming through CSS custom properties in the project's global stylesheet. Components reference these variables directly — for example, the `Button` component applies `bg-primary text-primary-foreground` classes, which Tailwind resolves through `hsl(var(--primary))` and `hsl(var(--primary-foreground))`.

Key characteristics of shadcn's variable system:

- All color variables store **HSL channel values only** (e.g., `222.2 84% 4.9%`), not full `hsl()` expressions. The `hsl()` wrapper is applied in tailwind.config.js.
- Variables use short names without a category prefix: `--primary`, not `--color-primary`.
- Every color has a paired `-foreground` variable for accessible text contrast.
- Dark mode overrides are scoped under `.dark` class selector.
- The `--radius` variable controls the global border-radius base.

## Default shadcn/ui Variables and Their Purposes

### Core Background & Text

| Variable | Purpose | Typical Light Value | Typical Dark Value |
|---|---|---|---|
| `--background` | Page/app background | `0 0% 100%` | `222.2 84% 4.9%` |
| `--foreground` | Default body text | `222.2 84% 4.9%` | `210 40% 98%` |

### Semantic Color Pairs

Each pair consists of a background and its readable foreground text color.

| Variable | Purpose |
|---|---|
| `--primary` | Primary actions: main buttons, links, active states |
| `--primary-foreground` | Text rendered on `--primary` backgrounds |
| `--secondary` | Secondary actions: alternative buttons, less prominent UI |
| `--secondary-foreground` | Text on `--secondary` backgrounds |
| `--destructive` | Dangerous actions: delete buttons, error states |
| `--destructive-foreground` | Text on `--destructive` backgrounds |
| `--muted` | Subdued surfaces: disabled backgrounds, subtle sections |
| `--muted-foreground` | Subdued text: placeholders, helper text, secondary labels |
| `--accent` | Highlighted elements: hover backgrounds, selected items |
| `--accent-foreground` | Text on `--accent` backgrounds |

### UI Element Variables

| Variable | Purpose |
|---|---|
| `--card` | Card component backgrounds |
| `--card-foreground` | Text within cards |
| `--popover` | Popover, dropdown, and tooltip backgrounds |
| `--popover-foreground` | Text within popovers |
| `--border` | Default border color for dividers, separators, table borders |
| `--input` | Border color specifically for form inputs |
| `--ring` | Focus ring color for keyboard navigation indicators |

### Layout Variable

| Variable | Purpose |
|---|---|
| `--radius` | Base border-radius used by all components (e.g., `0.5rem`) |

## Mapping Generated Tokens to shadcn Variables

The design-token-enforcer generates tokens with a `--color-` prefix for clarity and namespacing. To maintain shadcn compatibility, include an alias layer that maps the prefixed tokens to shadcn's expected names.

### The Compatibility Layer

Add this block at the end of the `:root` declaration in tokens.css:

```css
:root {
  /* ---- Generated design tokens ---- */
  --color-primary: 221.2 83.2% 53.3%;
  --color-primary-foreground: 210 40% 98%;
  /* ... all other --color-* tokens ... */

  /* ---- shadcn/ui compatibility aliases ---- */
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
  --card: var(--color-card);
  --card-foreground: var(--color-card-foreground);
  --popover: var(--color-popover);
  --popover-foreground: var(--color-popover-foreground);
  --border: var(--color-border);
  --input: var(--color-input);
  --ring: var(--color-ring);
  --radius: var(--radius-md);
}
```

This dual-layer approach provides two benefits:

1. Custom CSS and new components reference the descriptive `--color-*` tokens directly.
2. Existing shadcn/ui components continue to work without modification, since they reference the unprefixed aliases.

### Repeat for Dark Mode

The `.dark` block must include the same alias structure:

```css
.dark {
  /* ---- Dark mode generated tokens ---- */
  --color-primary: 217.2 91.2% 59.8%;
  --color-primary-foreground: 222.2 47.4% 11.2%;
  /* ... all other dark --color-* tokens ... */

  /* ---- shadcn/ui compatibility aliases ---- */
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
  --card: var(--color-card);
  --card-foreground: var(--color-card-foreground);
  --popover: var(--color-popover);
  --popover-foreground: var(--color-popover-foreground);
  --border: var(--color-border);
  --input: var(--color-input);
  --ring: var(--color-ring);
}
```

The `--radius` alias does not need dark mode overrides, since border-radius values do not change between themes.

## Extending Without Breaking shadcn Defaults

### Adding New Semantic Colors

shadcn/ui ships with a fixed set of color variables. Projects frequently need additional semantics (warning, success, info). Add these as new tokens without touching shadcn's defaults:

```css
:root {
  /* New tokens — not part of shadcn defaults */
  --color-warning: 38 92% 50%;
  --color-warning-foreground: 38 92% 14%;
  --color-success: 142 76% 36%;
  --color-success-foreground: 142 76% 98%;
  --color-info: 199 89% 48%;
  --color-info-foreground: 199 89% 98%;
}
```

Register these in tailwind.config.js alongside the shadcn colors:

```js
colors: {
  // shadcn defaults (already present)
  primary: "hsl(var(--primary))",
  // ...

  // Extended tokens
  warning: {
    DEFAULT: "hsl(var(--color-warning))",
    foreground: "hsl(var(--color-warning-foreground))",
  },
  success: {
    DEFAULT: "hsl(var(--color-success))",
    foreground: "hsl(var(--color-success-foreground))",
  },
  info: {
    DEFAULT: "hsl(var(--color-info))",
    foreground: "hsl(var(--color-info-foreground))",
  },
},
```

### Adding State Variants

shadcn components do not define hover or active color tokens by default — they use Tailwind opacity modifiers (e.g., `hover:bg-primary/90`). The design-token-enforcer generates explicit hover/active tokens for more precise control:

```css
:root {
  --color-primary-hover: 221.2 83.2% 46%;
  --color-primary-active: 221.2 83.2% 40%;
}
```

These do not conflict with shadcn because shadcn never defines `--primary-hover` or `--primary-active`. Use them in custom components for pixel-perfect hover states instead of relying on opacity approximations.

### Preserving the Radius System

shadcn uses a single `--radius` variable that components reference with `calc()`:

```css
/* shadcn pattern */
.button { border-radius: calc(var(--radius) - 4px); }
.card   { border-radius: var(--radius); }
```

The generated token system defines discrete radius values (`--radius-sm`, `--radius-md`, `--radius-lg`). To preserve shadcn's `calc()` behavior, set `--radius` to the same value as `--radius-md`:

```css
--radius: var(--radius-md);
```

This ensures shadcn's built-in components use the medium radius as their base, while custom components can reference any radius token directly.

## Dark Mode Token Structure

### Theme Switching Mechanism

shadcn/ui uses the `class` strategy for dark mode. A `.dark` class on the `<html>` element activates dark tokens. The tailwind.config.js must include `darkMode: "class"` for this to work.

### What Changes in Dark Mode

Only color tokens and shadow tokens change between light and dark modes. Spacing, typography, and border-radius tokens remain constant.

| Category | Changes in Dark Mode |
|---|---|
| Colors | All color tokens get dark-appropriate values |
| Shadows | Increase opacity for visibility on dark surfaces |
| Spacing | No change |
| Typography | No change |
| Radii | No change |

### Dark Mode Color Principles

Follow these principles when generating dark mode values:

1. **Invert background/foreground polarity.** Light backgrounds become dark; dark text becomes light.
2. **Desaturate slightly.** Highly saturated colors appear harsh on dark backgrounds. Reduce saturation by 5-15% or increase lightness.
3. **Maintain contrast ratios.** Every background/foreground pair must meet WCAG AA (4.5:1 for normal text, 3:1 for large text).
4. **Reduce shadow intensity.** Shadows are less visible on dark backgrounds. Increase opacity values and consider using lighter shadow colors or subtle border highlights instead.
5. **Keep semantic meaning.** `--color-destructive` must still look "dangerous" in dark mode — use a dark red background rather than switching to a different hue.

### Minimal Dark Mode Override Template

```css
.dark {
  --color-background: 222.2 84% 4.9%;
  --color-foreground: 210 40% 98%;

  --color-primary: 217.2 91.2% 59.8%;
  --color-primary-hover: 217.2 91.2% 66%;
  --color-primary-active: 217.2 91.2% 72%;
  --color-primary-muted: 217.2 91.2% 20%;
  --color-primary-foreground: 222.2 47.4% 11.2%;

  --color-secondary: 217.2 32.6% 17.5%;
  --color-secondary-hover: 217.2 32.6% 24%;
  --color-secondary-foreground: 210 40% 98%;

  --color-destructive: 0 62.8% 30.6%;
  --color-destructive-hover: 0 62.8% 37%;
  --color-destructive-foreground: 210 40% 98%;

  --color-muted: 217.2 32.6% 17.5%;
  --color-muted-foreground: 215 20.2% 65.1%;

  --color-accent: 217.2 32.6% 17.5%;
  --color-accent-foreground: 210 40% 98%;

  --color-border: 217.2 32.6% 17.5%;
  --color-input: 217.2 32.6% 17.5%;
  --color-ring: 224.3 76.3% 48%;
  --color-card: 222.2 84% 4.9%;
  --color-card-foreground: 210 40% 98%;
  --color-popover: 222.2 84% 4.9%;
  --color-popover-foreground: 210 40% 98%;

  /* shadcn/ui compatibility aliases */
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
  --card: var(--color-card);
  --card-foreground: var(--color-card-foreground);
  --popover: var(--color-popover);
  --popover-foreground: var(--color-popover-foreground);
  --border: var(--color-border);
  --input: var(--color-input);
  --ring: var(--color-ring);
}
```
