# Where State Lives

🇬🇧 English | [🇹🇷 Türkçe](where-state-lives.tr.md)

Every value has one owner. When the same value lives in two places, sooner or later they disagree and the screen shows the wrong one. Before adding state, ask who owns the value.

## Choosing the place

Ask in this order; the first "yes" decides:

```mermaid
flowchart TD
    Q0{"Can it be calculated?"} -- yes --> A0["Calculate it during render"]
    Q0 -- no --> Q1{"Does the server own it?"}
    Q1 -- yes --> A1["TanStack Query"]
    Q1 -- no --> Q2{"Should a refresh or a shared link keep it?"}
    Q2 -- yes --> A2["URL"]
    Q2 -- no --> Q3{"Is it unsent form input?"}
    Q3 -- yes --> A3["React Hook Form"]
    Q3 -- no --> Q4{"Is it a preference of this browser?"}
    Q4 -- yes --> A4["Zustand + persist"]
    Q4 -- no --> Q5{"Do distant components need it?"}
    Q5 -- yes --> A5["Zustand, in memory"]
    Q5 -- no --> A6["useState"]
```

| Place | Examples | Details |
| --- | --- | --- |
| Calculated | Total price, filtered list, "is the form valid" | [Component and Effect Rules](component-rules.md) |
| TanStack Query | Orders, the user's profile, permissions | [Server State](server-state-tanstack-query.md) |
| URL | Search text, filters, sort, page, active tab | [URL Search Parameters](url-search-params.md) |
| React Hook Form | Fields of a form that is not sent yet | [Forms](forms.md) |
| Zustand + `persist` | Language, theme, table density | [Client State](client-state-zustand.md) |
| Zustand, in memory | Access token, a multi-step flow across routes | [Client State](client-state-zustand.md) |
| `useState` | Open menu, hovered row, selected row id | |

Start with `useState`. If a sibling needs the value, move it to the closest common parent. Reach for a global store only when that parent is far away.

React Context passes a value down; it does not manage state. Use it for values that rarely change, such as the theme provider. Every consumer re-renders when the value changes.

## Common mistakes

### Copying server data

```tsx
// ❌ the copy does not change when the cache does
const { data } = useQuery(postsQueryOptions(filters))
const [posts, setPosts] = useState<PostDto[]>([])
useEffect(() => {
  if (data) setPosts(data)
}, [data])

// ✅ read the cache directly
const { data: posts = [] } = useQuery(postsQueryOptions(filters))
```

The one exception is an edit form: it starts from server data and then belongs to the user until it is saved.

### Storing the whole record

```tsx
// ❌ a copy of the record; it is stale after an edit
const [selectedPost, setSelectedPost] = useState<PostDto | null>(null)

// ✅ store the id, look the record up
const [selectedId, setSelectedId] = useState<number | null>(null)
const selectedPost = posts.find((post) => post.id === selectedId)
```

### Keeping filters in `useState`

The user opens a record, presses back, and the filters are gone. Nobody can share the list either. Filters belong in the URL.

### A global store for everything

If every dialog and input writes to one store, any screen can change any other screen, and stale values survive navigation. Local state disappears with its component, which is usually what you want.

## References

- [React: Choosing the State Structure](https://react.dev/learn/choosing-the-state-structure)
- [React: Sharing State Between Components](https://react.dev/learn/sharing-state-between-components)
