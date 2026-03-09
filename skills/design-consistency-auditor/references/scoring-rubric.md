# Scoring Rubric

Define how to score each audit lens and calculate the composite design debt score.

---

## Per-Lens Grading

Assign each lens one of four grades based on the number and severity of inconsistencies found.

### Clean (Score: 0)

Zero inconsistencies detected. All values follow a single coherent system.

- **Buttons**: one height per size variant, one padding per size variant, one font weight across all buttons.
- **Colors**: all color references use CSS variables or semantic Tailwind classes. Zero hardcoded hex/rgb values in component files. No near-duplicate colors.
- **Spacing**: all padding, margin, and gap values fall on the standard Tailwind scale. Same component types use identical internal spacing across all instances.
- **Border Radius**: three or fewer unique radius values in use. All values align with the shadcn/ui `--radius` variable or a clear intentional system. No size-to-radius mismatches.
- **Icons**: single icon library in use. All icons have explicit size props. Consistent stroke width. Icon sizes match adjacent text sizes.

### Minor Debt (Score: 1-3 issues | Numeric: 15)

Small deviations that are likely accidental and easy to fix in a single pass.

- **Buttons**: one or two buttons deviate from the dominant pattern. Likely a copy-paste oversight.
- **Colors**: one to three hardcoded hex values in component files, but the rest of the system uses tokens correctly.
- **Spacing**: a few instances of off-grid values (e.g., `p-5` where `p-4` or `p-6` is the norm), or one component type with inconsistent padding across two files.
- **Border Radius**: four unique radius values in use, or one minor size-to-radius mismatch.
- **Icons**: one or two icons missing explicit size props, or a single instance of a secondary icon library import.

### Major Debt (Score: 4-10 issues | Numeric: 50)

Pattern fragmentation is visible to end users. Requires a coordinated cleanup effort.

- **Buttons**: three or more distinct height/padding combinations for the same logical size. Custom button styles outside the variant system.
- **Colors**: four to ten hardcoded values. Multiple near-duplicate colors in active use. Some semantic misuse.
- **Spacing**: widespread use of arbitrary spacing values. Same component types differ by two or more spacing steps across instances (e.g., `p-3` vs `p-6` on cards).
- **Border Radius**: five or more unique radius values. Stylistic clashes between pill and sharp elements without clear hierarchy.
- **Icons**: two icon libraries in active use. Multiple stroke widths. Several icons with no explicit sizing.

### Critical (Score: 11+ issues or semantic misuse | Numeric: 100)

No coherent system exists for this lens, or misuse creates user-facing confusion.

- **Buttons**: no discernible button size system. Inline styles override component variants. Five or more unique height/padding combinations.
- **Colors**: more than ten hardcoded values. Five or more near-duplicate color pairs. Semantic misuse in critical UI (e.g., red used for primary actions, green used for destructive actions).
- **Spacing**: no consistent spacing rhythm. Arbitrary values outnumber scale values. Component spacing varies wildly between files.
- **Border Radius**: six or more unique radius values with no relationship to element size. Inline `border-radius` overrides in multiple components.
- **Icons**: three or more icon libraries. No consistent sizing. Mixed stroke widths within the same view.

---

## Numeric Score Mapping

Convert each lens grade to a numeric value:

| Grade | Numeric Score |
|---|---|
| Clean | 0 |
| Minor Debt | 15 |
| Major Debt | 50 |
| Critical | 100 |

For finer granularity within a grade, interpolate based on issue count:

- **Minor Debt**: 1 issue = 10, 2 issues = 15, 3 issues = 20
- **Major Debt**: 4 issues = 35, 7 issues = 50, 10 issues = 65
- **Critical**: 11 issues = 75, 15 issues = 85, 20+ issues = 100

---

## Severity Weights

Not all lenses carry equal impact on overall design quality. Apply these weights when calculating the composite score:

| Lens | Weight | Rationale |
|---|---|---|
| Color Token Consistency | 30% | Color is the most immediately visible attribute. Inconsistent colors erode brand trust and confuse semantic meaning. |
| Button Consistency | 25% | Buttons are the primary interactive elements. Inconsistent sizing and styling directly impacts perceived quality and usability. |
| Spacing Scale Consistency | 20% | Spacing establishes visual rhythm. Inconsistent spacing makes layouts feel unpolished, though individual deviations are less noticeable than color or button issues. |
| Border Radius Consistency | 15% | Radius contributes to design language cohesion. Inconsistencies are noticeable but less impactful than color or spacing drift. |
| Icon Size Consistency | 10% | Icons are supporting elements. Size inconsistencies matter but are the least likely to cause user confusion on their own. |

---

## Composite Score Calculation

Compute the final design debt score as a weighted sum:

```
Design Debt Score = (Color Score * 0.30)
                  + (Button Score * 0.25)
                  + (Spacing Score * 0.20)
                  + (Radius Score * 0.15)
                  + (Icon Score * 0.10)
```

The result is a value from 0 to 100.

### Score Interpretation

| Score Range | Interpretation |
|---|---|
| 0-10 | Excellent. The design system is well-maintained with minimal drift. |
| 11-25 | Good. A few minor inconsistencies exist but the system is fundamentally sound. A quick cleanup pass resolves most issues. |
| 26-45 | Moderate debt. Visible inconsistencies exist across multiple lenses. Dedicate a focused session to address the highest-weight lenses first. |
| 46-65 | Significant debt. The codebase has drifted substantially from any coherent system. Prioritize establishing or reinstating design tokens before adding new features. |
| 66-85 | High debt. Multiple lenses score Major or Critical. Consider a design system reset: define canonical values, update the shadcn/ui theme layer, and refactor all components in a single coordinated effort. |
| 86-100 | Critical debt. No coherent design system is in effect. The UI likely feels inconsistent to end users. Treat design system establishment as a blocking priority. |

---

## Example Scores

### Example A: Well-maintained shadcn/ui project

| Lens | Grade | Numeric | Weighted |
|---|---|---|---|
| Colors | Clean | 0 | 0.0 |
| Buttons | Minor Debt | 15 | 3.75 |
| Spacing | Clean | 0 | 0.0 |
| Radius | Clean | 0 | 0.0 |
| Icons | Minor Debt | 10 | 1.0 |
| **Total** | | | **4.75** |

Interpretation: Excellent. Two minor issues to clean up.

### Example B: Vibe-coded MVP after 3 months

| Lens | Grade | Numeric | Weighted |
|---|---|---|---|
| Colors | Major Debt | 50 | 15.0 |
| Buttons | Major Debt | 50 | 12.5 |
| Spacing | Minor Debt | 20 | 4.0 |
| Radius | Major Debt | 35 | 5.25 |
| Icons | Critical | 75 | 7.5 |
| **Total** | | | **44.25** |

Interpretation: Moderate debt. Focus on color token consolidation and button variant standardization first.

### Example C: Rapid prototype with no design system

| Lens | Grade | Numeric | Weighted |
|---|---|---|---|
| Colors | Critical | 100 | 30.0 |
| Buttons | Critical | 85 | 21.25 |
| Spacing | Major Debt | 65 | 13.0 |
| Radius | Critical | 80 | 12.0 |
| Icons | Critical | 90 | 9.0 |
| **Total** | | | **85.25** |

Interpretation: High debt. Establish a design token system before continuing feature development.

---

## Priority Ordering for Fixes

When presenting fix recommendations, order by weighted impact:

1. **Color fixes** — consolidate hardcoded values into CSS variables. Resolve semantic misuse immediately.
2. **Button fixes** — standardize on the shadcn/ui variant system. Remove inline overrides.
3. **Spacing fixes** — replace arbitrary values with scale values. Normalize cross-component spacing.
4. **Radius fixes** — reduce to three or fewer radius values. Align with `--radius` variable.
5. **Icon fixes** — standardize on one library. Add explicit size props to all icon usages.
