# Component and Effect Rules

🇬🇧 English | [🇹🇷 Türkçe](component-rules.tr.md)

Most React bugs come from a few habits: an effect that should not exist, a value stored twice, or a list with unstable keys. This document gives one rule for each. [Code Quality and CI](code-quality-and-ci.md) turns on the lint rules that catch most of them.

## When to write an effect

An effect keeps a component in sync with something **outside React**: a browser event, a timer, a WebSocket, a map library. If nothing outside React is involved, there is usually a simpler way:

| You want to | Use instead of an effect |
| --- | --- |
| Calculate a value from props or state | Calculate it during render |
| React to a click or a submit | The event handler |
| Load data | [TanStack Query](server-state-tanstack-query.md) |
| Reset a form when the record changes | A `key` on the component |
| Tell the parent about a change | Call the parent's callback in the event handler |

### Calculate, do not store

```tsx
// ❌ a second copy, updated one render late
const [total, setTotal] = useState(0)
useEffect(() => {
  setTotal(items.reduce((sum, item) => sum + item.price, 0))
}, [items])

// ✅ calculated during render
const total = items.reduce((sum, item) => sum + item.price, 0)
```

### Put the reaction in the event

```tsx
// ❌ the effect has to guess why `isSaved` changed
useEffect(() => {
  if (isSaved) showToast('Saved')
}, [isSaved])

// ✅ the event that caused it does the work
async function handleSave() {
  await save(values)
  showToast('Saved')
}
```

### Reset with a key

```tsx
// ❌ the form shows the previous customer for one render
useEffect(() => {
  setName(customer.name)
}, [customer])

// ✅ a new key gives a new component with fresh state
<CustomerEditor key={customer.id} customer={customer} />
```

## Writing an effect correctly

- One effect does one job.
- An effect that starts something returns a cleanup that stops it.
- List every value it reads in the dependency array. Do not silence `exhaustive-deps`; if the list causes a loop, the effect is doing too much.
- Put it in a named hook, so the component says what happens, not how.

```tsx
export function useIsOnline(): boolean {
  const [isOnline, setIsOnline] = useState(navigator.onLine)

  useEffect(() => {
    const update = () => setIsOnline(navigator.onLine)

    window.addEventListener('online', update)
    window.addEventListener('offline', update)
    return () => {
      window.removeEventListener('online', update)
      window.removeEventListener('offline', update)
    }
  }, [])

  return isOnline
}
```

In development, StrictMode mounts every component twice. If that breaks something, the cleanup is missing. Do not remove StrictMode.

## Keys in lists

```tsx
// ❌ delete the first row and its input text moves to the next row
{rows.map((row, index) => <EditableRow key={index} row={row} />)}

// ✅ the key belongs to the data
{rows.map((row) => <EditableRow key={row.id} row={row} />)}
```

The index is safe only for a list that never changes order, never loses items and has no state in its rows. Never use `Math.random()`; every render would recreate the rows.

## State rules

- Never change state in place. Create a new array or object: `setItems([...items, item])`.
- When the next value depends on the previous one, pass a function: `setCount((count) => count + 1)`.
- Do not store two values that can contradict each other. Use one `status` instead of `isLoading` plus `isError`.
- Keep state as close as possible to where it is used. See [Where State Lives](where-state-lives.md).

## Performance

Measure first, with the React DevTools Profiler. Then fix in this order:

1. Move state down, so fewer components re-render.
2. Load pages and heavy widgets lazily; see [Route Lazy Loading](route-lazy-loading.md).
3. Render only the visible rows of a long list.
4. Add `useMemo`, `useCallback` or `memo`.

Memoization is the last step because it adds code and breaks silently when one dependency changes on every render. It is worth it for a calculation that is measurably slow, or for a value passed to a component wrapped in `memo`. A project that enables React Compiler does not add it by hand.

### Long lists

Prefer server-side pagination. When a screen really needs hundreds of rows at once, such as a log or a chat history, render only what is visible with `@tanstack/react-virtual`:

```tsx
const scrollRef = useRef<HTMLDivElement>(null)
const virtualizer = useVirtualizer({
  count: events.length,
  getScrollElement: () => scrollRef.current,
  estimateSize: () => 48,
})
```

Browser search (`Ctrl+F`) does not find rows that are not rendered, so offer a search field.

### Measure real users

A fast developer laptop hides slow pages. Report Core Web Vitals from production with the `web-vitals` package:

```ts
import { onCLS, onINP, onLCP } from 'web-vitals'

onLCP(sendMetric)
onINP(sendMetric)
onCLS(sendMetric)
```

Targets for 75% of visits: LCP up to 2.5 s, INP up to 200 ms, CLS up to 0.1. `sendMetric` posts to the monitoring tool the project already uses; see [Error Handling](error-handling.md).

## References

- [React: You Might Not Need an Effect](https://react.dev/learn/you-might-not-need-an-effect)
- [React: Rules of Hooks](https://react.dev/reference/rules/rules-of-hooks)
- [React: Rendering Lists](https://react.dev/learn/rendering-lists)
- [React: useMemo](https://react.dev/reference/react/useMemo)
- [React Compiler](https://react.dev/learn/react-compiler)
- [TanStack Virtual](https://tanstack.com/virtual/latest)
- [web.dev: Web Vitals](https://web.dev/articles/vitals)
