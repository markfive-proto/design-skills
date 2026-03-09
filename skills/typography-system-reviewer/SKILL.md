---
name: typography-system-reviewer
description: This skill should be used when the user asks for a "typography review", "text looks inconsistent", "fix the fonts", "type system audit", "font sizes are all over the place", "heading hierarchy", or mentions inconsistent text sizing, font weight issues, or readability problems. Audits type scale ratios, font size count per view, line-height, measure, font weight logic, and mobile text breaking in Tailwind codebases.
---

# Typography System Reviewer

Audit the entire typographic system of a Tailwind CSS codebase across five dimensions: type scale ratio, font size count per view, line-height and measure, font weight logic, and mobile text breaking. Produce a comprehensive type inventory, identify inconsistencies, and deliver specific class-change recommendations to establish a coherent type system.

## Audit Dimensions

### 1. Type Scale Ratio

Determine whether the codebase follows a consistent modular type scale. A modular scale derives every font size by multiplying a base size by a fixed ratio. Common ratios include:

| Name | Ratio | Character |
|------|-------|-----------|
| Major Second | 1.125 | Tight, compact UI |
| Minor Third | 1.2 | General purpose, dashboards |
| Major Third | 1.25 | Balanced, editorial |
| Perfect Fourth | 1.333 | Marketing, expressive |
| Perfect Fifth | 1.5 | Bold, dramatic headlines |

Scan every `text-*` utility class in the codebase. Extract the set of unique font sizes in use. Convert each Tailwind class to its pixel (or rem) value. Plot the sizes against known modular scales by computing the ratio between each consecutive pair. Flag any size that does not fit within a 5% tolerance of any standard scale step. Identify the closest matching scale and report the deviation of each outlier.

When no discernible scale exists, report the raw size list and recommend the closest standard scale that would require the fewest changes. Prefer scales that preserve the most frequently used sizes in the current codebase.

### 2. Maximum Font Sizes Per View

Vibe-coded interfaces commonly accumulate 6-8 different text sizes on a single screen, creating visual noise and weakening hierarchy. The goal is a maximum of 3 distinct sizes per view: one for headings, one for body, and one for captions or metadata. A fourth size is acceptable only when a clear subheading level exists.

For each page-level component or route, count the number of unique `text-*` size classes rendered in that view (including sizes pulled in from child components). Flag any view that exceeds 4 unique sizes. Rank the flagged views by severity (number of excess sizes).

When recommending consolidation, group the existing sizes into the three target tiers by proximity. For example, if a view uses `text-sm`, `text-xs`, and `text-[11px]`, recommend collapsing all three into a single caption size. Provide the specific class replacements needed.

### 3. Line-Height and Measure

Body text readability depends on three interrelated properties: line length (measure), line-height (leading), and the relationship between the two.

**Measure rules:**
- Optimal body text measure: 45-75 characters per line.
- In Tailwind, `max-w-prose` enforces ~65ch. Prefer this for any block of running text.
- Flag any body text (`text-base`, `text-lg`, or `text-sm` used for paragraphs) sitting inside a full-width container (`w-full`, `max-w-7xl`, `max-w-screen-*`) without a `max-w-prose` or similar constraint.
- For UI text (labels, table cells), measure rules are relaxed. Only flag paragraphs and multi-sentence content.

**Line-height rules:**
- Body text (14-18px): use `leading-relaxed` (1.625) or `leading-normal` (1.5). Acceptable range: 1.4-1.65.
- Headings (20px+): use `leading-tight` (1.25) or `leading-snug` (1.375). Acceptable range: 1.1-1.35.
- Captions and small text (12px and below): use `leading-normal` (1.5) minimum. Small text needs more breathing room.

Flag any body paragraph with `leading-tight` or `leading-none`. Flag any heading with `leading-loose` or `leading-relaxed`. Flag body text that lacks any explicit `leading-*` class when the inherited line-height is not in the acceptable range.

### 4. Font Weight Logic

Font weight should signal content hierarchy, not serve as decoration. Establish whether weight assignments follow a logical pattern.

**Expected weight hierarchy:**
- Primary headings: `font-bold` (700) or `font-semibold` (600)
- Secondary headings / subheadings: `font-semibold` (600) or `font-medium` (500)
- Body text: `font-normal` (400)
- Captions and metadata: `font-normal` (400) or `font-light` (300)
- Interactive emphasis (buttons, links): `font-medium` (500) or `font-semibold` (600)

Scan every element with a `font-*` weight class. Cross-reference with the element's role (determined by tag name, ARIA role, or size class). Flag violations:

- Body text (`text-base`, `text-sm` in `<p>` tags) using `font-bold` or `font-semibold` without a clear emphasis reason.
- Captions or metadata using `font-semibold` or `font-bold`.
- Headings using `font-normal` or `font-light` (weak hierarchy signal).
- More than 3 different weight values used across a single view.
- Weight used inconsistently for the same semantic role across different components (e.g., card titles that are `font-bold` in one component and `font-medium` in another).

Recommend a weight map: a lookup from semantic role to weight class that can be applied globally.

### 5. Mobile Text Breaking

Audit how text behaves at narrow viewport widths. Poor mobile typography manifests as oversized headings that wrap awkwardly, orphaned words, and missing responsive size adjustments.

**Check for responsive sizing:**
- Headings (`text-2xl` and above) should have responsive prefixes (`text-xl md:text-2xl lg:text-3xl`). Flag headings that use a single large size without any breakpoint variants.
- Body text typically does not need responsive sizing, but display text (hero headings, `text-4xl`+) always does.

**Check for text breaking issues:**
- Headings longer than 6 words without `text-balance` or `text-pretty` (Tailwind v3.4+) risk orphans on mobile.
- Flag any heading with a hardcoded `<br>` tag that will break at the wrong point on different screen widths.
- Check for `whitespace-nowrap` on text that could overflow its container on mobile.
- Flag `text-[*]` arbitrary values that use fixed pixel sizes instead of responsive units.

**Check for minimum tap/read targets:**
- Body text below `text-sm` (14px) on mobile is hard to read. Flag any visible mobile text using `text-xs` (12px) for content (not badges or labels).
- Ensure sufficient contrast between text size tiers on mobile. If two sizes differ by less than 2px at the mobile breakpoint, they are visually indistinct and should be consolidated.

## Workflow

Follow these steps in order:

1. **Scan** all component files (`.tsx`, `.jsx`, `.vue`, `.svelte`, `.html`, `.astro`) for text-related Tailwind classes: `text-*`, `font-*`, `leading-*`, `tracking-*`, `max-w-prose`, `text-balance`, `text-pretty`, and `whitespace-*`.

2. **Build a type inventory** listing every unique combination of size + weight + line-height found in the codebase. Record the file path, line number, and element context for each occurrence. Count how many times each combination appears.

3. **Analyze the type scale** by extracting all unique size values, sorting them, computing the ratios between consecutive sizes, and matching against known modular scales. Report the closest scale and all deviations.

4. **Count unique sizes per view** by walking each page-level component and tallying the distinct `text-*` classes it renders (recursively through imported child components when feasible). Flag views exceeding 4 unique sizes.

5. **Audit line-height and measure** for every body text element. Check that `leading-*` values fall in the acceptable range for the element's role. Check that paragraph text has an appropriate max-width constraint.

6. **Audit font weight distribution** by mapping every `font-*` weight class to the element's semantic role. Identify violations of the expected weight hierarchy. Flag inconsistent weight assignments for the same role across components.

7. **Audit responsive text handling** by checking headings and display text for breakpoint-variant size classes. Flag large headings without responsive sizing. Check for orphan/widow risk and hardcoded breaks.

8. **Rate each dimension** on a 3-point scale:
   - **Solid** — Consistent system, minor issues only.
   - **Needs work** — Partial system, several violations.
   - **No system** — Ad hoc usage, no discernible pattern.

9. **Produce recommendations** with specific class changes. Group recommendations by priority: high-impact changes first (scale consolidation, view size reduction), then refinements (line-height tuning, weight normalization), then polish (responsive sizing, orphan prevention).

## Output Format

Structure the audit report as follows:

### Type Inventory Table

| Size Class | Weight | Leading | Occurrences | Files |
|------------|--------|---------|-------------|-------|
| text-base | font-normal | leading-normal | 47 | 12 |
| ... | ... | ... | ... | ... |

### Scale Analysis

Report the detected sizes, the closest modular scale, and the deviation of each size from the ideal scale step. Include a visual number line if helpful.

### Per-Dimension Ratings

| Dimension | Rating | Key Issues |
|-----------|--------|------------|
| Type scale ratio | Needs work | 3 off-scale sizes |
| Sizes per view | No system | 5 views exceed 4 sizes |
| Line-height & measure | Solid | Minor leading issues |
| Font weight logic | Needs work | Body text using bold |
| Mobile text breaking | No system | No responsive headings |

### Recommendations

List each recommendation as:
- **What to change**: The specific files and classes.
- **Why**: The dimension and rule being violated.
- **How**: The exact old class to new class replacement.

Prioritize recommendations that affect the most files first. When multiple sizes need consolidation, provide a migration map showing which current class maps to which target class.

## Important Notes

- Only audit Tailwind utility classes. Do not audit inline styles or CSS custom properties unless they directly set font-size, font-weight, line-height, or letter-spacing.
- When a project uses a custom Tailwind theme with extended font sizes, resolve the custom values to their pixel equivalents before analyzing the scale.
- Treat `text-[arbitrary]` values as the strongest signal of a missing system. These almost always indicate ad-hoc sizing that should be folded into the scale.
- Do not recommend changes to third-party or library components. Only audit application code.
- When the codebase uses a component library with its own type tokens (e.g., `<Heading size="lg">`), audit the token definitions rather than the consuming components.
