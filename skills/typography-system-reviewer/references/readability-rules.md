# Readability Rules Reference

## Line Length (Measure)

Measure is the number of characters per line of text. It is the single most impactful readability factor for running text. Too wide and the eye loses its place returning to the next line. Too narrow and the constant line breaks disrupt reading rhythm.

### Optimal Ranges

| Content Type | Optimal Range | Ideal |
|-------------|---------------|-------|
| Body text (paragraphs) | 45-75 characters | 65 characters |
| Wide body (multi-column) | 40-60 characters | 50 characters |
| Captions and annotations | 30-50 characters | 40 characters |
| Mobile body text | 35-50 characters | 40 characters |

### Tailwind Max-Width Equivalents

| Class | Width | Approximate Characters (at 16px) |
|-------|-------|----------------------------------|
| max-w-prose | 65ch | 65 |
| max-w-sm | 384px | ~45 |
| max-w-md | 448px | ~52 |
| max-w-lg | 512px | ~60 |
| max-w-xl | 576px | ~67 |
| max-w-2xl | 672px | ~78 |
| max-w-3xl | 768px | ~90 (too wide) |
| max-w-4xl | 896px | ~105 (far too wide) |

`max-w-prose` is the preferred constraint for any paragraph text. It uses the `ch` unit, which scales correctly with font size. Fixed-pixel max-widths require recalculation when the font size changes.

### When to Apply Measure Constraints

- Apply `max-w-prose` to any `<p>` element or text block containing more than one sentence.
- Apply to article bodies, blog content, documentation text, and description fields.
- Do not apply to UI labels, table cells, navigation items, or single-line form inputs.
- For card descriptions, use `max-w-sm` or `max-w-md` depending on the card width.
- For hero subtitles, use `max-w-xl` or `max-w-2xl` to allow slightly wider lines while maintaining readability.

## Line-Height (Leading)

Line-height controls the vertical space between lines of text. Insufficient line-height makes text feel cramped and hard to scan. Excessive line-height disconnects lines and wastes vertical space.

### Rules by Text Size

| Text Size | Tailwind Class | Recommended Leading | Tailwind Leading Class |
|-----------|---------------|--------------------|-----------------------|
| 12px (text-xs) | text-xs | 1.5-1.667 | leading-normal to leading-relaxed |
| 14px (text-sm) | text-sm | 1.43-1.571 | leading-normal to leading-relaxed |
| 16px (text-base) | text-base | 1.5-1.625 | leading-normal to leading-relaxed |
| 18px (text-lg) | text-lg | 1.5-1.556 | leading-normal to leading-relaxed |
| 20px (text-xl) | text-xl | 1.3-1.4 | leading-snug to leading-normal |
| 24px (text-2xl) | text-2xl | 1.25-1.333 | leading-tight to leading-snug |
| 30px (text-3xl) | text-3xl | 1.2-1.267 | leading-tight to leading-snug |
| 36px+ (text-4xl+) | text-4xl+ | 1.1-1.222 | leading-none to leading-tight |

### Tailwind Leading Classes

| Class | Value | Best For |
|-------|-------|----------|
| leading-none | 1.0 | Display text only (single line) |
| leading-tight | 1.25 | Headings (text-2xl and above) |
| leading-snug | 1.375 | Subheadings (text-xl to text-2xl) |
| leading-normal | 1.5 | Body text default |
| leading-relaxed | 1.625 | Body text with generous spacing |
| leading-loose | 2.0 | Almost never appropriate; too airy |

### Key Principle

As text size increases, line-height ratio should decrease. Large headings at `leading-relaxed` (1.625) produce enormous gaps between lines. Small text at `leading-tight` (1.25) becomes cramped and unreadable. Match leading to size.

## Letter-Spacing (Tracking)

Letter-spacing adjustments are subtle but affect readability at size extremes.

### Tailwind Tracking Classes

| Class | Value | Use Case |
|-------|-------|----------|
| tracking-tighter | -0.05em | Large display text (48px+) only |
| tracking-tight | -0.025em | Headings (24px+) |
| tracking-normal | 0em | Body text (default, leave unset) |
| tracking-wide | 0.025em | All-caps labels, small button text |
| tracking-wider | 0.05em | All-caps headings, overlines |
| tracking-widest | 0.1em | Extreme all-caps, use sparingly |

### Guidelines

- Never apply negative tracking to body text. It reduces legibility at reading sizes.
- Apply positive tracking (`tracking-wide` or `tracking-wider`) to any `uppercase` text. All-caps text is harder to read without increased spacing because the uniform height removes word-shape cues.
- Large display headings (text-4xl and above) benefit from `tracking-tight` to visually tighten the natural looseness at large sizes.
- Never use `tracking-widest` on lowercase text. It creates an unnatural, hard-to-read appearance.
- Leave body text at default tracking. If body text feels too tight or too loose, the font choice is likely wrong rather than the tracking.

## Font Pairing

### Principles

- Limit to 2 typefaces maximum: one for headings, one for body. A single typeface for everything is also valid and simpler to maintain.
- When pairing, choose fonts with contrasting structures: a serif with a sans-serif, or a geometric sans with a humanist sans. Avoid pairing two fonts that are too similar.
- Ensure both fonts have matching x-heights so they appear visually balanced at the same size.
- Verify that both fonts include all needed weights. A heading font needs at least bold; a body font needs regular and potentially medium or semibold for emphasis.

### Common Tailwind Patterns

- `font-sans` for body + `font-serif` for headings: Classic editorial feel.
- `font-sans` for everything: Clean, modern SaaS look. Use weight and size alone for hierarchy.
- `font-mono` for code + `font-sans` for everything else: Technical documentation.

### Anti-Patterns

- Three or more typefaces on one page. Each additional font weakens the system and increases page weight.
- Using a display font for body text. Display fonts are designed for large sizes and become unreadable below 20px.
- Pairing fonts from the same classification (two geometric sans-serifs) where the difference is imperceptible to users but doubles font loading cost.

## Mobile Typography Adjustments

### Size Scaling

- Reduce heading sizes by 1-2 Tailwind steps on mobile. A desktop `text-4xl` heading should become `text-2xl` or `text-3xl` on mobile via `text-2xl md:text-4xl`.
- Body text (`text-base`) generally does not need to change across breakpoints. 16px is readable on all screen sizes.
- Avoid body text below 14px (`text-sm`) on mobile for primary content. Reserve `text-xs` (12px) for badges, timestamps, and non-essential metadata only.

### Line Length on Mobile

- On screens narrower than 640px, the viewport itself constrains measure. Add horizontal padding (`px-4` or `px-6`) to prevent text from touching screen edges.
- Do not apply `max-w-prose` on mobile if it would cause the text block to be narrower than the available width minus padding. Use responsive application: `max-w-prose` at `md:` breakpoint and above.

### Touch Target Considerations

- Text-only links and buttons should have a minimum tap target of 44x44px. If the text is `text-sm`, add padding to meet this minimum.
- Inline links within body text do not need enlarged tap targets, but ensure sufficient spacing between adjacent links.

### Vertical Rhythm

- Maintain consistent spacing between text blocks. Use Tailwind's `space-y-*` utilities on parent containers rather than ad-hoc margin on each text element.
- Heading-to-body spacing should be smaller than body-to-next-heading spacing, grouping each heading with its content. For example: `mt-8` before a heading, `mt-3` between heading and body, `mt-4` between body paragraphs.
