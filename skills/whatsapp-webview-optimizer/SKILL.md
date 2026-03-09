---
name: whatsapp-webview-optimizer
description: This skill should be used when the user asks to "optimize for WhatsApp", "WebView review", "fix mobile WhatsApp UI", "Malaysian market mobile", "touch target audit", "thumb zone analysis", "mobile-first review", or mentions building UIs for WhatsApp in-app browser, mobile web optimization for Southeast Asian markets, or touch-friendly mobile interfaces. Audits touch targets, thumb zones, viewport handling, keyboard avoidance, CSS compatibility, and bottom navigation patterns.
---

# WhatsApp WebView Optimizer

## Purpose

WhatsApp is the primary communication app in Malaysia and across Southeast Asia. A significant portion of digital products in these markets ship as links shared via WhatsApp that open inside WhatsApp's in-app WebView rather than in a standalone browser. This WebView — built on Android System WebView (Chromium-based but often running an older version) — introduces specific constraints that standard mobile-first responsive design does not account for.

Common failures include touch targets too small for reliable tapping, primary actions placed outside the natural thumb arc, forms that break when the virtual keyboard appears, CSS properties that render incorrectly or not at all, and navigation patterns that force users to reach the top corners of the screen. These issues disproportionately affect users on lower-end Android devices prevalent in the Malaysian market, where screen sizes range widely and performance budgets are tighter.

This skill audits a UI across six dimensions specific to WhatsApp WebView delivery and produces actionable, element-level fixes — primarily using Tailwind CSS classes.

## Audit Dimensions

### 1. Touch Targets

Ensure a minimum of 44x44px for ALL interactive elements, per Apple Human Interface Guidelines and WCAG 2.5.5 (AAA) / 2.5.8 (AA) target size requirements.

**Elements to scan:**
- Buttons (including icon-only buttons)
- Links (including inline text links)
- Input fields, textareas
- Checkboxes and radio buttons
- Select dropdowns and custom dropdowns
- Toggle switches
- Clickable cards and list items
- Close/dismiss icons (X buttons)
- Pagination controls and steppers

**What to check:**
- Presence of `min-h-11` (44px) and `min-w-11` on interactive elements, or equivalent padding that achieves a 44px tap area (e.g., `p-3` on a 20px icon yields 44px total).
- Inline links within body text — these often have zero padding and rely solely on text height, making them nearly impossible to tap accurately.
- Icon buttons that use only the icon's intrinsic size (typically 16-24px) without additional tap padding.
- Spacing between adjacent touch targets — a minimum of 8px gap to prevent accidental taps on neighboring elements.

**Flagging criteria:**
- CRITICAL: Any interactive element with a computed tap area below 44x44px.
- WARNING: Adjacent interactive elements with less than 8px separation.
- INFO: Elements that meet 44px only through padding (functionally correct but verify visually).

**Recommended fixes:**
- Add `min-h-11 min-w-11` to buttons and interactive containers.
- Apply `p-3` or `p-2.5` to icon buttons to expand the tap area.
- Wrap inline links in a container with `inline-flex items-center min-h-11` or add `py-2` to the link itself.
- Use `gap-2` or `space-x-2` between adjacent interactive elements.

### 2. Thumb Zone Analysis

Primary actions must be reachable within the natural thumb arc — the bottom two-thirds of the screen when holding a phone one-handed. Research from Steven Hoober's touch studies shows that 75% of interactions are thumb-driven and the most comfortable zone is the bottom-center of the screen.

**What to check:**
- Placement of primary CTAs (submit buttons, confirm actions, main navigation). Flag any primary CTA positioned in the top 33% of the viewport.
- Navigation pattern — top-only navigation bars force the thumb to stretch to the hardest-to-reach zone.
- Modal and dialog action buttons — confirm/cancel buttons at the top of a modal are difficult to reach.
- Floating action button (FAB) position — should be bottom-right for right-handed majority, with sufficient margin from edges.

**Flagging criteria:**
- CRITICAL: Primary CTA (form submit, checkout, confirm) positioned in top corners.
- WARNING: Primary navigation accessible only via top hamburger menu with no bottom alternative.
- WARNING: Modal/dialog actions placed at the top of the overlay.
- INFO: Secondary actions in the top zone (acceptable but worth noting).

**Recommended patterns:**
- Use sticky bottom CTA bars: `fixed bottom-0 inset-x-0 p-4 bg-white border-t`.
- Implement bottom sheet navigation instead of top hamburger menus.
- Place modal actions at the bottom of the modal body.
- Position FABs at `fixed bottom-6 right-6` with `min-h-14 min-w-14` (56px, Material Design standard).
- Refer to `references/thumb-zone-patterns.md` for full implementation patterns.

### 3. Viewport Handling

Ensure correct viewport configuration and prevent horizontal scroll — a common failure in WebView contexts where the address bar and WhatsApp chrome consume vertical space.

**What to check:**
- Presence of correct meta viewport tag: `<meta name="viewport" content="width=device-width, initial-scale=1">`.
- Inclusion of `viewport-fit=cover` for devices with notches/rounded corners.
- No elements with fixed pixel widths exceeding the viewport (e.g., `w-[500px]`).
- No elements causing horizontal overflow — check for `overflow-x` issues, negative margins without matching padding on the container, and absolutely positioned elements extending beyond the viewport.
- Use of `100dvh` instead of `100vh` for full-height layouts — `vh` does not account for the WhatsApp chrome and virtual keyboard, causing content to extend behind them.

**Flagging criteria:**
- CRITICAL: Missing or malformed viewport meta tag.
- CRITICAL: Horizontal scroll present on any page/view.
- WARNING: Use of `100vh` or `h-screen` instead of `100dvh` / `h-dvh` for full-viewport layouts.
- WARNING: Fixed pixel widths on containers that may exceed small screens (below 360px width).
- INFO: Missing `viewport-fit=cover` (only critical for notched devices).

**Recommended fixes:**
- Set viewport meta to `<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">`.
- Replace `h-screen` with `h-dvh` and `min-h-screen` with `min-h-dvh`.
- Add `overflow-x-hidden` to the body/root container as a safety net.
- Use `max-w-full` on images and media elements.
- Apply safe area insets: `px-[env(safe-area-inset-right)]` and `px-[env(safe-area-inset-left)]`.

### 4. Keyboard Avoidance

Ensure forms remain usable when the virtual keyboard appears — the keyboard consumes 40-50% of the viewport on most devices, and WhatsApp WebView does not always handle scroll adjustment automatically.

**What to check:**
- Input elements inside `fixed` or `sticky` containers — these will be covered by the keyboard on many Android WebView versions because the WebView does not resize the layout viewport when the keyboard opens.
- Forms positioned at the bottom of the page without `scroll-margin-bottom` or equivalent spacing.
- Use of `vh` units for form containers — these do not adjust when the keyboard opens. Prefer `dvh` or percentage-based layouts.
- Labels and helper text above inputs — ensure they remain visible when the input scrolls into view (the browser may scroll to show the input but clip the label).

**Flagging criteria:**
- CRITICAL: Input or textarea inside a `fixed` or `sticky bottom-0` container without keyboard handling logic.
- WARNING: Form at the bottom of a scrollable page without `scroll-margin-bottom` or `scroll-padding-bottom`.
- WARNING: Full-height form containers using `vh` units.
- INFO: Missing `inputmode` attributes on inputs (e.g., `inputmode="numeric"` for phone/OTP fields, `inputmode="email"` for email fields) — these control which keyboard layout appears.

**Recommended fixes:**
- Move inputs out of `fixed` containers. Use a scrollable form body with a separate fixed submit button.
- Add `scroll-margin-bottom: 50vh` to input elements so they scroll well above the keyboard: `[&_input]:scroll-mb-[50vh]`.
- Use `dvh` for form layout containers.
- Add `inputmode` attributes: `inputmode="tel"` for phone numbers, `inputmode="numeric"` for OTPs, `inputmode="email"` for email, `inputmode="decimal"` for currency amounts.
- Implement a `visualViewport` resize listener to dynamically adjust layout when the keyboard opens.

### 5. CSS Compatibility

Identify CSS properties with limited or no support in WhatsApp's Android WebView and provide fallback patterns.

**What to check — flag these properties:**
- `backdrop-filter` — Limited support in older WebView versions. Provide a solid background color fallback.
- `gap` in flexbox — Not supported in Android WebView versions below 84. Use margin-based spacing as fallback.
- CSS Grid `subgrid` — Not supported. Flatten the grid or use nested grids.
- `:has()` selector — Not supported in WebView versions below 105. Use JavaScript or restructure markup.
- Container queries (`@container`) — Not supported in WebView versions below 105. Use media queries.
- `overflow: overlay` — Non-standard, not supported. Use `overflow: auto`.
- `text-wrap: balance` — Not supported in older versions. Remove or use JavaScript fallback.
- `color-mix()` — Not supported in WebView versions below 111. Use pre-computed color values.
- Nested CSS (`&` nesting) — Not supported in WebView versions below 120. Flatten selectors.

**Flagging criteria:**
- CRITICAL: Use of completely unsupported features with no fallback (`:has()`, container queries in older targets).
- WARNING: Use of partially supported features without fallback (`backdrop-filter`, `gap` in flex).
- INFO: Use of newer features that work in recent WebView but may fail for users who have not updated.

**Recommended approach:**
- Always provide a solid-color fallback before `backdrop-filter`: `bg-white/95 backdrop-blur-sm`.
- Replace flex `gap` with `space-x-*` or `space-y-*` utilities, or use margin on children.
- Replace `:has()` with data attributes and Tailwind's `group` / `peer` modifiers.
- Refer to `references/webview-compatibility.md` for the full compatibility table.

### 6. Bottom Navigation

Evaluate navigation patterns for thumb-friendly access. Top-only hamburger menus are one of the most common UX failures in mobile WebView applications.

**What to check:**
- Presence of hamburger/drawer menu accessible only from the top navigation bar.
- Whether primary navigation destinations are reachable without stretching to the top of the screen.
- Tab bar placement — should be at the bottom for apps with 3-5 primary destinations.
- Use of bottom sheets for secondary navigation and contextual actions.
- Back/close actions — availability at the bottom or via swipe, not only via a top-left button.

**Flagging criteria:**
- CRITICAL: Primary navigation only via top hamburger menu, no bottom navigation alternative.
- WARNING: More than 5 items in a bottom tab bar (overcrowded, recommend grouping).
- WARNING: No swipe-to-go-back or bottom-placed back button.
- INFO: Hamburger menu present but supplemented by bottom navigation (acceptable).

**Recommended patterns:**
- Implement a bottom tab bar for 3-5 primary destinations: `fixed bottom-0 inset-x-0 flex items-center justify-around h-16 bg-white border-t`.
- Use bottom sheets for settings, filters, and secondary actions.
- Add swipe-to-dismiss on modals and drawers.
- Ensure the bottom nav accounts for safe area insets: `pb-[env(safe-area-inset-bottom)]`.
- Refer to `references/thumb-zone-patterns.md` for implementation patterns.

## Workflow

Follow this sequence for every audit:

1. **Check viewport meta tag and global CSS.** Open the root HTML file or layout component. Verify the viewport meta tag is present and correct. Check global styles for `overflow-x`, `vh` usage, and safe area handling.

2. **Scan all interactive elements for touch target sizes.** Walk through every component file. Identify all buttons, links, inputs, and other interactive elements. Measure or estimate tap areas from class names and styles. Log every element below 44x44px.

3. **Analyze CTA placement relative to thumb zones.** Identify the primary action on each page/view. Check whether it falls within the bottom two-thirds of the viewport. Flag any primary CTA in the top zone.

4. **Check form behavior with virtual keyboard.** Find all form components. Check whether inputs are inside fixed/sticky containers. Verify scroll margin and `dvh` usage. Check `inputmode` attributes.

5. **Audit CSS for WebView compatibility issues.** Search for flagged CSS properties and selectors across all style files and component classes. Check for fallback patterns.

6. **Review navigation patterns.** Identify the primary navigation mechanism. Check for bottom navigation, bottom sheets, and swipe gestures. Flag top-only hamburger patterns.

7. **Rate each dimension and provide fixes.** Assign a severity-rated summary per dimension. Provide specific element references (file path, line number, component name) and concrete Tailwind class fixes or code changes.

## Output Format

Present the audit as a structured report with six sections, one per audit dimension:

```
## [Dimension Name] — [PASS / WARNING / FAIL]

### Issues Found
- [severity] file/path:line — Description of the issue
  Fix: `specific tailwind classes or code change`

### Summary
[1-2 sentence summary of the dimension's status]
```

End with an overall readiness rating:
- **Ready for WhatsApp WebView** — All dimensions pass.
- **Needs fixes before shipping** — One or more warnings, no critical failures.
- **Not ready** — One or more critical failures that will break the experience.
