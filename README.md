# GDD: Günlük Birleştirme Bulmacası (çalışma adı)

| | |
|---|---|
| Sürüm | v0.3: tek motor (Dart), Java + Spring, PostgreSQL + Redis, GlitchTip, Matomo |
| Tarih | 2026-11-27 |
| Platform | Android (Flutter), sonra iOS |
| Durum | Taslak. Her bölüm gözden geçirilip onaylanacak. |

Bu dokümanda **v0** ile işaretlenen sayılar başlangıç önerisidir. Kesin değerler prototipte oynanarak ayarlanacak.

## Bölümler

| # | Dosya | Konu |
|---|---|---|
| 00 | [00-vision.md](00-vision.md) | Vizyon, oyun sütunları, hedef kitle, pazar ve rakipler |
| 01 | [01-core-rules.md](01-core-rules.md) | Tahta, hareket, birleştirme, kare üretimi, skor, günün kuralları |
| 02 | [02-daily-and-competition.md](02-daily-and-competition.md) | Günlük döngü, sıralamalar, meydan okuma, lig, seri, paylaşım, hile önleme |
| 03 | [03-ux-ui.md](03-ux-ui.md) | Ekran akışı, wireframe'ler, kontroller, tutorial, erişilebilirlik |
| 04 | [04-art-audio.md](04-art-audio.md) | Görsel dil, animasyon, ses |
| 05 | [05-tech-overview.md](05-tech-overview.md) | Mimari, paket yapısı, backend, veri modeli, doğrulama |
| 06 | [06-monetization-analytics.md](06-monetization-analytics.md) | Gelir modeli, reklam kuralları, eventler, KPI'lar, büyüme ve reklam bütçesi |
| 07 | [07-scope-roadmap.md](07-scope-roadmap.md) | MVP kapsamı, kapsam dışı, kilometre taşları |
| 08 | [08-learning-roadmap.md](08-learning-roadmap.md) | Kilometre taşlarına bağlı öğrenme planı |
| 09 | [09-market-analysis.md](09-market-analysis.md) | Pazar analizi: doğrudan rakipler, günlük bulmaca pazarı, Türkiye, çıkarımlar |
| — | [open-questions.md](open-questions.md) | Açık kararlar |

## Karar günlüğü

| Tarih | Karar | Gerekçe |
|---|---|---|
| 2026-11-27 | Teknoloji olarak **Flutter** seçildi | Tek kod tabanıyla Android ve iOS. 2D ve UI ağırlıklı bir oyun için uygun. Geliştirme Mac'te yapıldığı için iOS simülatöründe de erken test edilebilir. |
| 2026-11-27 | Çıkış sırası **önce Android, tutarsa iOS** | Play Console tek seferlik 25$, Apple yıllık 99$. Talep önce düşük maliyetle doğrulanır. |
| 2026-11-27 | **Gerçek zamanlı 1v1 2048 fikrinden vazgeçildi** | Pazarda zaten var (2048 Multiplayer, 2048 Showdown, 2048 Fight) ve hiçbiri öne çıkmamış. Yeni bir oyunda eşleşecek oyuncu bulunamama riski çok yüksek. Teknik maliyeti en yüksek seçenek. |
| 2026-11-27 | **Günlük bulmaca + asenkron rekabet** (A seçeneği) seçildi | Bulmaca, 2026'da anlamlı büyüyen tek büyük tür. Herkes aynı bulmacayı oynadığı için rakip beklemek gerekmiyor. Paylaşım ile organik büyüme mümkün. 4–8 haftalık MVP'ye uygun. |
| 2026-11-27 | İleride **roguelite + ghost PvP** (B seçeneği) moduna büyüme hedefi | Tekrar izleme altyapısı (hamle listesi) ghost PvP'nin temeli olur. Bu pahalı iş, oyuncu kitlesi kanıtlandıktan sonra yapılır. |
| 2026-11-27 | GDD, koddan **ayrı bir depoda** (`project-grid-gdd`) Markdown olarak tutulacak | Tasarım dokümanı kod geçmişinden bağımsız versiyonlanır ve ayrıca paylaşılabilir. Kod `project-grid` deposunda. |
| 2026-11-27 | Ürün "2048" adını ve görünümünü kullanmayacak | Mekanik türün ortak malı ama isim ve görünüm değil. Mağazada yüzlerce klondan ayrışmak için de gerekli. |
| 2026-11-27 | Backend **Java + Spring Boot**, **kendi sunucularımızda** çalışacak; Firebase kullanılmayacak | Geliştirici Spring'e aşina ve kendi sunucuları var. Veri ve maliyet kontrolü bizde, üçüncü taraf bulut bağımlılığı yok. |
| 2026-11-27 | Kullanıcı verisi, hata kayıtları ve analitik **kendi sunucularımızda** tutulacak | Veri sorumlusu biziz; KVKK/GDPR yükümlülükleri ve hesap silme [05 §4.4](05-tech-overview.md#44-veri-sorumluluğu-kvkk--gdpr)'te. |
| 2026-11-27 | **MVP'de gelir modeli yok** | Önce oyuncuların geri gelip gelmediği ölçülecek. Gelir v1.1'de, KPI'lar hedefe yakınsa. |
| 2026-11-27 | Görsel efekt ve **haptik** oyun hissinin ana parçası olarak ayrıntılı tasarlandı | Bu türde tatmin büyük ölçüde efekt ve titreşimden gelir. Ayrıntılar [04 §2–3](04-art-audio.md#2-görsel-efektler-juice)'te. |
| 2026-11-27 | Joker karesi çok renkli geçişe çevrildi | Vurgu rengindeki ilk hali 4096/8192 kareleriyle karışıyordu. |
| 2026-11-27 | Oyun kuralları **tek motor**: yalnızca Dart `core`. Sunucu, derlenmiş `engine` programını Spring konteynerinin içinden `ProcessBuilder` ile çağırır. | Dart JVM için derlenemiyor. Ayrı bir servis ya da Java'da ikinci bir motor yerine en sade çözüm: kurallar tek yerde, kayma riski yok, Spring yalnızca veri + API. |
| 2026-11-27 | Çökme raporları için kendi sunucumuzda **GlitchTip** | Açık kaynak, Sentry uyumlu, veri bizde. |
| 2026-11-27 | Analitik için kendi sunucumuzda **Matomo**; asıl KPI'lar oyun veritabanından SQL ile | Geliştirici başka sitelerinde de Matomo kullanıyor. Kohort/huni raporları ücretli eklenti olduğu için asıl metrikler Matomo'ya bağımlı değil. |
| 2026-11-27 | **PostgreSQL + Redis**: PostgreSQL tek doğru kaynak, Redis türetilmiş veri (sıralama, oran sınırlama, önbellek) | Hızlı sıralama sorguları. Redis kaybolursa PostgreSQL'den yeniden kurulur. |
| 2026-11-27 | Bulmaca kurulumu (duvar, taş, karışık gün kuralları) ayrı bir **K akışından** yapılır ([01 §8.1](01-core-rules.md#81-bulmaca-kurulumu)) | Kurulum, kare akışlarını (Q, P) kaydırmaz. Kural `core` yazılırken netleşti. |
| 2026-11-27 | Doğrulamada tek bir geçersiz hamle **bütün gönderimi** geçersiz kılar. Bitmemiş oyun `finished: false` ile döner ([01 §11](01-core-rules.md#11-tekrar-oynatma-ve-doğrulama)). | İstemci geçersiz hamle kaydetmez, böyle bir dizi ancak oynanmış oyunla oynanmamışsa oluşur. Yarıda bırakılan oyunun kabulü sunucunun kararı. |
| 2026-11-27 | Tahta boyutu **3×3 ile 8×8** arası ([01 §1](01-core-rules.md#1-bulmaca-tanımı)) | 3×3 tutorial için, 8×8 makul üst sınır. Motor bu aralığın dışındaki tanımları reddeder. |
| 2026-11-27 | Yayıncı markası **GulByte**, alan adı **gulbyte.com** (Cloudflare Registrar, DNS Cloudflare'de) | Oyun ve sonraki uygulamalar aynı çatı altında. Ad, alan adı ve web'de benzersiz. "Burak GÜL" geliştirici adı, 2024'te etkinlik nedeniyle kapanan eski Play hesabında kaldığı için kullanılamıyor. |
| 2026-11-27 | **Play Console kişisel hesabı** "GulByte" açıldı, doğrulamalar ve tacir beyanı tamam | Şirket yok. Kişisel hesap olduğu için 12 testçi / 14 gün kapalı test kuralı geçerli. Tacir olduğu için ad, adres ve telefon ilk yayınla birlikte mağazada herkese açık görünecek. Ayrıntılar kod deposunda: `docs/play-console-kurulum.md`. |
| 2026-11-27 | Gelir başlayınca **GVK 20/B istisna hesabıyla** tahsil edilecek | Şirket kurmadan %15 stopajla nihai vergileme. Play ve AdMob ödemeleri yalnızca bu hesaba gelecek. Sınır ve şartlar ilk gelirden önce teyit edilecek. |
| 2026-11-27 | **gulbyte.com** tanıtım sitesi yayında: statik site, nginx, vega sunucusu (Almanya), EN/TR | Play'e web sitesi ve gizlilik politikası adresi gerekiyordu. Sitenin gizlilik sayfası `/privacy` ve `/tr/gizlilik`. Oyunun sayfaları `/ikizle/privacy` ve `/tr/ikizle/gizlilik` yoluyla eklenecek. |
| 2026-11-27 | Site analitiği **Matomo log analytics**: sitede JS izleyici yok, IP loga yazılmadan kısaltılıyor | Engelleyici atlatma yok, çerez bildirimi gerekmiyor. Matomo Türkiye'de olduğu için AB'den Türkiye'ye tam IP aktarılmıyor. |
| 2026-11-27 | Destek adresi `support@gulbyte.com` (Cloudflare Email Routing) | Herkese açık adres markalı. Google'ın kritik bildirimleri doğrudan Gmail'e geliyor. |
| 2026-11-28 | Android paket adı (`applicationId`) **`com.gulbyte.katla`** | Play'e ilk yüklemeden sonra değiştirilemez, oyunun görünen adından bağımsız tutuldu. Türkçe karakter yok. Görünen ad (açık soru #1) ayrıca seçilecek. |
| 2026-11-28 | Meydan okuma linki **web'de de oynanabilecek** (yalnızca linkle açılan bulmaca, tam web sürümü yok). Web'de reklam yok. | Paylaşımın önündeki "önce uygulamayı yükle" engeli kalkar; Wordle ve Waffle bu türde web'le büyüdü ([09 §5](09-market-analysis.md#5-günlük-bulmaca-pazarı)). Web bir oyuncu kazanma kanalı; reklam çerez onayı getirir ve dönüşümü düşürür ([06 §4](06-monetization-analytics.md#web-sürümünde-reklam)). Teknoloji ve skorun nereye yazılacağı açık soru #18, #19. |
| 2026-11-28 | Mağaza metinlerinde "2048" yalnızca açıklamada "2048 tarzı" olarak geçecek; ürün adında ve görsellerde yok | Aramada "2048" baskın, tamamen yok saymak görünürlüğü düşürür. Ad ve görselde kullanmamak ayrışma ilkesini korur. |
| 2026-11-28 | Kapalı test ve ilk çıkışta **ücretli reklam bütçesi 0 $**; KPI'lar tutarsa 100–300 $'lık ölçme testi | Oyuncu başı beklenen gelir (5–10 sent) yükleme maliyetinin (0,5–5 $) çok altında. Önce tutunma ve paylaşım kanıtlanır ([06 §6](06-monetization-analytics.md#6-büyüme-ve-reklam-bütçesi-oyuncu-kazanma)). |
| 2026-11-28 | Depolar **`project-grid`** (kod) ve **`project-grid-gdd`** (GDD) olarak yeniden adlandırıldı (eski adları `project-2048ish`, `project-2048ish-gdd`). Uzak depolar GitHub'da `burakkggul/project-grid` ve `burakkggul/project-grid-gdd`. | Depo adları ürün adından bağımsız. Ürün adı hâlâ açık (soru #1). |
| 2026-11-29 | **M1 kapandı.** Eğlence testi geliştiricinin kendi oyunuyla yeterli görüldü; uygulama ekosisteme giriş denemesi. Asıl ölçüm kapalı testte (M4) Matomo ve KPI'larla. | 5+ kişilik test planlanmıştı. Erken veriyi Matomo topluyor, ayarlar gerekirse M4'ten önce bir kez gözden geçirilir. |
| 2026-11-29 | Oyun ayarları `v0` değerleriyle kesinleşti: hamle bütçesi **60** (Cumartesi 90, Pazar 70), kombo **`(k+1)/2`**, yeni kare **%90 2 / %10 4**, taş **2 can, kırılınca +32** | M1 boyunca bu değerlerle oynandı, değiştirmeyi gerektiren bir şey çıkmadı. M2'de sunucu doğrulaması ve sıralamalar başladıktan sonra değişiklik eski skorları karşılaştırılamaz yapacağı için şimdi sabitlendi. |
| 2026-11-29 | Günün kuralı **sabit haftalık takvimden** gelir ([01 §8](01-core-rules.md#8-günün-kuralları-haftalık-takvim-utc-günü)) | "Perşembe taş günü" gibi bir alışkanlık yaratır. Pratik modunda kural serbest seçilir. |
| 2026-11-29 | Günlük bulmaca **hamle bütçeli**; süreli oyun (90 sn) yalnızca pratikte, sıralamaya girmez | Sunucu süreyi hamle listesinden doğrulayamıyor. Süreli günlük mod, hamle zaman damgası doğrulaması ([02 §9](02-daily-and-competition.md#9-hile-önleme)) yapılırsa sonra eklenebilir. |
| 2026-11-29 | Durum yönetimi Flutter'ın yerleşik **`ChangeNotifier`**'ı; Riverpod kullanılmadı | Pratik modunun durumu tek bir denetleyicide toplanıyor, ek kütüphaneye gerek çıkmadı. Online katmanda (M2) ihtiyaç doğarsa yeniden değerlendirilir. |
| 2026-11-29 | Ürün adı **Ikizle** (TR mağaza: "İkizle", logo: "ikizle"). Paket adı `com.gulbyte.katla` olarak kalır. Oyun sayfaları `gulbyte.com/ikizle` altında. | App Store (TR) ve Google Play aramasında eşi yok. TMview'de (EUIPO, TÜRKPATENT ve diğer ofisler) "ikizle" markası yok; en yakınlar ilgisiz sektörlerde "İkizler" markaları ve AB'de yalnızca simülasyon yazılımı (sınıf 9) ve danışmanlık için tescilli "Ikiz" (Ikiz Holding B.V.). Türkçede büyük "I" noktasız okunduğu için Türkçe yazımda "İ" kullanılır. Elenenler: Katla (aynı türde oyun var), Ikiro (Fransa'da oyun sınıflarında tescilli), Pairly, Doubly, Sumday, Twofold, Gridday (mağazada dolu). |
| 2026-11-29 | **Kapalı test (M4) evdeki sunucuda, canlı (M5) Türkiye'de bir VPS'te.** Uygulama alan adıyla bağlanır, geçiş DNS değişikliğiyle olur; beta verisi canlıya taşınır. | Beta için maliyet yok, 20–25 testçi için yük önemsiz. Canlıda ev bağlantısının kesinti, upload hızı ve IP'nin açığa çıkması riskleri kabul edilmedi. İki durumda da oyuncu verisi Türkiye'de kaldığı için KVKK yurt dışı aktarımı gerekmiyor (açık soru #14 kapandı). Sunucu kurulumu ve işletimi geliştiricide. |
| 2026-11-29 | Anonim hesap: uygulamanın ürettiği **kurulum kimliği hesabın anahtarı**; aynı kimlikle gelen aynı hesaba girer. Erişim token'ı JWT (HS256, 1 saat), yenileme token'ı 180 gün ve **tek kullanımlık** (iptal edilmiş token tekrar gelirse kullanıcının bütün token'ları iptal). Kimlik ve token'ların yalnızca SHA-256 özeti saklanır. `DELETE /v1/me` hesabı ve bağlı veriyi **kalıcı** siler. | Token kaybolsa da hesap kaybolmaz; çalınan yenileme token'ı fark edilir. Veritabanı sızsa bile kimlik ve token'lar kullanılamaz. KVKK ve Play hesap silme kuralı için yumuşak silme yerine gerçek silme. Play Integrity doğrulaması M4'te açılacak (istekte alanı var). |
| 2026-11-29 | Resmî deneme gönderimi: aynı hamle dizisi tekrar gelirse **aynı sonuç** döner, farklı dizi reddedilir; oynanamaz dizi kaydedilmez (422). Gönderim gün bittikten sonra **24 saat** daha kabul edilir. Sıra ve yüzdelik ("oyuncuların %X'inden iyi") gönderim anındaki duruma göre döner. | Çevrimdışı istemci gönderimi güvenle yeniden deneyebilir. Skoru sunucu hesapladığı için dizi tekrarının bir faydası yok. Ek süre, gece yarısına yakın oynayıp bağlantısı geç gelen oyuncuyu kaybetmemek için. |
| 2026-11-29 | Sıralama şimdilik **doğrudan PostgreSQL'den** (`(date, score)` indeksi, pencere fonksiyonları); Redis sıralı kümesi oyuncu sayısı gerektirince önüne konacak. Eşit skorlar aynı sırayı paylaşır, listede önce gönderen önde. | Beta ve ilk çıkış ölçeğinde (binler) PostgreSQL yeterince hızlı. Redis ile ikinci bir kopya tutmak, hesap silme ve işaretleme gibi durumlarda tutarlılık işi getiriyordu. Redis Compose'ta duruyor (oran sınırlama ve önbellek için). |
| 2026-11-29 | Seri veritabanında tutulmaz, oyuncunun **gönderdiği günlerden her seferinde hesaplanır**. Seri bozulduğunda biriken dondurucular kalır. | Ek süreyle geç gönderilen bir gün de seriye doğru oturur, sayaç bozulmaz. Oyuncu başına yılda en fazla 365 satır. |
| 2026-11-29 | Zorluk botu: açgözlü arama (1–2 hamle ileri, oyun deterministik olduğu için kesin), stratejiler değerlendirme ağırlıkları ve dikkatsizlik oranıyla çeşitlenir. Referans medyanlar kalibrasyonla sabitlendi (kural başına 40 seed, karışık günde **kural çiftine göre ayrı** referans). Banda giren seed 20 denemede bulunamazsa en yakını seçilir. | Tarihsel oyuncu verisi henüz yok. Karışık günde kural çiftleri arasında medyan 3 kata kadar değişiyor, tek referans çoğu günü reddederdi. Bant çoğunlukla tıkanan duvarlı tahtaları eliyor. Üretim bir gün için ~0,3 sn. |
| 2026-11-29 | Uygulamanın açılış ekranı **günün bulmacası**; pratik oradan açılır. Paylaşım metninde bağlantı şimdilik `gulbyte.com/ikizle`. | Ürünün merkezi günlük ritüel. Meydan okuma linki (M3) gelince bağlantı ona döner. |
| 2026-11-29 | Kod deposunun dizinleri: `flutter-app` (uygulama), `api` (Spring backend, içinde Dart `engine`), `core` (kökte, uygulama ve sunucunun ortak kuralları), `compose` (Docker Compose). `core` ve `engine` ayrı paket kalır. | Geliştiricinin tercihi: kökten bakınca uygulama, backend ve kurulum ayrı görünsün. `core` iki tarafın da kullandığı için ikisinin dışında. `engine` yalnızca sunucunun parçası; `core` ise web'e de derlenebilecek kadar temiz kalmalı. |
