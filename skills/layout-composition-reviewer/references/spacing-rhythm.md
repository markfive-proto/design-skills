# Spacing Rhythm Reference

Spacing systems and rhythm patterns for Tailwind CSS codebases. Use this reference when auditing whitespace intent, evaluating spacing consistency, and identifying density zone mismatches.

## The Base Unit System

Tailwind's spacing scale is built on a 4px base unit. Every spacing value in the default scale is a multiple of 4px:

| Class suffix | Value | Base units |
|-------------|-------|------------|
| `1` | 0.25rem (4px) | 1x |
| `2` | 0.5rem (8px) | 2x |
| `3` | 0.75rem (12px) | 3x |
| `4` | 1rem (16px) | 4x |
| `5` | 1.25rem (20px) | 5x |
| `6` | 1.5rem (24px) | 6x |
| `8` | 2rem (32px) | 8x |
| `10` | 2.5rem (40px) | 10x |
| `12` | 3rem (48px) | 12x |
| `16` | 4rem (64px) | 16x |
| `20` | 5rem (80px) | 20x |
| `24` | 6rem (96px) | 24x |

**Rule:** Always use values from this scale. Arbitrary values (`mt-[13px]`, `py-[22px]`) break the rhythm and signal accidental spacing. The only exception is when matching a design token that intentionally falls outside the 4px grid, which should be documented.

### The 8px Preference

While the 4px base allows fine-grained control, prefer 8px increments (scale values 2, 4, 6, 8, 12, 16, 20, 24) for most layout spacing. Reserve 4px increments (scale values 1, 3, 5) for tight internal component spacing — icon-to-label gaps, badge padding, inline element offsets.

**Guideline:**
- Layout-level spacing (section padding, grid gaps, container margins): use 8px increments
- Component-level spacing (internal padding, element gaps): use 4px or 8px increments
- Micro-spacing (icon offsets, border spacing): use 4px increments

## Section Spacing Scale

Vertical padding between major page sections should follow a consistent, escalating scale. Establish a section spacing system and apply it uniformly.

### Recommended Section Spacing

| Section Type | Mobile | Tablet | Desktop | Classes |
|-------------|--------|--------|---------|---------|
| Tight section divider | `py-4` | `py-6` | `py-8` | `py-4 sm:py-6 lg:py-8` |
| Standard section | `py-8` | `py-12` | `py-16` | `py-8 sm:py-12 lg:py-16` |
| Feature section | `py-12` | `py-16` | `py-20` | `py-12 sm:py-16 lg:py-20` |
| Hero section | `py-16` | `py-20` | `py-24` | `py-16 sm:py-20 lg:py-24` |
| Major page break | `py-20` | `py-24` | `py-32` | `py-20 sm:py-24 lg:py-32` |

**Rule:** Pick one scale and apply it consistently across the entire page. A hero section should always have more vertical padding than a standard content section. If two standard sections have different padding values, flag it as a rhythm break.

### Section Spacing Anti-Patterns

- Random padding: `py-7` on one section, `py-11` on the next, `py-5` on the third
- Identical padding everywhere: every section uses `py-8` regardless of hierarchy
- Mixing margin and padding for section spacing: one section uses `mb-12` while the next uses `pt-8`
- No responsive scaling: desktop padding values unchanged on mobile (`py-24` on a 320px screen)

## Component Internal Spacing

### Card Components

Standard card spacing follows a predictable internal rhythm:

```html
<div class="p-4 sm:p-6">          <!-- card padding -->
  <h3 class="text-lg font-semibold">Title</h3>
  <p class="mt-2 text-gray-600">Description</p>  <!-- tight coupling -->
  <div class="mt-4">              <!-- section break within card -->
    <span class="text-sm">Meta info</span>
  </div>
</div>
```

Internal spacing rules for cards:
- Card padding: `p-4` (compact), `p-6` (default), `p-8` (spacious)
- Title-to-description gap: `mt-1` or `mt-2` (tight coupling signals relationship)
- Section breaks within card: `mt-4` or `mt-6` (clear separation)
- Card-to-card gap in grids: `gap-4` (compact), `gap-6` (default), `gap-8` (spacious)

**Rule:** All cards in the same grid must share the same internal padding and spacing. Mixed card padding within a single grid breaks visual rhythm.

### Form Components

Form spacing establishes a vertical rhythm between label, input, helper text, and error states:

```html
<div class="space-y-6">                    <!-- between form groups -->
  <div>
    <label class="block text-sm font-medium">Label</label>
    <input class="mt-1 block w-full" />    <!-- tight label-input coupling -->
    <p class="mt-1 text-sm text-gray-500">Helper text</p>
  </div>
</div>
```

Form spacing rules:
- Label-to-input gap: `mt-1` or `mt-1.5`
- Input-to-helper/error gap: `mt-1`
- Between form groups: `space-y-4` (compact), `space-y-6` (default)
- Form sections (fieldsets): `space-y-8` or separated with a divider and `py-6`

### List Components

List item spacing depends on content density:

- Simple text list: `space-y-1` or `space-y-2`
- List with descriptions: `space-y-3` or `space-y-4`
- List with avatars/icons and multi-line content: `space-y-4` or `divide-y` with `py-4` per item
- Navigation list: `space-y-1` with `px-3 py-2` per item

## Gap Consistency in Flex and Grid Layouts

### The One-Gap Rule

Within a single layout context (one grid or flex container), use exactly one `gap-*` value. Mixed horizontal and vertical gaps are acceptable with `gap-x-*` and `gap-y-*`, but each axis should have one consistent value.

```html
<!-- Correct: one gap value -->
<div class="grid grid-cols-3 gap-6">...</div>

<!-- Correct: different x and y gaps for a specific layout need -->
<div class="grid grid-cols-4 gap-x-6 gap-y-8">...</div>

<!-- Incorrect: using margin instead of gap for grid items -->
<div class="grid grid-cols-3">
  <div class="m-2">...</div>
  <div class="m-3">...</div>
  <div class="m-2">...</div>
</div>
```

### Gap vs. Margin vs. Space-y

Choose the right spacing mechanism:

| Mechanism | Use When |
|-----------|----------|
| `gap-*` | Grid or flex container with uniform spacing between all children |
| `space-y-*` / `space-x-*` | Vertical or horizontal stack where all items need equal spacing |
| `mt-*` / `ml-*` (margin) | Individual elements need specific offsets that differ from siblings |

**Rule:** Prefer `gap-*` over margins for grid and flex layouts. Margins on grid children create double-spacing issues and make the gap inconsistent. Use `space-y-*` for simple stacks. Reserve individual margins for cases where one element genuinely needs different spacing than its siblings.

### Cross-Grid Gap Consistency

When multiple grids appear on the same page in the same structural role (e.g., three card grids in different sections), use the same gap value for all of them. Varying gaps across structurally similar grids signals accidental inconsistency.

Acceptable gap variation:
- Dashboard stat widgets: `gap-4` (compact density)
- Feature card grid: `gap-6` or `gap-8` (default density)
- Hero section content: `gap-8` or `gap-12` (spacious density)

Unacceptable gap variation:
- Feature card grid A: `gap-4`
- Feature card grid B: `gap-7`
- Feature card grid C: `gap-5`

## Density Zone Definitions

### Compact Density

For data-heavy interfaces where users scan large amounts of information: dashboards, data tables, admin panels, sidebars, navigation lists.

Characteristics:
- Component padding: `p-2` to `p-4`
- Grid/list gaps: `gap-2` to `gap-4`
- Section padding: `py-4` to `py-8`
- Text sizes: `text-xs` to `text-sm`
- Line height: `leading-tight` to `leading-snug`

### Default Density

For standard content interfaces where readability and scannability are balanced: content pages, settings panels, form pages, standard list views.

Characteristics:
- Component padding: `p-4` to `p-6`
- Grid/list gaps: `gap-4` to `gap-6`
- Section padding: `py-8` to `py-16`
- Text sizes: `text-sm` to `text-base`
- Line height: `leading-normal`

### Spacious Density

For marketing and presentation interfaces where breathing room and visual impact matter: hero sections, landing pages, feature showcases, pricing pages, empty states.

Characteristics:
- Component padding: `p-6` to `p-12`
- Grid/list gaps: `gap-6` to `gap-12`
- Section padding: `py-16` to `py-32`
- Text sizes: `text-lg` to `text-5xl`
- Line height: `leading-relaxed` to `leading-loose`

### Density Transition Rules

- Adjacent sections with different densities should be separated by a clear visual boundary (border, background color change, or generous vertical spacing).
- Do not jump directly from compact to spacious density without a transitional element or clear section break.
- Within a single section, maintain one density level. Mixing compact and spacious spacing within the same section creates visual dissonance.
- Sidebar navigation (compact) adjacent to main content (default) should be separated by a border or background change, not just spacing.
