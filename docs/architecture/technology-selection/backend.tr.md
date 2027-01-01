# Backend Dili ve Framework

[🇬🇧 English](backend.md) | 🇹🇷 Türkçe

Bu doküman, yeni bir backend'in hangi dil ve HTTP framework'üyle yazılacağını belirler. Üç seçenek vardır: **Go ile chi**, **TypeScript ile Hono** ve **Java ile Spring Boot**. Seçim; projenin ölçeğine, ekibin ne bildiğine, sunucu kaynaklarının ne kadar kısıtlı olduğuna ve projenin ne kadar kurumsal ve uzun ömürlü olduğuna göre yapılır. Java başlangıç noktası değil, son seçenektir. API tasarım kuralları hangi stack seçilirse seçilsin aynıdır: bkz. [REST API Tasarım Rehberi](../../api/rest/rest-api-design.tr.md).

## Ölçeğe göre özet

| Ölçek | Seçim | Neden (tek satır) |
| --- | --- | --- |
| Küçük, kaynak kısıtlı | Go + chi | Tek küçük binary, düşük bellek, hızlı açılış; ucuz VPS'e, edge veya IoT cihazına sığar |
| Küçük, kaynak sorun değil | TypeScript + Hono | En hızlı geliştirme; React frontend'le aynı dil |
| Orta | TypeScript + Hono (kaynak veya performans önemliyse Go + chi) | Tek ekip için yüksek verim; istek başı maliyet veya bellek kısıt olunca Go |
| Büyük, kurumsal, uzun ömürlü | Java + Spring Boot | Güvenlik, transaction, entegrasyon ve yıllarca çalışacak çok ekip için olgun ekosistem |

## Varsayılan seçim ve nedeni

- **Önce ekibin deneyimi gelir.** Ekip bu üç seçenekten birini zaten production'da iyi işletiyorsa, tablo başka bir şey gösterse bile bu onu korumak için güçlü bir nedendir. Aşağıdaki kurallar, ekibin belirgin bir deneyimi yoksa veya kesin bir sınır (bellek, açılış süresi, cihaz) bilinen seçeneği eliyorsa karar verir.
- **Kaynaklar kısıtlıysa küçük projeler Go + chi ile başlar.** Go servisi tek bir statik binary'ye derlenir, boşta az bellek kullanır ve neredeyse anında açılır. Çok sayıda küçük process tek bir ucuz VPS'e sığar. Aynı kod ARM kartlar ve edge cihazlar için de derlenir: bir binary tek bir işletim sistemi ve CPU tipinde çalışır, bu yüzden her hedef için `GOOS` ve `GOARCH` ile ayrı derlenir. Binary'nin statik olduğundan emin olmak için `CGO_ENABLED=0` verilir. chi, standart `net/http` paketinin üzerinde ince bir router'dır; öğrenilecek ve güncellenecek framework yükü azdır. Go 1.22'den beri `net/http` de metot ve path parametresi eşler (`GET /orders/{id}`); bu yüzden çok küçük bir servis chi'ye ihtiyaç duymayabilir. chi, middleware ve route grupları için hâlâ işe yarar.
- **Kaynaklar sorun değilse varsayılan TypeScript + Hono'dur.** Bu kural orta ölçekli projeler için de geçerlidir. Frontend zaten TypeScript'tir (React + Vite, bkz. [frontend.tr.md](frontend.tr.md)); böylece tüm ürün tek dille yazılır, tipler ve doğrulama şemaları paylaşılabilir ve bir geliştirici frontend ile backend arasında rahatça geçiş yapar. Hono küçüktür, Web Standard `Request`/`Response` üzerine kuruludur ve Node.js, Bun, Deno ve edge runtime'larında çalışır.
- **Java + Spring Boot son seçenektir.** Sadece proje büyük, kurumsal, önemli ve uzun yıllar yaşayacaksa ve bu doğası daha ağır runtime'ı ve daha büyük kod tabanını haklı çıkarıyorsa seçilir. "Güvenli seçim" olduğu düşünüldüğü için seçilmez.
- **Bir ürün, bir dil.** Tek bir modüler monolit içinde stack'ler karıştırılmaz. İkinci bir dil, ancak bir modül kanıtlanmış bir nedenle ayrı bir servise bölündüğünde ortaya çıkar (bkz. [architecture-style.tr.md](architecture-style.tr.md)).

Hangi stack seçilirse seçilsin her backend aynı temeli sağlar:

- OpenAPI sözleşmesi varsa (önerilir, zorunlu değil) gerçek davranışla aynıdır.
- Her girdinin (body, query, path, header) sunucuda doğrulanması.
- Her istekte trace ID taşıyan yapısal (JSON) loglar.
- Container platformu için liveness ve readiness endpoint'leri.
- Deploy sırasında çalışan, versiyonlu veritabanı migration'ları.
- Environment variable'larla konfigürasyon; image içinde secret yok.
- Graceful shutdown: yeni istek almayı bırak, süren işi bitir, sonra çık.
- CI'da build edilen ve Docker Compose ile deploy edilen bir Docker image'ı (bkz. [deployment.tr.md](deployment.tr.md)).

## Seçenekler

### Go + chi

- **Ne zaman seçilir:** RAM, CPU veya maliyetin gerçek bir sınır olduğu küçük ve orta projeler: ucuz VPS, tek sunucuda çok sayıda küçük servis, edge veya IoT cihazları, CLI benzeri worker'lar, yüksek trafikli endpoint'ler.
- **Sinyaller:** hedef sunucunun belleği az; servis hızlı açılmalı veya çok sayıda instance olarak çalışmalı; iş yükünde çok sayıda concurrent bağlantının yanında gerçek CPU işi de var (I/O ağırlıklı işi Node.js de iyi yürütür, yani tek başına I/O bir neden değildir); teslim edilecek şey kurulacak runtime'ı olmayan tek bir binary.
- **Ödünleşimler:** başka ekosistemlerin hazır verdiği şeyler (doğrulama, ORM benzeri eşleme, admin araçları) için daha çok el yazımı kod gerekir. Hata yönetimi açık ve uzundur. TypeScript frontend'le paylaşılan tip yoktur; köprü OpenAPI sözleşmesidir. chi sadece routing ve middleware verir; veritabanı erişimi (ör. `database/sql`, `pgx`, `sqlc`), doğrulama ve konfigürasyon ayrıca seçilir ve proje bazında standartlaştırılmalıdır.
- **İşletme maliyeti:** üçü içinde en düşüğü. Küçük bir Docker image'ı (çoğunlukla distroless veya scratch tabanlı), düşük boşta bellek, JIT ısınması yok.

### TypeScript + Hono

- **Ne zaman seçilir:** kaynakların sorun olmadığı küçük projeler ve varsayılan olarak orta projeler: tek ekibin geliştirdiği ürünler, SaaS'lar, paneller ve bunların API'leri.
- **Sinyaller:** ekip React frontend'i zaten TypeScript'le yazıyor; teslim hızı instance başı bellekten daha önemli; tipler veya Zod şemaları istemci ile sunucu arasında paylaşılmalı.
- **Ödünleşimler:** Hono küçük bir web framework'üdür: routing, middleware ve yardımcılar verir, tam bir stack vermez; ORM, doğrulama, background job'lar ve DI projede seçilir (seçim projeler arasında aynı tutulur). npm dependency ağacı büyüktür; düzenli güncelleme ve denetim gerekir. CPU ağırlıklı iş event loop'u bloklar; worker thread'lere veya ayrı bir worker process'e taşınmalıdır. Runtime'da tip güvenliği sadece girdinin doğrulandığı yerde vardır.
- **İşletme maliyeti:** orta. Bir Node.js process'i Go binary'sinden belirgin şekilde fazla, tipik bir JVM servisinden ise çok daha az bellek kullanır. Build kodu bundle etmiyorsa `node_modules` yüzünden image'lar büyür.

### Java + Spring Boot

- **Ne zaman seçilir:** büyük, kurumsal, önemli ve uzun ömürlü projeler: birden fazla ekip, karmaşık iş kuralları, diğer kurumsal sistemlerle yoğun entegrasyon, sıkı güvenlik ve denetim gereksinimleri.
- **Sinyaller:** alan; olgun transaction yönetimi, Spring Security, batch işleme veya çok sayıda standart entegrasyon gerektiriyor; proje yıllarca, değişen ekipler tarafından bakılacak; kurum zaten JVM işletiyor ve bu yetkinlikte işe alım yapıyor.
- **Ödünleşimler:** en ağır seçenektir: daha fazla bellek, daha yavaş açılış, daha fazla konfigürasyon ve annotation'lar ile auto-configuration üzerinden daha fazla "sihir". Karşılığında üçü içinde en eksiksiz ekosistemi sunar. Uzun ömürlü olmak güncellemesiz olmak değildir: Java LTS sürümleri yıllarca desteklenir, ama her Spring Boot minor sürümü yalnızca yaklaşık 13 ay açık kaynak güncellemesi alır; düzenli yükseltme planlanır veya uzatılmış destek satın alınır. Küçük bir projede kullanmak fayda getirmeden maliyet ekler.
- **İşletme maliyeti:** en yüksek. JVM servisleri instance başına daha fazla RAM ister ve daha geç açılır; container içinde heap boyutunu ayarlamak işin parçasıdır. GraalVM native image çok daha hızlı açılır ve daha az bellek kullanır, ama build yavaşlar, reflection ve dinamik özellikler ek ayar ister. Virtual thread'ler başka bir sorunu çözer: tek instance'ın aynı anda daha çok bloklayan I/O yürütmesini sağlar; açılışı veya CPU işini hızlandırmaz.

## Ölçülmüş örnek

Aynı küçük API (`GET /orders/{id}` JSON döner) üç şekilde yazıldı ve tek bir dizüstü bilgisayarda çalıştırıldı (Apple Silicon, macOS, Ocak 2027). Değerler 5 çalıştırmanın ortancasıdır.

| Stack | Açılıştan sonra ilk cevap | Boşta bellek | Build çıktısı |
| --- | --- | --- | --- |
| Go 1.24 + chi | 8 ms | 10 MB | 5,7 MB binary, başka bir şey gerekmez |
| Node.js 22 + Hono | 49 ms | 56 MB | 0,1 MB bundle, ayrıca Node.js |
| Java 25 + Spring Boot 4.2 | 0,9 sn | 267 MB | 20 MB jar, ayrıca JVM |

Bu tablo bir sıralamadır, söz değildir. Gerçek bir servise veritabanı havuzu, kütüphaneler ve cache eklenir; JVM de makineye göre değişen varsayılan heap ayarlarıyla çalıştırıldı. Saniyedeki istek sayısı hakkında bir şey söylemez. Sayılara göre karar vermeden önce kendi servisini ölç.

## Üç seçeneğin dışında

- **Python:** ürünün çekirdeği makine öğrenmesi veya veri kütüphaneleriyse seçilir. Ana backend'in yanında ayrı bir servis olarak tutulur.
- **C# ve ASP.NET Core:** kurum zaten .NET ile çalışıyorsa Spring Boot'un yerine iyi bir seçenektir.
- **NestJS:** TypeScript ekibi her parçayı tek tek seçmek yerine modüllü ve dependency injection'lı tam bir framework istiyorsa bir seçenektir.

Her ek stack kendi build'ini, güncellemelerini ve bilgisini ister; yalnızca net bir nedenle eklenir.

## Örnek senaryolar

Bunlar kararların nasıl uygulandığını gösteren örnek senaryolardır. Gerçek projeler değildir.

| Senaryo | Ölçek | Kısıtlar | Seçim | Neden |
| --- | --- | --- | --- | --- |
| Tek kart bilgisayarda çalışan ev sensörü gateway'i | Küçük | Az RAM, ARM cihaz, gözetimsiz çalışmalı | **Go + chi** | ARM için derlenmiş tek binary, küçük bellek ayak izi |
| Randevu planlama için B2B SaaS | Orta | Tek ekip, orta trafik, React frontend | **TypeScript + Hono** | Orta ölçek için varsayılan; paylaşılan tipler geliştirmeyi hızlandırır |
| Düşük maliyetli sunucularda multi-tenant izleme ajanı veri toplama | Orta | Yüksek istek hızı, instance başı maliyet önemli | **Go + chi** | Kaynak ve performans, paylaşılan tiplerden daha önemli |
| Sigorta poliçe ve hasar platformu | Büyük | Birden fazla ekip, uzun ömür, çok sayıda kurumsal entegrasyon, denetimler | **Java + Spring Boot** | Kurumsal doğası daha ağır stack'i haklı çıkarır |

## Bir sonraki seviyeye ne zaman geçilir

Çalışan bir ürünün dilini değiştirmek pahalıdır. Sadece net sinyallerle ve modül modül geçilir; asla her şey bir anda yeniden yazılmaz.

- **Hono → Go (aynı ölçek):** faturadaki ana maliyet kalemi instance başı bellek veya CPU; p95 gecikmesine Node.js process'indeki CPU işi hâkim; servisin bugünkünden daha küçük bir sunucuda çalışması gerekiyor. Önce ucuz çözümler denenir: yavaş sorgular düzeltilir, CPU işi worker thread'lere taşınır, birden fazla process çalıştırılır. Yol: sıcak modül aynı OpenAPI sözleşmesinin arkasında ayrılır, Go + chi ile yeniden yazılır, trafik ona yönlendirilir, geri kalanı TypeScript'te kalır.
- **Hono veya Go → Spring Boot:** proje birden fazla ekibe büyümüş, alan kurumsal özellikler (karmaşık transaction'lar, batch işler, standart kurumsal entegrasyonlar) gerektiriyor ve projenin uzun yıllar yaşaması bekleniyor. Yol: yeni sınırlı modüller Spring Boot ile yazılır; mevcut modüller ancak zaten büyük değişiklik gerektirdiklerinde taşınır.
- **Geçiş nedeni değildir:** bir framework'ün popülerliği, tek bir yavaş sorgu (sorgu düzeltilir; bkz. [database.tr.md](database.tr.md)) veya hiçbir ölçüm ihtiyacı göstermeden "ölçeğe hazır olma" isteği.

## Anti-pattern'ler

- Bir benchmark güzel göründü diye ekipte kimsenin production'da işletmediği bir stack seçmek.
- Küçük veya orta bir proje için "kurumsal varsayılan" diye Spring Boot seçmek.
- Tek bir modüler monolit içinde iki backend dilini karıştırmak.
- Çalışan bir servisi ölçülmüş bir neden olmadan başka bir dilde yeniden yazmak.
- CPU ağırlıklı işi (görsel işleme, büyük rapor üretimi) Node.js event loop'unda çalıştırmak.
- Kütüphane seçimlerini (ORM, doğrulama, loglama) proje bazında sabitlemek yerine her geliştiriciye bırakmak.
- chi veya Hono'yu tam bir framework sanıp her projede üzerine kendi el yapımı framework'ünü kurmak.
- TypeScript'te "tipler zaten söylüyor" diye girdi doğrulamasını atlamak.
