# Audit Patterns Reference

Grep patterns, regex expressions, and file paths for each audit lens. Use these patterns to build the inventory tables described in the main skill file.

---

## File Discovery Patterns

Before running any lens-specific scans, locate all relevant files.

### Component Files

```
components/**/*.tsx
components/**/*.jsx
src/components/**/*.tsx
src/components/**/*.jsx
app/**/*.tsx
app/**/*.jsx
src/app/**/*.tsx
src/app/**/*.jsx
pages/**/*.tsx
pages/**/*.jsx
```

### Configuration Files

```
tailwind.config.ts
tailwind.config.js
tailwind.config.mjs
globals.css
app/globals.css
src/app/globals.css
src/styles/globals.css
```

### shadcn/ui Primitives

```
components/ui/*.tsx
src/components/ui/*.tsx
```

Read `components/ui/button.tsx` (or `src/components/ui/button.tsx`) first to extract the `buttonVariants` definition. This establishes the canonical button sizes and styles.

---

## Lens 1: Button Patterns

### Element Detection

Grep for button elements and components:

```
<Button
<button
className=.*btn
buttonVariants
```

Regex to match Button component usage with props:

```regex
<Button[^>]*(?:variant|size|className)[^>]*>
```

Regex to match native button elements with Tailwind classes:

```regex
<button[^>]*className=["\{][^>]*>
```

### Height Classes

Grep for height utilities on button-context lines:

```regex
\bh-(6|7|8|9|10|11|12|14|16)\b
```

Also detect arbitrary heights:

```regex
\bh-\[\d+(?:px|rem)\]
```

### Padding Classes

Horizontal padding on buttons:

```regex
\bpx-(1|1\.5|2|2\.5|3|3\.5|4|5|6|7|8)\b
```

Vertical padding on buttons:

```regex
\bpy-(0\.5|1|1\.5|2|2\.5|3|4)\b
```

Shorthand padding:

```regex
\bp-(1|2|3|4|5|6)\b
```

### Font Classes

Font size on button elements:

```regex
\btext-(xs|sm|base|lg|xl)\b
```

Font weight:

```regex
\bfont-(normal|medium|semibold|bold)\b
```

### Icon Button Detection

Square buttons wrapping a single icon:

```regex
\b(h-\d+)\s+.*\b(w-\d+)\b.*(?:<[A-Z][a-zA-Z]*Icon|<(?:Icon|Svg))
```

Also look for the pattern where `size="icon"` is used in shadcn/ui:

```
size="icon"
size={"icon"}
```

---

## Lens 2: Color Patterns

### Hardcoded Hex Values

Match any hex color in className strings or inline styles:

```regex
#[0-9a-fA-F]{3,8}\b
```

More precise matching for 3-digit, 6-digit, and 8-digit hex:

```regex
#(?:[0-9a-fA-F]{3}){1,2}\b
#[0-9a-fA-F]{8}\b
```

### Hardcoded RGB/RGBA/HSL/HSLA

```regex
rgba?\(\s*\d{1,3}\s*,\s*\d{1,3}\s*,\s*\d{1,3}
hsla?\(\s*\d{1,3}\s*,\s*\d{1,3}%?\s*,\s*\d{1,3}%?
```

### Tailwind Color Utility Classes

Match Tailwind color utilities with specific palette references:

```regex
\b(?:bg|text|border|ring|outline|shadow|accent|fill|stroke)-(?:slate|gray|zinc|neutral|stone|red|orange|amber|yellow|lime|green|emerald|teal|cyan|sky|blue|indigo|violet|purple|fuchsia|pink|rose)-(?:50|100|200|300|400|500|600|700|800|900|950)\b
```

### CSS Variable References

Detect shadcn/ui-style CSS variable usage:

```regex
var\(--[a-zA-Z-]+\)
hsl\(var\(--[a-zA-Z-]+\)\)
```

Common shadcn/ui variables to track:

```
--background
--foreground
--card
--card-foreground
--popover
--popover-foreground
--primary
--primary-foreground
--secondary
--secondary-foreground
--muted
--muted-foreground
--accent
--accent-foreground
--destructive
--destructive-foreground
--border
--input
--ring
```

### Near-Duplicate Detection

After collecting all hex values, convert each to RGB and compute the Euclidean distance between every pair. Flag pairs with a distance below 30 (on a 0-441 scale) as near-duplicates. Common offenders:

| Color A | Color B | Distance | Notes |
|---|---|---|---|
| `#3B82F6` (blue-500) | `#2563EB` (blue-600) | ~28 | Adjacent palette steps |
| `#EF4444` (red-500) | `#DC2626` (red-600) | ~22 | Adjacent palette steps |
| `#F3F4F6` (gray-100) | `#F9FAFB` (gray-50) | ~10 | Barely distinguishable |

### Semantic Misuse Detection

Cross-reference color usage with component context:

- Red/destructive colors (`red-*`, `#ef4444`, `#dc2626`, `var(--destructive)`) appearing outside error, delete, or destructive action contexts.
- Green/success colors (`green-*`, `#22c55e`, `#16a34a`) appearing in non-success contexts.
- Primary/brand colors used for error or warning states.

Check the surrounding JSX for contextual clues: prop names like `error`, `danger`, `destructive`, `success`, `warning`, or aria attributes.

---

## Lens 3: Spacing Patterns

### Padding Detection

```regex
\bp[xytblr]?-(0|0\.5|1|1\.5|2|2\.5|3|3\.5|4|5|6|7|8|9|10|11|12|14|16|20|24|28|32|36|40|44|48|52|56|60|64|72|80|96)\b
```

### Margin Detection

```regex
\b-?m[xytblr]?-(0|0\.5|1|1\.5|2|2\.5|3|3\.5|4|5|6|7|8|9|10|11|12|14|16|20|24|28|32|36|40|44|48|52|56|60|64|72|80|96)\b
```

### Gap Detection

```regex
\bgap(-[xy])?-(0|0\.5|1|1\.5|2|2\.5|3|3\.5|4|5|6|7|8|9|10|11|12|14|16|20|24)\b
```

### Space-Between Detection

```regex
\bspace-[xy]-(0|0\.5|1|1\.5|2|2\.5|3|3\.5|4|5|6|7|8|9|10|11|12|14|16)\b
```

### Arbitrary Spacing Values

Flag any spacing that escapes the Tailwind scale:

```regex
\b[pm][xytblr]?-\[\d+(?:px|rem|em)\]
\bgap(?:-[xy])?-\[\d+(?:px|rem|em)\]
\bspace-[xy]-\[\d+(?:px|rem|em)\]
```

### Off-Grid Detection

The standard Tailwind spacing scale follows a 4px base grid at commonly used sizes. Flag these values as potentially off-grid:

- `p-5` = 20px (acceptable but check if intentional)
- `p-7` = 28px (off the common 4/8/12/16/24/32 rhythm)
- `p-9` = 36px (off rhythm)
- `p-11` = 44px (off rhythm)

Compare all spacing values within the same component type. When a `Card` uses `p-4` in one file and `p-6` in another, flag the discrepancy.

---

## Lens 4: Border Radius Patterns

### Tailwind Radius Classes

```regex
\brounded(-none|-sm|-md|-lg|-xl|-2xl|-3xl|-full)?\b
```

Match directional radius classes:

```regex
\brounded-(t|r|b|l|tl|tr|bl|br)(-none|-sm|-md|-lg|-xl|-2xl|-3xl|-full)?\b
```

### Arbitrary Radius Values

```regex
\brounded-\[\d+(?:px|rem|%)\]
```

### CSS Border-Radius

In CSS files and inline styles:

```regex
border-radius:\s*\d+(?:px|rem|em|%)
```

### shadcn/ui Radius Variable

Check `globals.css` for the `--radius` variable:

```regex
--radius:\s*[\d.]+(?:px|rem)
```

Then check which components reference it:

```regex
var\(--radius\)
```

Flag any component in `components/ui/` that hardcodes a radius instead of using `var(--radius)` or the Tailwind `rounded-*` class that maps to it.

### Size-to-Radius Heuristics

| Element Height | Maximum Sensible Radius | Flag If |
|---|---|---|
| `h-6` (24px) | `rounded-md` (6px) | `rounded-xl` or larger |
| `h-8` (32px) | `rounded-lg` (8px) | `rounded-2xl` or larger |
| `h-10` (40px) | `rounded-xl` (12px) | `rounded-2xl` on non-pill elements |
| `h-12` (48px) | `rounded-xl` (12px) | `rounded-3xl` on non-pill elements |
| Cards / containers | `rounded-lg` or `rounded-xl` | `rounded-full` |

---

## Lens 5: Icon Patterns

### Icon Import Detection

Lucide React (most common with shadcn/ui):

```regex
from\s+["']lucide-react["']
import\s+\{[^}]+\}\s+from\s+["']lucide-react["']
```

Heroicons:

```regex
from\s+["']@heroicons/react/(?:20|24)/(?:solid|outline)["']
```

React Icons:

```regex
from\s+["']react-icons/[a-z]{2}["']
```

Radix Icons:

```regex
from\s+["']@radix-ui/react-icons["']
```

Font Awesome:

```regex
from\s+["']@fortawesome/(?:free-solid|free-regular|pro)-svg-icons["']
```

### Icon Size Props

Explicit size prop:

```regex
<[A-Z][a-zA-Z]*(?:Icon)?\s[^>]*\bsize=\{?(\d+)\}?
```

Width/height props:

```regex
<[A-Z][a-zA-Z]*(?:Icon)?\s[^>]*\b(?:width|height)=\{?(\d+)\}?
```

Tailwind size classes on icons:

```regex
<[A-Z][a-zA-Z]*(?:Icon)?\s[^>]*className=[^>]*\b[wh]-(\d+)\b
```

### Stroke Width Detection

```regex
strokeWidth=\{?([\d.]+)\}?
stroke-width=["']([\d.]+)["']
```

### Icon-to-Text Ratio Reference

| Text Size | Appropriate Icon Size | Flag If |
|---|---|---|
| `text-xs` (12px) | 12-14px (`w-3 h-3` or `w-3.5 h-3.5`) | 20px+ icons |
| `text-sm` (14px) | 14-16px (`w-3.5 h-3.5` or `w-4 h-4`) | 20px+ icons |
| `text-base` (16px) | 16-20px (`w-4 h-4` or `w-5 h-5`) | 24px+ icons |
| `text-lg` (18px) | 18-20px (`w-5 h-5`) | 28px+ icons |
| `text-xl` (20px) | 20-24px (`w-5 h-5` or `w-6 h-6`) | 32px+ icons |

---

## shadcn/ui Component Paths to Check

These are the standard shadcn/ui primitive files. Read each to understand the project baseline before flagging deviations in consuming components.

```
components/ui/button.tsx
components/ui/input.tsx
components/ui/card.tsx
components/ui/badge.tsx
components/ui/dialog.tsx
components/ui/dropdown-menu.tsx
components/ui/select.tsx
components/ui/tabs.tsx
components/ui/avatar.tsx
components/ui/alert.tsx
components/ui/toast.tsx
components/ui/tooltip.tsx
```

Also check for a `components/ui/index.ts` barrel export to understand which primitives the project has installed.

---

## Tailwind Config Extraction

Read `tailwind.config.ts` (or `.js` / `.mjs`) and extract:

1. **Extended colors**: any custom color names under `theme.extend.colors`. These are canonical project colors.
2. **Extended spacing**: custom spacing values under `theme.extend.spacing`.
3. **Extended borderRadius**: custom radius values, especially if overriding the default scale.
4. **Content paths**: verify that all component directories are included in the `content` array, ensuring Tailwind scans them.

```regex
colors:\s*\{[\s\S]*?\}
spacing:\s*\{[\s\S]*?\}
borderRadius:\s*\{[\s\S]*?\}
```

---

## Quick Pattern Summary

| Lens | Primary Grep Target | Key Regex |
|---|---|---|
| Buttons | `<Button`, `<button` | `h-\d+.*px-\d+.*text-(xs\|sm\|base)` |
| Colors | All `.tsx` files | `#[0-9a-fA-F]{3,8}` |
| Spacing | All `.tsx` files | `[pm][xytblr]?-\d+`, `gap-\d+` |
| Radius | All `.tsx` + CSS | `rounded(-\w+)?` |
| Icons | Import statements | `from ["']lucide-react["']` |
