---
name: ui-hierarchy-reviewer
description: This skill should be used when the user asks to "review hierarchy", "the layout feels flat", "nothing stands out", "improve the visual flow", "review visual weight", "fix the focal point", or mentions that the UI lacks emphasis or visual direction. Analyzes component code for visual hierarchy issues including focal points, type scale contrast, color weight, Gestalt proximity, and above-the-fold content priority.
---

# UI Hierarchy Reviewer

## Purpose

Analyze user interface component code to identify visual hierarchy problems and provide actionable fixes. Visual hierarchy determines the order in which the human eye processes information on a screen. When hierarchy is weak or broken, users feel lost, nothing stands out, and conversion suffers. This skill systematically audits five dimensions of visual hierarchy and produces concrete remediation steps.

## When to Activate

Invoke this skill when any of the following conditions apply:

- The user explicitly requests a hierarchy or visual flow review.
- A layout is described as "flat," "busy," "cluttered," or "everything looks the same."
- A page has no clear focal point or call-to-action prominence.
- Multiple elements compete for attention at the same visual weight.
- The user mentions that the UI lacks emphasis, direction, or scannability.

## The Five Audit Dimensions

### 1. Primary Focal Point Identification

Determine whether the layout contains one unmistakable hero element that draws the eye first. Inspect the component tree for the following signals:

- **Competing visual weight.** Flag any case where two or more elements share similarly large font sizes (within 4px of each other), similarly bold colors, or similarly large container dimensions. A layout with two equally sized headings at the top of the page has no focal point.
- **Multiple large headings.** Scan for more than one `h1` or visually-h1-equivalent element (e.g., `text-4xl font-bold` or larger) within the same viewport section. Only one element should command hero-level sizing.
- **Color collision.** Identify cases where more than two elements use high-saturation brand or accent colors in the same section. When everything is colorful, nothing is colorful. Map each element's color to an approximate luminance-contrast value against its background and flag clusters of high-contrast elements that compete.
- **Size dominance.** Calculate relative size ratios. The primary focal element should be at least 1.5x the visual area of the next-largest element in the same section. If no element achieves this ratio, the layout lacks a clear entry point.

For each issue found, record the element selector or component name, its computed visual weight factors (size, color, position), and the competing element it collides with.

### 2. Type Scale Contrast

Evaluate whether the typographic scale creates sufficient differentiation between hierarchy levels. Inspect heading, body, and caption text sizes throughout the component tree:

- **Ratio check.** Calculate the size ratio between each adjacent pair in the heading chain: h1 to h2, h2 to h3, h3 to body, body to caption. Flag any pair where the ratio falls below 1.2x. A ratio below 1.2x creates insufficient visual distinction; the levels blur together.
- **Body-to-heading proximity.** Flag cases where body text size is greater than 60% of the h3 size. This compresses the bottom of the type scale and makes subheadings feel insignificant.
- **Font weight as supplement.** When size ratios are tight, check whether font weight differences compensate. An h2 at `text-xl font-bold` next to an h3 at `text-lg font-bold` has only size doing the work. Recommend differentiating with weight, color, or letter-spacing in addition to size.
- **Consistency.** Flag cases where the same semantic level uses different sizes in different sections of the page (e.g., h2 is `text-2xl` in one card and `text-xl` in another). Inconsistent type scales erode the user's mental model of information importance.

Record each type-scale violation with the specific Tailwind classes or CSS values involved and the computed ratio.

### 3. Color as Hierarchy Signal

Assess whether color usage correctly reinforces the intended action hierarchy. Inspect buttons, links, and interactive elements:

- **Primary CTA dominance.** The primary call-to-action must be the most visually prominent interactive element on the page. Check that it uses a filled background with a brand or accent color (`bg-blue-600`, `bg-indigo-500`, etc.) and sufficient contrast against the page background.
- **Secondary action subordination.** Secondary buttons should be visually quieter than primary ones. Flag secondary buttons that use filled backgrounds with saturated colors. Correct patterns include outlined variants (`border border-gray-300 text-gray-700`), ghost variants (`text-blue-600 hover:bg-blue-50`), or muted fills (`bg-gray-100 text-gray-700`).
- **Tertiary action minimalism.** Tertiary or low-priority actions (cancel, skip, dismiss) should use text-only styling. Flag tertiary actions that carry borders, backgrounds, or bold font weights.
- **Link vs. button confusion.** Flag cases where styled links visually outweigh buttons, or where multiple link colors exist without clear semantic reason.
- **Destructive action handling.** Verify that destructive actions (delete, remove) use a red/danger color only when they are the intended primary action. In confirmation dialogs the destructive button may be primary; in list item rows it should be subordinate.

### 4. Gestalt Proximity

Evaluate whether spatial relationships correctly communicate element grouping. Inspect margin and padding values throughout the component layout:

- **Inter-group vs. intra-group spacing.** Measure the spacing between elements within a logical group (e.g., a label and its input, a card title and its description) versus the spacing between separate groups (e.g., between two form sections, between two cards). Flag when these values are equal or when intra-group spacing exceeds inter-group spacing.
- **Recommended ratio.** Intra-group spacing should be no more than 50% of inter-group spacing. For example, if sections are separated by `space-y-8` (32px), elements within a section should use `space-y-3` or `space-y-4` (12-16px) at most.
- **Uniform spacing anti-pattern.** Flag layouts where a single spacing value is applied uniformly (`space-y-4` on every vertical gap, `gap-4` on every grid). This creates a "sheet of elements" effect where nothing groups naturally.
- **Card and container boundaries.** When proximity alone is insufficient, check whether container boundaries (cards, dividers, background colors) supplement grouping. Flag sections that rely solely on identical spacing with no visual container to aid grouping.

### 5. Above-the-Fold Audit

Determine whether the highest-priority content appears within the initial viewport (approximately 600px of vertical height for desktop). Inspect the component render order and spacing:

- **Navigation height.** Measure the total height consumed by top navigation, announcement banners, breadcrumbs, and other chrome. Flag when navigation elements consume more than 80px of vertical space. Identify removable or collapsible elements.
- **Hero content position.** Identify the primary value proposition or hero content. Calculate its vertical offset from the top of the viewport. Flag when the hero begins below 200px, as this pushes key content dangerously close to or below the fold.
- **Excessive padding.** Flag hero sections with top padding exceeding 48px (`pt-12`) or bottom padding exceeding 64px (`pb-16`). Generous whitespace is valuable but not at the expense of pushing content below the fold.
- **Content priority ordering.** Verify that the first content block is the most important one. Flag pages that lead with secondary information (social proof, partner logos, secondary navigation) before the primary value proposition.
- **Mobile consideration.** Note that mobile fold height is approximately 500px. If the layout is responsive, verify that stacking behavior does not push the primary CTA below the mobile fold.

## Workflow

Follow these steps in order for every hierarchy review:

### Step 1: Read and Map the Component Tree

Read all page and component files relevant to the review target. Construct a mental model of the component tree: which elements are parents, children, and siblings. Identify the intended content hierarchy from semantic HTML elements (`h1`-`h6`, `main`, `nav`, `aside`, `section`) and component naming conventions.

### Step 2: Compute Visual Weight Map

For each significant element in the component tree, estimate its visual weight as a product of three factors:

- **Size**: font size, element dimensions, image area.
- **Color contrast**: saturation and luminance difference against the immediate background.
- **Position**: top-left receives the highest natural reading weight (in LTR layouts); center receives the highest fixation weight.

Assign a relative weight score (1-10) to each element. Identify the top three elements by weight. Verify that this ranking matches the intended content hierarchy.

### Step 3: Rate Each Dimension

Evaluate each of the five audit dimensions and assign a severity rating:

- **Critical** -- The issue actively harms usability or conversion. The focal point is absent, the CTA is invisible, or content hierarchy is inverted.
- **Needs Work** -- The issue is noticeable and degrades the experience, but does not completely break usability. Type scale ratios are tight, spacing is somewhat uniform, or secondary actions are slightly too prominent.
- **Good** -- The dimension meets professional standards. No action required.

### Step 4: Produce the Hierarchy Map

Output a structured hierarchy map that visualizes the element weight distribution. Format as an indented tree with weight annotations:

```
[10] Hero Heading (text-5xl font-bold text-gray-900)
  [7] Hero Subheading (text-xl text-gray-600)
  [8] Primary CTA Button (bg-blue-600 text-white px-8 py-3 text-lg)
[5] Feature Section Title (text-3xl font-semibold)
  [3] Feature Card Title (text-lg font-medium)
  [2] Feature Card Body (text-sm text-gray-500)
[6] Secondary CTA (bg-gray-100 text-gray-800 px-6 py-2)
```

Flag any weight inversions where a lower-priority element scores higher than a higher-priority one.

### Step 5: Provide Fix Suggestions

For the top three issues identified, provide specific rewrite suggestions. Each suggestion must include:

1. **The problem**: which elements are involved and why the current state is incorrect.
2. **The current code**: the relevant Tailwind classes or CSS.
3. **The suggested fix**: the exact replacement classes with rationale.
4. **The expected impact**: which dimension improves and by how much.

Prioritize fixes by impact-to-effort ratio. A single class change that resolves a Critical issue outranks a multi-file refactor that resolves a Needs Work issue.

## Output Format

Structure every review output as follows:

```
## Hierarchy Review: [Component/Page Name]

### Visual Weight Map
[indented tree as described in Step 4]

### Dimension Ratings
| Dimension                  | Rating     | Key Finding                        |
|----------------------------|------------|------------------------------------|
| Focal Point                | [rating]   | [one-sentence finding]             |
| Type Scale Contrast        | [rating]   | [one-sentence finding]             |
| Color Hierarchy            | [rating]   | [one-sentence finding]             |
| Gestalt Proximity          | [rating]   | [one-sentence finding]             |
| Above-the-Fold             | [rating]   | [one-sentence finding]             |

### Top Issues and Fixes
#### Issue 1: [title]
- **Problem**: ...
- **Current**: `[current classes]`
- **Fix**: `[replacement classes]`
- **Impact**: ...

#### Issue 2: [title]
...

#### Issue 3: [title]
...
```

## Key Principles

- Always ground observations in measurable properties: pixel sizes, contrast ratios, spacing values. Avoid subjective statements like "it feels off" without supporting evidence.
- Respect the designer's intent. When the intended hierarchy is ambiguous, state the assumption explicitly before proceeding.
- Prefer minimal changes. A good hierarchy fix changes the fewest classes to achieve the greatest visual differentiation.
- Consider the full viewport. An element's visual weight depends on what surrounds it. Review elements in context, not in isolation.
- Account for responsive behavior. A hierarchy that works on desktop may collapse on mobile. Note breakpoint-specific concerns when relevant.
