# Visual Hierarchy Design Principles

This reference document covers the foundational design theory behind visual hierarchy analysis. Use it as background knowledge when evaluating UI component code for hierarchy issues.

## Visual Weight Factors

Every element on a screen carries visual weight -- the degree to which it attracts the viewer's eye. Visual weight is not a single property but an aggregate of several factors. Understand each factor independently to diagnose why an element commands too much or too little attention.

### Size

Larger elements attract more attention than smaller ones. This applies to font size, container dimensions, image area, and icon scale. Size is the single strongest weight factor because the human visual system is wired to notice large objects first. In code, look for:

- Font sizes: `text-xs` through `text-9xl` in Tailwind, or explicit `font-size` values. Compare the largest text on the page to the smallest. A healthy range spans at least a 3:1 ratio between the hero heading and body text.
- Container dimensions: `w-full`, `max-w-lg`, explicit `width`/`height` values. A full-width hero banner will always outweigh a constrained card.
- Image and media area: Images with large intrinsic dimensions or `object-cover` on full-width containers create strong focal points. Identify whether image dominance is intentional.

### Color and Contrast

High-contrast elements draw the eye before low-contrast ones. Contrast operates on two axes: luminance contrast (light vs. dark) and chromatic contrast (saturated color vs. neutral). In code, evaluate:

- **Luminance contrast**: Dark text on light backgrounds (`text-gray-900` on `bg-white`) has high contrast. Light text on light backgrounds (`text-gray-400` on `bg-gray-50`) recedes. Use the WCAG contrast ratio as a proxy for visual weight -- elements above 7:1 are high-weight, elements below 3:1 are low-weight.
- **Chromatic contrast**: A saturated blue button (`bg-blue-600`) on a neutral page pops because it is the only chromatic element. When multiple saturated colors compete (`bg-blue-600`, `bg-red-500`, `bg-green-500`), none of them pop. The principle of chromatic isolation states that color is most effective as a hierarchy tool when used sparingly.
- **Background differentiation**: Elements on colored or shaded backgrounds (`bg-gray-50`, `bg-blue-50`) separate from the main flow and create implicit grouping. This can elevate or suppress visual weight depending on the contrast direction.

### Position

The human eye follows predictable scanning patterns on screens. Elements positioned at natural scanning entry points carry more inherent weight:

- **Top-left origin**: In left-to-right reading cultures, the eye enters the page at the top-left corner. Elements positioned here receive first fixation.
- **Center-screen**: Centered elements, especially in hero sections, receive strong fixation weight because peripheral vision draws the eye inward.
- **Above the fold**: Elements visible without scrolling carry more weight than those requiring scroll interaction.
- **Isolation**: An element surrounded by whitespace gains weight because there is nothing nearby to compete with it. This is why hero sections use generous padding.

### Whitespace

Whitespace (negative space) is not the absence of content but an active hierarchy tool. More whitespace around an element increases its perceived importance by:

- Reducing visual competition from neighboring elements.
- Creating breathing room that signals "this is worth pausing on."
- Establishing group boundaries through Gestalt proximity.

In code, look for padding and margin values. An element with `p-12` communicates more importance than the same element with `p-4`. Section-level whitespace (`py-16`, `py-24`) creates rhythm and pacing in the scroll experience.

### Texture and Complexity

Elements with greater visual complexity (detailed illustrations, patterned backgrounds, dense text blocks) attract attention. Conversely, simple elements (single-color icons, short labels) recede. In code review, note:

- Dense card layouts with multiple text lines, badges, and icons will outweigh simpler cards even at the same size.
- Background patterns or gradients add texture that can inadvertently elevate a container's weight.

## The Squint Test

The squint test is a classic design technique for evaluating hierarchy. Physically squinting at a screen blurs fine details and reveals the underlying weight distribution. Elements that remain visible through squinted eyes are the dominant ones; elements that disappear are subordinate.

### Simulating the Squint Test in Code Review

Since code review is not visual, simulate the squint test by abstracting away content and focusing solely on structural properties:

1. **Strip all text content.** Replace every text node with a placeholder like `[TEXT]`. This removes semantic bias (reading words pulls attention regardless of visual weight).
2. **Reduce each element to its weight factors.** For each element, note only: size (font size or dimensions), color (contrast level), and position (vertical offset from top).
3. **Rank elements by aggregate weight.** Assign a 1-10 score. The top-ranked element is the one the user's eye would hit first.
4. **Compare to intended hierarchy.** If the top-ranked element is not the intended focal point, there is a hierarchy inversion.

This mental exercise takes 30-60 seconds and catches the majority of hierarchy problems before diving into detailed dimension audits.

## Scanning Patterns

### F-Pattern

The F-pattern describes how users scan text-heavy pages. Eye-tracking studies show three fixation phases:

1. A horizontal sweep across the top of the content area (the first bar of the F).
2. A shorter horizontal sweep partway down the page (the second bar of the F).
3. A vertical scan down the left side (the stem of the F).

**Code-level implications:**

- Place the most important content in the first 1-2 lines of text in each section.
- Left-align key information (labels, headings, primary values). Right-aligned or centered content in text-heavy layouts gets skipped.
- Use bold or colored text for the first few words of paragraphs to catch the horizontal sweep.

### Z-Pattern

The Z-pattern applies to pages with minimal text and strong visual blocks (landing pages, dashboards). The eye moves:

1. Top-left to top-right (across the header/navigation).
2. Diagonally from top-right to bottom-left.
3. Bottom-left to bottom-right (across the footer CTA area).

**Code-level implications:**

- Place the logo or brand mark at the top-left and the primary navigation CTA (sign up, get started) at the top-right.
- Position the hero content or primary value proposition along the diagonal.
- Place the conversion CTA at the bottom-right of the hero section, where the Z-pattern terminates.

## Gestalt Principles in Code

Gestalt principles describe how humans perceive groups and patterns. Each principle has direct code-level indicators.

### Proximity

Elements close together are perceived as related. In code:

- **Indicator**: Compare `gap`, `space-y`, `space-x`, `margin`, and `padding` values between sibling elements. If two form fields have `space-y-2` between them but `space-y-2` also separates the form from an unrelated section, proximity grouping is broken.
- **Fix pattern**: Increase inter-section spacing to at least 2x the intra-section spacing.

### Similarity

Elements that look alike are perceived as related. In code:

- **Indicator**: Check whether sibling elements in a group share consistent styling (same text size, same color, same border treatment). A card grid where one card uses `shadow-lg` and others use `shadow-sm` breaks similarity and creates unintended emphasis.
- **Fix pattern**: Normalize stylistic properties within groups. Use similarity breaks intentionally to highlight featured or promoted items.

### Continuity

The eye follows lines and curves. In code:

- **Indicator**: Check alignment. Elements aligned along a vertical or horizontal axis create an implicit line that guides the eye. Misaligned elements break the flow. Look for inconsistent `text-left`/`text-center` mixing, ragged grid columns, or elements that break the alignment grid.
- **Fix pattern**: Enforce consistent alignment within sections. Use CSS Grid or Flexbox with uniform column widths.

### Closure

The mind completes incomplete shapes. In code:

- **Indicator**: Partial borders (`border-b` without `border-t`), implied containers (elements grouped by background color without explicit borders), and cropped images all leverage closure. These are generally positive patterns.
- **Fix pattern**: Use closure intentionally. A `border-b` on list items implies containment without the heaviness of full card borders.

## Common Hierarchy Anti-Patterns in Vibe-Coded UIs

Vibe-coded UIs -- interfaces built rapidly with AI assistance or minimal design oversight -- share recurring hierarchy failures.

### The Democracy Problem

Every element receives equal treatment: same font size, same padding, same color weight. Nothing stands out because nothing is allowed to be more important. This typically manifests as uniform `text-base`, `p-4`, `text-gray-700` applied to all content elements.

**Diagnosis**: Count the number of distinct font sizes on the page. If fewer than three sizes are used, the type scale is too flat. A healthy page uses 4-6 distinct sizes.

### The Carnival Problem

The opposite of democracy: everything is bold, colorful, and large. Multiple elements use `font-bold`, saturated background colors, and large sizes simultaneously. The eye bounces between competing elements with no resting point.

**Diagnosis**: Count elements with high visual weight (bold text AND saturated color AND size > `text-lg`). If more than two such elements exist in a single viewport, the layout has the carnival problem.

### The Spacer Problem

Uniform spacing throughout. Every gap is `space-y-4` or `gap-6`. There is no rhythm, no grouping, no breathing room. The layout reads as a single undifferentiated column.

**Diagnosis**: Extract all spacing values used on the page. If a single value accounts for more than 60% of all spacing instances, the layout lacks spatial hierarchy.

### The Buried CTA Problem

The primary call-to-action is visually equivalent to -- or less prominent than -- surrounding elements. This happens when the CTA uses muted colors, small text, or is surrounded by equally prominent elements.

**Diagnosis**: Locate the primary CTA button. Compare its visual weight to its three nearest siblings. If any sibling scores higher, the CTA is buried.

### The Top-Heavy Chrome Problem

Excessive navigation, breadcrumbs, announcement banners, and utility bars consume the top 200-300px of the viewport, pushing the hero content toward or below the fold. Common in enterprise UIs and template-based sites.

**Diagnosis**: Sum the height of all non-content elements above the hero. If this sum exceeds 120px on desktop or 80px on mobile, investigate which elements can be collapsed, removed, or made more compact.
