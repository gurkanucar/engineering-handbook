# Component ve Effect Kuralları

[🇬🇧 English](component-rules.md) | 🇹🇷 Türkçe

React hatalarının çoğu birkaç alışkanlıktan çıkar: gereksiz bir effect, iki yerde saklanan bir değer veya key'i sabit olmayan bir liste. Bu doküman her biri için bir kural verir. Bunların çoğunu yakalayan lint kuralları [Kod Kalitesi ve CI](code-quality-and-ci.tr.md) dokümanında açılır.

## Ne zaman effect yazılır

Effect, component'i **React'in dışındaki** bir şeyle uyumlu tutar: tarayıcı event'i, zamanlayıcı, WebSocket, harita kütüphanesi. React'in dışında bir şey yoksa genellikle daha basit bir yol vardır:

| Yapılmak istenen | Effect yerine |
| --- | --- |
| Props veya state'ten bir değer hesaplamak | Render sırasında hesaplanır |
| Tıklamaya veya form gönderimine tepki vermek | Event handler |
| Veri yüklemek | [TanStack Query](server-state-tanstack-query.tr.md) |
| Kayıt değişince formu sıfırlamak | Component'e verilen `key` |
| Değişikliği üst component'e bildirmek | Event handler içinde üst component'in callback'i çağrılır |

### Saklama, hesapla

```tsx
// ❌ a second copy, updated one render late
const [total, setTotal] = useState(0)
useEffect(() => {
  setTotal(items.reduce((sum, item) => sum + item.price, 0))
}, [items])

// ✅ calculated during render
const total = items.reduce((sum, item) => sum + item.price, 0)
```

### Tepkiyi event'in içine koy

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

### Key ile sıfırla

```tsx
// ❌ the form shows the previous customer for one render
useEffect(() => {
  setName(customer.name)
}, [customer])

// ✅ a new key gives a new component with fresh state
<CustomerEditor key={customer.id} customer={customer} />
```

## Effect'i doğru yazmak

- Bir effect tek iş yapar.
- Bir şey başlatan effect, onu durduran bir cleanup döner.
- Okuduğu her değer dependency listesine yazılır. `exhaustive-deps` susturulmaz; liste döngüye yol açıyorsa effect fazla iş yapıyordur.
- İsmi olan bir hook'a konur; böylece component nasıl yapıldığını değil, ne olduğunu söyler.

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

Geliştirme ortamında StrictMode her component'i iki kez mount eder. Bu bir şeyi bozuyorsa cleanup eksiktir. StrictMode kaldırılmaz.

## Listelerde key

```tsx
// ❌ delete the first row and its input text moves to the next row
{rows.map((row, index) => <EditableRow key={index} row={row} />)}

// ✅ the key belongs to the data
{rows.map((row) => <EditableRow key={row.id} row={row} />)}
```

Index yalnızca sırası hiç değişmeyen, elemanı silinmeyen ve satırlarında state olmayan listede güvenlidir. `Math.random()` asla kullanılmaz; her render satırları yeniden oluşturur.

## State kuralları

- State yerinde değiştirilmez. Yeni bir dizi veya nesne oluşturulur: `setItems([...items, item])`.
- Yeni değer öncekine bağlıysa fonksiyon verilir: `setCount((count) => count + 1)`.
- Birbiriyle çelişebilecek iki değer saklanmaz. `isLoading` ve `isError` yerine tek bir `status` kullanılır.
- State, kullanıldığı yere olabildiğince yakın tutulur. Bkz. [State Nerede Durur](where-state-lives.tr.md).

## Performans

Önce React DevTools Profiler ile ölçülür. Sonra şu sırayla düzeltilir:

1. State aşağı taşınır; böylece daha az component yeniden render olur.
2. Sayfalar ve ağır widget'lar lazy yüklenir; bkz. [Route Lazy Loading](route-lazy-loading.tr.md).
3. Uzun listede yalnızca görünen satırlar render edilir.
4. `useMemo`, `useCallback` veya `memo` eklenir.

Memoization son adımdır, çünkü kod ekler ve tek bir dependency her render'da değişirse sessizce çalışmaz hale gelir. Ölçümde yavaş çıkan bir hesaplama veya `memo` ile sarılmış bir component'e verilen değer için buna değer. React Compiler kullanan projede elle eklenmez.

### Uzun listeler

Öncelik sunucu taraflı pagination'dadır. Log veya sohbet geçmişi gibi bir ekran gerçekten yüzlerce satırı aynı anda gerektiriyorsa `@tanstack/react-virtual` ile yalnızca görünen satırlar render edilir:

```tsx
const scrollRef = useRef<HTMLDivElement>(null)
const virtualizer = useVirtualizer({
  count: events.length,
  getScrollElement: () => scrollRef.current,
  estimateSize: () => 48,
})
```

Tarayıcı araması (`Ctrl+F`) render edilmeyen satırları bulamaz; bu yüzden bir arama alanı sunulur.

### Gerçek kullanıcıyı ölç

Hızlı bir geliştirici bilgisayarı yavaş sayfaları gizler. Core Web Vitals değerleri production'dan `web-vitals` paketiyle raporlanır:

```ts
import { onCLS, onINP, onLCP } from 'web-vitals'

onLCP(sendMetric)
onINP(sendMetric)
onCLS(sendMetric)
```

Ziyaretlerin %75'i için hedefler: LCP en fazla 2,5 sn, INP en fazla 200 ms, CLS en fazla 0,1. `sendMetric`, projenin zaten kullandığı izleme aracına gönderir; bkz. [Hata Yönetimi](error-handling.tr.md).

## Kaynaklar

- [React: You Might Not Need an Effect](https://react.dev/learn/you-might-not-need-an-effect)
- [React: Rules of Hooks](https://react.dev/reference/rules/rules-of-hooks)
- [React: Rendering Lists](https://react.dev/learn/rendering-lists)
- [React: useMemo](https://react.dev/reference/react/useMemo)
- [React Compiler](https://react.dev/learn/react-compiler)
- [TanStack Virtual](https://tanstack.com/virtual/latest)
- [web.dev: Web Vitals](https://web.dev/articles/vitals)
