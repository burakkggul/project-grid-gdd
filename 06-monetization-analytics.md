# 06 · Gelir modeli, analitik ve büyüme

> **Gözden geçiriliyor (2026-12-02):** §1–§4'teki gelir planı [10 · Gelir modeli çalışması](10-monetization-study.md) ekiyle yeniden ele alındı (hibrit reklam + satın alma, yeni modlar). Çelişen yerlerde ek 10 geçerli; uygulama durumu [ek 10 §11](10-monetization-study.md#11-uygulama-durumu-2026-12-02).

## 1. İlke
Sütun 1 (adil rekabet) gereği, **sıralamaya etki eden hiçbir şey satılmaz ve reklamla kazanılmaz.** Para yalnızca görünüm, rahatlık ve destek içindir.

## 2. Aşamalar
| Aşama | Gelir | Gerekçe |
|---|---|---|
| **MVP** | **Yok** | Amaç tutunmayı (retention) ve paylaşımı ölçmek. Reklam erken dönemde verileri bozar ve yayını yavaşlatır. |
| **v1.1** | Kozmetik + ödüllü reklam | Yalnızca KPI'lar hedefe yakınsa (bkz. §5) |
| **v1.2+** | "Destekçi" aboneliği (isteğe bağlı) | Reklamsız + arşivin tamamı + aylık tema |

## 3. Kozmetik mağaza (v1.1)
- **Kare temaları:** 3 ücretsiz tema (varsayılan, koyu, yüksek kontrast) + ücretli paketler (`v0`: tanesi yaklaşık 1,99 $, yerel fiyatlandırmayla).
- **Tahta arka planları ve birleşme efektleri.**
- **Profil rozetleri:** Satılmaz, kazanılır (seri, lig, ilk %1 gibi başarılar). Sosyal statü için önemli.
- Ödeme Google Play Billing ile (Flutter `in_app_purchase`).

## 4. Reklam kuralları (v1.1)
| Yer | Reklam? |
|---|---|
| Günlük bulmaca (öncesi, sırası, sonrası) | **Hiçbir zaman** |
| Geçiş (interstitial) reklam | **Hiçbir zaman** |
| Pratik modunda undo hakkı | Ödüllü reklam (isteğe bağlı) |
| Arşiv | Son 7 gün ücretsiz, daha eskiler ödüllü reklamla veya abonelikle |
| Banner | Yok |
| Web'deki meydan okuma sayfası | **Yok** (bkz. aşağıda) |

Reklam SDK'sı: Google AdMob (`google_mobile_ads`). AB ve Türkiye için kullanıcı onayı (UMP / GDPR / KVKK) akışı gerekir.

### Web sürümünde reklam
Meydan okuma linki web'de de oynanabiliyor ([02 §4](02-daily-and-competition.md#4-meydan-okuma-challenge-linki)). Web sürümü **bir oyuncu kazanma kanalıdır, gelir kanalı değildir.** MVP'de de, v1.1'de de web'de reklam yok. Gerekçeler:

- **İlk izlenim:** Linke tıklayan kişi uygulamayı henüz tanımıyor. Amaç, onu birkaç saniyede oyuna sokup sonunda uygulamayı yüklemeye ikna etmek. Reklam sayfayı yavaşlatır ve bu dönüşümü düşürür.
- **Gizlilik ve çerez onayı:** Web reklamı (AdSense ya da Google'ın HTML5 oyun reklamları, Ad Placement API) çerez ve izleyici getirir. AB ve Türkiye'deki ziyaretçiler için sertifikalı bir çerez onay penceresi gerekir. Şu an gulbyte.com'da JS izleyici ve çerez yok, onay penceresi de gerekmiyor. Bu avantajı küçük bir gelir için kaybetmeye değmez.
- **Gelir küçük olur:** Web'de oyuncu tek bir bulmaca oynar. Ödüllü reklamın konacağı yerler (pratikte undo, arşiv) web'de yok.

**Ne zaman yeniden bakılır:** Web trafiği kendi başına büyük olursa (`v0`: günde 10 binden fazla web oyuncusu). O zaman da yalnızca sonuç ekranında, oyunu bölmeyen tek bir reklam alanı düşünülür, oyun sırasında asla.

## 5. Analitik
### Eventler (MVP)
| Event | Parametreler |
|---|---|
| `tutorial_start` / `tutorial_complete` | adım |
| `daily_view` | puzzleNo, rule |
| `daily_start` | puzzleNo, rule |
| `daily_complete` | score, maxTile, movesUsed, durationMs, percentile |
| `daily_abandon` | movesUsed (gün sonunda otomatik gönderilenler) |
| `practice_start` / `practice_complete` | rule, size |
| `share_click` | kaynak (sonuç ekranı / ana ekran) |
| `challenge_create` / `challenge_open` / `challenge_complete` | kaynak, yüklemeden mi geldi |
| `leaderboard_view` | tür (global / ülke / arkadaş) |
| `streak_extend` / `streak_freeze_used` / `streak_lost` | uzunluk |
| `account_link_play_games` | sonuç (bağlandı / mevcut hesaba geçti / başarısız) |

**Durum (M1, pratik modu):** Matomo istemcisi (`matomo_tracker`) uygulamada. Matomo event'i olarak kategori `practice`, ad modun rekor anahtarı (ör. `classic`, `stones.timed`):
- `start`; `abandon` (değer: hamle sayısı; en az bir hamle yapılıp bitmeden bırakılan oyun); `undo`
- oyun sonunda `complete` (skor), `max_tile`, `moves`, `seconds`, `undos`, `record` (rekor kırıldıysa), `end_reason` (ad: `<mod>.budget|stuck|time`)
- `settings`: `sound` ve `analytics` (ad: `on`/`off`)

Olaylar cihazda bekletilir, bağlantı gelince gönderilir. Ziyaretçi kimliği cihazda üretilen rastgele değerdir. Kapatma şimdilik kural menüsünde.

**Veriler nereye gidiyor** (üçüncü taraf analitik servisi kullanılmaz):
- **Matomo** (kendi sunucumuz, [05 §3](05-tech-overview.md#3-istemci-flutter)): yukarıdaki eventler, ekran görüntülemeleri ve tıklama davranışları (paylaş, meydan okuma, tutorial adımları).
- **Oyun veritabanı** (PostgreSQL): geri dönüş oranları (D1/D7/D30), günlük tamamlama, seri ve meydan okuma dönüşümü gibi asıl KPI'lar doğrudan oyun verisinden SQL ile hesaplanır. Kendi sunucuya kurulan Matomo'da kohort ve huni raporları ücretli eklenti olduğu için asıl metrikler Matomo'ya bağımlı olmaz.

Kişisel veri event parametresi olarak gönderilmez, Matomo'da IP anonimleştirme açıktır. Analitik onayı ayarlardan kapatılabilir.

### KPI'lar ve başlangıç hedefleri
Hedefler başlangıç tahminidir (`v0`). Kapalı testten sonra gözden geçirilecek.

| KPI | Tanım | Hedef |
|---|---|---|
| D1 retention | Yüklemeden 1 gün sonra geri gelen oyuncu oranı | ≥ %35 |
| D7 retention | 7. gün geri gelen | ≥ %15 |
| D30 retention | 30. gün geri gelen | ≥ %7 |
| Günlük tamamlama | `daily_complete` / `daily_start` | ≥ %85 |
| Paylaşım oranı | `share_click` / `daily_complete` | ≥ %5 |
| Meydan okuma dönüşümü | `challenge_complete` / `challenge_open` | ≥ %30 |
| Viral katsayı (k) | Oyuncu başına meydan okumadan gelen yeni yükleme | ≥ 0,2 |
| Ortalama seri | Aktif oyuncuların ortalama serisi | ≥ 5 gün |

**Karar kuralı:** Kapalı testte D7 %10'un altındaysa ve oyuncu geri bildirimi "sıkıcı" yönündeyse, gelir modeline geçilmez. Önce çekirdek döngü (kurallar, bütçe, günün kuralları) yeniden ele alınır.

## 6. Büyüme ve reklam bütçesi (oyuncu kazanma)
Bu bölüm, oyunu tanıtmak için ücretli reklama (kullanıcı edinme, UA) ne kadar para harcanacağını konu alıyor. Oyun içi reklam §4'te.

**Kısaca:** Kapalı test ve ilk çıkış için bütçe **0 $**. KPI'lar tutarsa ölçme amaçlı **100–300 $**. Sonrası gerçek verilere göre karar verilir. Oyunu reklam bütçesi değil, oyuncuların geri gelmesi büyütür; reklam ancak tutan bir oyunu hızlandırır.

### 6.1 Neden şimdi para harcanmaz
Rakamlar 2026 sektör raporlarından alınan ortalamalardır ve kaynaklar birbirini tam tutmuyor (kaynaklar §6.5'te).

**Bir yükleme ne kadar?** Android bulmaca oyunlarında yükleme başına maliyet (CPI):

| Pazar | CPI |
|---|---|
| ABD | ~4,8 $ |
| İngiltere | ~3,5 $ |
| Almanya | ~3,1 $ |
| Japonya | ~2,4 $ |
| Brezilya | ~0,5 $ |
| Hindistan | ~0,1 $ |
| Türkiye | Veri bulunamadı. **Tahmin** 0,3–1 $, doğrulanmadı (§6.2'deki 3. adım ölçecek). |

**Oyuncular ne kadar kalıyor?** Bulmaca türü ortalaması: D1 ~%30, D7 ~%10, D30 ~%4–5. GameAnalytics medyanı daha düşük (D1 %22, D7 %4), en iyi %10'luk dilim D1 %40, D7 %12. Bu oranlarla bir oyuncu ortalama **3–4 gün** oynayıp bırakıyor.

**Bir oyuncu ne kazandırıyor?** MVP'de gelir yok. v1.1'de oyunu bölmeyen ödüllü reklamla bile günlük aktif oyuncu başına gelir (ARPDAU) 1–3 sent civarında olur, Türkiye'de daha az ([09 §7](09-market-analysis.md#7-gelir-beklentisi)). 3–4 günlük ömürle bir oyuncu toplam **5–10 sent** getirir. Yükleme başına 0,5–5 $ ödemek her yüklemede zarar demek.

**Örnek: sıralamanın "canlı" görünmesi için günde 1.000 aktif oyuncu**
- Sabit durumda günlük aktif oyuncu ≈ günlük yükleme × ortalama oyuncu ömrü (gün).
- 3,5 günlük ömürle günde ~285 yükleme gerekir.
- Yalnızca Türkiye (CPI 0,5 $ varsayımı): ayda ~4.300 $.
- ABD (CPI 4,8 $): ayda ~41.000 $.
- Reklam durunca bu oyuncular birkaç günde kaybolur. Ömür uzarsa (D30 hedefi %7 tutarsa) aynı oyuncu sayısı için gereken yükleme hızla düşer. Bu yüzden önce tutunma.

### 6.2 Bütçe aşamaları

| Adım | Ne zaman | Bütçe | Ne yapılır | Sonraki adıma geçme şartı |
|---|---|---|---|---|
| 1. Kapalı test | M4 | 0 $ | 12+ testçiyle 14 gün (hedef 20–25). Testçiler Reddit'ten organik toplanır ([07 kritik yol](07-scope-roadmap.md#kritik-yol-notları)). §5'teki KPI'lar ölçülür. | D7 ≥ %10 ve geri bildirim olumlu (§5 karar kuralı) |
| 2. Organik çıkış | M5 | 0 $ (emek) | Reddit (r/puzzles, r/AndroidGaming), Türk toplulukları, X. Paylaşım kartı ve web'de oynanabilen meydan okuma linki asıl büyüme motoru. Mağaza sayfası Türkçe ve İngilizce özenli. | D1 ≥ %35, D7 ≥ %15, paylaşım ≥ %5 hedeflerine yakın |
| 3. Ölçme testi | M5 + 2–4 hafta | 100–300 $ | Ucuz pazarlarda (Türkiye, Brezilya) bir hafta reklam. Amaç büyümek değil: gerçek CPI'ı ve yabancı oyuncuların tutunmasını ölçmek. | Ücretli gelen oyuncuların D7'si organiklere yakın ve tahmini LTV, CPI'ın en az yarısı |
| 4. Büyütme | v1.1 sonrası | Verilere göre | Gelir modeli çalışıyorsa, LTV > CPI olan pazarlarda kademeli artış. | — |

LTV: bir oyuncunun oyun boyunca getirdiği toplam gelir. 3. adımdaki "CPI'ın en az yarısı" şartı, viral katsayının (§6.3) farkı kapatabileceği varsayımına dayanır (`v0`).

### 6.3 Viral katsayının etkisi
Her oyuncu ortalama k yeni oyuncu getiriyorsa, ödenen her yükleme toplamda **1 / (1 − k)** oyuncuya dönüşür:

| k | Ödenen bir yükleme toplamda |
|---|---|
| 0,2 (§5 hedefi) | ~1,25 oyuncu |
| 0,3 | ~1,4 oyuncu |
| 0,5 | 2 oyuncu |

Paylaşım katmanı (paylaşım kartı, meydan okuma linki, web'de oynanabilme) iyi çalışırsa aynı bütçe çok daha fazla oyuncu getirir. Bu yüzden büyüme yatırımı önce reklama değil bu katmana yapılır. k ≥ 1 olursa oyun reklamsız da kendi kendine büyür; Wordle ve Waffle böyle büyüdü ([09 §5](09-market-analysis.md#5-günlük-bulmaca-pazarı)).

### 6.4 Ölçüm
- Ücretli kampanyadan gelen yüklemeler Play Install Referrer'daki `utm_source` / `utm_campaign` ile ayrılır ([05 §6](05-tech-overview.md#6-deep-link-ve-meydan-okuma-linki)). Ücretli bir ölçüm (attribution) SDK'sı kullanılmaz.
- Kohort tutunması oyun veritabanından, kaynak (organik / meydan okuma / ücretli) kırılımıyla SQL ile hesaplanır (§5).

### 6.5 Kaynaklar
- [AppsFlyer, oyun karşılaştırmaları (2026 3. çeyrek)](https://www.appsflyer.com/?p=549948)
- [Game Growth Advisor, CPI karşılaştırmaları 2026](https://gamegrowthadvisor.com/blog/2026-03-17-user-acquisition-cpi-benchmarks-2026/)
- [Game Growth Advisor, mobil oyun KPI'ları 2026](https://gamegrowthadvisor.com/blog/2026-03-17-mobile-game-kpis-benchmarks-2026/)
- [Playio, mobil oyun CPI 2026](https://blog.playio.co/mobile-game-cpi-benchmarks-2026)
- [Segwise, oyuncu tutma 2026](https://segwise.ai/blog/mobile-gaming-app-user-retention-strategies)
- [GameAnalytics tutunma karşılaştırmaları 2026 (PDF)](https://investgame.net/wp-content/uploads/2026/01/2026-01-20-Mobile_retention_benchmarks_2026.pdf)
