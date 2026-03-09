---
name: loading-states-generator
description: This skill should be used when the user asks to "add loading states", "generate empty states", "skeleton loader", "handle all states", "add error boundaries", "create loading skeletons", "optimistic UI", or mentions missing loading feedback, blank screens during data fetch, or components without error handling. Generates skeleton loaders, error boundaries, empty states, and optimistic UI patterns for React + Tailwind + shadcn/ui components.
---

# Loading States Generator

## Purpose

Most vibe-coded components only handle the happy path — data loaded successfully, no errors, content present. This leaves users staring at blank screens during fetches, seeing uncaught exceptions crash the page, or wondering if an empty list means "loading" or "nothing here." This skill generates the four critical missing states for any React component: skeleton loaders, error boundaries, empty states, and optimistic UI for mutations. Apply it to close the gap between a prototype and a production-quality interface in minutes rather than hours.

## The 4 States Generated

### 1. Skeleton Loader

Generate a skeleton that matches the exact layout of the loaded component. Use `animate-pulse` with `bg-muted` rectangles that mirror text lines, images, and interactive elements. Preserve the same dimensions, padding, margin, gap, and border-radius as the real component to prevent layout shift when content appears.

Key rules for skeleton generation:
- Mirror the component's grid or flex layout exactly. If the real component uses `grid-cols-3 gap-4`, the skeleton must use the same.
- Represent text lines as rounded rectangles. Vary widths (e.g., first line 75%, second line 100%, third line 60%) to mimic natural text flow.
- Represent images as aspect-ratio-matched rectangles with `rounded` matching the real image treatment.
- Represent buttons and interactive elements as pill or rectangle shapes at the correct position. Do not make them interactive.
- Represent avatars as circles (`rounded-full`) at the same size as the real avatar.
- Use the shadcn/ui `Skeleton` component as the base primitive. Compose multiple `Skeleton` elements to form the full loader.
- Never show a single generic spinner for a complex layout. The skeleton must be structural.

### 2. Error Boundary with Recovery

Wrap the component with a React error boundary that catches render-time exceptions and displays a recovery UI. The error boundary must be a class component (React requirement for `componentDidCatch` and `getDerivedStateFromError`).

The error UI must include:
- A human-readable explanation of what went wrong, avoiding raw error messages or stack traces in production.
- A retry action that resets the error boundary state and re-renders the child tree.
- An optional fallback UI prop so parent components can customize the error display.
- Use the shadcn `Alert` component with the `destructive` variant for the error container.
- Include an `AlertTitle` ("Something went wrong") and `AlertDescription` (contextual message about the failed section, not the whole page).
- Provide a `Button` with `variant="outline"` for the retry action.
- Log the actual error and component stack to `console.error` or an error reporting service.

### 3. Empty State

Show an empty state when the data array is empty or the requested content does not exist yet. This state must feel intentional and guide the user toward the next action.

The empty state must include:
- An illustration placeholder area (an icon from `lucide-react` or a simple SVG) sized at 48-64px, rendered in `text-muted-foreground`.
- A heading that names what is absent (e.g., "No projects yet", "No results found").
- A description line offering context or encouragement (e.g., "Create your first project to get started").
- A call-to-action button when the user can take action to populate the state. Use shadcn `Button` with default variant.
- Center the entire composition vertically and horizontally within the component's container.
- Use `text-muted-foreground` for the heading and description to keep the empty state visually subdued.
- Distinguish between "empty because nothing exists yet" and "empty because of an error" — the latter should route to the error state instead.

### 4. Optimistic UI for Mutations

For components that perform data mutations — form submissions, toggle switches, adding items to lists, deleting items, status changes — generate optimistic UI that shows the expected result immediately while the network request processes in the background.

Implementation rules:
- On mutation trigger, immediately update local state to reflect the expected outcome.
- Show a subtle loading indicator (e.g., reduced opacity, a small spinner next to the item) to signal the request is in flight without blocking the UI.
- On success, replace the optimistic state with the server-confirmed state (usually identical).
- On failure, revert the optimistic state to the pre-mutation value and display an error toast using shadcn `toast` or `sonner`.
- Particularly important patterns to handle:
  - Adding items to lists: insert a ghost item with `opacity-70` and a pulse animation, replace with real item on success.
  - Toggling states (favorites, switches, checkboxes): flip immediately, revert on failure.
  - Form submissions: disable the submit button, show inline "Saving..." text, revert form to editable on failure.
  - Deleting items: remove from the list immediately with a brief undo window (5 seconds) before confirming.
- When using TanStack Query, leverage `useMutation` with `onMutate` for optimistic updates and `onError` for rollback. Use `queryClient.setQueryData` to update the cache optimistically.
- When using plain React state, store the previous value in a ref before applying the optimistic update, and restore from the ref on error.

## Workflow

Follow these steps in order when generating loading states for a component:

### Step 1: Read the Target Component

Read the target component file. Identify its JSX structure, layout containers, and visual hierarchy. Note every element that represents data: text, images, lists, counts, badges, avatars, timestamps.

### Step 2: Identify Data Dependencies

Find all data dependencies the component relies on:
- Props that receive data from a parent component.
- `useQuery`, `useSWR`, or `fetch` calls that load data asynchronously.
- `useEffect` calls that set state from an API response.
- Context consumers that depend on async-loaded context.
- Route params that might resolve to nonexistent resources.

Map each dependency to the state it affects: loading (not yet resolved), error (rejected), empty (resolved but no data), and mutation (user-initiated changes).

### Step 3: Generate Skeleton Loader

Build a skeleton component that replicates the target component's layout using `Skeleton` primitives. Match all container dimensions, flex/grid configurations, spacing, and border-radius values. Name it `{ComponentName}Skeleton`.

### Step 4: Generate Error Boundary

Create an error boundary class component named `{ComponentName}ErrorBoundary`. Configure it with a contextual error message that references the specific section (e.g., "Unable to load your project list" rather than "Something went wrong"). Wire the retry button to reset the error state.

### Step 5: Generate Empty State

Create a functional component named `{ComponentName}EmptyState`. Choose an appropriate `lucide-react` icon that relates to the content type (e.g., `FolderOpen` for projects, `Search` for search results, `Users` for team members). Write a heading and description appropriate to the component's domain. Include a CTA button if the user can take action.

### Step 6: Generate Optimistic UI (When Applicable)

Inspect the component for mutation operations. If the component contains forms, toggle handlers, add/delete operations, or any function that calls a POST/PUT/PATCH/DELETE endpoint, generate an optimistic UI wrapper. Create a custom hook named `use{ComponentName}Optimistic` that encapsulates the optimistic logic.

Skip this step if the component is purely presentational with no mutation capability.

### Step 7: Wire States Together

Create a parent wrapper component named `{ComponentName}WithStates` that composes all generated states with conditional rendering:

```
ErrorBoundary wraps everything
  -> if loading: show Skeleton
  -> if error from data fetch: show inline error with retry
  -> if empty: show EmptyState
  -> if data present: show real Component
  -> mutations within Component use optimistic patterns
```

Use React Suspense where the data-fetching library supports it (e.g., TanStack Query with `suspense: true`). In that case, the Skeleton becomes the Suspense fallback, simplifying the conditional logic.

## Implementation Patterns

### Suspense Integration

When the project uses React Suspense-compatible data fetching, wrap the component in a `Suspense` boundary with the skeleton as the fallback. Combine with the error boundary:

```
<ErrorBoundary fallback={<ErrorUI />}>
  <Suspense fallback={<ComponentSkeleton />}>
    <Component />
  </Suspense>
</ErrorBoundary>
```

This eliminates manual `isLoading` checks inside the component.

### shadcn/ui Skeleton Primitive

Use the shadcn `Skeleton` component (`@/components/ui/skeleton`) as the base building block. It renders a `div` with `animate-pulse rounded-md bg-muted`. Compose it with `className` overrides for width, height, and border-radius:

```tsx
<Skeleton className="h-4 w-[250px]" />
<Skeleton className="h-4 w-[200px]" />
<Skeleton className="h-12 w-12 rounded-full" />
```

### Error Boundary as Class Component

React requires error boundaries to be class components. Define `componentDidCatch(error, errorInfo)` for logging and `static getDerivedStateFromError(error)` for updating state. Provide a `resetErrorBoundary` method that sets `hasError` back to `false` and optionally calls an `onReset` callback prop.

### Optimistic Updates with TanStack Query

Use the `useMutation` hook with `onMutate`, `onError`, and `onSettled` callbacks:
- `onMutate`: cancel outgoing queries, snapshot previous data, set optimistic data.
- `onError`: restore the snapshot.
- `onSettled`: invalidate the query to refetch server truth.

### Optimistic Updates with Plain React State

Store the pre-mutation value in a `useRef`. Apply the optimistic state via `setState`. On error, restore from the ref. Use a `useCallback` to wrap the mutation logic and ensure cleanup runs in all code paths.

## Output Format

For each target component, produce:

1. `{ComponentName}Skeleton.tsx` — the skeleton loader component.
2. `{ComponentName}ErrorBoundary.tsx` — the error boundary class component.
3. `{ComponentName}EmptyState.tsx` — the empty state component.
4. `use{ComponentName}Optimistic.ts` — the optimistic UI hook (only if mutations exist).
5. `{ComponentName}WithStates.tsx` — the wrapper that composes all states.

Each file must be self-contained with its own imports. Use the project's existing import alias conventions (typically `@/`). Match the project's existing code style for formatting, naming, and file organization.
