# Empty State Patterns

Reference patterns for empty state components in React + Tailwind + shadcn/ui. Each pattern displays when data is absent, guiding the user toward the next action or explaining why the view is empty.

---

## Base Empty State Layout

All empty states share a centered layout with an icon, heading, description, and optional call-to-action. Use this as the foundation and customize per context.

```tsx
import { Button } from "@/components/ui/button";
import { type LucideIcon } from "lucide-react";

interface EmptyStateProps {
  icon: LucideIcon;
  title: string;
  description: string;
  actionLabel?: string;
  onAction?: () => void;
}

function EmptyState({ icon: Icon, title, description, actionLabel, onAction }: EmptyStateProps) {
  return (
    <div className="flex min-h-[300px] flex-col items-center justify-center px-4 py-12 text-center">
      <div className="flex h-16 w-16 items-center justify-center rounded-full bg-muted">
        <Icon className="h-8 w-8 text-muted-foreground" />
      </div>
      <h3 className="mt-4 text-lg font-semibold text-muted-foreground">{title}</h3>
      <p className="mt-1.5 max-w-sm text-sm text-muted-foreground/80">{description}</p>
      {actionLabel && onAction && (
        <Button className="mt-6" onClick={onAction}>
          {actionLabel}
        </Button>
      )}
    </div>
  );
}
```

Tailwind classes that define the empty state aesthetic:
- `flex flex-col items-center justify-center` — center everything vertically and horizontally.
- `text-muted-foreground` — keep text subdued so the empty state does not compete with primary content.
- `min-h-[300px]` — prevent the empty state from collapsing to a tiny height; adjust to match the expected content area.
- `max-w-sm` on the description — keep text readable and prevent overly wide lines.

---

## First-Time User Empty State

Display when a new user has no data yet. Emphasize onboarding and encourage the first action.

```tsx
import { FolderOpen, Plus } from "lucide-react";
import { Button } from "@/components/ui/button";

function ProjectsEmptyState({ onCreate }: { onCreate: () => void }) {
  return (
    <div className="flex min-h-[400px] flex-col items-center justify-center px-4 py-16 text-center">
      <div className="flex h-16 w-16 items-center justify-center rounded-full bg-muted">
        <FolderOpen className="h-8 w-8 text-muted-foreground" />
      </div>
      <h3 className="mt-4 text-lg font-semibold text-muted-foreground">No projects yet</h3>
      <p className="mt-1.5 max-w-sm text-sm text-muted-foreground/80">
        Create your first project to start organizing your work.
      </p>
      <Button className="mt-6" onClick={onCreate}>
        <Plus className="mr-2 h-4 w-4" />
        Create project
      </Button>
    </div>
  );
}
```

Key characteristics:
- Welcoming, encouraging tone ("Create your first...").
- CTA button is prominent (default variant, not outline or ghost).
- Icon reflects the content type (folders for projects, users for teams, etc.).

---

## Search with No Results

Display when a search query returns zero matches. Offer suggestions for refining the search.

```tsx
import { Search } from "lucide-react";

function SearchEmptyState({ query }: { query: string }) {
  return (
    <div className="flex min-h-[300px] flex-col items-center justify-center px-4 py-12 text-center">
      <div className="flex h-16 w-16 items-center justify-center rounded-full bg-muted">
        <Search className="h-8 w-8 text-muted-foreground" />
      </div>
      <h3 className="mt-4 text-lg font-semibold text-muted-foreground">
        No results for &ldquo;{query}&rdquo;
      </h3>
      <p className="mt-1.5 max-w-sm text-sm text-muted-foreground/80">
        Try adjusting your search terms or check for typos.
      </p>
    </div>
  );
}
```

Key characteristics:
- Echo the search query so the user sees exactly what was searched.
- No CTA button — the action is to modify the search input, which is already visible.
- Offer concrete suggestions (adjust terms, check spelling).

---

## Filtered List with No Matches

Display when filters narrow results to zero. Provide a way to clear filters.

```tsx
import { Filter } from "lucide-react";
import { Button } from "@/components/ui/button";

function FilteredEmptyState({ onClearFilters }: { onClearFilters: () => void }) {
  return (
    <div className="flex min-h-[300px] flex-col items-center justify-center px-4 py-12 text-center">
      <div className="flex h-16 w-16 items-center justify-center rounded-full bg-muted">
        <Filter className="h-8 w-8 text-muted-foreground" />
      </div>
      <h3 className="mt-4 text-lg font-semibold text-muted-foreground">No matching items</h3>
      <p className="mt-1.5 max-w-sm text-sm text-muted-foreground/80">
        No items match the current filters. Try adjusting or clearing filters to see more results.
      </p>
      <Button variant="outline" className="mt-6" onClick={onClearFilters}>
        Clear all filters
      </Button>
    </div>
  );
}
```

Key characteristics:
- CTA uses `variant="outline"` — clearing filters is corrective, not a primary creation action.
- Explain that filters are the reason for empty results, not absence of data.

---

## Error-Caused Empty State

Display when data failed to load, resulting in an empty view. Distinguish this from intentionally empty data. Route severe errors to the error boundary instead; use this pattern for soft failures where the page still renders.

```tsx
import { AlertCircle, RefreshCw } from "lucide-react";
import { Button } from "@/components/ui/button";

function ErrorEmptyState({ onRetry }: { onRetry: () => void }) {
  return (
    <div className="flex min-h-[300px] flex-col items-center justify-center px-4 py-12 text-center">
      <div className="flex h-16 w-16 items-center justify-center rounded-full bg-destructive/10">
        <AlertCircle className="h-8 w-8 text-destructive" />
      </div>
      <h3 className="mt-4 text-lg font-semibold text-muted-foreground">Unable to load data</h3>
      <p className="mt-1.5 max-w-sm text-sm text-muted-foreground/80">
        Something went wrong while loading this content. Please try again.
      </p>
      <Button variant="outline" className="mt-6" onClick={onRetry}>
        <RefreshCw className="mr-2 h-4 w-4" />
        Try again
      </Button>
    </div>
  );
}
```

Key characteristics:
- Icon background uses `bg-destructive/10` and icon uses `text-destructive` to signal an error condition.
- CTA is a retry action, not a creation action.
- Keep wording calm and non-technical.

---

## Choosing the Right Icon

Select a `lucide-react` icon that represents the absent content type:

| Content Type | Suggested Icon |
|---|---|
| Projects / folders | `FolderOpen` |
| Documents / files | `FileText` |
| Team members / users | `Users` |
| Messages / chat | `MessageSquare` |
| Notifications | `Bell` |
| Search results | `Search` |
| Filtered results | `Filter` |
| Images / media | `Image` |
| Tasks / todos | `CheckSquare` |
| Settings / config | `Settings` |
| Error / failure | `AlertCircle` |
| Generic / unknown | `Inbox` |

---

## Sizing and Spacing Guidelines

- Set `min-h` on the container to prevent the empty state from appearing too small. Match the minimum height to the expected content area (e.g., `min-h-[300px]` for a panel, `min-h-[400px]` for a full-page section).
- Use `py-12` or `py-16` for vertical padding to give the empty state breathing room.
- Cap description width at `max-w-sm` (24rem) to maintain readability.
- Icon container: `h-16 w-16` with `rounded-full bg-muted` as the default treatment. Scale up to `h-20 w-20` for full-page empty states.
- Maintain consistent spacing: `mt-4` between icon and heading, `mt-1.5` between heading and description, `mt-6` between description and CTA.
