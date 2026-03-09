---
name: component-states-reviewer
description: This skill should be used when the user asks to "review component states", "add loading states", "missing hover states", "empty state design", "check interactive states", "state coverage audit", or mentions missing visual states, incomplete interaction feedback, or components that feel broken when loading or empty. Audits default, hover, active, focus, disabled, loading, error, success, and empty states across all interactive components.
---

# Component States Reviewer

## Purpose

Audit all interactive components in a codebase for complete state coverage. Identify missing visual states that cause components to feel broken, unresponsive, or inaccessible. Produce a prioritized list of gaps with concrete implementation suggestions using Tailwind CSS.

Vibe-coded projects almost always ship with incomplete state coverage. Buttons lack loading indicators, forms swallow errors silently, empty pages show blank white screens, and keyboard users cannot see where focus sits. This skill systematically finds every gap.

## The 9 Interactive States

Every interactive component can exist in up to nine distinct visual states. Audit each component against all nine.

### 1. Default

The base visual state. Every component must have a clear, intentional default appearance. Check that the default is not just "unstyled browser chrome." Verify background colors, text colors, border styles, padding, and font sizing are all explicitly set. The default state is the anchor point from which all other states diverge — if it is unclear, every other state becomes ambiguous.

### 2. Hover

Mouse-over feedback indicating an element is interactive. Search for `hover:` Tailwind classes on all clickable and tappable elements. Verify that hover changes are perceptible but not jarring — a subtle background shift, underline, shadow elevation, or slight scale increase. Elements that are interactive but lack hover feedback feel dead to mouse users. Check buttons, links, cards with `onClick`, dropdown triggers, icon buttons, tabs, and navigation items.

### 3. Active/Pressed

Click or tap feedback confirming the user's action registered. Search for `active:` Tailwind classes. This state is one of the most commonly missing in vibe-coded projects because AI generators rarely add it. A slight scale-down (`active:scale-95`) or darker background (`active:bg-*`) on press provides essential tactile feedback. Without it, fast clicks feel uncertain — did the click register or not?

### 4. Focus

Keyboard navigation indicator showing which element currently has focus. Search for `focus:` and `focus-visible:` Tailwind classes. This state is critical for accessibility and is a WCAG 2.1 AA requirement. Verify that focus rings are visible against the component's background, that custom focus styles do not remove the outline without replacing it, and that `focus-visible:` is used where appropriate to avoid showing focus rings on mouse clicks. Check every interactive element: buttons, links, inputs, selects, textareas, checkboxes, radio buttons, and custom controls.

### 5. Disabled

Greyed-out, non-interactive appearance. Search for `disabled:` Tailwind classes and `aria-disabled` attribute handling. Verify that disabled elements have reduced opacity (`disabled:opacity-50`), a `not-allowed` cursor (`disabled:cursor-not-allowed`), and that pointer events are suppressed. Check that disabled buttons inside forms prevent submission, that disabled inputs do not accept keyboard input, and that the visual distinction between disabled and default is obvious.

### 6. Loading

Data fetching or processing indicator. Search for skeleton loaders, spinner components, `animate-pulse`, `animate-spin`, and loading boolean props. This is the most impactful missing state in typical vibe code. Without loading indicators, the UI appears frozen or broken during network requests. Evaluate whether loading states preserve layout (skeleton approach) or cause layout shift (spinner replacing content). Prefer skeletons for content areas and spinners for action buttons. Check page-level loading, component-level loading, and inline action loading (button spinners).

### 7. Error

Something-went-wrong feedback. Search for error boundary components, form validation display, API error handling in data fetching hooks, toast/notification error variants, and inline error messages. Verify that error states are visually distinct from default states — typically using red/destructive color palettes. Check that errors are communicated both visually and with text (not color alone, for colorblind accessibility). Audit form inputs for validation error messages below the field, API call wrappers for error fallback UI, and page-level error boundaries for crash recovery.

### 8. Success

Action-completed feedback confirming operations succeeded. Search for success toasts, inline success messages, check mark icons, green color variants, and transition animations after form submissions. Without success feedback, users wonder whether their action worked and may retry, causing duplicate submissions. Check form submissions, save operations, delete confirmations, copy-to-clipboard actions, and async operations that resolve.

### 9. Empty

No-data-available state. Search for empty state components, placeholder illustrations, "No results" messages, and call-to-action elements to populate content. Empty states are the first thing new users see and are critical for onboarding. Verify that lists, tables, dashboards, search results, and filtered views all have intentional empty state designs rather than blank white space. Good empty states explain what will appear, why it is empty, and offer a CTA to take action.

## Audit Process

### Step 1: Identify All Interactive Components

Scan the codebase for all interactive elements. Search for:
- Button components and `<button>` elements
- Link components and `<a>` elements with click handlers
- Form inputs: `<input>`, `<select>`, `<textarea>`, checkboxes, radio buttons
- Cards, rows, or containers with `onClick` handlers
- Custom interactive components: dropdowns, modals, tooltips, accordions, tabs
- Forms as composite interactive units

Build a complete inventory before proceeding.

### Step 2: Check State Coverage Per Component

For each component identified in Step 1, determine which of the 9 states are implemented. Read the component source code. Check for Tailwind state modifier classes (`hover:`, `active:`, `focus:`, `disabled:`). Check for conditional rendering based on loading, error, or empty data states. Check for success feedback after mutations or submissions.

### Step 3: Build a State Coverage Matrix

Construct a matrix with components as rows and the 9 states as columns. Mark each cell as one of:
- **Covered** — The state is implemented and visually distinct
- **Partial** — The state exists but is incomplete (e.g., hover color change but no transition)
- **Missing** — The state is not implemented at all
- **N/A** — The state does not apply to this component type

Present this matrix in the output for quick scanning.

### Step 4: Evaluate State Quality

Beyond presence/absence, evaluate the quality of implemented states:

- **Visual distinction**: Are all states clearly distinguishable from each other? Place hover, active, and default side by side — can a user tell them apart?
- **Layout stability**: Do loading states use skeletons that preserve content dimensions, or do they use spinners that cause layout shift when content loads?
- **Error/warning differentiation**: Are error states (red/destructive) visually distinct from warning states (yellow/amber)? Mixing these causes user confusion.
- **Transition smoothness**: Do state changes use `transition-*` classes for fluid movement between states, or do they snap abruptly? Check for `transition-colors`, `transition-all`, `transition-transform` paired with `duration-*` and `ease-*` classes.
- **Consistency**: Do similar components use the same state patterns? A hover that elevates shadow on one card but changes background on another creates incoherence.

### Step 5: Rate and Prioritize

Calculate an overall state coverage percentage. Prioritize missing states by user impact using the priority guide below. Generate specific implementation suggestions with Tailwind class recommendations for each gap.

## State Priority Guide

Use this priority framework to order recommendations by impact.

### P0 — Critical (Fix Immediately)

- **Missing loading states**: Without loading indicators, the UI appears broken during any network latency. Users abandon or rage-click. Every data fetch and mutation needs a loading state.
- **Missing error states**: Swallowed errors leave users stranded with no feedback and no recovery path. Every API call, form submission, and async operation needs error handling with visible feedback.
- **Missing focus states**: Without visible focus indicators, keyboard and assistive technology users cannot navigate the interface at all. This is an accessibility violation and potential legal liability.

### P1 — High (Fix Before Launch)

- **Missing empty states**: Blank screens confuse users and make new-user onboarding feel broken. Every list, table, and data-driven view needs an empty state.
- **Missing disabled states**: Without disabled styling, users cannot tell which actions are available. Form buttons that appear clickable but do nothing erode trust.

### P2 — Medium (Fix Soon)

- **Missing hover/active feedback**: Lack of hover and press feedback makes interactive elements feel dead. Users hesitate because they cannot confirm an element is clickable.
- **Missing success feedback**: Without confirmation, users retry actions, causing duplicate submissions and data corruption.

### P3 — Low (Polish Pass)

- **Missing transition animations**: Abrupt state snaps feel jarring but do not block functionality. Add `transition-colors duration-150` or `transition-all duration-200` for polish.

## Output Format

Structure the audit output as follows:

1. **Component Inventory**: List of all interactive components found, grouped by type (buttons, inputs, cards, etc.)
2. **State Coverage Matrix**: Table showing each component against each state with Covered/Partial/Missing/N/A markers
3. **Overall Coverage Score**: Percentage of applicable states that are covered
4. **Priority Findings**: Missing states grouped by P0/P1/P2/P3 with specific file locations and line numbers
5. **Implementation Suggestions**: For each missing state, provide the recommended Tailwind classes and a brief code pattern to follow

Always begin by reading the codebase structure and identifying component files before starting the audit. Use the references in this skill for Tailwind patterns and component-specific checklists.
