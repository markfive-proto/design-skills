# Skeleton Patterns

Reference patterns for generating skeleton loaders across common component types. Each pattern uses the shadcn/ui `Skeleton` component with Tailwind CSS classes. Import the Skeleton primitive as:

```tsx
import { Skeleton } from "@/components/ui/skeleton";
```

All skeletons must mirror the real component's layout exactly — same containers, same spacing, same border-radius — to prevent layout shift on load.

---

## Card Skeleton

Use for product cards, blog post cards, project cards, or any card with an image, title, description, and action row.

```tsx
function CardSkeleton() {
  return (
    <div className="rounded-lg border bg-card p-4 shadow-sm">
      {/* Image placeholder */}
      <Skeleton className="h-48 w-full rounded-md" />

      {/* Title */}
      <Skeleton className="mt-4 h-5 w-3/4" />

      {/* Description lines */}
      <Skeleton className="mt-2 h-4 w-full" />
      <Skeleton className="mt-1.5 h-4 w-5/6" />

      {/* Action row */}
      <div className="mt-4 flex items-center justify-between">
        <Skeleton className="h-9 w-24 rounded-md" />
        <Skeleton className="h-9 w-9 rounded-md" />
      </div>
    </div>
  );
}
```

For a grid of cards, render multiple instances inside the same grid container the real cards use:

```tsx
function CardGridSkeleton({ count = 6 }: { count?: number }) {
  return (
    <div className="grid grid-cols-1 gap-4 sm:grid-cols-2 lg:grid-cols-3">
      {Array.from({ length: count }).map((_, i) => (
        <CardSkeleton key={i} />
      ))}
    </div>
  );
}
```

---

## Table Skeleton

Use for data tables with a header row and multiple data rows. Vary cell widths across columns to mimic real data.

```tsx
function TableSkeleton({ rows = 5, cols = 4 }: { rows?: number; cols?: number }) {
  const colWidths = ["w-1/4", "w-1/3", "w-1/5", "w-2/5", "w-1/6"];

  return (
    <div className="rounded-md border">
      {/* Header */}
      <div className="flex items-center gap-4 border-b bg-muted/50 px-4 py-3">
        {Array.from({ length: cols }).map((_, i) => (
          <Skeleton key={i} className={`h-4 ${colWidths[i % colWidths.length]}`} />
        ))}
      </div>

      {/* Rows */}
      {Array.from({ length: rows }).map((_, rowIdx) => (
        <div
          key={rowIdx}
          className="flex items-center gap-4 border-b px-4 py-3 last:border-b-0"
        >
          {Array.from({ length: cols }).map((_, colIdx) => (
            <Skeleton
              key={colIdx}
              className={`h-4 ${colWidths[(colIdx + rowIdx) % colWidths.length]}`}
            />
          ))}
        </div>
      ))}
    </div>
  );
}
```

For tables with a checkbox column and row actions:

```tsx
function TableWithActionsSekelton({ rows = 5 }: { rows?: number }) {
  return (
    <div className="rounded-md border">
      <div className="flex items-center gap-4 border-b bg-muted/50 px-4 py-3">
        <Skeleton className="h-4 w-4 rounded-sm" />
        <Skeleton className="h-4 w-1/4" />
        <Skeleton className="h-4 w-1/3" />
        <Skeleton className="h-4 w-1/5" />
        <Skeleton className="ml-auto h-4 w-8" />
      </div>
      {Array.from({ length: rows }).map((_, i) => (
        <div key={i} className="flex items-center gap-4 border-b px-4 py-3 last:border-b-0">
          <Skeleton className="h-4 w-4 rounded-sm" />
          <Skeleton className="h-4 w-1/4" />
          <Skeleton className="h-4 w-1/3" />
          <Skeleton className="h-4 w-1/5" />
          <Skeleton className="ml-auto h-8 w-8 rounded-md" />
        </div>
      ))}
    </div>
  );
}
```

---

## List Skeleton

Use for lists with avatars, user lists, notification lists, or any repeating row with an icon/avatar and text.

```tsx
function ListSkeleton({ items = 5 }: { items?: number }) {
  return (
    <div className="space-y-4">
      {Array.from({ length: items }).map((_, i) => (
        <div key={i} className="flex items-center gap-3">
          {/* Avatar */}
          <Skeleton className="h-10 w-10 shrink-0 rounded-full" />

          {/* Text lines */}
          <div className="flex-1 space-y-1.5">
            <Skeleton className="h-4 w-2/5" />
            <Skeleton className="h-3.5 w-3/4" />
          </div>
        </div>
      ))}
    </div>
  );
}
```

For lists with trailing metadata (timestamp, badge, or action):

```tsx
function ListWithMetaSkeleton({ items = 5 }: { items?: number }) {
  return (
    <div className="space-y-3">
      {Array.from({ length: items }).map((_, i) => (
        <div key={i} className="flex items-center gap-3 rounded-md border p-3">
          <Skeleton className="h-10 w-10 shrink-0 rounded-full" />
          <div className="flex-1 space-y-1.5">
            <Skeleton className="h-4 w-2/5" />
            <Skeleton className="h-3.5 w-3/5" />
          </div>
          <Skeleton className="h-5 w-16 shrink-0 rounded-full" />
        </div>
      ))}
    </div>
  );
}
```

---

## Form Skeleton

Use for form-heavy views such as settings pages, profile editors, and creation dialogs.

```tsx
function FormSkeleton() {
  return (
    <div className="space-y-6">
      {/* Text input field */}
      <div className="space-y-2">
        <Skeleton className="h-4 w-20" /> {/* Label */}
        <Skeleton className="h-10 w-full rounded-md" /> {/* Input */}
      </div>

      {/* Textarea field */}
      <div className="space-y-2">
        <Skeleton className="h-4 w-24" />
        <Skeleton className="h-24 w-full rounded-md" />
      </div>

      {/* Select field */}
      <div className="space-y-2">
        <Skeleton className="h-4 w-16" />
        <Skeleton className="h-10 w-full rounded-md" />
      </div>

      {/* Two-column row */}
      <div className="grid grid-cols-2 gap-4">
        <div className="space-y-2">
          <Skeleton className="h-4 w-20" />
          <Skeleton className="h-10 w-full rounded-md" />
        </div>
        <div className="space-y-2">
          <Skeleton className="h-4 w-24" />
          <Skeleton className="h-10 w-full rounded-md" />
        </div>
      </div>

      {/* Toggle / checkbox row */}
      <div className="flex items-center justify-between rounded-md border p-4">
        <div className="space-y-1.5">
          <Skeleton className="h-4 w-32" />
          <Skeleton className="h-3.5 w-48" />
        </div>
        <Skeleton className="h-6 w-11 rounded-full" />
      </div>

      {/* Submit button */}
      <div className="flex justify-end">
        <Skeleton className="h-10 w-28 rounded-md" />
      </div>
    </div>
  );
}
```

---

## Dashboard Widget Skeleton

Use for dashboard cards that contain a stat number, a label, and a mini chart or sparkline.

```tsx
function StatWidgetSkeleton() {
  return (
    <div className="rounded-lg border bg-card p-6">
      <div className="flex items-center justify-between">
        <Skeleton className="h-4 w-24" /> {/* Label */}
        <Skeleton className="h-5 w-5 rounded" /> {/* Icon */}
      </div>
      <Skeleton className="mt-3 h-8 w-20" /> {/* Big number */}
      <Skeleton className="mt-1 h-3.5 w-32" /> {/* Subtext / change indicator */}
    </div>
  );
}

function DashboardWidgetSkeleton() {
  return (
    <div className="rounded-lg border bg-card p-6">
      <div className="flex items-center justify-between">
        <Skeleton className="h-5 w-32" /> {/* Title */}
        <Skeleton className="h-8 w-24 rounded-md" /> {/* Filter / dropdown */}
      </div>

      {/* Chart area */}
      <Skeleton className="mt-4 h-48 w-full rounded-md" />

      {/* Legend row */}
      <div className="mt-4 flex items-center gap-6">
        <div className="flex items-center gap-2">
          <Skeleton className="h-3 w-3 rounded-full" />
          <Skeleton className="h-3.5 w-16" />
        </div>
        <div className="flex items-center gap-2">
          <Skeleton className="h-3 w-3 rounded-full" />
          <Skeleton className="h-3.5 w-20" />
        </div>
      </div>
    </div>
  );
}
```

For a full dashboard grid:

```tsx
function DashboardSkeleton() {
  return (
    <div className="space-y-6">
      {/* Stat row */}
      <div className="grid grid-cols-1 gap-4 sm:grid-cols-2 lg:grid-cols-4">
        {Array.from({ length: 4 }).map((_, i) => (
          <StatWidgetSkeleton key={i} />
        ))}
      </div>

      {/* Chart row */}
      <div className="grid grid-cols-1 gap-4 lg:grid-cols-2">
        <DashboardWidgetSkeleton />
        <DashboardWidgetSkeleton />
      </div>
    </div>
  );
}
```

---

## Profile / Header Skeleton

Use for user profile headers, team member cards, or any layout with a prominent avatar, name, and metadata.

```tsx
function ProfileHeaderSkeleton() {
  return (
    <div className="flex items-start gap-6">
      {/* Large avatar */}
      <Skeleton className="h-20 w-20 shrink-0 rounded-full" />

      <div className="flex-1 space-y-3">
        {/* Name */}
        <Skeleton className="h-6 w-48" />

        {/* Role / subtitle */}
        <Skeleton className="h-4 w-32" />

        {/* Bio lines */}
        <div className="space-y-1.5">
          <Skeleton className="h-3.5 w-full" />
          <Skeleton className="h-3.5 w-4/5" />
        </div>

        {/* Action buttons */}
        <div className="flex items-center gap-3 pt-1">
          <Skeleton className="h-9 w-24 rounded-md" />
          <Skeleton className="h-9 w-24 rounded-md" />
        </div>
      </div>
    </div>
  );
}
```

---

## Navigation Skeleton

Use for sidebar navigation, tab bars, or breadcrumb trails that load dynamically.

Sidebar navigation:

```tsx
function SidebarSkeleton() {
  return (
    <div className="w-64 space-y-1 p-4">
      {/* Logo / brand area */}
      <div className="flex items-center gap-3 pb-4">
        <Skeleton className="h-8 w-8 rounded-md" />
        <Skeleton className="h-5 w-28" />
      </div>

      {/* Section label */}
      <Skeleton className="h-3 w-16 mb-2" />

      {/* Nav items */}
      {Array.from({ length: 5 }).map((_, i) => (
        <div key={i} className="flex items-center gap-3 rounded-md px-3 py-2">
          <Skeleton className="h-4 w-4 rounded" />
          <Skeleton className="h-4 w-24" />
        </div>
      ))}

      {/* Second section */}
      <Skeleton className="mt-4 h-3 w-20 mb-2" />
      {Array.from({ length: 3 }).map((_, i) => (
        <div key={i} className="flex items-center gap-3 rounded-md px-3 py-2">
          <Skeleton className="h-4 w-4 rounded" />
          <Skeleton className="h-4 w-20" />
        </div>
      ))}
    </div>
  );
}
```

Tab bar:

```tsx
function TabBarSkeleton({ tabs = 4 }: { tabs?: number }) {
  return (
    <div className="flex items-center gap-2 border-b pb-2">
      {Array.from({ length: tabs }).map((_, i) => (
        <Skeleton key={i} className="h-9 w-20 rounded-md" />
      ))}
    </div>
  );
}
```

Breadcrumb:

```tsx
function BreadcrumbSkeleton({ segments = 3 }: { segments?: number }) {
  return (
    <div className="flex items-center gap-2">
      {Array.from({ length: segments }).map((_, i) => (
        <div key={i} className="flex items-center gap-2">
          {i > 0 && <Skeleton className="h-3.5 w-3.5" />}
          <Skeleton className="h-4 w-16" />
        </div>
      ))}
    </div>
  );
}
```

---

## General Guidelines

- Always accept a `className` prop on skeleton components to allow parent overrides.
- Use `Array.from({ length: count })` to generate repeated skeleton rows; never hardcode duplicate JSX.
- Wrap skeleton components in the same semantic containers (e.g., `<Card>`, `<div className="rounded-lg border">`) as the real component to guarantee identical spacing.
- Prefer fractional widths (`w-3/4`, `w-2/5`) over pixel widths for text placeholders. Use fixed pixel or rem values only when the real component uses them (e.g., avatars, icons).
- Apply `shrink-0` to fixed-size elements (avatars, icons) inside flex containers to prevent them from compressing.
- Test the skeleton next to the loaded component at multiple breakpoints to verify layout alignment.
