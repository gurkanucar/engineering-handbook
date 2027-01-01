# Authentication and Protected Routes

🇬🇧 English | [🇹🇷 Türkçe](authentication-and-protected-routes.tr.md)

This document covers the client side of a login: where the session lives, how routes are protected, and what happens when a request returns `401`. It assumes a short-lived access token and a refresh token in an `HttpOnly` cookie. The server rules are in [Authentication and Sessions](../../security/authentication-and-sessions.md), the browser risks in [Frontend Security](../../security/frontend-security.md). With an identity provider, its SDK does the refresh; the route guard and the `401` rules stay the same.

## Rules

- The access token lives in memory. It is never written to `localStorage`.
- A route guard is for user experience only. The API checks every request.
- `401` means the session is missing or expired: refresh once, then retry once.
- `403` means the user is known but not allowed: show a message, do not refresh, do not sign out.
- A network error or `500` during a refresh does not sign the user out.
- Signing out clears the query cache.

## Session state

After a page reload the token is gone and the app does not know yet whether the user is signed in. That is a separate state. Without it, a signed-in user sees the login page for a moment on every reload.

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

The user's profile is server data, so it belongs in [TanStack Query](server-state-tanstack-query.md), not in this store.

## Refreshing the session

When a page sends five requests with an expired token, all five return `401`. If each one started its own refresh, a server that rotates refresh tokens would see the same token twice, treat it as stolen, and end the session. All callers therefore share one refresh. The Web Lock does the same between tabs.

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

Restore the session once, before the first render:

```tsx
// src/main.tsx
void restoreSession()

createRoot(rootElement).render(<App />)
```

## Handling 401 in one place

Only the shared API client knows about `401`; pages and hooks do not. `apiRequest` calls `authorizedFetch` instead of `fetch` for the application's own API. Never send the token to another origin.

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
    participant P as Page
    participant F as authorizedFetch
    participant A as API
    P->>F: GET /orders
    F->>A: GET /orders
    A-->>F: 401
    F->>A: POST /auth/refresh (refresh cookie)
    alt refresh token is valid
        A-->>F: 200 + accessToken
        F->>A: GET /orders
        A-->>F: 200
        F-->>P: 200
    else refresh token expired or revoked
        A-->>F: 401
        F-->>P: 401, status = signedOut
    end
```

The retry happens once. A second `401` goes back to the caller as an `ApiError`.

## Protecting routes

One layout route guards everything below it, so a new page cannot be added without protection by mistake:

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

When a refresh fails in the middle of a session, `status` becomes `signedOut` and the guard redirects. No other code navigates to the login page.

After a successful login, go back to the requested page. `returnUrl` comes from the address bar, so validate it with `safeReturnUrl` from [Open redirects](../../security/frontend-security.md#open-redirects):

```ts
navigate(safeReturnUrl(searchParams.get('returnUrl')), { replace: true })
```

Hide actions the user may not perform, but treat that as convenience. The API must still return `403`.

## Signing out

1. Call the logout endpoint, so the server revokes the refresh token and clears the cookie. The cookie's `Path` must cover this endpoint; with `Path=/auth/refresh` the browser does not send it to `/auth/logout`.
2. Set the store to `signedOut` with no token.
3. Call `queryClient.clear()`. Otherwise the next user on the same browser can see the previous user's cached data.

## Tests

- A signed-out user who opens a protected route reaches the login page with the right `returnUrl`.
- Five parallel `401` responses cause one refresh request.
- `401` from the refresh endpoint signs the user out; `500` does not.
- Signing out empties the query cache.

jsdom has no Web Locks API, so tests need a small stub for `navigator.locks`. See [Testing](testing.md).

## References

- [MDN: Web Locks API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Locks_API)
- [React Router: Navigate](https://reactrouter.com/api/components/Navigate)
- [TanStack Query: QueryClient](https://tanstack.com/query/latest/docs/reference/QueryClient)
