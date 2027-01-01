# Authentication ve Korumalı Route'lar

[🇬🇧 English](authentication-and-protected-routes.md) | 🇹🇷 Türkçe

Bu doküman login'in client tarafını anlatır: oturum nerede tutulur, route'lar nasıl korunur ve bir istek `401` döndüğünde ne olur. Kısa ömürlü bir access token ve `HttpOnly` cookie içinde bir refresh token olduğu varsayılır. Sunucu kuralları [Authentication ve Session](../../security/authentication-and-sessions.tr.md), tarayıcı riskleri [Frontend Güvenliği](../../security/frontend-security.tr.md) dokümanındadır. Identity provider kullanılıyorsa yenilemeyi onun SDK'sı yapar; route koruması ve `401` kuralları aynı kalır.

## Kurallar

- Access token bellekte tutulur. `localStorage`'a asla yazılmaz.
- Route koruması yalnızca kullanıcı deneyimi içindir. Her isteği API kontrol eder.
- `401`, oturumun olmadığını veya süresinin dolduğunu söyler: bir kez yenilenir, istek bir kez tekrarlanır.
- `403`, kullanıcının bilindiğini ama yetkisi olmadığını söyler: mesaj gösterilir, yenileme yapılmaz, oturum kapatılmaz.
- Yenileme sırasındaki ağ hatası veya `500`, kullanıcının oturumunu kapatmaz.
- Oturum kapatılınca query cache temizlenir.

## Oturum state'i

Sayfa yenilendiğinde token kaybolur ve uygulama kullanıcının giriş yapıp yapmadığını henüz bilmez. Bu ayrı bir durumdur. Bu durum tanımlanmazsa giriş yapmış kullanıcı her yenilemede kısa bir an login sayfasını görür.

```ts
// src/store/session-store.ts
import { create } from 'zustand'

type SessionStatus = 'checking' | 'signedIn' | 'signedOut' | 'unreachable'

interface SessionStore {
  status: SessionStatus
  accessToken: string | null
}

// No `persist` here: the token must never reach localStorage.
export const useSessionStore = create<SessionStore>()(() => ({
  status: 'checking',
  accessToken: null,
}))
```

Kullanıcının profili sunucu verisidir; bu store'a değil [TanStack Query](server-state-tanstack-query.tr.md)'ye aittir.

## Oturumu yenileme

Bir sayfa süresi dolmuş token ile beş istek gönderirse beşi de `401` döner. Her biri kendi yenilemesini başlatırsa, refresh token'ı her kullanımda değiştiren bir sunucu aynı token'ı iki kez görür, çalınmış sayar ve oturumu sonlandırır. Bu yüzden bütün çağıranlar tek bir yenilemeyi paylaşır. Web Lock aynı işi sekmeler arasında yapar.

```ts
// src/lib/auth/session.ts
import { env } from '@/config/env'
import { ApiError } from '@/lib/api/api-error'
import { useSessionStore } from '@/store/session-store'

let pendingRefresh: Promise<boolean> | null = null

/** Resolves to `true` when a new access token is in the store. */
export function refreshSession(): Promise<boolean> {
  pendingRefresh ??= navigator.locks
    .request('auth-refresh', requestRefresh)
    .finally(() => {
      pendingRefresh = null
    })

  return pendingRefresh
}

async function requestRefresh(): Promise<boolean> {
  const response = await fetch(`${env.apiBaseUrl}/auth/refresh`, {
    method: 'POST',
    credentials: 'include',
  })

  if (response.status === 401) {
    useSessionStore.setState({ status: 'signedOut', accessToken: null })
    return false
  }

  // A 500 is a server problem, not the end of the session.
  if (!response.ok) throw new ApiError(response.status)

  const { accessToken } = (await response.json()) as { accessToken: string }
  useSessionStore.setState({ status: 'signedIn', accessToken })
  return true
}

export async function restoreSession(): Promise<void> {
  useSessionStore.setState({ status: 'checking' })

  try {
    await refreshSession()
  } catch {
    useSessionStore.setState({ status: 'unreachable' })
  }
}
```

Oturum, ilk render'dan önce bir kez geri yüklenir:

```tsx
// src/main.tsx
void restoreSession()

createRoot(rootElement).render(<App />)
```

## 401'i tek yerde ele alma

`401`'i yalnızca ortak API client'ı bilir; sayfalar ve hook'lar bilmez. `apiRequest`, uygulamanın kendi API'si için `fetch` yerine `authorizedFetch` çağırır. Token başka bir origin'e asla gönderilmez.

```ts
// src/lib/api/authorized-fetch.ts
import { refreshSession } from '@/lib/auth/session'
import { useSessionStore } from '@/store/session-store'

function send(url: string, init: RequestInit, accessToken: string | null): Promise<Response> {
  const headers = new Headers(init.headers)
  if (accessToken) headers.set('Authorization', `Bearer ${accessToken}`)

  return fetch(url, { ...init, headers })
}

export async function authorizedFetch(url: string, init: RequestInit = {}): Promise<Response> {
  const usedToken = useSessionStore.getState().accessToken
  const response = await send(url, init, usedToken)
  if (response.status !== 401) return response

  // Another request may have refreshed the token while this one was in flight.
  const currentToken = useSessionStore.getState().accessToken
  const hasNewToken = currentToken !== null && currentToken !== usedToken
  if (!hasNewToken && !(await refreshSession())) return response

  return send(url, init, useSessionStore.getState().accessToken)
}
```

```mermaid
sequenceDiagram
    participant P as Sayfa
    participant F as authorizedFetch
    participant A as API
    P->>F: GET /orders
    F->>A: GET /orders
    A-->>F: 401
    F->>A: POST /auth/refresh (refresh cookie)
    alt refresh token geçerli
        A-->>F: 200 + accessToken
        F->>A: GET /orders
        A-->>F: 200
        F-->>P: 200
    else refresh token süresi dolmuş veya iptal edilmiş
        A-->>F: 401
        F-->>P: 401, status = signedOut
    end
```

Tekrar yalnızca bir kez yapılır. İkinci `401`, çağırana `ApiError` olarak döner.

## Route'ları koruma

Tek bir layout route'u altındaki her şeyi korur; böylece yeni bir sayfa yanlışlıkla korumasız eklenemez:

```tsx
// src/router/RequireSession.tsx
import { Navigate, Outlet, useLocation } from 'react-router'
import { restoreSession } from '@/lib/auth/session'
import { useSessionStore } from '@/store/session-store'
import { RouteLoading } from '@/router/RouteLoading'

export function RequireSession() {
  const status = useSessionStore((state) => state.status)
  const location = useLocation()

  if (status === 'checking') return <RouteLoading fullPage />

  if (status === 'unreachable') {
    return (
      <div role="alert">
        <p>The server cannot be reached.</p>
        <button type="button" onClick={() => void restoreSession()}>
          Try again
        </button>
      </div>
    )
  }

  if (status === 'signedOut') {
    const returnUrl = encodeURIComponent(location.pathname + location.search)
    return <Navigate to={`/login?returnUrl=${returnUrl}`} replace />
  }

  return <Outlet />
}
```

```tsx
{
  element: <RequireSession />,
  children: [
    {
      element: <AppLayout />,
      children: [{ path: 'dashboard', element: <DashboardPage /> }],
    },
  ],
}
```

Oturumun ortasında yenileme başarısız olursa `status` değeri `signedOut` olur ve yönlendirmeyi bu koruma yapar. Başka hiçbir kod login sayfasına yönlendirmez.

Başarılı login'den sonra istenen sayfaya dönülür. `returnUrl` adres çubuğundan gelir; bu yüzden [Open redirect](../../security/frontend-security.tr.md#open-redirect) bölümündeki `safeReturnUrl` ile doğrulanır:

```ts
navigate(safeReturnUrl(searchParams.get('returnUrl')), { replace: true })
```

Kullanıcının yapamayacağı aksiyonlar gizlenir, ama bu yalnızca kolaylıktır. API yine de `403` dönmelidir.

## Oturumu kapatma

1. Logout endpoint'i çağrılır; sunucu refresh token'ı iptal eder ve cookie'yi siler. Cookie'nin `Path` değeri bu endpoint'i kapsamalıdır; `Path=/auth/refresh` ise tarayıcı cookie'yi `/auth/logout`'a göndermez.
2. Store, token olmadan `signedOut` durumuna alınır.
3. `queryClient.clear()` çağrılır. Aksi halde aynı tarayıcıyı kullanan sonraki kişi, öncekinin cache'deki verisini görebilir.

## Testler

- Giriş yapmamış kullanıcı korumalı bir route açtığında doğru `returnUrl` ile login sayfasına gider.
- Paralel beş `401` cevabı tek bir yenileme isteğine yol açar.
- Yenileme endpoint'inden gelen `401` oturumu kapatır; `500` kapatmaz.
- Oturumu kapatmak query cache'i boşaltır.

jsdom'da Web Locks API yoktur; testler `navigator.locks` için küçük bir stub kullanır. Bkz. [Test](testing.tr.md).

## Kaynaklar

- [MDN: Web Locks API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Locks_API)
- [React Router: Navigate](https://reactrouter.com/api/components/Navigate)
- [TanStack Query: QueryClient](https://tanstack.com/query/latest/docs/reference/QueryClient)
