# Yük Testi ve Performans

[🇬🇧 English](load-testing.md) | 🇹🇷 Türkçe

Bir API'nin ne kadar yük kaldırdığını ölçmek, darboğazı bulmak ve doğru sırayla düzeltmek için izlenecek yol. Fonksiyonel testler [backend-testing.tr.md](backend-testing.tr.md), [api-testing-postman.tr.md](api-testing-postman.tr.md) ve [e2e-testing-playwright.tr.md](e2e-testing-playwright.tr.md) içinde anlatılır; bu doküman sadece yük ve performansla ilgilenir.

## 1. Önce hedef

Yük testinin doğal bir sonu yoktur. Hedef koymazsanız sonsuza kadar ölçeklendirebilirsiniz; bu yüzden ilk testten önce hedefi yazın.

- **Mevcut trafik:** log'lardan ya da izleme araçlarından bugünkü gerçek tepe trafiği saniyedeki request sayısı olarak bulun.
- **Güvenlik marjı:** beklenen tepe trafiğin **2-3 katını** kaldırmak genellikle yeterlidir.
- **Kırılma noktası:** sistemin *nasıl* bozulduğunu görmek için yaklaşık **10 katına** ya da bozulana kadar çıkın.
- **Kontrol edilebilir bir cümle yazın:**

> Saniyede 1000 request ile 10 dakika boyunca p95 50 ms'nin altında kalır ve request'lerin %1'inden azı başarısız olur.

50 ms bir kural değil, örnektir. Aynı ağ içindeki basit bir okuma için uygundur. Rapor ya da ödeme çağrısının kendi hedefi olmalıdır.

## 2. Gereken kavramlar

| Kavram | Anlamı |
| --- | --- |
| **Latency** | Bir request'in ne kadar sürdüğü |
| **Throughput** | Saniyede kaç request'in tamamlandığı |
| **RPS** | Saniyedeki request sayısı |
| **TPS** | Saniyedeki transaction sayısı. Bir transaction birden fazla request içerebilir; hangisini kastettiğinizi belirtin |
| **VU** | Virtual user: script'i döngüde çalıştıran sanal kullanıcı |
| **Error rate** | Başarısız request'lerin oranı |
| **Saturation** | Bir kaynağın ne kadar dolu olduğu: CPU, connection pool, kuyruk |
| **Knee (diz)** | Latency'nin aniden yükselmeye başladığı yük |

**Little Yasası** bunları birbirine bağlar:

```
işlenmekte olan request = saniyedeki request x saniye cinsinden ortalama latency
```

1000 RPS ve 50 ms'de her an yaklaşık 50 request işlenir. Latency 2 saniyeye çıkarsa bu sayı 2000 olur. Tek bir yavaş sorgunun bütün connection pool'u doldurabilmesinin sebebi budur.

## 3. Yüzdelik değerler

Bütün yanıt sürelerini en hızlıdan en yavaşa sıralayın.

| Metrik | Anlamı | Kullanımı |
| --- | --- | --- |
| **p50** (medyan) | Request'lerin yarısı daha hızlıydı | Tipik request |
| **p90** | %90'ı daha hızlıydı | Sorunun erken işaretleri |
| **p95** | %95'i daha hızlıydı | Genelde kullanılan hedef |
| **p99** | %99'u daha hızlıydı | Ödeme, bankacılık, yüksek trafik |
| **Max** | En yavaş tek request | Donma ve timeout'ları fark etmek. Tek bir ağ kesintisi bile sebep olabilir; hedef olarak kullanmayın |

- p95 = 50 ms, her 100 **request'ten** 95'inin 50 ms veya daha kısa sürdüğü anlamına gelir; 100 *kullanıcıdan* 95'i demek değildir. Bir sayfa 30 request atabilir, yani kullanıcıların çoğu yavaş %5'e er ya da geç denk gelir.
- p99 en kötü senaryo değildir. 1000 RPS'te her saniye 10 request p99'dan da yavaştır.
- **Ortalamayı** hedef olarak kullanmayın. Çok yavaş birkaç request ortalamanın içinde kaybolur.
- Yüzdelik değerlerin ortalaması alınmaz. Dört pod'un p95'i, dört p95 değerinin ortalaması değildir.

## 4. Test türleri

| Tür | Yük | Süre | Cevapladığı soru |
| --- | --- | --- | --- |
| **Smoke** | Birkaç kullanıcı | Saniyeler, dakikalar | Script çalışıyor mu? |
| **Load** | Normal tepe trafik | 5-60 dakika | Hedefi tutturuyor muyuz? |
| **Stress** | Tepe trafiğin üstü | 5-60 dakika | Planlanandan fazlası gelirse ne olur? |
| **Spike** | Ani sıçrama | Birkaç dakika | Kampanyayı ya da push bildirimini atlatır mıyız? |
| **Soak** | Normal | Saatler | Bellek, bağlantı ya da disk sızıntısı var mı? |
| **Breakpoint** | Bozulana kadar artar | Gerektiği kadar | Sınır nerede? |

Her zaman smoke test ile başlayın. Stress ya da spike testinden sonra sistemin **toparlandığını** da kontrol edin.

## 5. Test sırası: darboğazı ayırmak

Basitten karmaşığa gidin. Her adım bir katman ekler; sayılar kötüleşince sebebin hangi katman olduğunu bilirsiniz.

1. **Baseline:** `/healthcheck`. Ağ ve framework yükünü gösterir. Veritabanına sorgu *atmayan* bir health check kullanın.
2. **No I/O:** sadece hesaplama yapan ya da statik veri dönen endpoint'ler. Uygulamanın ham CPU ve bellek kapasitesini gösterir.
3. **Veritabanı okumaları:** `/get` ve `/list`. Sorgu performansını gösterir. Gerçekçi tablo boyutları ve farklı ID'ler kullanın; yoksa sadece veritabanının cache'ini ölçersiniz.
4. **Veritabanı yazmaları:** `create` ve `update`. Tabloları büyütür ve lock çekişmesine yol açabilir; yakından izleyin. Sonrasında veriyi temizleyin.
5. **Karmaşık akışlar:** iş mantığı yoğun endpoint'ler ya da uçtan uca bir kullanıcı yolculuğu.
6. **Karışık trafik:** hepsi birlikte ve production'daki oranlarla, örneğin %90 okuma ve %10 yazma. Endpoint'ler aynı pool ve CPU için yarışır; ayrı sonuçlar bütün resmi göstermez.

## 6. Kullanıcı mı request mi: kapalı ve açık model

Yanlış sonuç almanın en yaygın yolu budur.

| | Kapalı model | Açık model |
| --- | --- | --- |
| Belirlediğiniz | Kullanıcı sayısı | Saniyedeki request (iterasyon) |
| Sonraki request | Önceki bitince başlar | Ne olursa olsun zamanında başlar |
| Sunucu yavaşlarsa | Test de yavaşlar | Request'ler gelmeye devam eder |
| k6 executor'leri | `constant-vus`, `ramping-vus`, `stages` | `constant-arrival-rate`, `ramping-arrival-rate` |
| Uygun olduğu yer | Sayısı sabit istemci ya da worker'lar | Herkese açık API'ler ve web siteleri |

Gerçek ziyaretçiler, sunucunuz yavaşladı diye gelmeyi bırakmaz. Kapalı test ise bırakır: tam da işler kötüye gittiğinde daha az request gönderir ve sorunu gizler. Buna **coordinated omission** denir.

20 saniyelik test sırasında 3 saniye dondurulan küçük bir yerel sunucuda ölçülen sonuç:

| Aynı donma, iki test | Request | p95 | p99 |
| --- | --- | --- | --- |
| Kapalı: 10 kullanıcı, 0,1 sn bekleme | 1660 | 4 ms | 7 ms |
| Açık: saniyede 100 request | 2001 | **1994 ms** | **2803 ms** |

**100 kullanıcı 100 RPS değildir.** Kapalı testte formül şudur:

```
RPS = kullanıcı x iterasyon başına request / (yanıt süreleri + sleep)
```

2 request ve `sleep(1)` içeren bir script 100 kullanıcıyla 100 değil **199 RPS** üretti. Sunucu yavaşladıkça bu sayı düşer. Hedefiniz RPS olarak yazıldıysa arrival-rate executor'ü kullanın.

## 7. Kapasite ve ölçeklendirme

1. **Tek pod'un sınırını bulun.** Hatalar artana ya da latency hedefi aşana kadar yükü adım adım artırın. Son iyi adım pod'un kapasitesidir.
2. **Pod ekleyip tekrarlayın:** 1, 2, 4. Bu bölümde autoscaling'i kapatın; yoksa autoscaler'ı ölçersiniz.
3. **Kusursuz ölçeklenmeyle karşılaştırın.** 4 pod yaklaşık 4 kat vermiyorsa ortak kullandıkları bir şey vardır: veritabanı, lock, bağlantı sınırı ya da makinenin kendisi.
4. **Pay bırakın.** Ölçülen sınırın yaklaşık %60-70'inde çalışın ve bir pod'u kaybetmeye dayanabildiğinizi kontrol edin.

Yerel örnek, yavaş sorgulu tek process:

| Yük | p95 |
| --- | --- |
| 400 RPS | 2 ms |
| 500 RPS | 2 ms |
| 600 RPS | **643 ms** (yalnızca yaklaşık 550 RPS karşılanabildi) |

Önceden bir uyarı gelmedi. Request'ler karşılanabildiğinden hızlı gelmeye başlayınca kuyruk sadece büyür.

| Process | En yüksek RPS | Tek process'e göre |
| --- | --- | --- |
| 1 | 549 | 1x |
| 2 | 980 | 1,8x |
| 4 | 1675 | 3,1x |

Hepsi ve k6'nın kendisi aynı laptop'ı paylaştı; sonucun 4x olmamasının bir sebebi de budur.

Daha çok pod daha çok veritabanı bağlantısı da açar: `pod sayısı x pool boyutu` veritabanının sınırının altında kalmalıdır.

## 8. Test sırasında neler izlenir

k6 sistemin yavaş *olduğunu* söyler. İzleme araçları *nedenini* söyler. İkisine aynı zaman çizelgesinde bakın.

- **Uygulama:** latency, trafik, hatalar, saturation (dört altın sinyal), garbage collection, event loop ya da thread pool, connection pool bekleme süresi.
- **Pod ya da makine:** CPU, CPU throttling, bellek, yeniden başlamalar, ağ, açık dosyalar.
- **Veritabanı:** aktif bağlantılar, yavaş sorgular, lock beklemeleri, disk I/O, cache hit oranı, replication gecikmesi.
- **Yükü üreten makine:** kendi CPU'su ve ağı. %100'deyse laptop'ınızı test ediyorsunuzdur.

Metrikler ve dashboard'lar [../backend/observability.tr.md](../backend/observability.tr.md) içinde anlatılır.

## 9. Veritabanı ve optimizasyon

Ölçün, **tek bir şeyi** değiştirin, tekrar ölçün. Ucuzdan pahalıya gidin:

1. **Execution plan:** yavaş sorguda `EXPLAIN ANALYZE` çalıştırın. Sorguyu gerçekten çalıştırır; yazma işlemlerini transaction içine alıp rollback yapın.
2. **Index:** planın eksik gösterdiğini ekleyin. Her index yazmayı biraz yavaşlatır; körlemesine eklemeyin.
3. **Sorgunun şekli:** N+1 sorgularını kaldırın, yalnızca gereken kolonları seçin, listeleri sayfalayın.
4. **Connection pool:** çok küçükse beklenir, çok büyükse veritabanı kendisiyle yarışır.
5. **Cache:** ilk değil, son adım.

**Cache gerekli mi?** Tek başına yük sayısı bunu söylemez. Yerel örnekte 50 ms hedefiyle 1000 RPS için index yetti:

| 60.000 satır, tek process | Yük | p95 |
| --- | --- | --- |
| Index yok | 600 RPS | 643 ms |
| Index | 1000 RPS | 0,6 ms |
| Index + cache | 1000 RPS | 0,6 ms |

Cache; sorgu iyi bir planla bile pahalıysa, aynı veri tekrar tekrar okunuyorsa ya da ortak sınır veritabanıysa işe yarar. Yanında eski veri, invalidation ve cache stampede sorunlarını da getirir. Kullanıyorsanız hem **dolu** hem **boş** cache ile test edin.

Sorgu iyileştirme (N+1, index, pagination) [../backend/persistence-and-queries.tr.md](../backend/persistence-and-queries.tr.md), cache'in ne zaman ve nasıl kullanılacağı [../backend/caching-and-otp.tr.md](../backend/caching-and-otp.tr.md) içinde anlatılır.

## 10. Araçlar

| Araç | Yazdığınız | İyi olduğu yer | Dikkat |
| --- | --- | --- | --- |
| [k6](https://grafana.com/docs/k6/latest/) | JavaScript | Git'te tutulan ve CI'da çalışan testler, threshold'lar | Script'ler Node.js üzerinde çalışmaz; her npm paketi kullanılamaz |
| [JMeter](https://jmeter.apache.org/) | Arayüz, XML olarak kaydedilir | Çok sayıda protokol, arayüz isteyen ekipler | Testi arayüzde hazırlayın, yükü komut satırından çalıştırın |
| [Gatling](https://docs.gatling.io/) | Java, Kotlin, Scala, JavaScript, TypeScript | JVM ekipleri, ayrıntılı HTML raporlar | Tek dosyalık araçlara göre daha çok kurulum |
| [Locust](https://docs.locust.io/) | Python | Python ekipleri, özel kullanıcı davranışı | Bir process yaklaşık bir CPU çekirdeği kullanır; fazlası için worker ekleyin |
| [Artillery](https://www.artillery.io/docs) | YAML + JavaScript | Node.js ekipleri, hızlı senaryolar | Büyük yükler birden fazla worker ister |
| [Vegeta](https://github.com/tsenart/vegeta) | Komut satırı | Tek satırda sabit request hızı | Çok adımlı kullanıcı akışı yok |
| [hey](https://github.com/rakyll/hey), [oha](https://github.com/hatoo/oha), [wrk](https://github.com/wg/wrk) | Komut satırı | Hızlı bir ilk sayı | Varsayılan olarak kapalı model |

Bir tercihiniz yoksa **k6** ile başlayın. 10 saniyelik bir kontrol için **hey** ya da **oha** kullanın:

```bash
hey -z 10s -c 50 http://localhost:8080/healthcheck
```

## 11. Örnek k6 script'i

Yükü saniyedeki request olarak sabitler ve her endpoint için ayrı hedef koyar.

```js
import http from 'k6/http';
import { check } from 'k6';

const BASE_URL = __ENV.BASE_URL || 'http://localhost:8080';

export const options = {
  scenarios: {
    api: {
      executor: 'ramping-arrival-rate', // açık model: sunucu yavaşlasa da yük düşmez
      startRate: 10,
      timeUnit: '1s',
      preAllocatedVUs: 50,
      maxVUs: 500,
      stages: [
        { duration: '30s', target: 10 },  // ısınma
        { duration: '1m', target: 50 },   // yükselt
        { duration: '2m', target: 100 },  // hedefe çık: saniyede 100 iterasyon
        { duration: '2m', target: 100 },  // sabit tut: asıl sonuç burada
        { duration: '30s', target: 0 },   // soğuma
      ],
    },
  },
  thresholds: {
    http_req_failed: ['rate<0.01'],                    // hata %1'in altında
    checks: ['rate>0.99'],                             // check tek başına testi başarısız saymaz
    dropped_iterations: ['count==0'],                  // k6 yetişemedi: VU sayısını artır
    'http_req_duration{name:health}': ['p(95)<20'],
    'http_req_duration{name:products}': ['p(95)<50'],
  },
};

export default function () {
  // bir iterasyon = 2 request, yani saniyede 100 iterasyon = 200 RPS
  const health = http.get(`${BASE_URL}/healthcheck`, { tags: { name: 'health' } });
  check(health, { 'health: status is 200': (r) => r.status === 200 });

  // her seferinde farklı sayfa; yoksa hep cache'teki aynı satırı ölçeriz
  const page = Math.floor(Math.random() * 100) + 1;
  const list = http.get(`${BASE_URL}/api/v1/products?page=${page}`, { tags: { name: 'products' } });
  check(list, {
    'products: status is 200': (r) => r.status === 200,
    'products: body is not empty': (r) => r.body && r.body.length > 0,
  });
}
```

```bash
k6 run load_test.js
k6 run -e BASE_URL=https://staging.example.com load_test.js
```

Yükü kademeli artırmadan sabit tutmak için senaryoyu `constant-arrival-rate` ile değiştirin:

```js
api: {
  executor: 'constant-arrival-rate',
  rate: 100,           // her timeUnit'te başlatılan iterasyon sayısı
  timeUnit: '1s',
  duration: '2m',
  preAllocatedVUs: 50, // başta hazırlanan VU sayısı
  maxVUs: 200,         // yanıtlar yavaşlarsa k6 en fazla bu kadar VU açar
},
```

Bir threshold tutmazsa k6 sıfırdan farklı bir kodla (99) çıkar; aynı komut CI'da da kapı görevi görür. Her pull request'te kısa bir smoke sürümünü, tam testi ise zamanlanmış olarak çalıştırın.

## 12. Sık yapılan hatalar

- **Production'ı ya da başkasının servisini izinsiz test etmek.** Karşı taraf için saldırı gibi görünür. Ödeme, e-posta ve SMS sağlayıcılarını mock'layın.
- **k6'yı API ile aynı makinede çalıştırmak.** Aynı CPU için yarışırlar. Öğrenmek için uygundur, gerçek sayılar için değil.
- **Boş veritabanı.** 100 satırda her sorgu hızlıdır.
- **Tek kullanıcı, tek ürün ID'si.** Cache'i ölçersiniz.
- **Küçük bir staging sunucusu.** Sonuç çarpılarak production boyutuna taşınamaz.
- **Isınma yapmamak.** Boş cache, JIT ve boş pool'lar ilk saniyeleri kötü gösterir.
- **Yalnızca başarılı request'leri ölçmek.** Hızlı dönen bir 500 hatası harika latency gibi görünür.
- **Aradaki sınırları unutmak:** rate limiter, WAF, load balancer, CDN.
- **Aynı anda üç şeyi değiştirmek.** Hangisinin işe yaradığını bilemezsiniz.
- **Testi bir kez çalıştırmak.** Tekrarlayın; sonuçlar çok farklıysa nedenini bulun.

## 13. Kontrol listesi

- Hedef yazılı: yük, süre, p95, error rate
- İzin alındı, ortam güvenli
- Veri, trafik karışımı ve pod boyutu gerçekçi
- İzleme araçları aynı zaman çizelgesinde açık
- Smoke test geçiyor
- Baseline, no I/O, okuma, yazma, karmaşık, karışık
- Tek pod'un sınırı, ardından 2 ve 4
- Her seferinde tek değişiklik ve yeniden ölçüm
- Toparlanma kontrol edildi
- Smoke test CI'da, test verisi temizlendi

*Ölçülen sayılar küçük bir yerel denemeden gelir: Node.js ve 60.000 satırlık SQLite, k6 0.57, hepsi 8 çekirdekli tek bir laptop'ta. Kıyaslama için değil, örüntüyü görmek için kullanın.*
