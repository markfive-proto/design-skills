# WhatsApp WebView CSS and API Compatibility Reference

## Overview

WhatsApp uses Android System WebView for rendering in-app web content. This WebView is Chromium-based but often runs a version behind the latest stable Chrome release. The exact version depends on the user's device and whether Android System WebView has been updated via the Play Store. In the Malaysian market, a significant portion of users run older WebView versions due to delayed updates on lower-end devices.

Target a baseline of Android WebView version 80+ to cover approximately 95% of the Malaysian WhatsApp user base. For maximum reach on budget devices, consider WebView version 70+ as a conservative floor.

## Viewport and Display

### Viewport Meta Tag

Always include the full viewport meta tag with `viewport-fit=cover`:

```html
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
```

- `width=device-width` — Match the viewport to the device screen width.
- `initial-scale=1` — Prevent automatic zoom that can cause layout issues.
- `viewport-fit=cover` — Extend the layout into notch/cutout areas and provide access to safe area inset environment variables.

Do not include `maximum-scale=1` or `user-scalable=no` unless absolutely required (e.g., a game canvas). Disabling zoom breaks accessibility.

### Dynamic Viewport Units

| Unit | WebView Support | Notes |
|------|----------------|-------|
| `vh` | All versions | Does NOT account for WhatsApp chrome or virtual keyboard. Avoid for full-height layouts. |
| `dvh` | 108+ | Dynamic viewport height. Adjusts when keyboard opens. Preferred for full-height layouts. |
| `svh` | 108+ | Small viewport height (viewport minus all chrome). |
| `lvh` | 108+ | Large viewport height (viewport with minimal chrome). |

**Fallback for `dvh`:** Use `-webkit-fill-available` as a fallback for older WebView versions:

```css
.full-height {
  height: 100vh; /* fallback */
  height: 100dvh;
  height: -webkit-fill-available; /* older WebKit fallback */
}
```

### Safe Area Insets

Supported in WebView 69+. Use `env()` to access safe area values for notched devices:

```css
.container {
  padding-top: env(safe-area-inset-top);
  padding-bottom: env(safe-area-inset-bottom);
  padding-left: env(safe-area-inset-left);
  padding-right: env(safe-area-inset-right);
}
```

In Tailwind, apply as arbitrary values:

```html
<div class="pb-[env(safe-area-inset-bottom)] pt-[env(safe-area-inset-top)]">
```

## Supported CSS Features

The following features are safe to use across the target baseline (WebView 80+):

### Layout
- **Flexbox** — Fully supported. Use freely. Prefer `space-x-*` and `space-y-*` over `gap` for maximum compatibility.
- **CSS Grid** — Basic grid is supported (WebView 57+). `grid-template-columns`, `grid-template-rows`, `grid-column`, `grid-row` all work.
- **Position: sticky** — Supported (WebView 56+). Works reliably in scroll containers.
- **Aspect ratio** — `aspect-ratio` property supported in WebView 88+. For older versions, use the padding-bottom hack.

### Visual
- **CSS Custom Properties (variables)** — Supported (WebView 49+). Safe to use extensively.
- **CSS Filters** (`filter: blur(), brightness()`, etc.) — Supported (WebView 53+).
- **Object-fit / Object-position** — Supported (WebView 32+).
- **Border-radius, box-shadow** — Fully supported in all target versions.
- **Gradients** (linear, radial, conic) — Linear and radial supported in all target versions. Conic gradients supported in WebView 69+.
- **Clip-path** — Basic shapes supported in WebView 55+. `path()` syntax in WebView 88+.

### Typography
- **Variable fonts** — Supported (WebView 66+).
- **Font-display** — Supported (WebView 60+). Always use `font-display: swap` for web fonts.
- **Line-clamp** — `-webkit-line-clamp` supported in all WebView versions. The unprefixed `line-clamp` requires WebView 131+; always use the prefixed version.
- **Text-overflow: ellipsis** — Fully supported.

### Animation
- **CSS Transitions** — Fully supported.
- **CSS Animations / @keyframes** — Fully supported.
- **Transform** — Fully supported. Use `will-change: transform` sparingly for performance.
- **Scroll-behavior: smooth** — Supported (WebView 61+).

## Unsupported or Limited Features

### backdrop-filter — LIMITED (WebView 76+)

Works in most target versions but may cause performance issues on lower-end devices. The compositing required for backdrop-filter is expensive in WebView.

**Always provide a solid fallback:**

```html
<!-- Tailwind approach -->
<div class="bg-white/90 backdrop-blur-sm">
  <!-- Content -->
</div>
```

The `bg-white/90` renders on devices where `backdrop-blur-sm` is not supported or performs poorly.

### gap (in flexbox) — LIMITED (WebView 84+)

`gap` works in CSS Grid from WebView 66+, but in flexbox only from WebView 84+. Many budget Malaysian devices run WebView versions below 84.

**Fallback — use margin-based spacing:**

```html
<!-- Instead of: flex gap-4 -->
<div class="flex space-x-4">
```

For wrapping flex layouts where `space-x` breaks, use negative margin on the container and positive margin on children:

```html
<div class="flex flex-wrap -m-2">
  <div class="m-2">Item</div>
  <div class="m-2">Item</div>
</div>
```

### CSS Grid subgrid — NOT SUPPORTED (WebView 117+)

Subgrid has very limited adoption in the WebView versions found in the Malaysian market.

**Fallback:** Flatten the grid structure or use nested grids with explicit track sizing. Alternatively, use flexbox for the inner layout.

### :has() selector — NOT SUPPORTED (WebView 105+)

Not available in the majority of target WebView versions.

**Fallback:** Use Tailwind's `group` and `peer` modifiers, which compile to sibling and descendant selectors:

```html
<!-- Instead of: parent:has(input:checked) -->
<label class="group">
  <input type="checkbox" class="peer" />
  <span class="peer-checked:bg-blue-500">Label</span>
</label>
```

For cases where `:has()` is truly needed, use a JavaScript-based approach with data attributes:

```js
// Add data attribute that CSS can target
input.addEventListener('change', () => {
  input.closest('[data-form-group]').dataset.checked = input.checked;
});
```

### Container queries (@container) — NOT SUPPORTED (WebView 105+)

**Fallback:** Use media queries or JavaScript-based resize observation. For component-level responsiveness, use Tailwind's responsive prefixes with a layout that ensures the component is in a predictable container width.

### text-wrap: balance — NOT SUPPORTED (WebView 114+)

**Fallback:** Remove the property; the text will wrap normally. For headings where balanced wrapping is important, manually insert `<br>` tags at desired break points or constrain the `max-width`.

### color-mix() — NOT SUPPORTED (WebView 111+)

**Fallback:** Pre-compute the mixed color values and use them directly. Use CSS custom properties for theming instead of runtime color mixing.

### CSS Nesting (&) — NOT SUPPORTED (WebView 120+)

Native CSS nesting is too new for the target market.

**Fallback:** Tailwind's utility-first approach avoids the need for nesting. When writing custom CSS, flatten all selectors. PostCSS nesting plugin can flatten at build time.

### overflow: overlay — NON-STANDARD

Never use `overflow: overlay`. It is a non-standard value that behaves unpredictably.

**Fallback:** Use `overflow: auto`. To prevent scrollbar layout shift, apply `scrollbar-gutter: stable` (WebView 94+).

### Scroll snap — PARTIALLY SUPPORTED

`scroll-snap-type` and `scroll-snap-align` are supported from WebView 69+. However, `scroll-snap-stop: always` may not work reliably in all versions.

**Recommendation:** Use scroll snap for carousels and horizontal scrollers but do not rely on `scroll-snap-stop: always` for critical navigation.

## JavaScript API Limitations

### APIs to avoid or polyfill

- **ResizeObserver** — Supported from WebView 64+. Safe for the target baseline.
- **IntersectionObserver** — Supported from WebView 58+. Safe to use for lazy loading and scroll-based triggers.
- **Web Share API** — Limited support in WebView context. The share intent may not work correctly inside WhatsApp's WebView. Test thoroughly or provide a copy-to-clipboard fallback.
- **Clipboard API** — `navigator.clipboard.writeText()` supported from WebView 66+ but may be blocked by permissions in WebView. Always wrap in try/catch and provide a fallback using `document.execCommand('copy')`.
- **Service Workers** — NOT supported in most WebView contexts. Do not rely on service workers for offline functionality in WhatsApp WebView.
- **Push Notifications** — NOT supported in WebView. Use WhatsApp messaging or SMS as the notification channel instead.
- **WebRTC** — Partially supported but unreliable in WebView. Do not use for video/audio calls within the WebView; redirect to the native app or a full browser.
- **Payment Request API** — NOT supported in WebView. Use a standard form-based payment flow.
- **Geolocation API** — Supported but requires user permission. The permission prompt may appear differently in WebView vs. a full browser.

### Performance Considerations

WhatsApp WebView is consistently slower than Chrome on the same device. Budget 30-50% less processing headroom compared to standalone Chrome.

- **Minimize JavaScript bundle size.** Target under 100KB gzipped for initial load. The Malaysian market has a high proportion of mid-range and budget devices (Redmi, Realme, Samsung A-series) where parse and compile times are significant.
- **Avoid heavy animations.** Limit animations to `transform` and `opacity` properties, which can be GPU-accelerated. Avoid animating `width`, `height`, `margin`, `padding`, or `box-shadow`.
- **Use passive event listeners** for scroll and touch events: `addEventListener('scroll', handler, { passive: true })`.
- **Defer non-critical JavaScript.** Use `<script defer>` or dynamic imports for below-the-fold functionality.
- **Optimize images aggressively.** Use WebP format (supported in WebView 32+), implement lazy loading with `loading="lazy"`, and size images appropriately for mobile screens (max 750px width for full-bleed images).
- **Minimize DOM nodes.** Keep the total DOM node count under 800 for optimal performance in WebView on budget devices. Virtualize long lists.
- **Avoid layout thrashing.** Batch DOM reads and writes. Use `requestAnimationFrame` for visual updates.

### Network Considerations

Users accessing WebView content via WhatsApp in Malaysia may be on varying connection qualities — from fiber broadband to 4G to congested 3G in rural areas.

- Set a total page weight budget of 500KB for initial load (HTML + CSS + JS + critical images).
- Implement critical CSS inlining for above-the-fold content.
- Use resource hints: `<link rel="preconnect">` for API domains, `<link rel="preload">` for critical fonts.
- Implement skeleton screens rather than spinners — they reduce perceived loading time.
- Consider `Save-Data` client hint header to serve lighter assets on constrained connections.
