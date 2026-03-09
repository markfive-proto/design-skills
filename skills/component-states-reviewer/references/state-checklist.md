# State Checklist by Component Type

Quick-reference checklist for auditing state coverage. For each component type, states are marked as **Required** (must have before launch) or **Nice-to-have** (polish pass).

## Buttons

### Primary / Secondary / Destructive Buttons

- [ ] **Default** — Required. Clear background, text color, padding, border-radius.
- [ ] **Hover** — Required. Background shift or shadow elevation. Apply `hover:bg-*`.
- [ ] **Active/Pressed** — Nice-to-have. Scale-down or darken. Apply `active:scale-95`.
- [ ] **Focus** — Required. Visible ring on keyboard navigation. Apply `focus-visible:ring-2 focus-visible:ring-offset-2`.
- [ ] **Disabled** — Required. Reduced opacity and not-allowed cursor. Apply `disabled:opacity-50 disabled:cursor-not-allowed`.
- [ ] **Loading** — Required. Spinner icon replaces or prepends text. Disable the button during loading. Maintain button width with `min-w-*`.
- [ ] **Transition** — Nice-to-have. Apply `transition-all duration-150` for smooth state changes.

### Icon Buttons

- [ ] **Default** — Required. Clear icon color and hit area (minimum 40x40px touch target).
- [ ] **Hover** — Required. Background tint or icon color shift.
- [ ] **Focus** — Required. Focus ring visible around the button boundary.
- [ ] **Disabled** — Required. Faded icon with not-allowed cursor.
- [ ] **Loading** — Nice-to-have. Replace icon with spinner of the same size.
- [ ] **Tooltip** — Nice-to-have. Accessible label on hover/focus for icon-only buttons.

## Form Inputs

### Text Inputs / Textareas

- [ ] **Default** — Required. Border, background, padding, placeholder text color.
- [ ] **Hover** — Nice-to-have. Border color darkens slightly.
- [ ] **Focus** — Required. Border color change plus ring. Apply `focus:border-primary focus:ring-1 focus:ring-primary`.
- [ ] **Disabled** — Required. Reduced opacity, not-allowed cursor, non-editable.
- [ ] **Error** — Required. Red border, error message below the field. Apply `border-destructive`. Add `aria-invalid="true"`.
- [ ] **Success** — Nice-to-have. Green border or check icon after validation passes.
- [ ] **Placeholder** — Required. Muted placeholder text with `placeholder:text-muted-foreground`.
- [ ] **Read-only** — Nice-to-have. Visually distinct from disabled (selectable but non-editable).

### Select / Dropdown

- [ ] **Default** — Required. Styled select trigger with chevron indicator.
- [ ] **Focus** — Required. Ring and border highlight on the trigger.
- [ ] **Disabled** — Required. Faded with not-allowed cursor.
- [ ] **Error** — Required. Red border with error message.
- [ ] **Loading** — Nice-to-have. Skeleton or spinner while options load asynchronously.
- [ ] **Empty options** — Nice-to-have. "No options available" message inside the dropdown.

### Checkboxes / Radio Buttons

- [ ] **Default (unchecked)** — Required. Clear border and background.
- [ ] **Checked** — Required. Fill color, check mark, or dot indicator.
- [ ] **Focus** — Required. Ring around the control.
- [ ] **Disabled** — Required. Faded appearance for both checked and unchecked states.
- [ ] **Error** — Nice-to-have. Red border when part of a required group with no selection.

## Cards

### Clickable Cards (with onClick or link wrapper)

- [ ] **Default** — Required. Border, shadow, padding, content layout.
- [ ] **Hover** — Required. Shadow elevation or border color change. Apply `hover:shadow-md` or `hover:border-primary`.
- [ ] **Active/Pressed** — Nice-to-have. Slight scale-down. Apply `active:scale-[0.98]`.
- [ ] **Focus** — Required (if focusable). Ring around card boundary.
- [ ] **Loading** — Required. Skeleton preserving card dimensions — skeleton header, skeleton text lines, skeleton image.
- [ ] **Empty** — Nice-to-have. Placeholder card with dashed border and add-content CTA.
- [ ] **Transition** — Nice-to-have. Apply `transition-shadow duration-200` for smooth hover.

### Static Cards (display only)

- [ ] **Default** — Required. Clear visual hierarchy of card content.
- [ ] **Loading** — Required. Skeleton matching the card layout.
- [ ] **Empty** — Nice-to-have. Message when card data is unavailable.

## Tables

- [ ] **Default** — Required. Header row styling, alternating row colors or borders.
- [ ] **Row hover** — Nice-to-have. Subtle background highlight on row hover for readability.
- [ ] **Loading** — Required. Skeleton rows matching column widths. Show 3-5 skeleton rows to suggest content structure.
- [ ] **Empty** — Required. Full-width centered message with CTA. Maintain table headers above the empty state.
- [ ] **Error** — Required. Error message with retry button replacing table body.
- [ ] **Sorting active** — Nice-to-have. Visual indicator on the active sort column header.
- [ ] **Row selected** — Nice-to-have (if selectable). Background highlight on selected rows.

## Modals / Dialogs

- [ ] **Default open** — Required. Overlay backdrop, centered panel, close button.
- [ ] **Loading content** — Required. Skeleton or spinner inside the modal body while data fetches. Keep modal frame visible.
- [ ] **Error content** — Required. Error message with retry inside the modal body. Do not close the modal on error.
- [ ] **Success and close** — Nice-to-have. Brief success message before auto-closing, or redirect after action completes.
- [ ] **Focus trap** — Required. Keyboard focus must stay inside the modal while open. First focusable element receives focus on open. Focus returns to trigger on close.

## Navigation

### Nav Links / Menu Items

- [ ] **Default** — Required. Standard text color and weight.
- [ ] **Hover** — Required. Background tint or text color shift. Apply `hover:bg-accent hover:text-accent-foreground`.
- [ ] **Active/Current** — Required. Distinct style for the currently active route — bold text, background highlight, or left-border indicator.
- [ ] **Focus** — Required. Visible focus indicator for keyboard navigation through menu items.
- [ ] **Disabled** — Nice-to-have. Faded style for nav items that are visible but not yet accessible (e.g., locked features).

### Tabs

- [ ] **Default (inactive)** — Required. Muted text, no bottom border.
- [ ] **Active** — Required. Bold or primary-colored text with bottom border indicator.
- [ ] **Hover** — Required. Subtle background or text color shift on inactive tabs.
- [ ] **Focus** — Required. Ring or outline on keyboard navigation between tabs.
- [ ] **Disabled** — Nice-to-have. Faded text with not-allowed cursor for unavailable tabs.
- [ ] **Loading** — Nice-to-have. Skeleton content in the tab panel while tab content loads.

## Toasts / Notifications

- [ ] **Default/Info** — Required. Neutral colors with info icon.
- [ ] **Error** — Required. Destructive colors with error icon.
- [ ] **Success** — Required. Green colors with check icon.
- [ ] **Warning** — Nice-to-have. Amber/yellow colors with warning icon.
- [ ] **Auto-dismiss** — Required. Toasts disappear after 3-5 seconds. Error toasts may persist until manually dismissed.
- [ ] **Dismiss action** — Required. Close button or swipe-to-dismiss on all toasts.

## Coverage Summary Rule of Thumb

- **Minimum viable**: Default + Focus + Disabled + Loading + Error on all interactive components
- **Good coverage**: Add Hover + Empty states to the minimum
- **Complete coverage**: Add Active/Pressed + Success + Transitions for full polish
