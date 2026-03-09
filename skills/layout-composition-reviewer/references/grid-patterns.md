# Grid Patterns Reference

Standard grid systems and layout patterns for Tailwind CSS codebases. Use this reference when auditing column grid alignment and identifying common structural patterns and anti-patterns.

## Standard Container Patterns

### The Centered Container

The most common page-level container pattern in Tailwind constrains content to a max width and centers it horizontally with auto margins and horizontal padding:

```html
<div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
  <!-- page content -->
</div>
```

Standard container widths and their typical use cases:

| Class | Width | Typical Use |
|-------|-------|------------|
| `max-w-sm` | 24rem (384px) | Login forms, small modals |
| `max-w-md` | 28rem (448px) | Card content, narrow forms |
| `max-w-lg` | 32rem (512px) | Article body, medium modals |
| `max-w-xl` | 36rem (576px) | Single-column content |
| `max-w-2xl` | 42rem (672px) | Blog posts, documentation body |
| `max-w-3xl` | 48rem (768px) | Wide single-column content |
| `max-w-4xl` | 56rem (896px) | Content with sidebar context |
| `max-w-5xl` | 64rem (1024px) | Standard page content |
| `max-w-6xl` | 72rem (1152px) | Wide page content |
| `max-w-7xl` | 80rem (1280px) | Full application layouts |
| `max-w-screen-2xl` | 1536px | Ultra-wide dashboard layouts |

**Rule:** Choose one primary container width for the application and use it consistently. Narrower containers should nest inside, not replace, the primary container.

### The Tailwind `container` Class

Tailwind's built-in `container` class sets `max-width` to the current breakpoint width. Enable centering and padding in `tailwind.config.js`:

```js
theme: {
  container: {
    center: true,
    padding: '1rem',
  },
}
```

Use `container` when the layout should expand to fill each breakpoint exactly. Use `max-w-*` when the layout should cap at a fixed width regardless of screen size.

## 12-Column Grid with Tailwind

### Base 12-Column Setup

Establish a 12-column grid with `grid-cols-12` and span children across columns with `col-span-*`:

```html
<div class="grid grid-cols-12 gap-6">
  <div class="col-span-8">Main content</div>
  <div class="col-span-4">Sidebar</div>
</div>
```

Common column span mappings:

| Fraction | Columns | Class |
|----------|---------|-------|
| Full width | 12 | `col-span-12` |
| Three quarters | 9 | `col-span-9` |
| Two thirds | 8 | `col-span-8` |
| Half | 6 | `col-span-6` |
| One third | 4 | `col-span-4` |
| One quarter | 3 | `col-span-3` |
| One sixth | 2 | `col-span-2` |

### When to Use 12-Column vs. Simpler Grids

Use `grid-cols-12` with `col-span-*` when:
- The page has asymmetric layouts (content + sidebar, 2/3 + 1/3 splits)
- Multiple sections need different column ratios but must align to the same underlying grid
- The design spec references a 12-column grid explicitly

Use simpler grids (`grid-cols-2`, `grid-cols-3`, `grid-cols-4`) when:
- All items in the grid share equal width
- The layout is a uniform card grid, feature grid, or gallery
- No asymmetric splits are needed

**Rule:** Do not mix `grid-cols-12` with `col-span-*` and simpler `grid-cols-3` grids on the same page unless they serve clearly different structural purposes (e.g., page-level layout vs. card grid within a section).

## Common Page Layouts

### Sidebar + Content

The classic application layout with a fixed or collapsible sidebar and a main content area:

```html
<div class="flex min-h-screen">
  <aside class="w-64 shrink-0 hidden lg:block">
    <!-- sidebar navigation -->
  </aside>
  <main class="flex-1 min-w-0">
    <div class="max-w-5xl mx-auto px-4 py-8">
      <!-- page content -->
    </div>
  </main>
</div>
```

Key requirements:
- Sidebar uses a fixed width (`w-64`, `w-72`, `w-80`) and `shrink-0` to prevent compression
- Main content uses `flex-1` and `min-w-0` to fill remaining space and prevent overflow
- Content inside main has its own `max-w-*` container for readability
- Sidebar hides on mobile with `hidden lg:block` and surfaces via a mobile menu

### Dashboard Grid

Data-dense layouts with multiple widget cards arranged in a grid:

```html
<div class="grid grid-cols-1 md:grid-cols-2 xl:grid-cols-4 gap-4">
  <div class="bg-white rounded-lg p-4 shadow-sm">Widget 1</div>
  <div class="bg-white rounded-lg p-4 shadow-sm">Widget 2</div>
  <div class="bg-white rounded-lg p-4 shadow-sm">Widget 3</div>
  <div class="bg-white rounded-lg p-4 shadow-sm">Widget 4</div>
</div>
<div class="grid grid-cols-1 lg:grid-cols-3 gap-4 mt-4">
  <div class="lg:col-span-2">Main chart</div>
  <div>Side panel</div>
</div>
```

Key requirements:
- Stats/widget rows use equal-width columns that collapse at breakpoints
- Chart + panel combinations use asymmetric spans within the same grid
- Consistent `gap-*` value across all dashboard grids on the page
- All cards share the same padding and border-radius tokens

### Marketing Page

Long-scroll marketing pages with alternating sections:

```html
<section class="py-16 sm:py-20 lg:py-24">
  <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
    <div class="max-w-3xl mx-auto text-center">
      <h2 class="text-3xl sm:text-4xl font-bold">Section Heading</h2>
      <p class="mt-4 text-lg text-gray-600">Description text</p>
    </div>
    <div class="mt-12 grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-8">
      <!-- feature cards -->
    </div>
  </div>
</section>
```

Key requirements:
- Each section has its own vertical padding that scales with breakpoints
- An outer container constrains the full width; an inner container constrains text width
- Feature grids collapse from 3 columns to 2 to 1 at breakpoints
- Consistent section padding scale throughout the page (not alternating random values)

## Responsive Grid Collapse Patterns

### Standard Collapse Sequences

Design grids to collapse in logical steps. Common patterns:

**4-column grid:**
```
xl: grid-cols-4
md: grid-cols-2
sm: grid-cols-1
```

**3-column grid:**
```
lg: grid-cols-3
sm: grid-cols-1
(or sm: grid-cols-2 if items are narrow enough)
```

**12-column asymmetric layout:**
```
lg: col-span-8 + col-span-4 (side by side)
md: col-span-12 + col-span-12 (stacked)
```

### Collapse Rules

- Always provide at least one breakpoint fallback for any grid with more than one column.
- The base (mobile-first) class should be the smallest screen layout: `grid-cols-1 md:grid-cols-2 lg:grid-cols-3`.
- Never rely on the desktop layout as the base — Tailwind is mobile-first.
- Ensure stacking order makes sense when columns collapse: primary content should appear before secondary content in the DOM.

### Flex Wrap Patterns

For layouts that need flexible item counts (tag lists, button groups, icon rows):

```html
<div class="flex flex-wrap gap-2">
  <span class="px-3 py-1 rounded-full bg-gray-100">Tag 1</span>
  <span class="px-3 py-1 rounded-full bg-gray-100">Tag 2</span>
</div>
```

Flex wrap is preferable to grid when:
- The number of items is dynamic
- Items have varying widths
- Exact column alignment is not required

## Common Grid Anti-Patterns in Vibe-Coded UIs

### 1. The Arbitrary Width Soup

Mixing pixel widths, percentages, and Tailwind fractions with no system:

```html
<!-- Anti-pattern -->
<div class="w-[347px]">...</div>
<div class="w-[42%]">...</div>
<div class="w-3/5">...</div>
```

**Fix:** Map all widths to grid column spans or Tailwind fraction utilities. Choose one system and apply it consistently.

### 2. The Nested Grid Conflict

Grids inside grids where the inner grid's columns do not relate to the outer grid:

```html
<!-- Anti-pattern -->
<div class="grid grid-cols-3 gap-6">
  <div class="grid grid-cols-5 gap-4">...</div>
</div>
```

**Fix:** Ensure nested grids use column counts that subdivide cleanly (12 -> 6 -> 3, or 4 -> 2). Inner grids with unrelated column counts break visual rhythm.

### 3. The Missing Container

Content stretching to full viewport width with no max-width constraint:

```html
<!-- Anti-pattern -->
<div class="px-4">
  <p>This text runs the full width of a 4K monitor.</p>
</div>
```

**Fix:** Wrap content in a `max-w-*` container. Text content should rarely exceed `max-w-3xl` (768px) for readability. Page layouts should cap at `max-w-7xl` or similar.

### 4. The Breakpoint Desert

Grid layouts with no responsive classes at all:

```html
<!-- Anti-pattern -->
<div class="grid grid-cols-4 gap-6">
  <!-- four columns at every screen size, including 320px phones -->
</div>
```

**Fix:** Always define the mobile layout first and add columns at breakpoints: `grid-cols-1 sm:grid-cols-2 lg:grid-cols-4`.

### 5. The Flex-Only Page

Using only `flex` for every layout, including ones that need grid alignment:

```html
<!-- Anti-pattern -->
<div class="flex">
  <div class="w-1/3">...</div>
  <div class="w-1/3">...</div>
  <div class="w-1/3">...</div>
</div>
```

**Fix:** Use CSS grid (`grid grid-cols-3`) when items need equal-width columns with consistent gaps. Reserve flex for one-dimensional layouts (navbars, button groups, inline elements).

### 6. The Inconsistent Gap

Different gap values across grids that should share the same spacing:

```html
<!-- Anti-pattern -->
<div class="grid grid-cols-3 gap-4">...</div>  <!-- section 1 -->
<div class="grid grid-cols-3 gap-7">...</div>  <!-- section 2 -->
<div class="grid grid-cols-3 gap-3">...</div>  <!-- section 3 -->
```

**Fix:** Establish a standard gap value for card grids (typically `gap-6` or `gap-8`) and use it consistently. Only vary gap values when density zones intentionally differ.

### 7. The Overflow Trigger

Fixed-width elements that cause horizontal scrolling on small screens:

```html
<!-- Anti-pattern -->
<div class="w-[800px]">
  <table class="min-w-[600px]">...</table>
</div>
```

**Fix:** Replace fixed widths with responsive alternatives: `w-full max-w-4xl` for containers, `overflow-x-auto` for tables that genuinely need horizontal scroll.
