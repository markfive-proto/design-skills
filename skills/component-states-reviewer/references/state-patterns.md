# State Patterns — Tailwind CSS Reference

Canonical Tailwind patterns for implementing each of the 9 interactive states. Use these patterns as the baseline when auditing components and suggesting fixes.

## Hover Patterns

Apply hover feedback to every clickable element. Combine multiple hover utilities for richer feedback.

### Background shifts

- `hover:bg-gray-100` — Subtle lightening for light-theme surfaces
- `hover:bg-gray-800` — Subtle darkening for dark-theme surfaces
- `hover:bg-primary/90` — Slight opacity reduction on filled buttons
- `hover:bg-accent` — Switch to accent color on hover

### Text color shifts

- `hover:text-primary` — Highlight text links on hover
- `hover:text-gray-900` — Darken muted text on hover
- `hover:underline` — Classic link underline on hover

### Shadow elevation

- `hover:shadow-md` — Lift cards and containers on hover
- `hover:shadow-lg` — Stronger lift for primary actions
- `hover:-translate-y-0.5` — Combine with shadow for physical lift effect

### Scale transforms

- `hover:scale-105` — Subtle zoom for image thumbnails and avatars
- `hover:scale-[1.02]` — Very subtle zoom for cards

### Border changes

- `hover:border-primary` — Highlight input borders on hover
- `hover:ring-2 hover:ring-primary/20` — Soft ring glow on hover

## Focus Patterns

Ensure every interactive element has a visible focus indicator. Prefer `focus-visible:` to avoid showing rings on mouse clicks while still supporting keyboard navigation.

### Ring-based focus (recommended)

- `focus-visible:ring-2 focus-visible:ring-primary focus-visible:ring-offset-2` — Standard visible focus ring with offset
- `focus-visible:ring-2 focus-visible:ring-blue-500 focus-visible:ring-offset-2` — Blue ring variant
- `focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-background` — Shadcn/ui-compatible ring using CSS variables

### Outline-based focus

- `focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-primary` — Outline variant for elements where ring does not render well
- `focus:outline-none focus-visible:ring-2` — Remove default outline, replace with ring only on keyboard focus

### Input-specific focus

- `focus:border-primary focus:ring-1 focus:ring-primary` — Border highlight plus subtle ring for text inputs
- `focus:ring-2 focus:ring-primary/20 focus:border-primary` — Soft glow ring for inputs

### Important rules

- Never use `outline-none` or `outline-0` without providing an alternative focus indicator
- Always test focus visibility against the component's background color
- Use `focus-visible:` instead of `focus:` for buttons and links to avoid showing rings on click
- Use `focus:` (not `focus-visible:`) for form inputs, as they should always show focus state

## Active/Pressed Patterns

Provide immediate tactile feedback on click or tap. These classes apply only during the press duration.

### Scale-down (recommended)

- `active:scale-95` — Standard press-down effect for buttons
- `active:scale-[0.98]` — Subtle press for larger elements like cards

### Background darken

- `active:bg-primary/80` — Darken filled button background on press
- `active:bg-gray-200` — Darken surface on press for ghost buttons

### Combined press effect

- `active:scale-95 active:bg-primary/80` — Scale plus darken for strong tactile feel
- `active:translate-y-px active:shadow-sm` — Push down with reduced shadow for physical depth

## Disabled Patterns

Communicate non-interactivity clearly. Apply to buttons, inputs, links, and custom controls.

### Opacity reduction

- `disabled:opacity-50` — Standard half-opacity for disabled elements
- `disabled:opacity-40` — Slightly more faded for subtle controls

### Cursor feedback

- `disabled:cursor-not-allowed` — Show not-allowed cursor on hover
- `disabled:pointer-events-none` — Prevent all interaction (use when also handling via JS)

### Combined disabled state

- `disabled:opacity-50 disabled:cursor-not-allowed` — Standard disabled pattern
- `disabled:opacity-50 disabled:cursor-not-allowed disabled:hover:bg-transparent` — Prevent hover effects from firing on disabled elements

### Aria-disabled handling

For components that use `aria-disabled` instead of the native `disabled` attribute:
- `aria-disabled:opacity-50 aria-disabled:cursor-not-allowed aria-disabled:pointer-events-none`

## Loading Patterns

### Skeleton loaders (preserve layout)

Use skeletons when the shape and size of the content is known. Skeletons prevent layout shift.

- `animate-pulse bg-gray-200 rounded` — Basic skeleton block
- `animate-pulse bg-muted rounded-md` — Shadcn/ui-compatible skeleton
- `h-4 w-3/4 animate-pulse bg-gray-200 rounded` — Text line skeleton
- `h-10 w-full animate-pulse bg-gray-200 rounded-md` — Input skeleton
- `h-40 w-full animate-pulse bg-gray-200 rounded-lg` — Card skeleton
- `size-10 animate-pulse bg-gray-200 rounded-full` — Avatar skeleton

### Spinner indicators (for actions)

Use spinners for button actions and small inline operations where layout shape is not predictable.

- `animate-spin h-4 w-4 border-2 border-current border-t-transparent rounded-full` — Inline CSS spinner
- `animate-spin` applied to a spinner SVG icon (e.g., Lucide `Loader2`)

### Button loading pattern

Combine a spinner with disabled state and text change:
- Add `disabled` attribute to prevent re-clicks
- Replace button text with spinner + "Loading..." or keep original text with spinner prepended
- Apply `disabled:opacity-70` (slightly higher opacity than standard disabled to indicate active processing)
- Set a fixed `min-w-*` to prevent button width from changing when text changes

### Page-level loading

- Full-page skeleton composed of header skeleton + content area skeletons
- Avoid single centered spinner for page loads — it causes jarring layout shift when content arrives

## Error State Patterns

### Color palette

- `text-destructive` / `text-red-500` — Error text color
- `bg-destructive/10` / `bg-red-50` — Error background tint
- `border-destructive` / `border-red-500` — Error border color
- `ring-destructive` / `ring-red-500` — Error ring indicator

### Form input error

- `border-destructive focus:ring-destructive` — Red border and ring on invalid input
- Pair with a `<p>` element below the input: `text-sm text-destructive mt-1` for the error message
- Add `aria-invalid="true"` and `aria-describedby` pointing to the error message element

### Inline error alerts

- `bg-destructive/10 text-destructive border border-destructive/20 rounded-md p-4` — Error alert box
- Include an error icon (e.g., `AlertCircle`) at the start of the message

### API error fallback

- Center an error message with a retry button
- Pattern: icon + heading + description + retry CTA
- `flex flex-col items-center justify-center gap-4 p-8 text-center`

## Success State Patterns

### Color palette

- `text-green-600` / `text-emerald-600` — Success text
- `bg-green-50` / `bg-emerald-50` — Success background tint
- `border-green-500` / `border-emerald-500` — Success border

### Inline success feedback

- `bg-green-50 text-green-800 border border-green-200 rounded-md p-4` — Success alert box
- Include a check icon (`CheckCircle`) at the start

### Toast/notification success

- Use the application's toast system with a `success` variant
- Ensure toasts auto-dismiss after 3-5 seconds
- Include a brief message confirming the specific action: "Changes saved" not just "Success"

### Form submission success

- Replace the form with a success message, or
- Show an inline success banner above/below the form, or
- Redirect to the next logical page with a success toast

## Empty State Patterns

### Layout structure

- `flex flex-col items-center justify-center gap-4 p-12 text-center` — Centered empty state container
- Include: illustration or icon + heading + description + CTA button

### Content guidance

- Heading: explain what will appear here (e.g., "No projects yet")
- Description: explain how to populate (e.g., "Create your first project to get started")
- CTA: primary action button to add content

### Visual elements

- `text-muted-foreground` — Muted description text
- `size-12 text-muted-foreground/50` — Large muted icon
- Use a relevant illustration if the design system provides one

### Table/list empty state

- Span the full width of the table or list container
- `py-12` for generous vertical padding
- Maintain table headers above the empty state to preserve context

## Transition Patterns

Apply transitions to smooth state changes. Without transitions, state changes snap abruptly.

### Color transitions

- `transition-colors duration-150` — Fast color transition for hover/focus on buttons and links
- `transition-colors duration-200` — Slightly slower for larger surfaces

### All-property transitions

- `transition-all duration-200` — Animate all changing properties (use sparingly, can be expensive)
- `transition-all duration-150 ease-in-out` — Standard all-property transition

### Transform transitions

- `transition-transform duration-150` — For scale and translate changes
- `transition-transform duration-200 ease-out` — Smooth ease-out for lifts and presses

### Shadow transitions

- `transition-shadow duration-200` — For shadow elevation changes on cards

### Easing

- `ease-in-out` — Standard easing for most interactions
- `ease-out` — Preferred for elements entering view or expanding
- `ease-in` — Preferred for elements exiting view or collapsing

### Combined transition pattern for buttons

- `transition-all duration-150 ease-in-out hover:bg-primary/90 active:scale-95 focus-visible:ring-2`
- Apply `transition-*` alongside state modifiers so changes animate smoothly
