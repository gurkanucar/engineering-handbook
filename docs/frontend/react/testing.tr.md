# Test

[🇬🇧 English](testing.md) | 🇹🇷 Türkçe

Unit ve component testleri Vitest, React Testing Library ve MSW ile çalışır. Component'in nasıl yazıldığını değil, kullanıcının ne gördüğünü ve ne yaptığını kontrol ederler; bu yüzden refactor testleri bozmaz. Gerçek tarayıcıdaki uçtan uca akışlar [Playwright](../../testing/e2e-testing-playwright.tr.md) ile test edilir.

## Ne nerede test edilir

| Seviye | Kapsam | Araç |
| --- | --- | --- |
| Unit | İş kuralları, parser'lar, biçimlendiriciler, URL parametreleri | Vitest |
| Component veya sayfa | Loading, boş, hata ve başarı durumları; formlar; kayıttan sonra listenin yenilenmesi | Vitest + React Testing Library + MSW |
| Uçtan uca | Login veya ödeme gibi birkaç kritik akış | Playwright |

Bir React uygulamasındaki testlerin çoğu orta seviyededir. UI kütüphanesi, TanStack Query ve stil detayları test edilmez.

## Kurulum

```bash
pnpm add -D vitest jsdom msw @testing-library/react @testing-library/user-event @testing-library/jest-dom
```

```ts
// vite.config.ts
import react from '@vitejs/plugin-react'
import { defineConfig } from 'vitest/config'

export default defineConfig({
  plugins: [react()],
  resolve: { tsconfigPaths: true },
  test: {
    environment: 'jsdom',
    setupFiles: './src/test/setup.ts',
  },
})
```

```ts
// src/test/setup.ts
import '@testing-library/jest-dom/vitest'
import { cleanup } from '@testing-library/react'
import { afterAll, afterEach, beforeAll } from 'vitest'
import { server } from './server'

beforeAll(() => server.listen({ onUnhandledFrame: 'error' }))

afterEach(() => {
  cleanup()
  server.resetHandlers()
})

afterAll(() => server.close())
```

```ts
// src/test/server.ts
import { setupServer } from 'msw/node'

export const server = setupServer()
```

Karşılığı tanımlanmamış bir istek testi düşürür; böylece hiçbir test yanlışlıkla gerçek API'ye gitmez. Bu ayarın adı MSW 3'ten önce `onUnhandledRequest`'tir.

Test çalıştırma, [proje script'lerine](project-setup.tr.md) eklenir:

```json
{
  "scripts": {
    "test": "vitest run",
    "check": "pnpm lint && pnpm typecheck && pnpm test"
  }
}
```

## Provider'larla render etme

Her test kendi `QueryClient`'ını alır; ortak kullanılırsa bir testin cache'deki verisi diğerine sızar. Retry kapalıdır, yoksa hata testleri tekrar deneme süresini bekler.

```tsx
// src/test/render.tsx
import { QueryClient, QueryClientProvider } from '@tanstack/react-query'
import { render } from '@testing-library/react'
import type { ReactElement } from 'react'

export function renderWithProviders(ui: ReactElement) {
  const queryClient = new QueryClient({ defaultOptions: { queries: { retry: false } } })

  return render(<QueryClientProvider client={queryClient}>{ui}</QueryClientProvider>)
}
```

## Örnek: sayfa testi

Aşağıdaki handler'lar küçük bir sunucu gibi davranır: oluşturulan kayıt bir sonraki liste cevabında görünür. Bu yüzden mutation listeyi invalidate etmeyi unutursa test düşer.

```tsx
// src/features/posts/pages/PostsListPage.test.tsx
import { screen } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import { http, HttpResponse } from 'msw'
import { expect, test } from 'vitest'
import { env } from '@/config/env'
import { renderWithProviders } from '@/test/render'
import { server } from '@/test/server'
import { PostsListPage } from './PostsListPage'

const postsUrl = `${env.apiBaseUrl}/posts`

test('shows a new post in the list after it is created', async () => {
  const posts = [{ id: 1, title: 'First post' }]
  server.use(
    http.get(postsUrl, () => HttpResponse.json(posts)),
    http.post(postsUrl, async ({ request }) => {
      const { title } = (await request.json()) as { title: string }
      posts.push({ id: 2, title })
      return HttpResponse.json(posts[1], { status: 201 })
    }),
  )
  const user = userEvent.setup()
  renderWithProviders(<PostsListPage />)

  expect(await screen.findByText('First post')).toBeInTheDocument()
  await user.type(screen.getByLabelText('Title'), 'Second post')
  await user.click(screen.getByRole('button', { name: 'Create' }))

  expect(await screen.findByText('Second post')).toBeInTheDocument()
})

test('shows an error when the list cannot be loaded', async () => {
  server.use(http.get(postsUrl, () => new HttpResponse(null, { status: 500 })))
  renderWithProviders(<PostsListPage />)

  expect(await screen.findByRole('alert')).toHaveTextContent('could not be loaded')
})
```

## Kurallar

- Elemanlar kullanıcının bulduğu gibi bulunur: önce `getByRole` ve `getByLabelText`, sonra `getByText`, en son `getByTestId`. Bir buton rolü ve adıyla bulunamıyorsa ekran okuyucu da bulamaz.
- `fireEvent` yerine `userEvent` kullanılır.
- Sonradan görünen her şey için `findBy...` kullanılır. Sabit süreyle beklenmez.
- Kendi hook'larımız veya API modüllerimiz değil, MSW ile ağ mock'lanır. Hook'u mock'lamak key, istek ve cache hatalarını gizler.
- Yalnızca başarı durumu değil, hata ve boş durumlar da test edilir.
- Büyük snapshot'lardan kaçınılır; okunmadan güncellenirler.
- Düzeltilen her bug için, düzeltme olmadan düşen bir test yazılır.

Route testleri, dışa aktarılan `routes` dizisiyle `createMemoryRouter` kullanır; bkz. [Routing](routing.tr.md).

## CI

Her pull request'te `pnpm check` çalıştırılır ve hata verdiği sürece merge edilmez. Workflow [Kod Kalitesi ve CI](code-quality-and-ci.tr.md) dokümanındadır.

## Kaynaklar

- [Vitest: Getting Started](https://vitest.dev/guide/)
- [Testing Library: Query priority](https://testing-library.com/docs/queries/about/#priority)
- [MSW: Node.js integration](https://mswjs.io/docs/integrations/node)
- [TanStack Query: Testing](https://tanstack.com/query/latest/docs/framework/react/guides/testing)
