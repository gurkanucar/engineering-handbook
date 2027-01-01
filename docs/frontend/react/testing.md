# Testing

🇬🇧 English | [🇹🇷 Türkçe](testing.tr.md)

Unit and component tests run with Vitest, React Testing Library and MSW. They check what the user sees and does, not how a component is built, so a refactor does not break them. Full flows in a real browser belong to [Playwright](../../testing/e2e-testing-playwright.md).

## What to test where

| Level | Covers | Tool |
| --- | --- | --- |
| Unit | Business rules, parsers, formatters, URL parameter handling | Vitest |
| Component or page | Loading, empty, error and success states; forms; list refresh after a save | Vitest + React Testing Library + MSW |
| End to end | A few critical flows such as login or checkout | Playwright |

Most tests of a React application belong to the middle level. Do not test the UI library, TanStack Query, or styling details.

## Setup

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

An unhandled request fails the test, so no test reaches a real API by accident. The option is called `onUnhandledRequest` before MSW 3.

Add the test run to the [project scripts](project-setup.md):

```json
{
  "scripts": {
    "test": "vitest run",
    "check": "pnpm lint && pnpm typecheck && pnpm test"
  }
}
```

## Rendering with providers

Each test gets its own `QueryClient`; a shared one leaks cached data from one test to the next. Retries are off, otherwise error tests wait for the retry delay.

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

## Example: a page test

The handlers below behave like a small server: the created post appears in the next list response. The test therefore fails if the mutation forgets to invalidate the list.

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

## Rules

- Find elements the way a user does: `getByRole` and `getByLabelText` first, `getByText` next, `getByTestId` last. If a button cannot be found by role and name, a screen reader cannot find it either.
- Use `userEvent`, not `fireEvent`.
- Use `findBy...` for anything that appears later. Never wait with a fixed timeout.
- Mock the network with MSW, not your own hooks or API modules. Mocking a hook hides errors in the key, the request and the cache.
- Test the error and empty states, not only the success state.
- Avoid large snapshots; they get updated without being read.
- Every fixed bug gets a test that fails without the fix.

Route tests use `createMemoryRouter` with the exported `routes` array; see [Routing](routing.md).

## CI

Run `pnpm check` on every pull request and do not merge while it fails. The workflow is in [Code Quality and CI](code-quality-and-ci.md).

## References

- [Vitest: Getting Started](https://vitest.dev/guide/)
- [Testing Library: Query priority](https://testing-library.com/docs/queries/about/#priority)
- [MSW: Node.js integration](https://mswjs.io/docs/integrations/node)
- [TanStack Query: Testing](https://tanstack.com/query/latest/docs/framework/react/guides/testing)
