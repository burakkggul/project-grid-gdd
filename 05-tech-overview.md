# 05 · Teknik genel bakış

Bu bölüm GDD seviyesindedir: yönü belirler. Ayrıntılar prototipten sonra yazılacak teknik tasarım dokümanında (TDD) olacak.

## 1. Mimari

```
┌──────────────── Flutter uygulaması (Android, sonra iOS) ────────────────┐
│  UI (widget'lar, animasyon)  ◄──►  Durum (Riverpod)  ◄──►  core (Dart)  │
│                                        │                                │
│                             Yerel depo (devam eden oyun, ayarlar)       │
└────────────────────────────────────────┼────────────────────────────────┘
                                         │ HTTPS + Firebase SDK
          ┌──────────────────────────────┼───────────────────────────┐
          ▼                              ▼                           ▼
   Firebase Auth                 Doğrulama servisi             Firestore
   (anonim → Google)             (Dart, Cloud Run)             (sıralama, profil,
                                 core'u kullanır               meydan okuma)
                                         ▲
                       Bulmaca üretici (zamanlanmış iş, Dart, core + bot)
```

**Temel fikir:** Oyun kuralları saf Dart ile yazılmış tek bir `core` paketinde yaşar. Uygulama, doğrulama servisi ve bulmaca üretici **aynı paketi** kullanır. Kurallar bir kez yazılır, determinizm garanti olur ve tek dil öğrenilir.

## 2. Depo yapısı
İki ayrı depo var:
- **`project-2048ish-gdd`**: bu doküman (GDD).
- **`project-2048ish`**: kod, monorepo olarak:

```
/packages/core      # saf Dart: rng, tahta, hamle, skor, kurallar, tekrar
/app                # Flutter uygulaması
/server             # Dart HTTP servisi: /daily, /start, /submit (Cloud Run)
/tools              # CLI: bulmaca üretici, zorluk botu, tekrar oynatıcı
```

- `core` Flutter'a bağımlı **değildir**, yalnızca saf Dart'tır. Bu sayede sunucuda ve CLI'da da çalışır.
- `core` için hedef: %100'e yakın birim test kapsamı ve [01 §7.5](01-core-rules.md#75-referans-test-vektörleri)'teki referans vektörler.

## 3. İstemci (Flutter)
| Konu | Seçim (öneri) | Not |
|---|---|---|
| Durum yönetimi | **Riverpod** | Bloc alternatif; bkz. açık sorular |
| Animasyon | Flutter'ın yerleşik animasyonları (`AnimationController`, implicit animasyonlar) | Flame büyük ihtimalle gerekmez |
| Yerel depolama | `shared_preferences` + JSON | Devam eden oyun = bulmaca tanımı + hamle dizisi |
| Yerelleştirme | `flutter_localizations` + ARB | TR + EN |
| Titreşim | `HapticFeedback` (Flutter servisi) | |
| Paylaşım | `share_plus` | |
| Analitik / çökme | Firebase Analytics + Crashlytics | |

## 4. Backend
**Öneri: Firebase + kendi Dart servisimiz (Cloud Run).**

| Bileşen | Görev |
|---|---|
| Firebase Auth | İlk açılışta anonim hesap. Cihaz değişiminde ilerleme kaybolmasın diye istenirse Google hesabına bağlama. |
| Firestore | Profil, günlük skorlar, sıralama okuma, meydan okumalar. İstemci skor **yazamaz**, yalnızca okur (güvenlik kuralları). |
| Doğrulama servisi (Cloud Run, Dart) | `GET /daily`: günün bulmaca tanımı. `POST /start`: resmî denemeyi başlatır. `POST /submit`: hamle dizisini tekrar oynatır, skoru Firestore'a yazar. |
| Zamanlanmış iş (Cloud Scheduler) | Her gece bulmaca üretimi ve doğrulaması; haftalık lig kapanışı (v1.1). |
| App Check | Yalnızca gerçek uygulamanın API'yi çağırabilmesi için. |

**Maliyet:** MVP ölçeğinde (birkaç bin günlük oyuncu) Firebase ve Cloud Run ücretsiz kotaları içinde kalması beklenir. Kotalar ve fiyatlar kurulumda tekrar kontrol edilecek.

**Değerlendirilen alternatifler** ([açık sorular](open-questions.md)):
- Doğrulamayı Cloud Functions'ta yapmak: `core`'u JS'e derlemek gerekir, kırılgan.
- Supabase (Postgres + Edge Functions): motoru TypeScript'e taşımak gerekir, iki motor iki kat risk demek.

## 5. Veri modeli (taslak)
```
users/{uid}
  displayName, country, createdAt, linkedGoogle: bool
  streak, bestStreak, freezes, tier (v1.1)

dailies/{yyyy-mm-dd}
  puzzleNo, rule, size, moveBudget, walls, stones, rulesetVersion
  // seed Firestore'da DEĞİL, yalnızca sunucuda tutulur

dailies/{yyyy-mm-dd}/scores/{uid}
  score, maxTile, movesUsed, moves: "LLURD…", stonesBroken
  startedAt, submittedAt, durationMs, verified: bool, flagged: bool

challenges/{id}
  creatorUid, puzzleRef (günlük tarih | pratik seed+tanım)
  score, moves, createdAt

users/{uid}/friends/{friendUid}
  since, h2hWins, h2hLosses
```

Sıralama sorguları `score DESC` indeksiyle yapılır. Yüzdelik dilim hesabı için gün içinde her 5 dakikada bir güncellenen bir skor dağılımı (histogram) dokümanı tutulur.

## 6. Deep link ve meydan okuma linki
- Firebase Dynamic Links Ağustos 2025'te kapatıldı, **kullanılmayacak**.
- Kendi alan adımız + **Android App Links** (`/.well-known/assetlinks.json`). iOS'a geçince **Universal Links** eklenecek.
- **Uygulama yüklü değilse:** Web'deki `/c/<id>` sayfası, `referrer` parametresinde meydan okuma ID'si olan bir Play Store linkine yönlendirir. Uygulama ilk açılışta bu ID'yi **Play Install Referrer API** ile okuyup meydan okumayı açar.
- Web sayfası aynı zamanda paylaşım önizlemesi (Open Graph) için skor kartını gösterir.

## 7. Çevrimdışı davranış
| Durum | Davranış |
|---|---|
| Pratik modu | Tamamen çevrimdışı |
| Günlük bulmaca, başlamadan önce | İnternet gerekir (seed) |
| Günlük bulmaca, başladıktan sonra | Çevrimdışı oynanır. Gönderim sıraya alınır, bağlantı gelince yeniden denenir. |
| Sıralama / meydan okuma | İnternet gerekir. Son görülen veri önbellekten gösterilir. |

## 8. Sürümleme
- Her bulmaca `rulesetVersion` taşır. Kural değişikliği yeni sürümdür ve eski tekrarlar eski kurallarla oynatılır.
- Uygulama sunucudan "minimum desteklenen sürüm" bilgisini alır. Eski istemciye "güncelle" ekranı gösterilir.
