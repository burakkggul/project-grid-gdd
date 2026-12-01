# 05 · Teknik genel bakış

Bu bölüm GDD seviyesindedir: yönü belirler. Ayrıntılar prototipten sonra yazılacak teknik tasarım dokümanında (TDD) olacak.

**Temel kararlar:**
- Backend **Java + Spring Boot** ile yazılır ve **kendi sunucularımızda** çalışır. Spring'in görevi **veri ve API**'dir; içinde oyun mantığı yoktur.
- Oyun kuralları **yalnızca bir kez, Dart ile** yazılır. Telefon ve sunucu aynı kodu kullanır.
- Kullanıcı verisi, hata kayıtları ve analitik üçüncü taraf bir buluta değil, **kendi sunucularımıza** gider (PostgreSQL, GlitchTip, Matomo).

## 1. Mimari

```
┌──────────────── Flutter uygulaması (Android, sonra iOS) ────────────────┐
│  UI (widget'lar, animasyon, haptik)  ◄──►  Durum (ChangeNotifier) ◄► core│
│                                                              (Dart)     │
│                          Yerel depo (devam eden oyun, ayarlar, token)   │
└───────────┬──────────────────────────┬─────────────────────┬────────────┘
            │ HTTPS (JSON, JWT)        │ çökme raporları     │ analitik
┌───────────▼──────────────────────┐   ▼                     ▼
│ Ters vekil (Caddy): TLS,         │  GlitchTip            Matomo
│ IP bazlı oran sınırlama          │  (kendi sunucumuz)    (kendi sunucumuz)
└───────────┬──────────────────────┘
┌───────────▼──────────────────────────────────────────┐
│ Spring Boot konteyneri (Java)                        │
│  · Kimlik (anonim + Play Games), JWT                 │
│  · Günlük bulmaca API'si, sıralama, meydan okuma     │
│  · Zamanlanmış işler (@Scheduled)                    │
│  · Web: /c/<id>, assetlinks, gizlilik, hesap silme   │
│                                                      │
│  ┌─────────────────────────────┐                     │
│  │ engine (Dart, derlenmiş tek │ ◄── ProcessBuilder   │
│  │ dosya): verify / generate   │     ile çağrılır     │
│  └─────────────────────────────┘                     │
└───────────┬───────────────────────────┬──────────────┘
      PostgreSQL                     Redis
   (tek doğru kaynak)      (sıralama, oran sınırlama, önbellek)
```

### Tek motor: Dart kodu sunucuda nasıl çalışıyor?
Sunucunun skoru kendisi doğrulaması gerekiyor. Telefon skor değil hamle listesi gönderiyor, sunucu oyunu tekrar oynatıyor ([02 §9](02-daily-and-competition.md#9-hile-önleme)). Bunun için sunucunun da oyun kurallarını bilmesi lazım.

Dart, JVM için derlenemediği için `core` paketi Java'dan doğrudan bir sınıf gibi çağrılamıyor. Çözüm:
1. `core` paketini kullanan küçük bir komut satırı programı (`engine`) yazılır.
2. Bu program `dart compile exe` ile **tek bir çalıştırılabilir dosyaya** derlenir. Derleme Docker çok aşamalı build içinde yapılır, dosya Spring imajına kopyalanır.
3. Spring bu dosyayı `ProcessBuilder` ile çalıştırır. Girdiyi stdin'den JSON olarak verir, sonucu stdout'tan JSON olarak okur:
   - `engine verify`: bulmaca tanımı + hamle dizisi → skor, en büyük kare, kullanılan hamle, geçerli mi
   - `engine generate --date --seed`: tarih + seed → günün kuralı (core takviminden) ve bulmaca tanımı. Zorluk botu sonra bu komuta eklenecek.
4. Ayrı bir servis, port ya da ağ bağlantısı yoktur. Programın açılması birkaç on milisaniye sürer. Günde oyuncu başına tek gönderim olduğu için bu yeterlidir.

**Sonuç:** Kurallar tek yerde, telefon ve sunucu birebir aynı kodu çalıştırıyor, kurallar arasında kayma riski yok.

**Dikkat edilecekler:**
- Program sunucunun işletim sistemi ve işlemci mimarisi için derlenmeli (ör. linux-x64). Docker build bunu otomatik halleder.
- Spring çağrıya süre sınırı koyar (ör. 2 sn). Aynı anda çalışan program sayısı sınırlanır (ör. 4).
- Program da her bulmacanın `rulesetVersion` değerini kontrol eder. Desteklemediği bir sürüm gelirse açık bir hatayla döner.

## 2. Depo yapısı
Kod 2026-11-30'dan beri ayrı GitHub repolarında (hepsi private, ana dal `master`):

| Repo | İçerik |
|---|---|
| [`project-grid-gdd`](https://github.com/burakkggul/project-grid-gdd) | Bu doküman (GDD) |
| [`ikizle-core`](https://github.com/burakkggul/ikizle-core) | Dart paketi `ikizle_core`: rng, tahta, hamle, skor, kurallar, tekrar (TEK motor). Nexus `pub-hosted`'a yayınlanır. |
| [`ikizle-api`](https://github.com/burakkggul/ikizle-api) | Java + Spring Boot (Gradle) ve `engine/` (Dart CLI: verify / generate / play). `ikizle_core`'u Nexus'tan çeker. |
| [`ikizle-app`](https://github.com/burakkggul/ikizle-app) | Flutter uygulaması. `ikizle_core`'u Nexus'tan çeker. |
| [`ikizle-compose`](https://github.com/burakkggul/ikizle-compose) | docker compose (api + PostgreSQL + Redis) |
| [`jenkins-pipelines`](https://github.com/burakkggul/jenkins-pipelines) | Jenkins generic job'ları: Dart paketi yayını, Flutter derlemesi, Docker imajı |

CI/CD: Jenkins (`ikizle/core`, `ikizle/api`, `ikizle/app`) master'a her gönderimde test eder; paketi Nexus `pub-hosted`'a, imajı Nexus Docker registry'sine, Android derlemelerini (APK + AAB) Nexus `apps/ikizle/<sürüm>+<derleme>/`'ye koyar. Uygulama ve sunucu aynı `ikizle_core` sürümünü kullanmalıdır; skoru etkileyen kural değişikliği yeni paket sürümü + iki tarafın birlikte güncellenmesi demektir.

- `core` Flutter'a bağımlı **değildir**, yalnızca saf Dart'tır.
- Hedef: `core` için %100'e yakın test kapsamı ve [01 §7.5](01-core-rules.md#75-referans-test-vektörleri)'teki referans vektörler.

## 3. İstemci (Flutter)
| Konu | Seçim (öneri) | Not |
|---|---|---|
| Durum yönetimi | Flutter `ChangeNotifier` | Riverpod planlanmıştı, gerek çıkmadı ([karar günlüğü](README.md#karar-günlüğü)) |
| Animasyon | Flutter'ın yerleşik animasyonları (`AnimationController`, implicit animasyonlar) + hafif parçacık sistemi | Flame büyük ihtimalle gerekmez |
| Haptik | `HapticFeedback` + Android'de zengin titreşim için platform kanalı | Bkz. [04 §3](04-art-audio.md#3-titreşim-haptik-tasarımı) |
| HTTP | `dio` + JWT yenileme | |
| Yerel depolama | `shared_preferences` + JSON; token'lar için `flutter_secure_storage` | Devam eden oyun = bulmaca tanımı + hamle dizisi |
| Yerelleştirme | `flutter_localizations` + ARB | TR + EN |
| Paylaşım | `share_plus` | |
| Play Games sessiz giriş | Play Games Services v2 (Flutter `games_services`) | Uygulama sunucu erişim kodunu (server auth code) alır, sunucu Google'da takas edip oyuncu kimliğini öğrenir |
| Çökme raporu | `sentry_flutter` → **kendi GlitchTip** sunucumuz (`https://errors.gulbyte.com`, proje `ikizle-app`) | GlitchTip Sentry uyumlu. Kişisel veri gönderilmez (`sendDefaultPii` kapalı, ekran görüntüsü yok), performans izleme ve oturum takibi kapalı, debug derlemede kapalı. DSN `--dart-define=SENTRY_DSN`, ortam `SENTRY_ENVIRONMENT` (varsayılan `beta`). |
| Analitik | **Matomo** (ör. `matomo_tracker` paketi) → kendi Matomo sunucumuz | Bkz. [06 §5](06-monetization-analytics.md#5-analitik) |

## 4. Backend (Java + Spring Boot, kendi sunucumuz)

### 4.1 Bileşenler
| Bileşen | Görev |
|---|---|
| **Kimlik** | İlk açılışta **anonim hesap**: uygulama bir kurulum kimliği üretir, sunucu kendi JWT'sini (erişim + yenileme) verir. Android'de **Play Games Services v2 sessiz giriş**: oyuncu bir şeye dokunmadan Play Games hesabıyla girmiş olur; uygulama sunucu erişim kodunu gönderir, sunucu bunu Google'ın OAuth uç noktasında web istemcisinin kimliğiyle takas eder ve `games/v1/players/me`'den oyuncu kimliğini (`playerId`) alır. Kimlik o hesaba önceden bağlıysa o hesaba girer (telefon değişimi, yeniden kurulum), değilse mevcut anonim hesaba bağlanır. PGS'e giriş yapılamazsa (profil yok, reddedildi) oyun anonim hesapla devam eder. iOS'ta Apple ile giriş (v1.2). Spring Security (OAuth2 resource server, kendi JWT'lerimiz). |
| **Günlük bulmaca API'si** | Günün meta bilgisi, resmî denemeyi başlatma, gönderim (bkz. §4.2) |
| **Doğrulama** | Gönderilen hamle dizisini `engine verify` ile tekrar oynatır (§1). Skoru sunucu hesaplar ve yazar. |
| **Sıralama** | **PostgreSQL** skorların tek doğru kaynağıdır. **Redis** sıralı kümeleri (sorted set) hızlı sıra, ilk 100 ve "etrafındaki ±10" sorguları için kullanılır. Redis'teki her şey PostgreSQL'den yeniden kurulabilir: Redis çökerse veri kaybolmaz, sadece yeniden doldurulur. Yüzdelik dilim için 5 dakikada bir güncellenen skor dağılımı tutulur. |
| **Önbellek** | Günün bulmaca meta bilgisi ve sıralama sayfaları Redis'te kısa süreli önbelleklenir |
| **Zamanlanmış işler** | Spring `@Scheduled`: gece `engine generate` ile 14 gün ilerisinin bulmacalarını üretme ([02 §2](02-daily-and-competition.md#2-bulmaca-üretimi)), skor dağılımı güncelleme, haftalık lig kapanışı (v1.1) |
| **Uygulama bütünlüğü** | **Play Integrity API:** istemci bütünlük token'ı alır, sunucu Google API'siyle doğrular. Değiştirilmiş APK'ların ve botların işini zorlaştırır. |
| **Oran sınırlama** | Ters vekilde IP bazlı, uygulamada kullanıcı bazlı (Bucket4j + Redis) |
| **Web sayfaları** | `/c/<id>` meydan okuma sayfası (Open Graph önizlemesiyle), `/.well-known/assetlinks.json`, gizlilik politikası, web üzerinden hesap silme talebi. Hepsi **gulbyte.com** altında. Statik tanıtım sitesi zaten yayında (nginx, vega, Almanya). Gizlilik sayfaları sitede statik olarak durur (`/ikizle/privacy`, `/tr/ikizle/gizlilik`). Dinamik yollar (`/c/`, hesap silme talebi) nginx'ten Spring'e yönlendirilir ([açık soru #15](open-questions.md)). |

### 4.2 API taslağı (v1)
Adres: `https://ikizle.gulbyte.com/api/v1/...` (her uygulamanın kendi alt alan adı; sağlık kontrolü `/api/health`).
| Uç nokta | Açıklama |
|---|---|
| `POST /api/v1/auth/anonymous` | Kurulum kimliği + bütünlük token'ı → JWT |
| `POST /api/v1/auth/play-games` | PGS sunucu erişim kodu → oyuncu kimliği; o kimliğin hesabıyla giriş yap ya da mevcut anonim hesaba bağla |
| `POST /api/v1/auth/refresh` | Erişim token'ını yenile |
| `GET /api/v1/daily/today` | Bulmaca no, gün kuralı, kalan süre. **Seed yok.** |
| `POST /api/v1/daily/{date}/start` | Resmî denemeyi başlatır ve kaydeder. Tam bulmaca tanımını **seed dahil** döner. |
| `POST /api/v1/daily/{date}/submit` | Hamle dizisi → doğrulanmış skor, yüzdelik dilim, sıra |
| `GET /api/v1/leaderboard/{date}?scope=global\|country\|friends` | İlk 100 + oyuncunun etrafındaki ±10 kişi |
| `POST /api/v1/challenges`, `GET /api/v1/challenges/{id}` | Meydan okuma oluştur / getir |
| `GET /api/v1/me`, `PATCH /api/v1/me`, `DELETE /api/v1/me` | Profil, ad değiştirme, **hesap ve veri silme** |
| `GET /api/v1/config` | Minimum desteklenen sürüm, özellik bayrakları |

### 4.3 Altyapı (kendi sunucumuz)
- **Kurulum:** Docker Compose ile Spring uygulaması (`engine` dosyası imajın içinde), PostgreSQL, Redis ve ters vekil (Caddy, otomatik Let's Encrypt TLS).
- **Yan servisler:** GlitchTip (çökme raporları) ve Matomo (analitik). Kendi sunucularımızda. GlitchTip `https://errors.gulbyte.com` (repo `glitchtip-compose`: GlitchTip 6 + PostgreSQL + Valkey; vega'daki nginx ters vekil, kayıt kapalı, hata kayıtları 90 gün sonra silinir, e-posta `burakgul.com.tr` mail sunucusundan). Projeler: `ikizle-app` (Flutter) ve `ikizle-api` (Spring, `sentry-spring-boot-4-starter`; 4xx hataları gönderilmez, ERROR logları gider; DSN `SENTRY_DSN` ortam değişkeninde). Matomo zaten kurulu ve **Türkiye'de** (`ua.burakgul.com.tr`). gulbyte.com sitesi site ID 2 olarak, log analytics ile bağlı. Oyun için ayrı bir site ID açılacak.
- **Yedekleme:** Günlük `pg_dump`, şifrelenmiş ve sunucu dışı bir yere kopyalanır. Geri yükleme ayda bir denenir. Redis yedeklenmez, PostgreSQL'den yeniden kurulur.
- **İzleme:** Spring Actuator + Prometheus/Grafana veya basit bir uptime kontrolü. Disk ve sertifika süresi uyarıları.
- **Ortamlar:** `staging` (geliştirme ve testler için) ve `prod`. **Kapalı test (M4) geliştiricinin evdeki sunucusunda** çalışır. **Canlı (M5) Türkiye'de bir VPS'e** taşınır: aynı Compose dosyası, `pg_dump` ile veri ve DNS değişikliği. Betadaki hesaplar ve seriler canlıya taşınır.
- **Adres:** Uygulama sunucuya IP ile değil alan adıyla bağlanır (ör. `api.gulbyte.com`). Evden VPS'e geçişte uygulama güncellemesi gerekmez.
- **Gizli bilgiler:** JWT imza anahtarı, veritabanı şifresi ve PGS web istemcisinin gizli anahtarı (client secret), Google servis hesabı ortam değişkeni veya dosya olarak tutulur, depoya **asla** girmez.

### 4.4 Veri sorumluluğu (KVKK / GDPR)
Verileri kendimiz tuttuğumuz için **veri sorumlusu** biziz. (Bu bölüm hukuki tavsiye değildir; yayından önce bir avukata danışılacak.)
- **Veri minimizasyonu:** E-posta ya da gerçek ad istenmez. Play Games'te yalnızca oyuncu kimliği (`playerId`) saklanır; görünen ad ve avatar alınmaz. Matomo'da IP anonimleştirme açık olur, kullanıcı kimliği gönderilmez.
- **Hesap silme:** Play Store kuralı gereği hesap oluşturan uygulamalar hem uygulama içinden hem web üzerinden hesap silmeye izin vermeli.
  - **Uygulama içi:** Ayarlar > Hesap > "Hesabı sil", onaydan sonra `DELETE /api/v1/me`. Hesap ve bağlı bütün satırlar (denemeler, meydan okumalar ve sonuçları, Play Games kimliği, token'lar) kalıcı silinir (`ON DELETE CASCADE`). Cihazdaki kimlik ve günün kaydı da silinir; oyun yeni, boş bir hesapla sürer. Pratik rekorları hesaba bağlı değil, cihazda kalır.
  - **Web:** `https://ikizle.gulbyte.com/delete-account` (dil tarayıcıdan, `?hl=en|tr`; `/hesap-silme` Türkçe). Play Console'daki "Hesap silme URL'si" bu. Hesaplar anonim olduğu için web'de kimlik doğrulanamaz: sayfa uygulama içi silmeyi, Play Games bağlıysa yeniden kurup silmeyi, olmazsa **hesap kodunu** `support@gulbyte.com`'a göndermeyi anlatır; istek en geç 30 gün içinde (KVKK süresi) elle yerine getirilir.
  - **Hesap kodu:** hesap kimliğinin (UUID) tire olmadan ilk 8 karakteri, büyük harfle; Ayarlar'da "Hesabı sil"in altında görünür, uzun basınca kopyalanır. Gizli değil. Elle silmede hesap şöyle bulunur, görünen adla da karşılaştırılır: `SELECT id, display_name FROM users WHERE replace(id::text, '-', '') ILIKE '<kod>%';` sonra `DELETE FROM users WHERE id = '<id>';`
- **Gizlilik politikası** ve Play "Veri güvenliği" formu bu bölüme göre doldurulur.
- **Sunucu konumu (karar 2026-11-29):** Oyuncu verisi **Türkiye'de** tutulur: kapalı testte evdeki sunucuda, canlıda Türkiye'de bir VPS'te. Böylece Türkiye'deki oyuncular için yurt dışına aktarım yok. Aşağıdaki notlar karar öncesi değerlendirme.
- Mevcut sunucular (vega, site) **Almanya'da**.
  - GDPR açısından Almanya sorun değil.
  - KVKK açısından Türkiye'deki kullanıcıların verisini yurt dışında tutmak **yurt dışına aktarım** sayılır. Haziran 2024'ten beri bu, barındırma şirketiyle KVKK standart sözleşmesi imzalanıp 5 iş günü içinde Kurum'a bildirilerek yapılabiliyor.
  - Alternatif: prod'u (PostgreSQL + Redis + Spring) Türkiye'de uygun fiyatlı bir sunucuda tutmak. Kişisel veri içermeyen staging ve GlitchTip Almanya'da kalabilir.
  - **Matomo Türkiye'de.** Türkiye'deki kullanıcılar için KVKK açısından sade. AB'deki kullanıcıların analitik verisi ise Türkiye'ye aktarılmış olur. Bu yüzden Matomo'ya tam IP ve kullanıcı kimliği gönderilmez, gizlilik politikasında aktarım belirtilir.
  - Dikkat: GlitchTip Almanya'da kalırsa çökme raporları yurt dışına gider; kişisel veri içermemeli. Sunucuya giden trafik yurt dışından geçen bir vekil (ör. Cloudflare Tunnel) kullanırsa bu da gizlilik politikasında belirtilir.

## 5. Veri modeli (taslak, PostgreSQL)
```
users            (id, display_name, country, created_at, tier)
                                       -- silinen hesap kalıcı silinir; seri
                                       -- attempts'tan hesaplanır
auth_identities  (user_id, provider[install|play_games], subject, created_at)
refresh_tokens   (hash PK, user_id, created_at, expires_at, revoked_at)
dailies          (date PK, puzzle_no, rule,
                  puzzle jsonb /* core Puzzle.toJson, seed dahil; gizli,
                                  API'den yalnızca start ile */)
attempts         (user_id, date, started_at, submitted_at, duration_ms,
                  moves, score, max_tile, moves_used, stones_broken,
                  finished, flagged)       -- PK (user_id, date); yalnızca
                                           -- doğrulanmış dizi kaydedilir
score_histograms (date, bucket, count, updated_at)
challenges       (id, creator_id, daily_date /* pratikse null */, rule,
                  puzzle jsonb, moves, score, max_tile, moves_used,
                  created_at)
challenge_results (challenge_id, user_id, moves, score, max_tile,
                  moves_used, created_at)  -- PK (challenge_id, user_id)
friendships      (user_id, friend_id, since, h2h_wins, h2h_losses)
```

Redis anahtarları (türetilmiş, yeniden kurulabilir): `lb:{date}:global`, `lb:{date}:country:{cc}` (sorted set), `daily:{date}:meta`, oran sınırlama kovaları.

## 6. Deep link ve meydan okuma linki
- Firebase Dynamic Links Ağustos 2025'te kapatıldı, **kullanılmayacak**.
- Link: **`https://ikizle.gulbyte.com/c/<id>`** (uygulamanın kendi alt alan adı, [karar günlüğü](README.md#karar-günlüğü)). `<id>` 8 karakter, karışan harfler (0/O, 1/l/I) yok. **Android App Links:** `/.well-known/assetlinks.json` ve `/c/<id>` Spring'den servis edilir; ters vekil bu iki yolu da sunucuya geçirmeli. assetlinks'teki imza parmak izleri `IKIZLE_APP_SHA256` ortam değişkeninden gelir (Play App Signing anahtarı, Play dışı APK için yükleme anahtarı); boşsa dosya 404 döner ve linkler tarayıcıda açılır. iOS'a geçince **Universal Links** eklenecek.
- **Uygulama yüklü değilse:** `/c/<id>` sayfası gönderenin adını, skorunu ve kuralı gösterir; "Tarayıcıda oyna", "Google Play'den yükle" ve "Uygulamada aç" (Chrome `intent://`, uygulama yoksa Play Store'a düşer) düğmeleri var. **Tarayıcı oyunu** hafif bir sayfa: kurallar `ikizle_core`'dan, arayüz sade HTML/CSS; `ikizle-api/webgame` paketi `dart compile js` ile tek dosyaya derlenir (~115 KB, gzip ~37 KB) ve Spring `/web/challenge.js` olarak sunar. Bulmacayı sayfa değil betik API'den alır. Bugünün günlük bulmacası tarayıcıda oynanmaz (alıcının resmî denemesi sayılır). Web'de hesap yok, skor sunucuya yazılmaz: oyun bitince "Google Play'den yükle" linkinin `referrer`'ına meydan okuma ve hamleler konur (`challenge=<id>&moves=LURD…`). Uygulama ilk açılışta bunu **Play Install Referrer API** ile bir kez okur, meydan okumayı açar ve hamleleri sonucu olarak gönderir; skoru sunucu `engine verify` ile hesaplar.
- Aynı sayfa paylaşım önizlemesi (Open Graph) için başlıkta gönderenin skorunu taşır ("Ayşe 2.340 puan yaptı. Geçebilir misin?"). Görsel kart (og:image) v1.1'de.
- **Kurallar:** Meydan okuma, gönderenin bitirdiği günlük (resmî deneme) ya da pratik (seed + kural; süreli mod hariç, süreyi sunucu doğrulayamaz) oyundur; skoru sunucu `engine verify` ile hesaplar. Alıcı başına tek sonuç (ilk oyun). Bugünün günlük bulmacasında alıcının resmî denemesi sayılır, bulmaca ona meydan okumadan verilmez. Gönderenin hamleleri alıcı oynadıktan sonra API'de görünür (tekrar izleme v1.1). İki oyuncunun bütün meydan okumaları karşılaşma kaydını verir ("Ayşe ile 3–1").

## 7. Çevrimdışı davranış
| Durum | Davranış |
|---|---|
| Pratik modu | Tamamen çevrimdışı |
| Günlük bulmaca, başlamadan önce | İnternet gerekir (`start` seed'i verir) |
| Günlük bulmaca, başladıktan sonra | Çevrimdışı oynanır. Gönderim sıraya alınır, bağlantı gelince yeniden denenir. |
| Sıralama / meydan okuma | İnternet gerekir. Son görülen veri önbellekten gösterilir. |
| Analitik ve çökme raporları | Yerelde biriktirilir, bağlantı gelince gönderilir |

## 8. Sürümleme
- Her bulmaca `rulesetVersion` taşır. Kural değişikliği yeni sürümdür; eski tekrarlar eski kurallarla oynatılır. `core` ve dolayısıyla `engine` bütün desteklenen sürümleri çalıştırabilir.
- API yolları sürümlüdür (`/v1`). Uygulama `GET /api/v1/config`'ten minimum desteklenen sürümü alır. Eski istemciye "güncelle" ekranı gösterilir.
