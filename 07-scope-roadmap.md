# 07 · Kapsam ve yol haritası

## 1. MVP kapsamı
Her özellik ilgili GDD bölümüne bağlıdır. Bu listede olmayan hiçbir şey MVP'ye girmez.

| # | Özellik | Bölüm |
|---|---|---|
| 1 | Çekirdek motor: hamle, birleşme, skor, kombo, RNG, oyun sonu | [01 §2–7, §9](01-core-rules.md) |
| 2 | 7 günün kuralı (duvar, çarpan, taş, joker, 5×5, karışık) | [01 §8](01-core-rules.md#8-günün-kuralları-haftalık-takvim-utc-günü) |
| 3 | Günlük bulmaca, tek resmî deneme, devam etme | [02 §1](02-daily-and-competition.md#1-günlük-döngü) |
| 4 | Bulmaca üretici + zorluk botu | [02 §2](02-daily-and-competition.md#2-bulmaca-üretimi) |
| 5 | Sunucuda hamle doğrulaması | [02 §9](02-daily-and-competition.md#9-hile-önleme), [05 §4](05-tech-overview.md#4-backend-java--spring-boot-kendi-sunucumuz) |
| 6 | Global, ülke ve arkadaş sıralaması + yüzdelik dilim | [02 §3](02-daily-and-competition.md#3-sıralamalar) |
| 7 | Meydan okuma linki (App Links + Install Referrer), uygulama yoksa web'de oynanabilir | [02 §4](02-daily-and-competition.md#4-meydan-okuma-challenge-linki), [05 §6](05-tech-overview.md#6-deep-link-ve-meydan-okuma-linki) |
| 8 | Seri + seri dondurucu | [02 §6](02-daily-and-competition.md#6-seri-streak) |
| 9 | Metin/emoji paylaşım kartı | [02 §7](02-daily-and-competition.md#7-paylaşım-kartı) |
| 10 | Pratik modu (çevrimdışı, undo var) | [01 §8](01-core-rules.md#8-günün-kuralları-haftalık-takvim-utc-günü), [03](03-ux-ui.md) |
| 11 | Ana, oyun, sonuç, sıralama, profil/ayarlar ekranları | [03 §1–2](03-ux-ui.md) |
| 12 | Tutorial | [03 §5](03-ux-ui.md#5-tutorial-ilk-açılış) |
| 13 | Animasyon, titreşim, ses efektleri | [03 §4](03-ux-ui.md#4-geri-bildirim-ve-titreşim-haptics), [04](04-art-audio.md) |
| 14 | Açık/koyu tema, renk körlüğü dostu palet | [04 §1](04-art-audio.md#1-görsel-yön), [03 §6](03-ux-ui.md#6-erişilebilirlik) |
| 15 | TR + EN yerelleştirme | [03 §7](03-ux-ui.md#7-yerelleştirme) |
| 16 | Anonim hesap + Android'de Play Games Services sessiz giriş (kendi JWT'lerimiz) | [05 §4](05-tech-overview.md#4-backend-java--spring-boot-kendi-sunucumuz) |
| 17 | Analitik (kendi Matomo'muz) + çökme raporu (kendi GlitchTip'imiz) | [06 §5](06-monetization-analytics.md#5-analitik) |
| 18 | Hesap ve veri silme (uygulama içi + web), gizlilik politikası | [05 §4.4](05-tech-overview.md#44-veri-sorumluluğu-kvkk--gdpr) |
| 19 | Java + Spring Boot backend, PostgreSQL + Redis, staging + prod ortamı kendi sunucumuzda | [05 §4](05-tech-overview.md#4-backend-java--spring-boot-kendi-sunucumuz) |
| 20 | `engine` programı (Dart motoru, Spring konteynerinin içinde): verify + generate | [05 §1](05-tech-overview.md#1-mimari) |

## 2. Kapsam dışı (MVP'de yok)
- Haftalık lig, tekrar izleme, arşiv → **v1.1**
- Kozmetik mağaza, ödüllü reklam → **v1.1**
- Görsel (PNG) paylaşım kartı, müzik → **v1.1**
- iOS → **v1.2**
- Roguelite modu ve ghost PvP → **v2**
- Gerçek zamanlı PvP → planlanmıyor
- Rehber/sosyal ağ ile arkadaş bulma, sohbet → planlanmıyor
- Tablet için özel düzen → planlanmıyor

## 3. Kilometre taşları
Süreler tek kişi, yarı zamanlı değil odaklı çalışma ve mobilde yeni biri için kabaca tahmindir.

| # | Kilometre taşı | Süre | Bitti sayılması için |
|---|---|---|---|
| **M0** | Kurulum + `core` | 1. hafta | Flutter/Android Studio kurulu. `core` paketi testleriyle hazır, CLI'dan oynanabiliyor. Referans vektörler geçiyor. |
| **M1** ✅ | Oynanabilir prototip | 2–3. hafta | Telefonda pratik modu, jestler, animasyonlar. **Eğlence testi:** 5+ kişi oynadı. Hamle bütçesi ve skor ayarlandı, kararlar karar günlüğünde. **Kapandı (2026-11-29):** eğlence testi geliştiricinin kendisiyle yapıldı, ayarlar `v0` değerleriyle kesinleşti. Ses ve Matomo analitiği (M3) öne alındı. |
| **M2** ✅ | Günlük mod + online | 4–5. hafta | Java + Spring Boot backend (kendi sunucumuzda, staging ortamı), PostgreSQL + Redis, `engine` programıyla doğrulama, bulmaca üretici, sıralamalar, seri, paylaşım kartı **Kod tamam (2026-11-29):** sunucu, engine generate + zorluk botu, anonim hesap, resmî deneme, sıralama, seri, uygulamada günlük mod ve paylaşım kartı. Sunucunun evde kurulumu geliştiricide. Sıralama şimdilik PostgreSQL'den. |
| **M3** | Sosyal + cila | 6. hafta | Meydan okuma linki (web'de oynanabilir sayfa dahil), tutorial, TR/EN, Matomo analitiği, GlitchTip çökme raporu, efektler + zengin haptik, ses, **Play Games sessiz giriş** (anonim hesap oyuncunun Play Games kimliğine kendiliğinden bağlanır; telefon değişince ya da yeniden kurulumda sıralama ve seri geri gelir, kapalı testten önce şart) |
| **M4** | Kapalı test | 7–8. hafta | Play Console hesabı (✅ 2026-11-27'de açıldı), "Ikizle" marka başvurusu, imzalı AAB, mağaza sayfası, **en az 12 testçi ile 14 gün kapalı test**. KPI'lar ölçüldü. |
| **M5** | Production yayını | 9. hafta civarı | Play Store'da yayında |
| v1.1 | Lig, tekrar, arşiv, kozmetik | +4–6 hafta | KPI'lara göre önceliklendirilir |
| v1.2 | iOS | +2–3 hafta | Apple Developer hesabı, TestFlight, App Store incelemesi, Universal Links |
| v2 | Roguelite + ghost PvP | — | Ayrı bir GDD eki ile tasarlanır |

### Kritik yol notları
- **Play Games testçileri (2026-12-01):** Play Games Services yapılandırması yayımlanmadıkça yalnızca Play Console → Play Games Services → Testers listesindeki hesaplar oyuna Play Games ile girebilir; diğerlerinde giriş sessizce başarısız olur (hesap kurtarma çalışmaz). Kapalı test başlamadan PGS yapılandırması yayımlanır ya da her testçi bu listeye de eklenir. Bu liste, Google Cloud OAuth izin ekranı test kullanıcıları ve Play test kanalı testçilerinden ayrıdır.
- **Kapalı test şartı:** Yeni kişisel Play geliştirici hesaplarında production'a çıkmadan önce kapalı testte en az 12 testçinin 14 gün boyunca katılmış olması gerekiyor (güncel şart, başvuru sırasında tekrar kontrol edilecek). Testçi listesini **M1'de** toplamaya başla. Bu testçiler aynı zamanda ilk sıralama topluluğu olacak.
- **Testçi bulma (karar 2026-11-29):** Önce yakın çevreyle M1 eğlence testi (APK doğrudan). Kapalı test testçileri Reddit'ten organik olarak toplanır: Türk toplulukları (r/Turkey, r/KGBTR), bulmaca toplulukları (r/puzzles, r/AndroidGaming) ve testçi takası toplulukları (r/AndroidClosedTesting, r/TestersCommunity). Kayıt herkese açık Google Grubu ve `gulbyte.com/ikizle/beta` sayfası üzerinden. 14 günde dökülenler için hedef 20–25 testçi. Ücretli "12 testçi" servisleri kullanılmaz (oynamayan hesaplar production başvurusunu riske atar). Reklam (Google Ads uygulama kampanyası kapalı testte çalışmaz) gerekirse Reddit/Instagram reklamı tanıtım sayfasına yönlenir; tutunmayı ölçmek için günlük mod (M2) ve analitik (M3) hazır olmalı.
- **Alan adı:** ✅ `gulbyte.com` alındı (2026-11-27). Meydan okuma sayfası ve App Links için bu alan adının altında bir yol mu, ayrı bir alan adı mı kullanılacağı açık soru ([#15](open-questions.md)).
- **Gizlilik politikası** sayfası, **hesap silme** (uygulama içi + web) ve Play "Veri güvenliği" formu M4'te zorunlu. Sitenin kendi gizlilik sayfası hazır (`gulbyte.com/privacy`, `/tr/gizlilik`). Oyuna özel sayfalar oyunun kendi alan adında: hesap silme ✅ `ikizle.gulbyte.com/delete-account` ve gizlilik politikası ✅ `ikizle.gulbyte.com/privacy` (`/gizlilik`, `/hesap-silme`; 2026-12-01). Metinler `ikizle-api` reposunda düz HTML (`src/main/resources/static/legal/`); oyuna yeni bir veri işleme eklenince politika aynı commit'te güncellenir.
- **Marka tescili (M4 öncesi):** "Ikizle" için TÜRKPATENT'e sınıf 9 (oyun yazılımı) ve 41 (çevrim içi oyun hizmetleri) başvurusu, kapalı test başlamadan yapılır. Önce TÜRKPATENT'in kendi aramasında (e-Devlet) son başvurular kontrol edilir, çünkü TMview yayınlanmamış başvuruları göstermiyor. AB tescili (EUIPO) yurt dışında büyüme görülürse sonra değerlendirilir.
- **Play Console:** ✅ Kişisel hesap "GulByte" açıldı ve doğrulandı. Adım adım süreç ve kontrol listesi kod deposunda: `docs/play-console-kurulum.md`.
- **Sunucu:** staging ortamı M2'nin başında hazır olmalı. Kapalı test (M4) staging'e değil, evdeki sunucudaki beta ortamına bağlanır; canlıda (M5) bu ortam Türkiye'deki VPS'e taşınır. Sunucu kurulumu ve işletimi geliştiricide.
- **Canlıya çıkmadan önce beta ayarlarını geri al (M5):** Beta deploy'u (`ikizle-api` Jenkinsfile, `EXTRA_ENV`) iki kuralı değiştiriyor; canlı ortamda ikisi de olmamalı:
  - `IKIZLE_LEADERBOARD_NEW_ACCOUNT_HIDDEN=0s`: betada herkes yeni hesap olduğu için yeni hesap gizleme kapalı. Canlıda varsayılan 3 gün geçerli olmalı (02 §9).
  - `IKIZLE_DAILY_EPOCH=2026-11-30`: beta bulmaca numaraları buna göre. Canlıda 1 numaralı bulmacanın günü çıkış günü olarak ayrıca belirlenir; canlı veritabanı sıfırdan kurulur (`dailies.puzzle_no` tekil, epoch sonradan değişirse sunucu açılmaz).
  - `SENTRY_ENVIRONMENT=beta` (sunucu, Jenkinsfile) ve uygulamanın varsayılanı `beta`: canlıda sunucuda `production`, uygulama derlemesinde `--dart-define=SENTRY_ENVIRONMENT=production`. `SENTRY_DSN` ve `IKIZLE_APP_SHA256` kalır.
- **Sunucu konumu:** ✅ Türkiye (karar 2026-11-29): beta evde, canlı Türkiye'de VPS ([05 §4.4](05-tech-overview.md#44-veri-sorumluluğu-kvkk--gdpr)). Yurt dışı aktarım bildirimi gerekmiyor.

## 4. Riskler
| Risk | Olasılık | Etki | Azaltma |
|---|---|---|---|
| Çekirdek döngü eğlenceli değil | Orta | Yüksek | M1'deki eğlence testi. Sunucuya yatırım yapmadan önce karar verilir. |
| Az oyuncu, boş sıralama | Yüksek | Orta | Yüzdelik dilim gösterimi, arkadaş sıralaması öne çıkar, kapalı test topluluğu |
| Flutter öğrenme eğrisi takvimi kaydırır | Orta | Orta | M0–M1'e tampon. Kapsam kesilir, takvim uzatılmaz. |
| Hile/çözücü botlar | Orta | Orta | [02 §9](02-daily-and-competition.md#9-hile-önleme) |
| Mekanik kolayca kopyalanır | Yüksek | Düşük | Asıl değer topluluk ve seride; mekanik değil |
| `engine` programı ile Spring arasında sürüm veya mimari uyumsuzluğu | Düşük | Orta | Program Docker build içinde Spring imajıyla birlikte derlenir; `rulesetVersion` kontrolü; çağrılara süre sınırı ([05 §1](05-tech-overview.md#1-mimari)) |
| Kendi sunucumuzun bakımı (kesinti, güvenlik, veri kaybı) | Orta | Yüksek | Docker Compose, otomatik TLS, günlük şifreli ve sunucu dışı yedek, izleme ([05 §4.3](05-tech-overview.md#43-altyapı-kendi-sunucumuz)) |
