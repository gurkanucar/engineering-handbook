# React Hook Form and Zod

🇬🇧 English | [🇹🇷 Türkçe](react-hook-form.tr.md)

A summary of the React Hook Form API and the Zod schemas that forms need most. [Forms](forms.md) has the rules for submitting, server errors and unsaved changes. Examples use plain inputs to keep the API visible; in a project, use the `Field` layout from [shadcn/ui Frontend Standards](shadcn-ui.md#10-forms). Written for React Hook Form 7 and Zod 4.

```bash
pnpm add react-hook-form zod @hookform/resolvers
```

## Which API for what

| Need | Use |
| --- | --- |
| Connect a native input | `register('name')` |
| Connect a component without a `ref` to a real input (select, date picker) | `Controller` |
| A list the user can extend | `useFieldArray` |
| Show something that depends on a field | `useWatch` |
| Read values once, in an event handler | `getValues` |
| React to changes without rendering, such as saving a draft | `subscribe` |
| Change a field from code | `setValue` |
| Validate some fields now, such as one wizard step | `trigger(['name'])` |
| Use the form in deeply nested components | `FormProvider` + `useFormContext` |

## A complete schema

One schema with the common field types:

```ts
import * as z from 'zod'

export const profileSchema = z.object({
  name: z.string().trim().min(1, 'Enter your name.').max(50, 'At most 50 characters.'),
  email: z.email('Enter a valid email.'),
  website: z.union([z.literal(''), z.url('Enter a full URL, starting with https://')]),
  age: z.number('Enter your age.').int('Use a whole number.').min(18, 'You must be 18 or older.'),
  birthDate: z.iso.date('Pick a date.'),
  country: z.enum(['tr', 'de', 'us'], 'Select a country.'),
  contactBy: z.enum(['email', 'phone'], 'Choose one.'),
  address: z.object({
    city: z.string().min(1, 'Enter a city.'),
    postalCode: z.string().regex(/^\d{5}$/, 'Use 5 digits.'),
  }),
  links: z.array(z.object({ url: z.url('Enter a valid URL.') })).min(1, 'Add at least one link.'),
  avatar: z
    .instanceof(FileList)
    .refine((files) => files.length === 1, 'Choose a picture.')
    .refine((files) => (files[0]?.size ?? 0) <= 2_000_000, 'The file must be 2 MB or smaller.')
    .transform((files) => files[0]),
  acceptTerms: z.boolean().refine((value) => value, 'Accept the terms to continue.'),
})

export type ProfileInput = z.input<typeof profileSchema>
export type ProfileValues = z.output<typeof profileSchema>
```

A schema can change a value: `trim` cleans the name and `transform` turns a `FileList` into a `File`. The form then holds the **input** type and `onSubmit` receives the **output** type, so pass both to `useForm`. Without transforms, `useForm<z.infer<typeof schema>>` is enough.

```tsx
const form = useForm<ProfileInput, unknown, ProfileValues>({
  resolver: zodResolver(profileSchema),
  defaultValues: {
    name: '',
    email: '',
    website: '',
    birthDate: '',
    address: { city: '', postalCode: '' },
    links: [{ url: '' }],
    acceptTerms: false,
  },
})
const { control, register, formState } = form
const { errors } = formState

return (
  <form onSubmit={form.handleSubmit(onSubmit)} noValidate>
    <label htmlFor="name">Name</label>
    <input id="name" aria-invalid={!!errors.name} {...register('name')} />
    {errors.name && <p role="alert">{errors.name.message}</p>}
    {/* the other fields */}
  </form>
)
```

With a resolver, validation rules inside `register` are ignored. Keep every rule in the schema.

## Field types

| Field | Register | Default | Schema |
| --- | --- | --- | --- |
| Text | `register('name')` | `''` | `z.string().trim().min(1, '...')` |
| Optional text with a format | `register('website')` | `''` | `z.union([z.literal(''), z.url('...')])` |
| Number, slider | `register('age', { valueAsNumber: true })` | none | `z.number('...')` |
| Date | `register('birthDate')` | `''` | `z.iso.date('...')` |
| Select, radio | `register('country')` | none | `z.enum([...], '...')` |
| Checkbox, switch | `register('acceptTerms')` | `false` | `z.boolean()` |
| File | `register('avatar')` | none | `z.instanceof(FileList)` |
| Nested object | `register('address.city')` | nested object | `z.object({ ... })` |

Three traps:

- **An empty text field is `''`, not `undefined`.** `z.string().optional()` therefore accepts it, but `z.email().optional()` rejects it. Use the union from the table.
- **An empty number field is `NaN`** with `valueAsNumber`. That is right for a required number, but an optional one would always fail. Convert it yourself:

```ts
const optionalNumber = (value: string) => (value === '' ? undefined : Number(value))

register('budget', { setValueAs: optionalNumber }) // schema: z.number().optional()
```

- **A date field is a string.** Keep `YYYY-MM-DD` as text. Converting a birthday to `Date` can move it by a day in another time zone.

### Custom components

```tsx
<Controller
  name="startsAt"
  control={control}
  render={({ field }) => (
    <DatePicker value={field.value} onChange={field.onChange} onBlur={field.onBlur} />
  )}
/>
```

## Lists

```tsx
const links = useFieldArray({ control, name: 'links' })

{links.fields.map((field, index) => (
  <div key={field.id}>
    <input aria-label={`Link ${index + 1}`} {...register(`links.${index}.url`)} />
    {errors.links?.[index]?.url && <p role="alert">{errors.links[index].url.message}</p>}
    <button type="button" onClick={() => links.remove(index)}>Remove</button>
  </div>
))}
{errors.links?.root && <p role="alert">{errors.links.root.message}</p>}
<button type="button" onClick={() => links.append({ url: '' })}>Add link</button>
```

- Use `field.id` as the key, never the index.
- Every entry is an object. `useFieldArray` does not support a plain `string[]`; wrap it as `{ url: string }[]`.
- An error about the whole list, such as "add at least one", is in `errors.links.root`.
- Every button that does not submit needs `type="button"`.

## Reading values

`useWatch` re-renders only the component that calls it. Put it in a small child component, not in the form.

`subscribe` runs a callback without rendering:

```ts
useEffect(
  () =>
    subscribe({
      formState: { values: true },
      callback: ({ values }) => saveDraft(values),
    }),
  [subscribe],
)
```

## Setting values

```ts
form.setValue('country', 'tr', { shouldValidate: true, shouldDirty: true })
form.reset() // back to defaultValues
form.reset(savedValues) // new values, and they become the new defaults
```

- `reset(savedValues)` after a save makes `isDirty` `false` again.
- When the form stays open after a save, call `reset` as the last statement of `onSubmit`. If the form also shows `isSubmitSuccessful`, reset in an effect, as the official documentation does.
- A field with `disabled: true` in `register` has the value `undefined` and its data is not sent. To show a value that cannot be edited but is still sent, use the `readOnly` attribute.

## Form state

| State | Use it for |
| --- | --- |
| `errors` | Field messages |
| `isSubmitting` | Disabling the submit button |
| `isDirty` | Warning about unsaved changes |
| `dirtyFields` | Sending only changed fields with `PATCH` |
| `isValid` | A hint only; do not disable the button with it |

Destructure what you need during render. `formState` is a proxy and only tracks the values that were read; reading one inside a condition can miss updates. `isDirty` compares with `defaultValues`, so a missing default makes it wrong.

### When validation runs

The default is right for most forms: nothing is shown before the first submit, and then every change is checked again. Use `mode: 'onTouched'` for a long form, so a field is checked when the user leaves it. Avoid `mode: 'onChange'`; it reports an invalid email after the first letter.

## Zod recipes

### Fields that depend on each other

```ts
const passwordSchema = z
  .object({
    password: z.string().min(12, 'At least 12 characters.'),
    passwordAgain: z.string(),
  })
  .refine((values) => values.password === values.passwordAgain, {
    error: 'The passwords do not match.',
    path: ['passwordAgain'],
  })
```

`path` decides which field shows the message. Zod skips this check while another field of the object has the wrong type, for example an unselected `z.enum`. The user then sees the second message only after fixing the first. The `when` option of `refine` changes that.

### Fields that depend on a choice

```ts
const invoiceSchema = z.discriminatedUnion('type', [
  z.object({ type: z.literal('person'), fullName: z.string().min(1, 'Enter a name.') }),
  z.object({ type: z.literal('company'), taxNumber: z.string().regex(/^\d{10}$/, 'Use 10 digits.') }),
])
```

Only the fields of the selected type are validated, and the others are removed from the result.

### One schema for create and update

```ts
const customerSchema = z.object({
  name: z.string().trim().min(1, 'Enter a name.'),
  email: z.email('Enter a valid email.'),
  note: z.string(),
})

const createCustomerSchema = customerSchema.omit({ note: true })
const updateCustomerSchema = customerSchema.partial()
```

Derive schemas before adding `refine`: `pick` and `omit` throw an error on a schema that already has one.

### Checks that need the server

Do not put a request in an async `refine`. The resolver validates the whole schema, so the request would run again when any other field changes. Show a hint with a debounced query instead:

```tsx
const usernameSchema = z.string().trim().min(3, 'At least 3 characters.')

function UsernameHint({ control }: { control: Control<SignUpValues> }) {
  const username = useDebouncedValue(useWatch({ control, name: 'username' }), 400)
  const { data: isFree } = useQuery({
    queryKey: ['username-availability', username],
    queryFn: ({ signal }) => isUsernameFree(username, signal),
    enabled: usernameSchema.safeParse(username).success,
  })

  return <p role="status">{isFree === false && 'This username is taken.'}</p>
}
```

This is only a hint; someone can take the name a second later. The server decides on submit, and `showServerErrors` puts its answer on the field. See [Forms](forms.md#server-errors).

## Multi-step forms

Keep one `useForm` around all steps and validate only the current one before moving on:

```tsx
function AccountStep({ onNext }: { onNext: () => void }) {
  const { register, trigger } = useFormContext<SignUpValues>()

  async function handleNext() {
    if (await trigger(['username'], { shouldFocus: true })) onNext()
  }

  return (
    <>
      <input aria-label="Username" {...register('username')} />
      <button type="button" onClick={() => void handleNext()}>
        Next
      </button>
    </>
  )
}
```

Wrap the steps in `<FormProvider {...form}>`. Values of a hidden step are kept, because `shouldUnregister` is `false` by default.

## Old patterns to replace

Older code and tutorials often contain these:

| Old | Now | Why |
| --- | --- | --- |
| `z.string().email()` | `z.email()` | Zod 4 moved formats to the top level; the method is deprecated |
| `required_error`, `invalid_type_error`, `errorMap` | `z.enum([...], 'Select one.')`, `error` | Zod 4 removed the first two and renamed `errorMap` to `error` |
| `watch(callback)` | `subscribe({ ... })` | The callback form is deprecated since `subscribe` exists |
| `watch('name')` | `useWatch({ control, name: 'name' })` | `watch` re-renders the whole form, and React Compiler may show a stale value |
| `z.coerce.number()` | `valueAsNumber` + `z.number()` | `coerce` turns an empty field into `0`, and its input type is `unknown` |
| `z.literal(true)` | `z.boolean().refine((value) => value, '...')` | `false` is not a valid default value for the type `true` |
| `disabled={!isValid}` | `disabled={isSubmitting}` | The user cannot press the button to find out what is wrong |

## References

- [React Hook Form: useForm](https://react-hook-form.com/docs/useform)
- [React Hook Form: register](https://react-hook-form.com/docs/useform/register)
- [React Hook Form: useFieldArray](https://react-hook-form.com/docs/usefieldarray)
- [React Hook Form: useWatch](https://react-hook-form.com/docs/usewatch)
- [React Hook Form: subscribe](https://react-hook-form.com/docs/useform/subscribe)
- [React Hook Form: formState](https://react-hook-form.com/docs/useform/formstate)
- [Zod: Defining schemas](https://zod.dev/api)
- [Zod 4: Migration guide](https://zod.dev/v4/changelog)
