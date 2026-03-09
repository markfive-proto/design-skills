---
name: layout-composition-reviewer
description: This skill should be used when the user asks for a "layout review", "the spacing feels wrong", "grid alignment issues", "layout looks messy", "fix the grid", "responsive layout review", or mentions spatial problems, alignment inconsistencies, or density issues in their UI. Audits column grids, whitespace intent, alignment axes, density zones, and responsive breakpoints in Next.js + Tailwind codebases.
---

# Layout Composition Reviewer

Audit the spatial structure and grid alignment of UI code in Next.js + Tailwind codebases. Evaluate layout quality across five dimensions: column grid alignment, whitespace intent, alignment axes, density zones, and responsive layout. Produce actionable ratings and Tailwind class fixes for every issue found.

## When to Use

Activate this skill when a request involves any of the following:
- Reviewing a page or component layout for structural issues
- Diagnosing why spacing "feels off" or "looks messy"
- Fixing grid alignment problems across a page
- Auditing responsive behavior at different breakpoints
- Evaluating information density and visual rhythm
- Cleaning up vibe-coded layouts that lack structural discipline

## Five Audit Dimensions

### 1. Column Grid Alignment

Determine whether elements snap to a consistent grid or float freely with arbitrary widths. A well-composed layout establishes a column grid — typically 12 columns — and constrains all major content blocks to span defined column counts.

**Check for:**
- Consistent use of `grid-cols-*` classes establishing a repeatable column system
- `max-w-*` containers that anchor the layout to a known width (e.g., `max-w-7xl`, `max-w-5xl`)
- Mixed grid systems within the same page — one section using `grid-cols-3` while another uses `grid-cols-4` with no clear reason
- Inline or arbitrary widths (`w-[347px]`, `w-[42%]`) that do not align to any grid column
- Nested grids that break the parent grid's rhythm

**Flag when:**
- Free-floating widths appear that do not correspond to any grid column span
- Multiple unrelated grid systems coexist on the same page without hierarchy
- A container's max-width differs between sections with no responsive or semantic justification
- Elements use percentage widths that do not map to clean column fractions (e.g., `w-[33%]` instead of `w-1/3`)

**Severity guide:**
- Minor: one or two elements slightly off-grid in a secondary section
- Moderate: multiple sections using incompatible grid systems
- Critical: no discernible grid system — widths are entirely ad hoc

### 2. Whitespace Intent

Evaluate whether negative space in the layout serves a deliberate purpose — creating breathing room, grouping related content, separating sections — or whether gaps appear randomly with no clear intent.

**Check for:**
- Consistent use of the Tailwind spacing scale (`gap-4`, `gap-6`, `gap-8`) rather than arbitrary values
- Orphaned whitespace — large empty gaps between elements that serve no grouping or breathing purpose
- Sections with no breathing room at all, where content is packed edge-to-edge
- Spacing that varies randomly across sections that serve the same structural role
- Inconsistent padding between cards, list items, or other repeated elements

**Flag when:**
- Whitespace varies randomly across visually similar sections (e.g., one card grid uses `gap-4` and another uses `gap-7`)
- Large gaps exist between elements with no semantic or visual grouping purpose
- Sections that need breathing room (hero, CTA) are as tightly packed as data tables
- Arbitrary spacing values (`mt-[13px]`, `py-[22px]`) appear instead of scale tokens
- Margin and padding are mixed inconsistently to achieve the same visual spacing

**Severity guide:**
- Minor: one or two off-scale spacing values in non-critical areas
- Moderate: inconsistent spacing across repeated patterns (card grids, list sections)
- Critical: no spacing rhythm — every gap is a different arbitrary value

### 3. Alignment Axes

Determine whether elements share consistent left, right, or center alignment axes throughout the layout. Strong layouts establish clear vertical axes that the eye can follow from top to bottom.

**Check for:**
- Mixed text alignment within the same section (`text-left` adjacent to `text-center` with no reason)
- Elements that break the visual axis — a heading left-aligned while its description is centered
- Inconsistent left margins across vertically stacked content blocks
- Navigation, headings, and body content sharing or not sharing a common left edge
- Center-aligned text blocks wider than comfortable reading width (~65 characters)

**Flag when:**
- Adjacent content blocks within the same section use different alignment
- A left-aligned section is followed by a center-aligned section with identical structure
- Stacked elements (heading, subheading, paragraph) each have a different left offset
- Centered content creates ragged left edges that are hard to scan
- Form labels and inputs do not share a consistent alignment axis

**Severity guide:**
- Minor: one element slightly off-axis in a secondary area
- Moderate: multiple sections with inconsistent alignment that disrupts scan flow
- Critical: no consistent alignment axes — every section aligns differently

### 4. Density Zones

Evaluate whether the layout appropriately distinguishes data-dense areas from breathable hero or marketing sections. Effective layouts modulate density — packing information tightly where users expect to scan data and opening up space where the content is meant to breathe.

**Check for:**
- Uniform density throughout the entire page — everything equally packed or equally sparse
- Data tables, dashboards, or list views that have the same generous spacing as hero sections
- Hero or marketing sections crammed with the same tight spacing as data grids
- Sidebar navigation with the same density as the main content area
- Form sections where inputs are either too tightly packed or too generously spaced for the context

**Flag when:**
- Information density does not match content purpose — a data table with `py-8` between rows, or a hero with `gap-1`
- The entire page maintains one uniform density with no variation
- Dense and sparse sections are not visually separated by clear section boundaries
- Card-based layouts do not adjust internal density based on content type (stats card vs. content card)
- Navigation density matches content density, making it hard to distinguish structure from content

**Severity guide:**
- Minor: one section slightly too dense or too sparse for its purpose
- Moderate: two or more density mismatches that confuse content hierarchy
- Critical: uniform density throughout — no differentiation between structural zones

### 5. Responsive Layout

Assess whether the grid collapses gracefully at mobile breakpoints and whether the layout adapts meaningfully to different screen sizes rather than simply shrinking.

**Check for:**
- Use of responsive prefixes (`sm:`, `md:`, `lg:`, `xl:`) on grid and layout classes
- Hidden-on-mobile patterns (`hidden md:block`) and whether they make sense
- `flex-wrap` behavior — do flex containers wrap gracefully or overflow?
- Stacking order — when columns collapse to rows, is the reading order logical?
- Fixed widths that prevent content from reflowing (`w-[800px]`, `min-w-[600px]`)

**Flag when:**
- Fixed widths trigger horizontal scroll at mobile breakpoints
- Grid columns do not collapse — a `grid-cols-4` with no `md:grid-cols-2 sm:grid-cols-1` fallback
- Responsive prefixes are missing entirely from layout containers
- Stacking order produces illogical reading sequence on mobile (sidebar above main content heading)
- Text sizes and spacing do not scale down — desktop `text-5xl` and `py-24` unchanged on mobile
- Images or media lack responsive sizing (`w-full`, `max-w-full`, `aspect-ratio`)

**Severity guide:**
- Minor: one or two elements missing responsive adjustments in non-critical areas
- Moderate: major content sections lack breakpoint handling
- Critical: no responsive design — layout is fixed-width or breaks at mobile sizes

## Audit Workflow

Follow these steps in order for every layout review.

### Step 1: Identify Layout Containers

Locate all layout container components and their grid/flex structures. Search for files containing `grid`, `flex`, `container`, `max-w-`, and layout-related class patterns. Map the component tree from page-level layouts down to section-level containers.

### Step 2: Map the Grid System

Extract the grid system in use. Catalog all `max-w-*` values, `grid-cols-*` declarations, and `container` class usage. Determine whether a single coherent grid system exists or whether multiple competing systems are in play. Document the intended column count and container width.

### Step 3: Analyze Spacing Tokens

Catalog spacing tokens used across sections. Extract all `gap-*`, `space-*`, `p-*`, `m-*`, `py-*`, `px-*` values. Look for rhythm (consistent use of a spacing scale) or randomness (arbitrary values with no pattern). Compare spacing between structurally similar sections.

### Step 4: Check Alignment Axes

Trace left-edge alignment through the component tree. Verify that headings, body text, cards, and form elements share consistent alignment axes. Check for alignment breaks where one element shifts off the established axis. Map the primary alignment axes (left edge of content, center axis, right edge).

### Step 5: Evaluate Density

Compare spacing in data-heavy sections (tables, lists, dashboards) versus hero and marketing sections. Identify whether the layout modulates density appropriately or maintains uniform spacing throughout. Check that compact zones use tight spacing and breathable zones use generous spacing.

### Step 6: Check Responsive Classes

Audit responsive class usage at `sm:`, `md:`, `lg:`, and `xl:` breakpoints. Verify that grid columns collapse, flex containers wrap, text sizes scale, and spacing adjusts. Check for fixed widths that break at small screens. Verify stacking order makes sense on mobile.

### Step 7: Rate and Recommend

Rate each of the five dimensions on a scale:
- **Pass** — No significant issues found
- **Warn** — Minor inconsistencies that do not break the layout but reduce polish
- **Fail** — Structural problems that degrade usability or visual coherence

Provide specific Tailwind class fixes for every flagged issue. Group fixes by file and component.

## Output Format

Structure every audit report as follows:

### Grid Map

Present a visual map of the grid system showing container widths, column counts, and how sections relate to the grid. Use ASCII or markdown table format.

### Alignment Axis Diagram

Diagram the primary alignment axes through the page. Show which elements share a left edge, center, or right edge. Highlight breaks in alignment.

### Per-Dimension Ratings

Rate each dimension with its status (Pass / Warn / Fail), a one-line summary, and the specific issues found:

| Dimension | Rating | Summary |
|-----------|--------|---------|
| Column Grid | Pass/Warn/Fail | One-line finding |
| Whitespace Intent | Pass/Warn/Fail | One-line finding |
| Alignment Axes | Pass/Warn/Fail | One-line finding |
| Density Zones | Pass/Warn/Fail | One-line finding |
| Responsive Layout | Pass/Warn/Fail | One-line finding |

### Tailwind Class Fixes

List every recommended fix grouped by file, showing the current class string and the corrected class string:

```
File: components/HeroSection.tsx
- Line 12: `className="mt-[13px] p-5"` -> `className="mt-3 p-4"`
- Line 28: `className="grid grid-cols-3"` -> `className="grid grid-cols-1 md:grid-cols-3"`
```

### Priority Order

Rank all fixes by impact. Address critical failures in grid alignment and responsive layout first, then whitespace and density issues, then alignment polish.

## Key Principles

- Treat layout as information architecture made visible — spatial structure communicates hierarchy.
- Prefer systematic grid adherence over pixel-perfect adjustments to individual elements.
- Evaluate spacing as a system, not element by element — rhythm matters more than any single gap.
- Always check responsive behavior — a layout that only works at one breakpoint is incomplete.
- Distinguish between intentional design variation (a hero section with different spacing) and accidental inconsistency (random gaps from vibe coding).
- When recommending fixes, always use Tailwind's built-in scale values rather than arbitrary values.
- Reference the grid-patterns and spacing-rhythm guides in the references directory for standard patterns and anti-patterns.
