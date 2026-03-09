# Tailwind Hierarchy Fix Patterns

Quick-reference guide for resolving visual hierarchy issues using Tailwind CSS utility classes. Organized by the type of hierarchy problem being addressed.

## Increasing Visual Weight

Use these patterns to make an element more prominent when it needs to serve as a focal point or primary action.

### Text Size Escalation

Promote an element up the type scale to increase its dominance:

| Current         | Fix             | Weight Increase |
|-----------------|-----------------|-----------------|
| `text-base`     | `text-lg`       | Minor           |
| `text-lg`       | `text-2xl`      | Moderate        |
| `text-2xl`      | `text-4xl`      | Strong          |
| `text-4xl`      | `text-5xl`      | Maximum         |

For hero headings that need to command the page, combine size with weight: `text-5xl font-extrabold tracking-tight`. The `tracking-tight` reduces letter-spacing on large text, which increases density and perceived weight.

### Font Weight Differentiation

When size changes alone are insufficient or undesirable:

- Promote from `font-normal` to `font-semibold` for moderate emphasis.
- Promote from `font-semibold` to `font-bold` for strong emphasis.
- Reserve `font-extrabold` or `font-black` for hero-level headings only.
- Demote subordinate text to `font-normal` or `font-light` to widen the gap.

### Color Intensity

Increase chromatic weight to draw the eye:

- **Text color**: Move from `text-gray-500` toward `text-gray-900` for neutral emphasis, or apply a brand color (`text-blue-700`, `text-indigo-600`) for chromatic emphasis.
- **Background fill**: Apply `bg-blue-600 text-white` to create a high-contrast block element. Filled elements always outweigh outlined or text-only elements.
- **Accent borders**: Add `border-l-4 border-blue-500` to create a left-accent bar that draws the eye without filling the entire background.

## Decreasing Visual Weight

Use these patterns to subordinate an element when it competes with a higher-priority item.

### Text Muting

Reduce an element's text contrast to push it into the background:

| Current           | Fix               | Effect                    |
|-------------------|-------------------|---------------------------|
| `text-gray-900`   | `text-gray-600`   | Moderate de-emphasis      |
| `text-gray-600`   | `text-gray-400`   | Strong de-emphasis        |
| `text-black`      | `text-gray-700`   | Slight de-emphasis        |

Combine with size reduction for maximum effect: change `text-lg text-gray-900` to `text-sm text-gray-500`.

### Button De-escalation

Reduce button prominence to establish proper action hierarchy:

**Primary (highest weight):**
```
bg-blue-600 text-white hover:bg-blue-700 px-6 py-2.5 rounded-lg font-medium
```

**Secondary (moderate weight):**
```
border border-gray-300 text-gray-700 hover:bg-gray-50 px-5 py-2 rounded-lg font-medium
```

**Tertiary (lowest weight):**
```
text-gray-500 hover:text-gray-700 text-sm font-medium
```

**Ghost (minimal weight, for dismiss/cancel actions):**
```
text-gray-400 hover:text-gray-600 text-sm
```

To fix a secondary button that visually overpowers a primary, remove its `bg-*` class and replace with `border border-gray-300 bg-transparent`. Simultaneously verify that the primary button uses a saturated `bg-*` class.

### Removing Unnecessary Emphasis

Common over-emphasis patterns to strip:

- Remove `font-bold` from body text, list items, and secondary labels. Reserve bold for headings and key values.
- Remove `shadow-lg` from non-focal cards. Use `shadow-sm` or `shadow` for standard cards, reserving `shadow-lg` or `shadow-xl` for modals or elevated feature cards.
- Replace `border-2` with `border` on containers that do not need strong boundary definition.
- Replace saturated background colors (`bg-blue-100`) with neutral ones (`bg-gray-50`) on non-focal sections.

## Creating Emphasis with Backgrounds, Shadows, and Borders

### Background Color Emphasis

Use subtle background fills to create visual sections and elevate specific areas:

- **Hero emphasis**: `bg-gradient-to-b from-blue-50 to-white` creates a gentle gradient that lifts the hero section above the content below.
- **Feature highlight**: `bg-white shadow-sm ring-1 ring-gray-200` creates a lifted card effect that separates a featured item from siblings.
- **Callout block**: `bg-amber-50 border-l-4 border-amber-400 p-4` creates a visually distinct callout without overwhelming the page.

### Shadow Hierarchy

Use shadow depth to indicate elevation and importance:

| Level        | Class          | Use Case                                  |
|--------------|----------------|-------------------------------------------|
| Flat         | `shadow-none`  | Inline elements, subordinate cards        |
| Subtle       | `shadow-sm`    | Standard cards, form inputs               |
| Default      | `shadow`       | Elevated cards, dropdowns                 |
| Prominent    | `shadow-lg`    | Featured cards, modals, focal containers  |
| Maximum      | `shadow-xl`    | Hero cards, primary modal overlays        |

Apply only one level of strong shadow (`shadow-lg` or above) per viewport section. Multiple deep shadows cancel each other out.

### Border Treatments

Borders define boundaries and create containment. Use border weight to reinforce hierarchy:

- `ring-1 ring-gray-200` for subtle containment (preferred over `border` for cleaner aesthetics).
- `border-2 border-blue-500` for active states, selected items, or focal containers.
- `divide-y divide-gray-100` for list item separation within a group.

## Spacing Adjustments for Proximity Grouping

### Tightening Intra-Group Spacing

Bring related elements closer together to signal grouping:

| Current      | Fix          | When to Use                                         |
|--------------|--------------|-----------------------------------------------------|
| `space-y-6`  | `space-y-2`  | Label-input pairs, title-description pairs          |
| `gap-6`      | `gap-3`      | Icon-text pairs in feature lists                    |
| `space-y-4`  | `space-y-1`  | Metadata lines (date, author, category)             |
| `mb-6`       | `mb-2`       | Heading to its immediately following paragraph      |

### Widening Inter-Group Spacing

Separate unrelated groups to create clear section boundaries:

| Current      | Fix          | When to Use                                         |
|--------------|--------------|-----------------------------------------------------|
| `space-y-4`  | `space-y-10` | Between form sections                               |
| `gap-4`      | `gap-8`      | Between card groups in different categories          |
| `py-8`       | `py-16`      | Between major page sections                         |
| `mt-4`       | `mt-12`      | Before a new content block after a CTA              |

### The 2:1 Rule

Maintain at least a 2:1 ratio between inter-group and intra-group spacing. Common pairings:

- Intra `space-y-2` (8px) / Inter `space-y-6` (24px) = 3:1 ratio.
- Intra `space-y-3` (12px) / Inter `space-y-8` (32px) = 2.67:1 ratio.
- Intra `gap-4` (16px) / Inter `gap-10` (40px) = 2.5:1 ratio.

Avoid pairing values closer than 2:1 (e.g., `space-y-3` / `space-y-4`), as the visual difference becomes imperceptible.

## Above-the-Fold Optimization

### Reducing Navigation Height

Compact the top chrome to reclaim vertical space for hero content:

| Element             | Bloated Pattern                     | Compact Pattern                           |
|---------------------|-------------------------------------|-------------------------------------------|
| Navbar              | `py-6 text-lg`                      | `py-3 text-sm`                            |
| Announcement banner | `py-4 text-base`                    | `py-2 text-xs`                            |
| Breadcrumbs         | `py-4 text-base`                    | `py-2 text-xs text-gray-400`              |
| Logo                | `h-12 w-auto`                       | `h-8 w-auto`                              |

A navigation bar with `py-6` (48px padding total) plus an announcement banner with `py-4` (32px) consumes 80px before any content appears. Compacting to `py-3` and `py-2` saves 36px.

### Tightening Hero Padding

Reduce excessive hero section whitespace without eliminating breathing room:

| Current                   | Fix                        | Pixels Saved |
|---------------------------|----------------------------|--------------|
| `py-24` (96px each side)  | `pt-12 pb-16`              | ~68px        |
| `py-20` (80px each side)  | `pt-10 pb-14`              | ~36px        |
| `mt-16` (64px hero offset)| `mt-8`                     | 32px         |

Use asymmetric padding (`pt-12 pb-16` rather than `py-14`) to create slightly more space below the hero content, which gives room for a scroll cue without wasting space above.

### Content Priority Reordering

When secondary content precedes primary content, reorder the DOM or use Flexbox/Grid ordering:

- Move partner logos or social proof below the fold: relocate the component after the hero section.
- Move secondary navigation (category tabs, filter bars) below the hero and primary CTA.
- Use `order-first` or `order-last` in Flexbox to visually reorder without changing DOM structure when semantic order matters for accessibility.

### Responsive Fold Considerations

The fold height varies by device. Apply responsive adjustments:

- Use `lg:py-16 py-8` to reduce hero padding on smaller screens.
- Use `lg:text-5xl text-3xl` to scale hero headings down on mobile, preventing text wrapping that pushes content lower.
- Stack hero content vertically on mobile (`flex-col`) and verify the CTA appears within 500px of viewport top.
- Hide non-essential above-the-fold elements on mobile: `hidden lg:block` for decorative images, secondary badges, or announcement banners.
