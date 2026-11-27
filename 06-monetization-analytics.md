# 06 · Gelir modeli ve analitik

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

Reklam SDK'sı: Google AdMob (`google_mobile_ads`). AB ve Türkiye için kullanıcı onayı (UMP / GDPR / KVKK) akışı gerekir.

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
| `account_link_google` | — |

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
