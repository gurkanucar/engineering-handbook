# React Hook Form ve Zod

[🇬🇧 English](react-hook-form.md) | 🇹🇷 Türkçe

React Hook Form API'sinin ve formlarda en çok gereken Zod şemalarının özeti. Gönderme, sunucu hataları ve kaydedilmemiş değişiklik kuralları [Formlar](forms.tr.md) dokümanındadır. API açık görünsün diye örneklerde düz input kullanılır; projede [shadcn/ui Frontend Standartları](shadcn-ui.tr.md#10-formlar) içindeki `Field` düzeni kullanılır. React Hook Form 7 ve Zod 4 için yazılmıştır.

```bash
pnpm add react-hook-form zod @hookform/resolvers
```

## Hangi iş için hangi API

| İhtiyaç | Kullanılan |
| --- | --- |
| Native bir input'u bağlamak | `register('name')` |
| Gerçek bir input'a `ref` vermeyen component'i bağlamak (select, tarih seçici) | `Controller` |
| Kullanıcının eleman ekleyebildiği liste | `useFieldArray` |
| Bir alana bağlı olarak bir şey göstermek | `useWatch` |
| Event handler içinde değeri bir kez okumak | `getValues` |
| Render etmeden değişikliğe tepki vermek, örneğin taslak kaydetmek | `subscribe` |
| Alanı koddan değiştirmek | `setValue` |
| Bazı alanları hemen doğrulamak, örneğin sihirbazın bir adımı | `trigger(['name'])` |
| Formu derindeki component'lerde kullanmak | `FormProvider` + `useFormContext` |

## Tam bir şema

Sık kullanılan alan tiplerini içeren tek bir şema:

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

Şema bir değeri değiştirebilir: `trim` ismi temizler, `transform` ise `FileList`'i `File`'a çevirir. Bu durumda form **input** tipini tutar, `onSubmit` ise **output** tipini alır; `useForm`'a ikisi de verilir. Dönüşüm yoksa `useForm<z.infer<typeof schema>>` yeterlidir.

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

Resolver varken `register` içindeki doğrulama kuralları dikkate alınmaz. Bütün kurallar şemada durur.

## Alan tipleri

| Alan | Register | Varsayılan | Şema |
| --- | --- | --- | --- |
| Metin | `register('name')` | `''` | `z.string().trim().min(1, '...')` |
| Formatı olan isteğe bağlı metin | `register('website')` | `''` | `z.union([z.literal(''), z.url('...')])` |
| Sayı, slider | `register('age', { valueAsNumber: true })` | yok | `z.number('...')` |
| Tarih | `register('birthDate')` | `''` | `z.iso.date('...')` |
| Select, radio | `register('country')` | yok | `z.enum([...], '...')` |
| Checkbox, switch | `register('acceptTerms')` | `false` | `z.boolean()` |
| Dosya | `register('avatar')` | yok | `z.instanceof(FileList)` |
| İç içe nesne | `register('address.city')` | iç içe nesne | `z.object({ ... })` |

Üç tuzak:

- **Boş metin alanı `undefined` değil `''` olur.** Bu yüzden `z.string().optional()` onu kabul eder ama `z.email().optional()` reddeder. Tablodaki union kullanılır.
- **Boş sayı alanı** `valueAsNumber` ile `NaN` olur. Zorunlu sayı için bu doğrudur, ama isteğe bağlı sayı her zaman hata verir. Dönüşüm elle yapılır:

```ts
const optionalNumber = (value: string) => (value === '' ? undefined : Number(value))

register('budget', { setValueAs: optionalNumber }) // schema: z.number().optional()
```

- **Tarih alanı string'dir.** `YYYY-MM-DD` metin olarak tutulur. Doğum gününü `Date`'e çevirmek, başka bir saat diliminde günü kaydırabilir.

### Özel component'ler

```tsx
<Controller
  name="startsAt"
  control={control}
  render={({ field }) => (
    <DatePicker value={field.value} onChange={field.onChange} onBlur={field.onBlur} />
  )}
/>
```

## Listeler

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

- Key olarak `field.id` kullanılır, asla index kullanılmaz.
- Her eleman bir nesnedir. `useFieldArray` düz `string[]` desteklemez; `{ url: string }[]` şeklinde sarılır.
- "En az bir tane ekle" gibi listenin tamamına ait hata `errors.links.root` içindedir.
- Form göndermeyen her butona `type="button"` verilir.

## Değer okumak

`useWatch` yalnızca çağrıldığı component'i yeniden render eder. Formun kendisine değil, küçük bir alt component'e konur.

`subscribe`, render etmeden bir callback çalıştırır:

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

## Değer yazmak

```ts
form.setValue('country', 'tr', { shouldValidate: true, shouldDirty: true })
form.reset() // back to defaultValues
form.reset(savedValues) // new values, and they become the new defaults
```

- Kayıttan sonra `reset(savedValues)` çağrılınca `isDirty` yeniden `false` olur.
- Form kayıttan sonra açık kalıyorsa `reset`, `onSubmit`'in son satırı olur. Form `isSubmitSuccessful` değerini de gösteriyorsa resmi dokümandaki gibi effect içinde reset edilir.
- `register` içinde `disabled: true` verilen alanın değeri `undefined` olur ve verisi gönderilmez. Düzenlenemeyen ama yine de gönderilen değer için `readOnly` attribute'u kullanılır.

## Form state'i

| State | Ne için kullanılır |
| --- | --- |
| `errors` | Alan mesajları |
| `isSubmitting` | Gönder butonunu devre dışı bırakmak |
| `isDirty` | Kaydedilmemiş değişiklik uyarısı |
| `dirtyFields` | `PATCH` ile yalnızca değişen alanları göndermek |
| `isValid` | Yalnızca ipucu; butonu bununla devre dışı bırakma |

Gereken değerler render sırasında destructure edilir. `formState` bir proxy'dir ve yalnızca okunan değerleri takip eder; koşul içinde okunan değerin güncellemesi kaçabilir. `isDirty`, `defaultValues` ile karşılaştırır; eksik bir varsayılan onu yanlış yapar.

### Doğrulama ne zaman çalışır

Varsayılan çoğu form için doğrudur: ilk gönderimden önce hiçbir şey gösterilmez, sonra her değişiklik yeniden kontrol edilir. Uzun formda `mode: 'onTouched'` kullanılır; alan, kullanıcı ondan çıkınca kontrol edilir. `mode: 'onChange'` kullanılmaz; ilk harften sonra e-postanın geçersiz olduğunu söyler.

## Zod tarifleri

### Birbirine bağlı alanlar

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

Mesajın hangi alanda görüneceğini `path` belirler. Nesnenin başka bir alanının tipi yanlışsa, örneğin seçilmemiş bir `z.enum` varsa, Zod bu kontrolü atlar. Kullanıcı ikinci mesajı ancak ilkini düzeltince görür. `refine`'ın `when` seçeneği bunu değiştirir.

### Seçime bağlı alanlar

```ts
const invoiceSchema = z.discriminatedUnion('type', [
  z.object({ type: z.literal('person'), fullName: z.string().min(1, 'Enter a name.') }),
  z.object({ type: z.literal('company'), taxNumber: z.string().regex(/^\d{10}$/, 'Use 10 digits.') }),
])
```

Yalnızca seçilen tipin alanları doğrulanır, diğerleri sonuçtan çıkarılır.

### Oluşturma ve güncelleme için tek şema

```ts
const customerSchema = z.object({
  name: z.string().trim().min(1, 'Enter a name.'),
  email: z.email('Enter a valid email.'),
  note: z.string(),
})

const createCustomerSchema = customerSchema.omit({ note: true })
const updateCustomerSchema = customerSchema.partial()
```

Yeni şemalar `refine` eklenmeden önce türetilir: `pick` ve `omit`, `refine` içeren bir şemada hata fırlatır.

### Sunucuya sorulan kontroller

Async `refine` içine istek konmaz. Resolver şemanın tamamını doğrular; başka bir alan değişince de istek yeniden gider. Bunun yerine debounce edilmiş bir sorguyla ipucu gösterilir:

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

Bu yalnızca bir ipucudur; ismi bir saniye sonra başkası alabilir. Kararı gönderimde sunucu verir ve `showServerErrors` cevabı alana yazar. Bkz. [Formlar](forms.tr.md#sunucu-hataları).

## Çok adımlı formlar

Bütün adımların etrafında tek bir `useForm` durur ve ilerlemeden önce yalnızca mevcut adım doğrulanır:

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

Adımlar `<FormProvider {...form}>` ile sarılır. `shouldUnregister` varsayılan olarak `false` olduğu için gizlenen adımın değerleri korunur.

## Değiştirilecek eski kalıplar

Eski kodlarda ve eğitimlerde sık görülenler:

| Eski | Şimdi | Neden |
| --- | --- | --- |
| `z.string().email()` | `z.email()` | Zod 4 formatları üst seviyeye taşıdı; metot deprecated |
| `required_error`, `invalid_type_error`, `errorMap` | `z.enum([...], 'Select one.')`, `error` | Zod 4 ilk ikisini kaldırdı, `errorMap`'in adını `error` yaptı |
| `watch(callback)` | `subscribe({ ... })` | `subscribe` geldiğinden beri callback'li kullanım deprecated |
| `watch('name')` | `useWatch({ control, name: 'name' })` | `watch` bütün formu yeniden render eder ve React Compiler ile eski değer gösterebilir |
| `z.coerce.number()` | `valueAsNumber` + `z.number()` | `coerce` boş alanı `0` yapar ve input tipi `unknown` olur |
| `z.literal(true)` | `z.boolean().refine((value) => value, '...')` | `false`, `true` tipi için geçerli bir varsayılan değildir |
| `disabled={!isValid}` | `disabled={isSubmitting}` | Kullanıcı neyin yanlış olduğunu görmek için butona basamaz |

## Kaynaklar

- [React Hook Form: useForm](https://react-hook-form.com/docs/useform)
- [React Hook Form: register](https://react-hook-form.com/docs/useform/register)
- [React Hook Form: useFieldArray](https://react-hook-form.com/docs/usefieldarray)
- [React Hook Form: useWatch](https://react-hook-form.com/docs/usewatch)
- [React Hook Form: subscribe](https://react-hook-form.com/docs/useform/subscribe)
- [React Hook Form: formState](https://react-hook-form.com/docs/useform/formstate)
- [Zod: Defining schemas](https://zod.dev/api)
- [Zod 4: Migration guide](https://zod.dev/v4/changelog)
