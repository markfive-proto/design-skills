# Error Handling Patterns

Reference patterns for error boundaries, inline error displays, and mutation failure handling in React + Tailwind + shadcn/ui components.

---

## React Error Boundary Class Component

The canonical error boundary template. Use this as the base for all component-level error boundaries.

```tsx
import React, { Component, ErrorInfo, ReactNode } from "react";
import { Alert, AlertDescription, AlertTitle } from "@/components/ui/alert";
import { Button } from "@/components/ui/button";
import { AlertCircle } from "lucide-react";

interface ErrorBoundaryProps {
  children: ReactNode;
  fallback?: ReactNode;
  onReset?: () => void;
  onError?: (error: Error, errorInfo: ErrorInfo) => void;
}

interface ErrorBoundaryState {
  hasError: boolean;
  error: Error | null;
}

class ComponentErrorBoundary extends Component<ErrorBoundaryProps, ErrorBoundaryState> {
  constructor(props: ErrorBoundaryProps) {
    super(props);
    this.state = { hasError: false, error: null };
  }

  static getDerivedStateFromError(error: Error): ErrorBoundaryState {
    return { hasError: true, error };
  }

  componentDidCatch(error: Error, errorInfo: ErrorInfo): void {
    console.error("Error boundary caught:", error, errorInfo);
    this.props.onError?.(error, errorInfo);
  }

  resetErrorBoundary = (): void => {
    this.props.onReset?.();
    this.setState({ hasError: false, error: null });
  };

  render(): ReactNode {
    if (this.state.hasError) {
      if (this.props.fallback) {
        return this.props.fallback;
      }

      return (
        <Alert variant="destructive">
          <AlertCircle className="h-4 w-4" />
          <AlertTitle>Something went wrong</AlertTitle>
          <AlertDescription className="mt-2">
            <p className="text-sm">
              This section failed to load. The error has been logged.
            </p>
            <Button
              variant="outline"
              size="sm"
              className="mt-3"
              onClick={this.resetErrorBoundary}
            >
              Try again
            </Button>
          </AlertDescription>
        </Alert>
      );
    }

    return this.props.children;
  }
}

export default ComponentErrorBoundary;
```

Customize the `AlertTitle` and description text per component. For example, a project list boundary should say "Unable to load your projects" rather than the generic "Something went wrong."

---

## Inline Error with Retry

Use for data-fetching errors that do not crash the component tree but leave a section without data. Display inline within the component's layout rather than replacing the entire page.

```tsx
import { Alert, AlertDescription, AlertTitle } from "@/components/ui/alert";
import { Button } from "@/components/ui/button";
import { AlertCircle, RefreshCw } from "lucide-react";

interface InlineErrorProps {
  message: string;
  onRetry: () => void;
  isRetrying?: boolean;
}

function InlineError({ message, onRetry, isRetrying = false }: InlineErrorProps) {
  return (
    <Alert variant="destructive">
      <AlertCircle className="h-4 w-4" />
      <AlertTitle>Failed to load</AlertTitle>
      <AlertDescription className="mt-2 flex items-center justify-between">
        <span className="text-sm">{message}</span>
        <Button
          variant="outline"
          size="sm"
          onClick={onRetry}
          disabled={isRetrying}
        >
          <RefreshCw className={`mr-2 h-3.5 w-3.5 ${isRetrying ? "animate-spin" : ""}`} />
          Retry
        </Button>
      </AlertDescription>
    </Alert>
  );
}
```

Usage in a component with TanStack Query:

```tsx
const { data, error, refetch, isRefetching } = useQuery({ queryKey: ["items"], queryFn: fetchItems });

if (error) {
  return (
    <InlineError
      message="Could not load your items. Check your connection and try again."
      onRetry={() => refetch()}
      isRetrying={isRefetching}
    />
  );
}
```

---

## Toast Notification for Mutation Failures

Use for background mutations (optimistic UI) where the main view remains intact but the action failed. Display a toast that describes the failure and optionally offers retry.

```tsx
import { toast } from "sonner";

function handleMutationError(action: string, retryFn?: () => void) {
  toast.error(`Failed to ${action}`, {
    description: "The change could not be saved. Please try again.",
    action: retryFn
      ? {
          label: "Retry",
          onClick: retryFn,
        }
      : undefined,
  });
}
```

Call from a TanStack Query mutation:

```tsx
const mutation = useMutation({
  mutationFn: updateItem,
  onError: (_error, _variables, context) => {
    // Revert optimistic update
    queryClient.setQueryData(["items"], context?.previousItems);
    handleMutationError("update the item", () => mutation.mutate(variables));
  },
});
```

---

## Form Validation Error Display

Use for synchronous and server-side validation errors displayed alongside form fields.

```tsx
import { cn } from "@/lib/utils";

interface FieldErrorProps {
  message?: string;
}

function FieldError({ message }: FieldErrorProps) {
  if (!message) return null;
  return (
    <p className="mt-1.5 text-sm text-destructive" role="alert">
      {message}
    </p>
  );
}
```

For a form-level error summary (e.g., after server-side validation):

```tsx
import { Alert, AlertDescription, AlertTitle } from "@/components/ui/alert";
import { AlertCircle } from "lucide-react";

interface FormErrorSummaryProps {
  errors: string[];
}

function FormErrorSummary({ errors }: FormErrorSummaryProps) {
  if (errors.length === 0) return null;
  return (
    <Alert variant="destructive">
      <AlertCircle className="h-4 w-4" />
      <AlertTitle>Please fix the following errors</AlertTitle>
      <AlertDescription>
        <ul className="mt-2 list-inside list-disc space-y-1 text-sm">
          {errors.map((err, i) => (
            <li key={i}>{err}</li>
          ))}
        </ul>
      </AlertDescription>
    </Alert>
  );
}
```

---

## Network Error Detection and Messaging

Detect common network failure modes and display appropriate messages. Avoid exposing raw HTTP status codes to users.

```tsx
function getErrorMessage(error: unknown): string {
  if (error instanceof TypeError && error.message === "Failed to fetch") {
    return "Unable to connect. Check your internet connection and try again.";
  }

  if (error instanceof Response || (error && typeof error === "object" && "status" in error)) {
    const status = (error as { status: number }).status;
    if (status === 401 || status === 403) {
      return "You don't have permission to access this. Please sign in again.";
    }
    if (status === 404) {
      return "The requested content could not be found. It may have been moved or deleted.";
    }
    if (status === 429) {
      return "Too many requests. Please wait a moment and try again.";
    }
    if (status >= 500) {
      return "The server encountered an error. Please try again in a few minutes.";
    }
  }

  return "An unexpected error occurred. Please try again.";
}
```

---

## Error Recovery Strategies

Match each error type to the appropriate recovery action:

| Error Type | Recovery Action | UI Pattern |
|---|---|---|
| Network timeout / connection lost | Retry the request | Inline error with retry button |
| 401 Unauthorized | Redirect to login | Alert with "Sign in" CTA |
| 403 Forbidden | Explain access restriction | Alert without retry (no point) |
| 404 Not Found | Navigate to parent or home | Alert with "Go back" link |
| 422 Validation error | Highlight invalid fields | Field-level error messages |
| 429 Rate limited | Auto-retry with backoff | Toast with countdown |
| 500+ Server error | Retry after delay | Inline error with retry |
| Render crash (JS error) | Reset error boundary | Error boundary with "Try again" |

Implement auto-retry with exponential backoff for transient errors:

```tsx
async function fetchWithRetry(
  fn: () => Promise<Response>,
  maxRetries = 3,
  baseDelay = 1000
): Promise<Response> {
  for (let attempt = 0; attempt <= maxRetries; attempt++) {
    try {
      const response = await fn();
      if (response.ok || response.status < 500) return response;
      throw response;
    } catch (error) {
      if (attempt === maxRetries) throw error;
      const delay = baseDelay * Math.pow(2, attempt);
      await new Promise((resolve) => setTimeout(resolve, delay));
    }
  }
  throw new Error("Max retries exceeded");
}
```

---

## shadcn Alert and AlertDialog for Errors

Use `Alert` for non-blocking inline errors. Use `AlertDialog` for blocking errors that require user acknowledgment before proceeding (e.g., unsaved changes about to be lost, destructive action confirmation).

AlertDialog for destructive action failure:

```tsx
import {
  AlertDialog,
  AlertDialogAction,
  AlertDialogCancel,
  AlertDialogContent,
  AlertDialogDescription,
  AlertDialogFooter,
  AlertDialogHeader,
  AlertDialogTitle,
} from "@/components/ui/alert-dialog";

interface ErrorDialogProps {
  open: boolean;
  onClose: () => void;
  onRetry: () => void;
  title?: string;
  description?: string;
}

function ErrorDialog({
  open,
  onClose,
  onRetry,
  title = "Action failed",
  description = "The operation could not be completed. Would you like to try again?",
}: ErrorDialogProps) {
  return (
    <AlertDialog open={open} onOpenChange={onClose}>
      <AlertDialogContent>
        <AlertDialogHeader>
          <AlertDialogTitle>{title}</AlertDialogTitle>
          <AlertDialogDescription>{description}</AlertDialogDescription>
        </AlertDialogHeader>
        <AlertDialogFooter>
          <AlertDialogCancel>Cancel</AlertDialogCancel>
          <AlertDialogAction onClick={onRetry}>Try again</AlertDialogAction>
        </AlertDialogFooter>
      </AlertDialogContent>
    </AlertDialog>
  );
}
```

Reserve `AlertDialog` for situations where the user must make a conscious decision. Default to the simpler `Alert` component for informational error displays.
