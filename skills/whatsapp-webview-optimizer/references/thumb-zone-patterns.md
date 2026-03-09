# Thumb Zone Patterns for Mobile WebView UIs

## Thumb Zone Model

When holding a phone one-handed, the thumb has a natural arc of motion that divides the screen into three zones:

- **Easy zone (bottom third, center)** — The most comfortable area to reach. Place primary actions and frequent interactions here. Minimal effort, high accuracy.
- **Stretch zone (middle third, edges)** — Reachable but requires some thumb extension. Suitable for secondary actions and content browsing. Moderate effort.
- **Hard zone (top corners, far edges)** — Requires hand repositioning or a second hand. Avoid placing primary actions here. Place infrequent actions like settings or profile access in this zone.

On typical Malaysian-market devices (5.5" to 6.7" screens), the easy zone covers approximately the bottom 40% of the screen at center, narrowing toward the edges. The hard zone includes the top-left and top-right corners and the bottom-left corner for right-handed users.

Design for right-handed users as the majority case (approximately 90%), but ensure left-handed users are not blocked — center-align primary actions when possible rather than anchoring to the right edge.

## Bottom Sheet Pattern

Bottom sheets present content and actions from the bottom of the screen, keeping everything within the easy thumb zone. Use for: secondary navigation, filters, action menus, confirmation dialogs, and form inputs.

### Structural implementation with Tailwind:

```html
<!-- Overlay backdrop -->
<div class="fixed inset-0 bg-black/50 z-40" aria-hidden="true"></div>

<!-- Bottom sheet container -->
<div class="fixed inset-x-0 bottom-0 z-50 flex flex-col max-h-[85vh] rounded-t-2xl bg-white pb-[env(safe-area-inset-bottom)]"
     role="dialog" aria-modal="true">

  <!-- Drag handle -->
  <div class="flex justify-center pt-3 pb-2">
    <div class="h-1.5 w-10 rounded-full bg-gray-300"></div>
  </div>

  <!-- Sheet header -->
  <div class="flex items-center justify-between px-4 pb-3 border-b">
    <h2 class="text-lg font-semibold">Title</h2>
    <button class="min-h-11 min-w-11 flex items-center justify-center" aria-label="Close">
      <!-- Close icon -->
    </button>
  </div>

  <!-- Sheet body (scrollable) -->
  <div class="flex-1 overflow-y-auto overscroll-contain px-4 py-4">
    <!-- Content -->
  </div>

  <!-- Sheet footer with actions -->
  <div class="border-t px-4 py-3">
    <button class="w-full min-h-11 rounded-lg bg-blue-600 text-white font-medium">
      Confirm
    </button>
  </div>
</div>
```

Key details:
- Limit maximum height to 85vh to keep the drag handle within the stretch zone.
- Include `overscroll-contain` on the scrollable body to prevent scroll chaining to the background.
- Round the top corners with `rounded-t-2xl` to visually distinguish the sheet from the page.
- Always include a drag handle for discoverability of the swipe-to-dismiss gesture.
- Account for safe area insets at the bottom with `pb-[env(safe-area-inset-bottom)]`.

## Sticky Bottom CTA Bar

Anchor the primary call-to-action to the bottom of the viewport. This pattern is essential for forms, product detail pages, checkout flows, and any page where the user must take a definitive action.

### Implementation:

```html
<!-- Page content (scrollable) -->
<main class="min-h-dvh pb-24">
  <!-- Content here. pb-24 prevents content from hiding behind the CTA bar. -->
</main>

<!-- Sticky CTA bar -->
<div class="fixed inset-x-0 bottom-0 z-30 border-t bg-white px-4 pt-3 pb-[max(0.75rem,env(safe-area-inset-bottom))]">
  <button class="w-full min-h-12 rounded-xl bg-blue-600 text-white font-semibold text-base">
    Continue
  </button>
</div>
```

Key details:
- Use `pb-[max(0.75rem,env(safe-area-inset-bottom))]` to ensure padding is at least 12px even on devices without a safe area inset.
- Set `min-h-12` (48px) for the button — slightly larger than the 44px minimum for a primary CTA to increase confidence in tapping.
- Add sufficient `padding-bottom` to the main content area to prevent the last content from being hidden behind the CTA bar.
- For dual-action bars (e.g., "Save Draft" and "Submit"), stack the primary action on top or place it on the right:

```html
<div class="fixed inset-x-0 bottom-0 z-30 border-t bg-white px-4 pt-3 pb-[max(0.75rem,env(safe-area-inset-bottom))]">
  <div class="flex space-x-3">
    <button class="flex-1 min-h-12 rounded-xl border border-gray-300 text-gray-700 font-medium">
      Save Draft
    </button>
    <button class="flex-1 min-h-12 rounded-xl bg-blue-600 text-white font-semibold">
      Submit
    </button>
  </div>
</div>
```

## Bottom Tab Navigation

Replace top hamburger menus with a bottom tab bar for apps with 3 to 5 primary destinations.

### Implementation:

```html
<nav class="fixed inset-x-0 bottom-0 z-30 flex items-center justify-around border-t bg-white h-16 pb-[env(safe-area-inset-bottom)]"
     aria-label="Main navigation">
  <a href="/home" class="flex flex-col items-center justify-center min-h-11 min-w-11 px-3 py-1 text-blue-600" aria-current="page">
    <!-- Icon (24px) -->
    <svg class="h-6 w-6" aria-hidden="true">...</svg>
    <span class="text-xs mt-0.5 font-medium">Home</span>
  </a>
  <a href="/search" class="flex flex-col items-center justify-center min-h-11 min-w-11 px-3 py-1 text-gray-500">
    <svg class="h-6 w-6" aria-hidden="true">...</svg>
    <span class="text-xs mt-0.5">Search</span>
  </a>
  <a href="/orders" class="flex flex-col items-center justify-center min-h-11 min-w-11 px-3 py-1 text-gray-500">
    <svg class="h-6 w-6" aria-hidden="true">...</svg>
    <span class="text-xs mt-0.5">Orders</span>
  </a>
  <a href="/profile" class="flex flex-col items-center justify-center min-h-11 min-w-11 px-3 py-1 text-gray-500">
    <svg class="h-6 w-6" aria-hidden="true">...</svg>
    <span class="text-xs mt-0.5">Profile</span>
  </a>
</nav>
```

Key details:
- Use `h-16` (64px) for the tab bar height — provides ample touch area for each tab.
- Each tab target must be at least 44x44px. The `min-h-11 min-w-11` with `px-3` padding ensures this.
- Limit to 5 tabs maximum. For more destinations, use the last tab as a "More" menu that opens a bottom sheet.
- Include `aria-current="page"` on the active tab for accessibility.
- Add `pb-[env(safe-area-inset-bottom)]` to the nav bar to avoid content being hidden behind the home indicator on notched devices.
- Add `pb-16` (matching the nav height) to the main content container to prevent content from being obscured.

## Swipe Gesture Areas

Define horizontal swipe targets for common actions without requiring precise tap targets.

### Common swipe patterns:

- **Swipe to dismiss** — Apply to modals, bottom sheets, and notification banners. Detect a downward swipe on the drag handle area and animate the component off-screen.
- **Swipe between tabs** — Allow horizontal swipe on the main content area to switch between tab views. Combine with the bottom tab bar for a dual-interaction model.
- **Swipe to reveal actions** — On list items, allow a horizontal swipe to reveal delete, archive, or edit actions. Provide a minimum swipe target height of 44px.
- **Pull to refresh** — Implement on scrollable content areas. Show a loading indicator at the top when the user pulls down from the top of the list.

### Pull-to-refresh implementation notes:

- Detect touch events on the scrollable container.
- Only trigger when `scrollTop === 0` and the user drags downward.
- Add `overscroll-behavior-y: contain` to the scroll container to prevent the browser's native pull-to-refresh from interfering.
- Show a visual indicator (spinner or progress bar) at the top of the content area.
- Use `touch-action: pan-y` on the swipe container to ensure vertical swipe is not blocked.

## Floating Action Button (FAB) Placement

Position the FAB in the bottom-right corner for right-handed users, within the easy thumb zone.

### Implementation:

```html
<button class="fixed bottom-20 right-4 z-30 flex items-center justify-center h-14 w-14 rounded-full bg-blue-600 text-white shadow-lg"
        aria-label="New message">
  <svg class="h-6 w-6" aria-hidden="true">...</svg>
</button>
```

Key details:
- Use `h-14 w-14` (56px) — the Material Design standard for FABs, well above the 44px minimum.
- Position with `bottom-20` (80px) to sit above a bottom tab bar if one is present. If no tab bar exists, use `bottom-6`.
- Apply `shadow-lg` to lift the FAB visually above the content.
- On pages with a sticky bottom CTA bar, either hide the FAB or position it above the bar with sufficient spacing.
- For extended FABs (icon + label), use `h-14 px-5 rounded-full` with `space-x-2` between icon and text.

## General Recommendations

- **Center-align primary actions** whenever possible. Center placement is accessible to both left-handed and right-handed users and falls in the easiest part of the thumb zone for both.
- **Avoid placing destructive actions (delete, cancel) adjacent to primary actions** without visual and spatial separation. Use color differentiation and at least 16px of separation.
- **Group related actions vertically** rather than horizontally when in the bottom zone — vertical stacking keeps all actions within the same thumb arc position.
- **Test on real devices** in the 5.5" to 6.7" range. Emulators do not accurately simulate thumb reach. Prioritize testing on Redmi Note series and Samsung Galaxy A series, which dominate the Malaysian market.
- **Account for phone cases** — Thick cases shift the grip point and reduce thumb reach slightly. Build in extra margin by targeting the bottom 60% rather than the theoretical bottom 67% as the easy zone.
