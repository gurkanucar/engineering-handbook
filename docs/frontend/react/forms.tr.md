# Formlar

[🇬🇧 English](forms.md) | 🇹🇷 Türkçe

Formlarda React Hook Form ve Zod kullanılır. Bu doküman davranışı anlatır: doğrulama, sunucu hataları, çift gönderim ve kaydedilmemiş değişiklikler. Düzen ve alan component'leri [shadcn/ui Frontend Standartları, bölüm 10](shadcn-ui.tr.md#10-formlar)'dadır. API'nin kendisi (alan tipleri, listeler, şemalar) için bkz. [React Hook Form ve Zod](react-hook-form.tr.md).

## Kurallar

- Doğrulamanın ve TypeScript tipinin (`z.infer`) tek kaynağı şemadır.
- Her alanın varsayılan değeri vardır; boş metin alanı `undefined` değil `''` olur.
- İstek başarısız olunca form asla temizlenmez.
- Başarısız her gönderim bir mesaj gösterir. Hiçbir şey sessizce başarısız olmaz.
- Client doğrulaması kullanıcıya yardım içindir. Sunucu her şeyi yeniden doğrular.

## Gönderme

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

`mutateAsync` başarısızlıkta hata fırlatır; böylece hata forma yazılabilir. Cache invalidation yine mutation hook'una aittir; bkz. [Server State](server-state-tanstack-query.tr.md).

## Sunucu hataları

Ortak API client'ı başarısız her cevap için `ApiError` fırlatır. Bu hata, [API hata formatındaki](../../api/rest/rest-api-design.tr.md) `errors` dizisini de taşır:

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

Tek bir yardımcı fonksiyon bunu form hatalarına çevirir:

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

Form seviyesindeki mesaj her zaman yazılır. Ağ hatasını ve bu formda gösterilmeyen bir alana ait hatayı da kapsar. Gönder butonunun üstünde gösterilir:

```tsx
{form.formState.errors.root?.server && (
  <p role="alert">{form.formState.errors.root.server.message}</p>
)}
```

## Çift gönderim

`isSubmitting` değeri `true` iken gönder butonu devre dışıdır. Bu, Enter tuşuyla ikinci gönderimi de engeller.

Buton, bağlantı koptuktan sonraki tekrar denemeye karşı korumaz: ilk istek kaydedilmiş olabilir. Sipariş ve ödeme için `Idempotency-Key` gönderilir; bkz. [Idempotency-Key](../../api/rest/rest-api-design.tr.md#idempotency-key).

## Kaydedilmemiş değişiklikler

Kullanıcı uzun bir formu kaybetmeden önce uyarılır. Arama kutusu veya iki alanlı dialog için gerekmez.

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

`LeaveDialog` bir `AlertDialog`'dur. Başarılı kayıttan sonra `allowLeaving()` çağrılır; yoksa form kendi yönlendirmesini engeller. Sekme kapatılırken tarayıcı kendi metnini gösterir ve bu değiştirilemez. `useBlocker`, [Routing](routing.tr.md) dokümanındaki data router'ı gerektirir.

## Düzenleme formları

Önce kayıt beklenir, sonra form o kayıttan gelen `defaultValues` ve `key={record.id}` ile mount edilir. Kayıt forma effect ile kopyalanmaz: arka plandaki bir refetch kullanıcının yazdıklarının üzerine yazar.

## Testler

- Geçersiz form istek göndermez ve alan mesajlarını gösterir.
- `422`, mesajı doğru alana yazar ve diğer değerleri korur.
- `500`, form seviyesindeki mesajı gösterir.
- Çift tıklama tek istek gönderir.
- Değişmiş formdan çıkarken sorulur; kayıttan sonra çıkarken sorulmaz.

Bkz. [Test](testing.tr.md).

## Kaynaklar

- [React Hook Form: useForm](https://react-hook-form.com/docs/useform)
- [React Hook Form: setError](https://react-hook-form.com/docs/useform/seterror)
- [Zod](https://zod.dev/)
- [React Router: useBlocker](https://reactrouter.com/api/hooks/useBlocker)
- [MDN: beforeunload](https://developer.mozilla.org/en-US/docs/Web/API/Window/beforeunload_event)
