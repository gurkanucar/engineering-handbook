# State Nerede Durur

[🇬🇧 English](where-state-lives.md) | 🇹🇷 Türkçe

Her değerin tek bir sahibi vardır. Aynı değer iki yerde durursa er ya da geç farklılaşırlar ve ekran yanlış olanı gösterir. State eklemeden önce değerin sahibi sorulur.

## Yeri seçmek

Sorular bu sırayla sorulur; ilk "evet" kararı verir:

```mermaid
flowchart TD
    Q0{"Hesaplanabilir mi?"} -- evet --> A0["Render sırasında hesapla"]
    Q0 -- hayır --> Q1{"Sahibi sunucu mu?"}
    Q1 -- evet --> A1["TanStack Query"]
    Q1 -- hayır --> Q2{"Yenilemede veya paylaşılan linkte kalmalı mı?"}
    Q2 -- evet --> A2["URL"]
    Q2 -- hayır --> Q3{"Gönderilmemiş form girdisi mi?"}
    Q3 -- evet --> A3["React Hook Form"]
    Q3 -- hayır --> Q4{"Bu tarayıcıya ait bir tercih mi?"}
    Q4 -- evet --> A4["Zustand + persist"]
    Q4 -- hayır --> Q5{"Birbirinden uzak component'ler mi kullanıyor?"}
    Q5 -- evet --> A5["Zustand, bellekte"]
    Q5 -- hayır --> A6["useState"]
```

| Yer | Örnekler | Ayrıntı |
| --- | --- | --- |
| Hesaplanan | Toplam fiyat, filtrelenmiş liste, "form geçerli mi" | [Component ve Effect Kuralları](component-rules.tr.md) |
| TanStack Query | Siparişler, kullanıcı profili, yetkiler | [Server State](server-state-tanstack-query.tr.md) |
| URL | Arama metni, filtreler, sıralama, sayfa, aktif sekme | [URL Search Parametreleri](url-search-params.tr.md) |
| React Hook Form | Henüz gönderilmemiş form alanları | [Formlar](forms.tr.md) |
| Zustand + `persist` | Dil, tema, tablo yoğunluğu | [Client State](client-state-zustand.tr.md) |
| Zustand, bellekte | Access token, route'lar arası çok adımlı akış | [Client State](client-state-zustand.tr.md) |
| `useState` | Açık menü, üzerinde durulan satır, seçili satırın id'si | |

`useState` ile başlanır. Kardeş bir component değere ihtiyaç duyarsa değer en yakın ortak üst component'e taşınır. Global store'a ancak bu üst component çok uzaktaysa geçilir.

React Context bir değeri aşağı aktarır; state yönetmez. Tema provider'ı gibi nadiren değişen değerler için kullanılır. Değer değişince onu okuyan her component yeniden render olur.

## Sık yapılan hatalar

### Sunucu verisini kopyalamak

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

Tek istisna düzenleme formudur: sunucu verisiyle başlar, kaydedilene kadar kullanıcıya aittir.

### Kaydın tamamını saklamak

```tsx
// ❌ a copy of the record; it is stale after an edit
const [selectedPost, setSelectedPost] = useState<PostDto | null>(null)

// ✅ store the id, look the record up
const [selectedId, setSelectedId] = useState<number | null>(null)
const selectedPost = posts.find((post) => post.id === selectedId)
```

### Filtreleri `useState` içinde tutmak

Kullanıcı bir kaydı açar, geri döner ve filtreler kaybolmuştur. Liste kimseyle paylaşılamaz da. Filtrelerin yeri URL'dir.

### Her şey için global store

Her dialog ve input tek bir store'a yazarsa her ekran diğerini değiştirebilir ve eski değerler sayfa değişince de kalır. Yerel state component'iyle birlikte kaybolur; çoğu zaman istenen de budur.

## Kaynaklar

- [React: Choosing the State Structure](https://react.dev/learn/choosing-the-state-structure)
- [React: Sharing State Between Components](https://react.dev/learn/sharing-state-between-components)
