# Forms

🇬🇧 English | [🇹🇷 Türkçe](forms.tr.md)

Forms use React Hook Form and Zod. This document covers behavior: validation, server errors, double submits and unsaved changes. The layout and the field components are in [shadcn/ui Frontend Standards, section 10](shadcn-ui.md#10-forms). For the API itself (field types, lists, schemas), see [React Hook Form and Zod](react-hook-form.md).

## Rules

- The schema is the single source for validation and for the TypeScript type (`z.infer`).
- Give every field a default value; an empty text field is `''`, not `undefined`.
- Never clear the form when a request fails.
- Every failed submit shows a message. Nothing fails silently.
- Client validation helps the user. The server validates everything again.

## Submitting

```tsx
const schema = z.object({
  name: z.string().min(2, 'At least 2 characters.'),
  email: z.email('Enter a valid email.'),
})
type CustomerValues = z.infer<typeof schema>

const form = useForm<CustomerValues>({
  resolver: zodResolver(schema),
  defaultValues: { name: '', email: '' },
})
const { isDirty, isSubmitting } = form.formState
const { blocker, allowLeaving } = useUnsavedChanges(isDirty)

async function onSubmit(values: CustomerValues) {
  try {
    await createCustomer.mutateAsync(values)
  } catch (error) {
    showServerErrors(form, error, 'The customer could not be saved. Try again.')
    return
  }

  allowLeaving()
  await navigate('/customers')
}
```

`mutateAsync` throws on failure, so the error can be written to the form. The mutation hook still owns the cache invalidation; see [Server State](server-state-tanstack-query.md).

## Server errors

The shared API client throws an `ApiError` for every unsuccessful response. Let it carry the `errors` array of the [API error format](../../api/rest/rest-api-design.md):

```ts
// src/lib/api/api-error.ts
export interface ApiFieldError {
  field: string
  message: string
}

export class ApiError extends Error {
  readonly status: number
  readonly fieldErrors: ApiFieldError[]

  constructor(status: number, message?: string, fieldErrors: ApiFieldError[] = []) {
    super(message ?? `Request failed with status ${status}`)
    this.name = 'ApiError'
    this.status = status
    this.fieldErrors = fieldErrors
  }
}
```

One helper turns it into form errors:

```ts
// src/lib/forms/show-server-errors.ts
import type { FieldPath, FieldValues, UseFormReturn } from 'react-hook-form'
import { ApiError } from '@/lib/api/api-error'

/** Writes API validation errors to their fields, and always leaves a form-level message. */
export function showServerErrors<Values extends FieldValues>(
  form: UseFormReturn<Values>,
  error: unknown,
  fallbackMessage: string,
): void {
  const isValidationError = error instanceof ApiError && error.status === 422

  if (isValidationError) {
    for (const { field, message } of error.fieldErrors) {
      // The API sends `items[0].quantity`, React Hook Form expects `items.0.quantity`.
      const name = field.replace(/\[(\d+)\]/g, '.$1') as FieldPath<Values>
      form.setError(name, { type: 'server', message })
    }
  }

  form.setError('root.server', {
    message: isValidationError ? error.message : fallbackMessage,
  })
}
```

The form-level message is always set. It covers a network error, and also a field error for a field this form does not show. Render it above the submit button:

```tsx
{form.formState.errors.root?.server && (
  <p role="alert">{form.formState.errors.root.server.message}</p>
)}
```

## Double submits

Disable the submit button while `isSubmitting` is `true`. This also stops a second submit with the Enter key.

The button does not protect against a retry after a lost connection: the first request may have been saved. For orders and payments, send an `Idempotency-Key`; see [Idempotency-Key](../../api/rest/rest-api-design.md#idempotency-key).

## Unsaved changes

Warn before the user loses a long form. Skip this for a search box or a two-field dialog.

```ts
// src/lib/forms/use-unsaved-changes.ts
import { useEffect, useRef } from 'react'
import { useBlocker } from 'react-router'

export function useUnsavedChanges(isDirty: boolean) {
  const isLeavingAllowed = useRef(false)

  // Navigation inside the application
  const blocker = useBlocker(
    ({ currentLocation, nextLocation }) =>
      isDirty &&
      !isLeavingAllowed.current &&
      currentLocation.pathname !== nextLocation.pathname,
  )

  // Reload, closed tab, or a link to another site
  useEffect(() => {
    if (!isDirty) return

    const warn = (event: BeforeUnloadEvent) => event.preventDefault()
    window.addEventListener('beforeunload', warn)
    return () => window.removeEventListener('beforeunload', warn)
  }, [isDirty])

  const allowLeaving = () => {
    isLeavingAllowed.current = true
  }

  return { blocker, allowLeaving }
}
```

```tsx
<LeaveDialog
  open={blocker.state === 'blocked'}
  onStay={() => blocker.reset?.()}
  onLeave={() => blocker.proceed?.()}
/>
```

`LeaveDialog` is an `AlertDialog`. Call `allowLeaving()` after a successful save; otherwise the form blocks its own redirect. For a closed tab the browser shows its own text, which cannot be changed. `useBlocker` needs the data router from [Routing](routing.md).

## Edit forms

Wait for the record, then mount the form with `defaultValues` from it and `key={record.id}`. Do not copy the record into the form with an effect: a background refetch would overwrite what the user typed.

## Tests

- An invalid form sends no request and shows the field messages.
- A `422` puts the message on the right field and keeps the other values.
- A `500` shows the form-level message.
- A double click sends one request.
- Leaving a changed form asks first; leaving after a save does not.

See [Testing](testing.md).

## References

- [React Hook Form: useForm](https://react-hook-form.com/docs/useform)
- [React Hook Form: setError](https://react-hook-form.com/docs/useform/seterror)
- [Zod](https://zod.dev/)
- [React Router: useBlocker](https://reactrouter.com/api/hooks/useBlocker)
- [MDN: beforeunload](https://developer.mozilla.org/en-US/docs/Web/API/Window/beforeunload_event)
