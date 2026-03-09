# Modular Type Scales Reference

## What Is a Modular Scale

A modular type scale generates font sizes by repeatedly multiplying a base size by a constant ratio. Starting from a base (typically 16px), each step up multiplies by the ratio, and each step down divides by it. This produces a harmonious set of sizes where every value has a mathematical relationship to every other value.

Formula: `size = base * ratio^n` where n is the scale step (positive for larger, negative for smaller).

## Standard Scales with Computed Sizes

All values below use a 16px base. Sizes are rounded to the nearest pixel.

### Major Second (1.125)

Tight, compact scale. Best for data-dense dashboards and admin interfaces where space is constrained.

| Step | Pixels | Rem | Nearest Tailwind Class |
|------|--------|-----|----------------------|
| -2 | 13px | 0.79rem | text-xs (12px) |
| -1 | 14px | 0.89rem | text-sm (14px) |
| 0 | 16px | 1rem | text-base (16px) |
| 1 | 18px | 1.125rem | text-lg (18px) |
| 2 | 20px | 1.266rem | text-xl (20px) |
| 3 | 23px | 1.424rem | text-[23px] |
| 4 | 26px | 1.602rem | text-2xl (24px) |
| 5 | 29px | 1.802rem | text-3xl (30px) |

### Minor Third (1.2)

Versatile, general-purpose scale. Works well for SaaS products, dashboards with moderate content density, and internal tools.

| Step | Pixels | Rem | Nearest Tailwind Class |
|------|--------|-----|----------------------|
| -2 | 11px | 0.694rem | text-[11px] |
| -1 | 13px | 0.833rem | text-xs (12px) |
| 0 | 16px | 1rem | text-base (16px) |
| 1 | 19px | 1.2rem | text-lg (18px) |
| 2 | 23px | 1.44rem | text-[23px] |
| 3 | 28px | 1.728rem | text-3xl (30px) |
| 4 | 33px | 2.074rem | text-[33px] |
| 5 | 40px | 2.488rem | text-[40px] |

### Major Third (1.25)

Balanced scale with clear size differentiation. Suitable for content-forward applications, editorial layouts, and marketing dashboards.

| Step | Pixels | Rem | Nearest Tailwind Class |
|------|--------|-----|----------------------|
| -2 | 10px | 0.64rem | text-[10px] |
| -1 | 13px | 0.8rem | text-xs (12px) |
| 0 | 16px | 1rem | text-base (16px) |
| 1 | 20px | 1.25rem | text-xl (20px) |
| 2 | 25px | 1.563rem | text-2xl (24px) |
| 3 | 31px | 1.953rem | text-3xl (30px) |
| 4 | 39px | 2.441rem | text-[39px] |
| 5 | 49px | 3.052rem | text-5xl (48px) |

### Perfect Fourth (1.333)

Expressive scale with strong contrast between levels. Ideal for marketing sites, landing pages, and content with clear headline hierarchy.

| Step | Pixels | Rem | Nearest Tailwind Class |
|------|--------|-----|----------------------|
| -2 | 9px | 0.563rem | text-[9px] |
| -1 | 12px | 0.75rem | text-xs (12px) |
| 0 | 16px | 1rem | text-base (16px) |
| 1 | 21px | 1.333rem | text-xl (20px) |
| 2 | 28px | 1.777rem | text-3xl (30px) |
| 3 | 38px | 2.369rem | text-[38px] |
| 4 | 50px | 3.157rem | text-5xl (48px) |
| 5 | 67px | 4.209rem | text-[67px] |

### Perfect Fifth (1.5)

Dramatic scale with very high contrast. Use only for hero-driven marketing pages or single-heading layouts. Not suitable for UIs with multiple heading levels.

| Step | Pixels | Rem | Nearest Tailwind Class |
|------|--------|-----|----------------------|
| -2 | 7px | 0.444rem | text-[7px] |
| -1 | 11px | 0.667rem | text-[11px] |
| 0 | 16px | 1rem | text-base (16px) |
| 1 | 24px | 1.5rem | text-2xl (24px) |
| 2 | 36px | 2.25rem | text-4xl (36px) |
| 3 | 54px | 3.375rem | text-[54px] |
| 4 | 81px | 5.063rem | text-[81px] |

## Tailwind Text Class to Pixel Mapping

| Class | Size | Rem |
|-------|------|-----|
| text-xs | 12px | 0.75rem |
| text-sm | 14px | 0.875rem |
| text-base | 16px | 1rem |
| text-lg | 18px | 1.125rem |
| text-xl | 20px | 1.25rem |
| text-2xl | 24px | 1.5rem |
| text-3xl | 30px | 1.875rem |
| text-4xl | 36px | 2.25rem |
| text-5xl | 48px | 3rem |
| text-6xl | 60px | 3.75rem |
| text-7xl | 72px | 4.5rem |
| text-8xl | 96px | 6rem |
| text-9xl | 128px | 8rem |

Note: Tailwind's default text classes do not follow any single modular scale. The jumps between sizes are irregular (12 to 14 is +2, 14 to 16 is +2, 16 to 18 is +2, 18 to 20 is +2, 20 to 24 is +4, 24 to 30 is +6). This means using every available Tailwind class does not produce a coherent scale. Select a subset that matches a target ratio.

## Detecting the Closest Scale

To determine which scale the current codebase most closely follows:

1. Collect all unique font sizes in use, sorted ascending.
2. Compute the ratio between each consecutive pair: `ratio = larger / smaller`.
3. Calculate the average ratio and the standard deviation.
4. Compare the average ratio against the standard scales. The closest match is the one with the smallest absolute difference.
5. Check the standard deviation. A low deviation (< 0.1) indicates consistent scale usage. A high deviation (> 0.2) indicates no coherent scale.
6. For each size, compute the nearest ideal size on the matched scale and report the deviation in pixels and percentage.

Sizes that deviate more than 10% from their nearest scale step are candidates for adjustment.

## Recommended Scales by UI Type

**Data-dense dashboards and admin panels:** Major Second (1.125) or Minor Third (1.2). Tight scales preserve vertical space and allow more heading levels without sizes becoming too large.

**SaaS products and web applications:** Minor Third (1.2) or Major Third (1.25). Provide enough contrast for clear hierarchy without dominating the interface.

**Marketing and landing pages:** Perfect Fourth (1.333) or Major Third (1.25). Expressive scales create visual impact for hero sections and calls to action.

**Mobile-first applications:** Major Third (1.25). Provides clear hierarchy on small screens without requiring excessively large headings.

**Documentation and long-form content:** Minor Third (1.2). Keeps heading sizes modest to avoid disrupting reading flow.

**E-commerce product pages:** Major Third (1.25). Balances product titles, prices, and description text with clear visual weight.

## Common Type Scale Anti-Patterns

### The "Use Every Class" Pattern
Using `text-xs`, `text-sm`, `text-base`, `text-lg`, `text-xl`, `text-2xl`, and `text-3xl` all on one page. Tailwind's default sizes do not form a scale, so using them all creates visual noise. Select 3-5 sizes from the available classes that approximate a chosen ratio.

### The "Arbitrary Value Creep" Pattern
Starting with standard classes, then adding `text-[13px]`, `text-[15px]`, `text-[17px]` to fill perceived gaps. Each arbitrary value weakens the system. If the standard sizes feel wrong, switch to a different scale rather than patching individual sizes.

### The "Pixel Perfect Mockup" Pattern
Translating every Figma text layer's exact pixel size into `text-[Npx]` classes. Design tools do not enforce scales either; map each design size to the nearest scale step instead of reproducing it exactly.

### The "Component Island" Pattern
Each component choosing its own sizes independently, leading to 3-4 different "body text" sizes across the app. Establish scale tokens (e.g., `text-body`, `text-heading`, `text-caption` via Tailwind theme extension) and use them everywhere.

### The "Bold Everything" Pattern
Using `font-bold` on body text, labels, and captions to create emphasis, destroying the weight hierarchy. When everything is bold, nothing stands out. Reserve bold for headings and true emphasis.

### The "Missing Middle" Pattern
Using `text-sm` and `text-2xl` with nothing in between. This creates a jarring jump between body and heading text. A scale should have at least one intermediate step.
