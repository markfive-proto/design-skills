---
name: design-consistency-auditor
description: This skill should be used when the user asks to "review consistency", "audit my components", "clean up the UI", "why does this look off", "inconsistent buttons", "inconsistent colors", "inconsistent spacing", "audit design debt", or mentions visual inconsistency across their components. Analyzes Next.js + Tailwind + shadcn/ui codebases for button, color, spacing, border-radius, and icon size inconsistencies.
---

# Design Consistency Auditor

Perform a structured visual consistency audit across a Next.js + Tailwind CSS + shadcn/ui codebase. Examine every UI component through five audit lenses, produce an inventory of inconsistencies, score the design debt, and deliver line-by-line fix recommendations.

---

## Audit Lenses

### 1. Button Consistency

Scan every file that renders a button element or a `<Button>` component. Build an inventory of every unique combination of height, horizontal padding, vertical padding, font size, and font weight found across the codebase.

**What to inspect:**

- Height classes: `h-8`, `h-9`, `h-10`, `h-11`, `h-12`, and any arbitrary `h-[...]` values.
- Padding classes: `px-2` through `px-8`, `py-1` through `py-4`, and shorthand `p-*` on button elements.
- Font sizing: `text-xs`, `text-sm`, `text-base`, `text-lg` applied to buttons.
- Font weight: `font-medium`, `font-semibold`, `font-bold` on button text.
- Icon button sizing: square buttons using `h-*` + `w-*` that wrap a single icon. Verify the icon size matches the button size (e.g., `h-9 w-9` should pair with a 16px or 18px icon, not 24px).
- Variant sprawl: count how many visual button variants exist outside the shadcn/ui `buttonVariants` definition. Flag any inline button styling that duplicates or contradicts an existing variant.

Flag when the same logical button size (e.g., "default") appears with two or more different height/padding combinations across files.

### 2. Color Token Consistency

Detect every color value in use and classify it into one of three tiers: CSS custom properties (design tokens), Tailwind semantic classes, or hardcoded literals.

**What to inspect:**

- Hardcoded hex values: any `#` followed by 3, 4, 6, or 8 hex digits in className strings, inline styles, or CSS files.
- Hardcoded `rgb()`, `rgba()`, `hsl()`, `hsla()` values in inline styles or CSS modules.
- Tailwind color utility classes: `bg-blue-500`, `text-gray-900`, `border-red-300`, etc. Check whether the project uses the default Tailwind palette or a customized one in `tailwind.config`.
- CSS variable references: `var(--primary)`, `var(--destructive)`, `hsl(var(--muted))` and similar patterns from shadcn/ui theming.
- Near-duplicate detection: identify hex values that are perceptually close (e.g., `#3B82F6` and `#2563EB` are both blue-500-adjacent). Group them and flag as candidates for consolidation.
- Semantic misuse: detect cases where a brand or primary color is used in error/destructive contexts, or where a success color appears in a warning context.

### 3. Spacing Scale Consistency

Verify that all spacing values adhere to a consistent base grid, typically 4px (Tailwind default).

**What to inspect:**

- Padding classes: `p-`, `px-`, `py-`, `pt-`, `pr-`, `pb-`, `pl-` on all component containers.
- Margin classes: `m-`, `mx-`, `my-`, `mt-`, `mr-`, `mb-`, `ml-` on all elements.
- Gap classes: `gap-`, `gap-x-`, `gap-y-` in flex and grid containers.
- Space utilities: `space-x-`, `space-y-` between sibling elements.
- Arbitrary values: any `p-[...]`, `m-[...]`, `gap-[...]` that fall outside the standard Tailwind scale. Flag these as candidates for replacement with scale values.
- Cross-component comparison: for each component type (card, modal, form field, list item), collect all padding values and flag when the same component type uses different internal spacing across instances.

### 4. Border Radius Consistency

Count every unique border-radius value in the codebase and assess whether the radius system is intentional or chaotic.

**What to inspect:**

- Tailwind radius classes: `rounded-none`, `rounded-sm`, `rounded`, `rounded-md`, `rounded-lg`, `rounded-xl`, `rounded-2xl`, `rounded-full`, and arbitrary `rounded-[...]`.
- CSS `border-radius` declarations in CSS modules, global CSS, or inline styles.
- Size-to-radius relationships: small interactive elements (icon buttons, badges) should use proportionally small radii. Flag a `rounded-2xl` on an `h-8` element or a `rounded-sm` on a large card.
- Stylistic clashes: detect when pill-shaped buttons (`rounded-full`) coexist with sharp-cornered cards (`rounded-none` or `rounded-sm`) without a clear design rationale. Identify whether the project follows a "soft" or "sharp" design language and flag outliers.
- shadcn/ui radius variable: check if the project uses `--radius` from shadcn/ui theming and whether components respect it or override it.

### 5. Icon Size Consistency

Audit every icon usage for size coherence, stroke width uniformity, and library mixing.

**What to inspect:**

- Icon dimensions: explicit `size`, `width`, `height` props on icon components, and Tailwind `w-*`/`h-*` classes on SVG or icon wrapper elements.
- Icon-to-text ratio: when an icon sits beside text, the icon size should correspond to the text size. A `text-sm` label paired with a 24px icon is a mismatch; 16px is appropriate.
- Stroke width: for stroke-based icon sets (Lucide, Heroicons outline), verify consistent `strokeWidth` values. Mixed `strokeWidth={1.5}` and `strokeWidth={2}` creates visual noise.
- Library mixing: detect imports from multiple icon libraries (`lucide-react`, `@heroicons/react`, `react-icons`, `@radix-ui/react-icons`). Flag files or components where icons from different libraries appear side by side, as they carry different visual weights.
- Missing icon sizing: flag icon usages that rely on the library default size without an explicit size prop, as this leads to inconsistency when libraries have different defaults.

---

## Audit Workflow

### Step 1: Scan the Codebase

Glob for all UI component files:
- `components/**/*.tsx`, `components/**/*.jsx`
- `app/**/*.tsx`, `app/**/*.jsx`
- `pages/**/*.tsx`, `pages/**/*.jsx`
- `src/components/**/*.tsx`, `src/app/**/*.tsx`

Also locate:
- `tailwind.config.ts` or `tailwind.config.js` for custom theme extensions.
- `globals.css` or `app/globals.css` for CSS variable definitions (shadcn/ui theme layer).
- Any `components/ui/*.tsx` files (shadcn/ui primitives) to understand the baseline.

### Step 2: Build Inventory Tables

For each audit lens, grep for the relevant patterns (see `references/audit-patterns.md`) and construct an inventory table. Each table row should contain:

| Column | Description |
|---|---|
| File | Relative path to the file |
| Line | Line number of the occurrence |
| Element | The component or HTML element type |
| Value | The specific class or style value found |
| Expected | What the value should be based on the dominant pattern |
| Severity | Clean / Minor / Major / Critical |

Group rows by component type to surface cross-component inconsistencies.

### Step 3: Score Each Lens

Apply the scoring rubric from `references/scoring-rubric.md` to rate each lens independently. Assign one of four grades:

- **Clean** (0 issues): all values follow a single consistent system.
- **Minor Debt** (1-3 issues): small deviations, likely accidental, easy to fix.
- **Major Debt** (4-10 issues): pattern fragmentation is visible to users, requires coordinated cleanup.
- **Critical** (11+ issues or semantic misuse): no coherent system exists, or misuse creates UX confusion (e.g., error states in brand color).

### Step 4: Calculate Composite Design Debt Score

Combine the five lens scores into a single design debt score from 0 to 100 (0 = pristine, 100 = maximum debt). Apply severity weights:

| Lens | Weight |
|---|---|
| Color Token Consistency | 30% |
| Button Consistency | 25% |
| Spacing Scale Consistency | 20% |
| Border Radius Consistency | 15% |
| Icon Size Consistency | 10% |

See `references/scoring-rubric.md` for the full calculation method.

### Step 5: Deliver Fix Recommendations

For every flagged inconsistency, provide:
- The exact file path and line number.
- The current value (e.g., `px-6 py-3 text-base`).
- The recommended replacement (e.g., `px-4 py-2 text-sm` to match the dominant button pattern).
- A brief rationale (e.g., "Align with the `default` button variant defined in `components/ui/button.tsx`").

Prioritize fixes by impact: color misuse and button inconsistency fixes first, icon sizing last.

---

## Output Format

Structure the final audit report as follows:

```
## Design Consistency Audit Report

### Summary
- Design Debt Score: [0-100]
- Lenses audited: 5
- Files scanned: [count]
- Total inconsistencies found: [count]

### Lens Scores
| Lens                     | Grade       | Issues |
|--------------------------|-------------|--------|
| Button Consistency       | [grade]     | [n]    |
| Color Token Consistency  | [grade]     | [n]    |
| Spacing Scale Consistency| [grade]     | [n]    |
| Border Radius Consistency| [grade]     | [n]    |
| Icon Size Consistency    | [grade]     | [n]    |

### Top Priority Fixes
1. [file:line] — [description of fix]
2. [file:line] — [description of fix]
3. ...

### Detailed Findings
[Per-lens inventory tables]

### Recommendations
[Ordered list of refactoring steps]
```

---

## Common Patterns to Flag

| Pattern | What It Indicates | Severity |
|---|---|---|
| More than 3 unique button heights | No button size system | Major |
| Hardcoded hex in className strings | Missing design tokens | Major |
| `#ef4444` used outside error context | Semantic color misuse | Critical |
| `p-5` or `p-7` (off-grid values) | Broken spacing scale | Minor |
| More than 4 unique `rounded-*` values | No radius system | Major |
| Mixed `lucide-react` and `react-icons` imports | Icon library fragmentation | Minor |
| `rounded-full` on buttons + `rounded-sm` on cards | Stylistic clash | Minor |
| Arbitrary Tailwind values `h-[42px]` on buttons | Escaping the design system | Major |
| Icon with no explicit size prop | Implicit sizing risk | Minor |
| Same component with different padding in different files | Component drift | Major |
| `font-bold` on some buttons, `font-medium` on others | Weight inconsistency | Minor |
| More than 5 near-duplicate color values | Palette sprawl | Critical |

---

## Notes

- Always read the shadcn/ui `button.tsx` variants definition first to establish the project baseline before auditing.
- Treat `globals.css` CSS variables as the source of truth for the color system. Anything not referencing these variables is a potential inconsistency.
- When the codebase uses a custom Tailwind theme, load `tailwind.config` before auditing to understand which color names are canonical.
- Present findings neutrally. Frame inconsistencies as "design debt" rather than "mistakes" — vibe-coded projects accumulate drift naturally.
