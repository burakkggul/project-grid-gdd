# 10 · Ek: Gelir modeli çalışması (Aralık 2026)

[06 · Gelir modeli](06-monetization-analytics.md) bölümündeki planın gözden geçirilmesidir. Çıkış noktası şu tespit: **bugünkü modelle bu oyundan para kazanılamaz.** Bu ek, reklam ile uygulama içi satın almayı birlikte kullanan (hibrit) bir model ve bunu besleyecek yeni modlar önerir.

Bu bir **öneri dokümanıdır**. Kararlar onaylandıkça [karar günlüğüne](README.md#karar-günlüğü) taşınır, açık kalanlar [açık sorularda](open-questions.md) (#20–#25). Bütün sayılar `v0` tahminidir; kapalı testte (M4) ve ilk çıkışta ölçülüp düzeltilecek.

## Özet

1. **Günlük bulmaca gelir üretmez, oyuncu kazandırır ve tutar.** Günde bir oyun, 3 dakika ve içinde reklam yok. Satılabilecek ya da reklam gösterilebilecek bir an neredeyse yok. Bugünkü tek gelir kaynağı (pratikte undo için ödüllü reklam) 1.000 günlük oyuncuyla ayda **10 $ civarı** getirir (§2).
2. **Gelir, günlük oyunun etrafında kurulacak ikinci bir katmandan gelmeli:** daha uzun oturumlu, sıralamaya girmeyen modlar (asıl aday: seviyeli **Sefer** modu, §5.1), oyunculara günlük oyunu daha iyi anlamayı satan bir **abonelik** (Ikizle+, §4.2) ve kozmetik.
3. **Adil rekabet ilkesi korunur, "oyunu bölen reklam yok" ilkesi gevşer.** Günlük bulmacada ve sıralamada para hâlâ hiçbir şey satın almaz. Ama pratik ve Sefer modunda oyunlar arasında sınırlı geçiş (interstitial) reklamı ve "reklamları kaldır" satın alımı gelir (§3).
4. **Ölçek şart.** Önerilen tam modelle bile günlük oyuncu başına gelir (ARPDAU) 1–2,5 sent civarında. Ayda 1.000 $ için yaklaşık **3.000 günlük oyuncu**, 3.000 $ için **8.000+** gerekir (§6). Gelir modeli oyunu büyütmez; büyütme yine paylaşım ve tutunmadan gelecek ([06 §6](06-monetization-analytics.md#6-büyüme-ve-reklam-bütçesi-oyuncu-kazanma)).
5. **Önerilen sıra:** çıkışta (M5) reklam yerleşimleri + "reklamları kaldır"; v1.1'de arşiv, Bot analizi ve Ikizle+; v1.2'de Sefer modu ve jeton ekonomisi (§8).

## 1. Bugünkü durum

| Gelir kaynağı | Durum | Not |
|---|---|---|
| Pratikte "Reklam: +1 geri al" (ödüllü) | Kodda var, AdMob'a bağlı | Oyun başına 3 ücretsiz undo, sonrası reklamla. Yalnızca undo'larını bitiren pratik oyuncusu görür. |
| Kozmetik mağaza | Planlı (v1.1), kod yok | [06 §3](06-monetization-analytics.md#3-kozmetik-mağaza-v11) |
| Arşiv | Planlı (v1.1), kod yok | Son 7 gün ücretsiz, eskisi reklam ya da abonelikle |
| Destekçi aboneliği | Planlı (v1.2+), kod yok | Reklamsız + arşiv + aylık tema |
| Web | Reklam yok, kalıyor | [06 §4](06-monetization-analytics.md#web-sürümünde-reklam) |

**Sorun:** Oyunun en çok oynanan kısmı (günlük bulmaca) bilerek reklamsız ve satışsız tasarlandı. Pratik modu ikincil, ve orada da tek reklam yerleşimi oyunun en sonunda, az oyuncunun ulaştığı bir yerde. Gösterilebilecek reklam sayısı (envanter) ve satılabilecek ürün sayısı neredeyse sıfır.

## 2. Neden kısır: sayılarla

**eCPM varsayımları** (1.000 gösterim başına yayıncının eline geçen, `v0`): Türkiye için 2026 verisi bulunamadı. Bölgesel tablolarda Orta Doğu Android ödüllü video ~8,4 $, geçiş reklamı ~1,6 $; Avrupa ~8,9 $ ve ~3,6 $; ABD ödüllü video kaynağa göre 13–30 $. Oyuncu kitlemizin önemli kısmı Türkiye olacağı için karma değerler düşük alındı:

| Reklam türü | Karma eCPM (`v0`) | Ağırlıkla İngilizce/Batı kitlesinde |
|---|---|---|
| Ödüllü video | 6 $ | 12–15 $ |
| Geçiş (interstitial) | 2,5 $ | 6–8 $ |
| Banner | 0,4 $ | 0,8–1 $ |

**Bugünkü model (Senaryo A):** Günlük oyuncuların ~%40'ı pratik oynar, bunların küçük bir kısmı 3 undo'yu bitirip reklam izler. Günlük oyuncu başına ~0,05 ödüllü gösterim:

- ARPDAU ≈ 0,05 × 6 $ / 1.000 = **0,0003 $**
- 1.000 günlük oyuncu → günde 0,30 $, **ayda ~9 $**
- 10.000 günlük oyuncu → **ayda ~90 $**

Satın alma ve abonelik henüz yok. Vergi, Play'in %15 payı ve sunucu maliyeti düşülmeden bile bu gelir bir VPS'in kirasını karşılamıyor.

## 3. İlkeler (güncellenmiş)

[06 §1](06-monetization-analytics.md)'deki ilke ikiye ayrılır: biri aynen kalır, diğeri gevşer.

| İlke | Durum |
|---|---|
| **Sıralamaya, seriye ve lige etki eden hiçbir şey satılmaz, reklamla kazanılmaz.** Günlük bulmacanın kendisi (resmî deneme, hamle bütçesi, kurallar) herkes için aynı. | **Aynen kalır.** Oyunun sütunu ([00](00-vision.md#oyun-sütunları-pillars)). |
| Günlük bulmacanın öncesinde, sırasında ve sonuç ekranında **zorunlu reklam yok**. | **Aynen kalır.** Sonuç ekranında yalnızca oyuncunun kendi seçtiği ödüllü reklam olabilir (ör. Bot analizi, §4.3). |
| Geçiş reklamı hiçbir zaman yok. | **Gevşer:** pratik ve Sefer modunda, iki oyun arasında, sıklık sınırıyla (§3.1). "Reklamları kaldır" satın alımı bunları kapatır. |
| Banner yok. | **Kalır.** Banner geliri çok düşük (karma ~0,4 $), ekranı daraltır ve oyunun temiz görünümünü bozar. |
| Para görünüm, rahatlık ve destek içindir. | **Genişler:** sıralamaya girmeyen modlarda zaman ve kolaylık da satılır (Sefer'de güçlendirici, pratikte sınırsız undo). |

### 3.1 Reklam sıklık kuralları (`v0`)

| Yer | Reklam | Sınır |
|---|---|---|
| Günlük bulmaca (öncesi, sırası, sonuç ekranı) | Zorunlu reklam yok. Sonuç ekranında isteğe bağlı ödüllü reklam (Bot analizi) | — |
| Uygulamanın ilk 2 günü | Geçiş reklamı yok | Yeni oyuncu önce oyunu sevsin |
| Pratik: oyun bitince "Yeni oyun"a basınca | Geçiş reklamı | En az 2 oyunda bir ve en az 3 dakikada bir |
| Sefer: seviye geçişlerinde | Geçiş reklamı | Seviye 10'dan sonra, en az 2 seviyede bir ve en az 3 dakikada bir |
| Ödüllü reklamdan hemen sonra | Geçiş reklamı yok | 3 dakika |
| Oturum başına toplam geçiş reklamı | — | En fazla 6 |
| Ödüllü yerleşimler | Undo, devam, arşiv bulmacası, Bot analizi, seri onarma, jeton | Gün başına yerleşim türüne göre sınır (§4) |
| Web | Yok | [06 §4](06-monetization-analytics.md#web-sürümünde-reklam) |

Sınırlar sunucudan gelen ayarla (uzaktan yapılandırma) değiştirilebilir olmalı; uygulama güncellemesi gerekmeden ayarlanır.

## 4. Gelir kaynakları

### 4.1 Reklamları kaldır (tek seferlik)

- **Ne:** Geçiş reklamlarını kalıcı olarak kapatır. Ödüllü reklamlar isteğe bağlı olduğu için kalır (oyuncu yine kendi seçimiyle izleyebilir).
- **Fiyat (`v0`):** 3,99 $. Rakiplerde tek başına 4,99–5,99 $, jetonla paketlenince 7,99 $ ve üstü. Türkiye için Play'in yerel fiyat önerisinin altında, satın alma gücüne göre ayrı fiyat.
- **Neden önemli:** Meta'nın rehberi bunu en etkili hibrit kalıplardan biri olarak anlatıyor. Satın alan oyuncu artık "ödeme yapan" olarak işaretlenir; sonraki tekliflerin (Ikizle+, kozmetik) asıl hedefi odur.
- **Ön şart:** Geçiş reklamları (§3.1). Geçiş reklamı yoksa kaldırılacak bir şey de yok.

### 4.2 Ikizle+ aboneliği

NYT Games ve Puzzmo, günlük bulmacada aboneliğin işlediğini gösteriyor (ikisi de yılda ~40 $; Puzzmo aylık 3,99 $). İkisinde de ücretsiz giriş oyunu kalıyor, ödeme **arşive, analize ve rekabetin derinliğine** yapılıyor. NYT, WordleBot'u da abonelere aldı.

| Ikizle+ içeriği | Ücretsiz oyuncuda |
|---|---|
| Reklamsız (geçiş reklamı yok, ödüllü yerleşimlerin ödülü reklamsız) | Geçiş reklamı var, ödüller reklamla |
| **Bütün arşiv** (geçmiş günlük bulmacalar, sıralamasız) | Son 7 gün; daha eskisi günde 1 tane ödüllü reklamla |
| **Bot analizi** her gün tam (§4.3) | Özet ücretsiz, tam analiz günde 1 ödüllü reklamla |
| **En iyi oyunların tekrarı** (gün bittikten sonra ilk 100'ün hamleleri) | Yalnızca meydan okumada rakibin tekrarı |
| **İstatistik geçmişi:** kurala göre ortalama, yüzdelik grafiği, en iyi günler | Son 7 gün |
| Pratikte sınırsız undo | 3 undo + reklamla fazlası |
| Her ay yeni bir kare teması (abonelik sürdükçe) | — |
| Profilde ve paylaşım kartında Ikizle+ rozeti | — |

- **Fiyat (`v0`):** aylık 2,99 $, yıllık 19,99 $ (7 gün ücretsiz deneme). Türkiye için ayrı ve belirgin şekilde düşük fiyat.
- **Satın almaz:** daha iyi skor, ek resmî deneme, ek hamle, seri dondurucu. Sıralamada abone ve ücretsiz oyuncu tamamen eşit.
- **Teklif anları:** Bot analizinin sonunda, 8. arşiv bulmacasında, 7 günlük seride, reklamları kaldır satın alındıktan sonra. Günde en fazla bir kez, oyun bitmeden asla.

### 4.3 Bot analizi (yeni özellik, abonelik ve ödüllü reklamın taşıyıcısı)

Zorluk botu ([02 §2](02-daily-and-competition.md#2-bulmaca-üretimi)) zaten her bulmacayı oynuyor. Aynı motor oyuncunun hamlelerini de değerlendirebilir:

- **Özet (ücretsiz, herkes):** "Bot bu bulmacada 3.120 yaptı. Sen 2.340. En büyük puan kaybın 23. hamlede."
- **Tam analiz (Ikizle+ ya da ödüllü reklam):** Hamle hamle karşılaştırma, kaçırılan kombolar, "burada sağa kaydırsaydın +180", oyuncunun en sık hata tipi.
- **Neden iyi bir ürün:** Oyun bittikten sonra çalışır, sıralamayı etkilemez, her gün yeniden değerli ve oyuncuyu bir sonraki gün için daha iyi yapar. NYT'nin WordleBot'u aynı mantıkla aboneliğe alındı.
- **Teknik:** Analiz sunucuda `engine` ile yapılır (hamle listesi ve seed sunucuda zaten var). Aynı gün paylaşılmaması için yalnızca oyuncunun kendi oyunu için, resmî denemeyi bitirdikten sonra açılır.

### 4.4 Kozmetik

[06 §3](06-monetization-analytics.md#3-kozmetik-mağaza-v11)'teki plan geçerli. Ekler:

- **Paylaşım kartı temaları:** Kart başkalarına gittiği için kozmetiğin görüldüğü tek yer. Satın alma isteğini artırır ve paylaşılan kart reklam da yapar.
- **Kare temaları ve birleşme efektleri:** tanesi 1,99 $; 3'lü paket 3,99 $.
- **Rozetler satılmaz**, kazanılır (değişmedi).
- Kozmetiklerin bir kısmı jetonla da alınabilir (§4.6); jetonla alınamayan "yalnızca para" kozmetikler sınırlı tutulur.

### 4.5 Ödüllü reklam yerleşimleri (genişletilmiş)

| Yerleşim | Ödül | Günlük sınır (`v0`) | Ne zaman |
|---|---|---|---|
| Pratikte undo (var) | +1 undo | Oyun başına 5 | Çıkışta |
| Pratikte "devam" | Oyun bitince +10 hamle (hamle bütçeli) ya da +15 sn (süreli). Kişisel rekora sayılır ama "devamlı" diye işaretlenir. | Oyun başına 1 | Çıkışta |
| Arşiv bulmacası | 8 günden eski bir bulmacayı aç | 1 | v1.1 |
| Bot analizi | Bugünkü tam analiz | 1 | v1.1 |
| Seri onarma | Kaçırılan günü kapatır (dondurucu gibi) | Ayda 1 (açık soru #22) | v1.1 |
| Günlük jeton | +N jeton | 3 | v1.2 |
| Sefer: devam ve güçlendirici | +5 hamle ya da tek bir güçlendirici | Seviye başına 1 | v1.2 |

**Seri onarma ve adalet:** Seri sıralamayı ve ligi etkilemiyor, ama profilde görünen bir statü ve [02 §6](02-daily-and-competition.md#6-seri-streak)'da "dondurucu satılmaz" yazıyor. Duolingo seri korumayı satarak büyük gelir elde ediyor; bizde önerilen orta yol: **satılmaz, ayda en fazla bir kez ödüllü reklamla onarılır.** Karar açık soru #22.

### 4.6 Jeton (tek yumuşak para birimi, v1.2)

Sefer moduyla birlikte gelir. Tek para birimi, ikincisi yok.

- **Kazanma:** günlük bulmacayı bitirmek (yüzdelik dilime göre değil, bitirmek yeter; adalet için), seri kilometre taşları, Sefer yıldızları, ödüllü reklam.
- **Harcama:** Sefer güçlendiricileri, Sefer'de devam, bazı kozmetikler, arşiv bulmacası.
- **Satın alma:** jeton paketleri (0,99 $ – 9,99 $). Sefer'de "başarısızlık teklifi" (hamleler bitince "+5 hamle: 100 jeton ya da reklam") hibrit-casual bulmacada gelirin ana kaynağı.
- **Asla:** günlük bulmacada, sıralamada ya da ligde kullanılamaz.

**Bağ:** Günlük bulmaca jeton kazandırır, jeton Sefer'de harcanır. Günlük ritüeli (tutunma) gelir katmanına bağlayan halka bu.

## 5. Gelir için yeni modlar

Mevcut modlar: günlük bulmaca (rekabet), pratik (serbest kural, hamle bütçeli ya da 90 sn). Gelir için gereken şey **daha fazla oturum ve sıralamaya girmeyen ilerleme**. Adaylar, gelir etkisi ve iş yüküyle:

| Mod | Ne | Gelir mekanizması | İş | Öneri |
|---|---|---|---|---|
| **Sefer** (seviyeli) | Hedefli seviyeler haritası | Geçiş reklamı, devam, güçlendirici, jeton | Büyük | **Ana gelir modu, v1.2** |
| **Arşiv** | Geçmiş günlük bulmacalar | Ödüllü reklam, Ikizle+ | Küçük | v1.1 (zaten planlı) |
| **Haftalık etkinlik + sezon kartı** | Haftalık özel kural, ödül yolu | Sezon kartı satışı | Orta | v1.3, Sefer tutarsa |
| **Sonsuz (Zen)** | Bütçesiz, klasik 2048 tarzı | Devam, geçiş reklamı | Küçük | Hayır (aşağıda) |
| **Bulmaca paketleri** | Elle seçilmiş zor bulmacalar | Tek seferlik satış | Küçük–orta | Sefer'in içine |

### 5.1 Sefer modu (önerilen ana gelir modu)

**Fikir:** Numaralı, giderek zorlaşan seviyeler. Her seviye bir tahta, bir kural, bir hamle bütçesi ve bir **hedef** ("30 hamlede 256 yap", "4 taşı kır", "duvarların arasında 128'i 2 kez yap"). 1–3 yıldız. Harita üzerinde ilerleme. Mekanik ve kurallar aynı motor (`core`); yeni kural yazılmıyor.

**Neden bu:**
- Hibrit-casual bulmacanın en çok kazanan kalıbı bu: seviye + başarısızlıkta teklif (AppMagic'in "başarısızlığı gelire çevirmek" analizi). Royal Match ve benzerleri bu döngüyle kazanıyor.
- Günlük oyun 3 dakikada bitiyor; Sefer "bir seviye daha" ile oturumu uzatır. Reklam envanteri buradan gelir.
- Sıralamaya girmez, adalet ilkesine dokunmaz. Güçlendirici satmak burada meşru.
- Günün kurallarını (duvar, taş, joker, çarpan) Sefer'de tek tek öğretmek, günlük oyunun da öğretimi olur.

**Seviye üretimi:** Elle tasarım yok. Bulmaca üreticisi ve zorluk botu ([02 §2](02-daily-and-competition.md#2-bulmaca-üretimi)) seviye tanımlarını üretir; bot hedefin ulaşılabilir olduğunu ve zorluk bandını doğrular. Seviyeler sunucuda üretilip uygulamayla gelir ya da paketler halinde indirilir (çevrimdışı oynanır). İlk sürüm `v0`: 200 seviye.

**Güçlendiriciler (`v0`):**

| Güçlendirici | Etki |
|---|---|
| +5 hamle | Bütçe bitince devam |
| Çekiç | Bir kareyi (taş dahil) kaldırır |
| Karıştır | Kareleri yeniden yerleştirir |
| Sıradaki kareyi değiştir | Önizlemedeki kareyi 2↔4 çevirir |

**Zorluk eğrisi:** İlk 20 seviye kolay (güçlendirici gerektirmez, reklam yok). Sonra "testere dişi": her 5–10 seviyede bir zor seviye. Zor seviyelerde başarısızlık teklifi çıkar. Bu eğri gelirin ana kaldıracı ama aşırısı oyuncuyu kaçırır; Sefer'in kendi tutunma ölçümü olmalı (§7).

**Can/enerji sistemi yok.** Oyuncunun vaktine saygı sütununa ([00](00-vision.md#oyun-sütunları-pillars)) aykırı ve rakiplerin en çok şikâyet aldığı şey.

### 5.2 Haftalık etkinlik ve sezon kartı (sonra)

Her hafta özel bir kural ya da kural çifti ile 7 günlük bir etkinlik; oynadıkça ilerleyen bir ödül yolu. Ücretsiz yol (jeton, bir kozmetik) ve ücretli yol (4,99 $: daha çok kozmetik, tema, jeton). Ücretli yol skor ya da sıralama avantajı vermez. Lig ([02 §5](02-daily-and-competition.md#5-haftalık-lig-v11)) ile karıştırılmamalı: lig rekabet, etkinlik ilerleme. Sefer tutarsa değerlendirilir.

### 5.3 Neden Sonsuz mod yok

Klasik sonsuz 2048 tarzı mod, pazarda yüzlerce reklam yoğun klonla doğrudan yarış demek ve "2048 adını ve görünümünü kullanmama" ayrışma kararıyla ([karar günlüğü](README.md#karar-günlüğü)) çelişir. Pratik modu zaten serbest oyun ihtiyacını karşılıyor; gelir için pratiğe "devam" eklemek (§4.5) yeterli.

## 6. Gelir modeli: senaryolar

Varsayımlar `v0`; eCPM'ler §2'deki karma değerler. Play'in payı (%15) abonelik ve satın almadan düşüldü. Vergi düşülmedi.

| | A: Bugün | B: Hibrit, mevcut modlar | C: B + Sefer + jeton |
|---|---|---|---|
| Ödüllü gösterim / DAU | 0,05 | 0,4 | 0,7 |
| Geçiş gösterimi / DAU | 0 | 0,6 | 1,3 |
| Reklam ARPDAU | 0,0003 $ | 0,0039 $ | 0,0075 $ |
| Satın alma + abonelik ARPDAU | 0 | 0,0015 $ | 0,005 $ |
| **Toplam ARPDAU** | **0,0003 $** | **~0,005 $** | **~0,012 $** |
| 1.000 DAU, aylık | ~9 $ | ~160 $ | ~370 $ |
| 10.000 DAU, aylık | ~90 $ | ~1.600 $ | ~3.700 $ |

- **B'deki satın alma payı:** DAU'nun ~%1'i Ikizle+ abonesi, ayda %0,1'i reklamları kaldır ya da kozmetik alır. Sektörde uygulama içi satın almaya ilgi genelde DAU'nun %1–3'ü.
- **C'deki Sefer payı:** DAU'nun ~%35'i Sefer oynar; oynayanlarda oturum başına 2 geçiş, 0,8 ödüllü, satın alma ARPDAU ~0,01 $.
- **Kitle karışımı:** Oyuncuların çoğu Türkiye dışından ve İngilizce konuşan pazarlardan gelirse reklam eCPM'leri 2–2,5 katına çıkar; C senaryosu ~0,025 $ ARPDAU'ya yaklaşır. Bu yüzden İngilizce mağaza sayfası ve küresel büyüme gelir için de şart ([09 §7](09-market-analysis.md#7-gelir-beklentisi)).

**Hedef gelire gereken günlük oyuncu (C senaryosu):**

| Aylık hedef | ARPDAU 0,012 $ (TR ağırlıklı) | ARPDAU 0,025 $ (küresel ağırlıklı) |
|---|---|---|
| 500 $ (sunucu + küçük kazanç) | ~1.400 DAU | ~700 DAU |
| 1.000 $ | ~2.800 DAU | ~1.300 DAU |
| 3.000 $ | ~8.300 DAU | ~4.000 DAU |

**Ücretli reklam bütçesine etkisi:** Oyuncu ömrü ~5–6 gün olursa (D30 %7 hedefi) C senaryosunda LTV ~0,07–0,15 $. Bu, Türkiye için tahmin edilen 0,3–1 $'lık yükleme maliyetinin hâlâ altında. Yani gelir modeli **ücretli büyümeyi tek başına karşılamaz**; [06 §6](06-monetization-analytics.md#6-büyüme-ve-reklam-bütçesi-oyuncu-kazanma)'daki "önce organik" planı geçerli. Sefer tutunmayı uzatırsa (ilerleme, seviye hedefleri) LTV de uzar; asıl kaldıraç bu.

## 7. Ölçüm

### 7.1 Eventler (ek)

| Event | Parametreler |
|---|---|
| `ad_offer` / `ad_shown` / `ad_reward` / `ad_failed` | yerleşim, tür (ödüllü / geçiş), hata kodu |
| `iap_view` / `iap_start` / `iap_purchase` / `iap_cancel` | ürün, kaynak ekran |
| `sub_trial_start` / `sub_start` / `sub_renew` / `sub_cancel` | plan (aylık / yıllık), kaynak |
| `bot_analysis_open` | özet / tam, açma yolu (abone / reklam) |
| `adventure_level_start` / `_complete` / `_fail` | seviye, yıldız, kullanılan güçlendirici |
| `fail_offer_shown` / `fail_offer_accept` | seviye, ödeme yolu (jeton / reklam / satın alma) |
| `coins_earn` / `coins_spend` | kaynak / hedef, miktar |

Satın alma ve abonelik gelirinin doğru kaynağı oyun veritabanı (sunucuda doğrulanmış satın almalar); reklam geliri AdMob raporlarından. Matomo yalnızca huni için.

### 7.2 KPI'lar (ek)

| KPI | Hedef (`v0`) |
|---|---|
| ARPDAU (toplam) | B: ≥ 0,005 $, C: ≥ 0,012 $ |
| Ödüllü gösterim / DAU | ≥ 0,4 |
| Ödeme yapan oyuncu (aylık) | ≥ DAU'nun %1,5'i |
| Ikizle+ deneme → ücretli dönüşüm | ≥ %40 |
| **Geçiş reklamının tutunmaya etkisi** | D1 ve D7 düşüşü 2 puandan az |
| Sefer: 10. seviyeyi geçen | ≥ Sefer'i açanların %60'ı |

**Koruma kuralı:** Geçiş reklamı açıldıktan sonra D7 2 puandan fazla düşerse sıklık azaltılır. Gelir, tutunmanın önüne geçmez: tutunma bozulursa gelir de biter.

**A/B testi:** Sıklık sınırları ve fiyatlar sunucudan gelen ayarla iki gruba ayrılarak denenir (hesap kimliğine göre bölme). Ücretli A/B aracı kullanılmaz.

## 8. Yol haritası

| Aşama | Ne zaman | Gelir kalemleri | Teknik iş |
|---|---|---|---|
| **G0** | Kapalı test (M4, şimdi) | Pratikte undo (var), pratikte "devam" | AdMob test cihazı, reklam yüklenemeyince düğmede "şu an reklam yok" notu, `ad_*` eventleri |
| **G1** | Çıkış (M5) | Pratikte geçiş reklamı (§3.1), **reklamları kaldır** | Geçiş reklam birimi, sıklık sınırı (uzaktan ayar), `in_app_purchase`, **sunucuda satın alma doğrulama** ve hesaba bağlı haklar |
| **G2** | v1.1 | **Arşiv**, **Bot analizi**, **Ikizle+**, ilk kozmetikler, seri onarma | Abonelik ürünü, analiz uç noktası (`engine`), arşiv uç noktaları, mağaza ekranı |
| **G3** | v1.2 | **Sefer modu**, jeton, güçlendiriciler, başarısızlık teklifi | Seviye üretimi (bot), harita ekranı, jeton defteri (sunucuda), seviye paketleri |
| **G4** | v1.3 | Haftalık etkinlik + sezon kartı | Etkinlik takvimi, ödül yolu |

**Güncelleme (2026-12-02):** G0–G4'ün hepsi kapalı test döneminde yazıldı (geliştirici kararı, [karar günlüğü](README.md#karar-günlüğü)). Uygulamanın durumu §11'de. Aşamalar artık "ne zaman açılır" sırası: özellikler sunucudaki ayarla açılıp kapatılabildiği ölçüde kademeli açılır; [06 §5](06-monetization-analytics.md#5-analitik)'teki D7 kuralı ve §7.2 koruma kuralı açılış kararında geçerli.

## 9. Teknik ve hukuki notlar

- **Satın alma doğrulama:** Haklar (abonelik, reklamları kaldır, kozmetik, jeton) **sunucuda** tutulur ve hesaba bağlanır; Play Games bağlantısıyla telefon değişince geri gelir ([karar günlüğü](README.md#karar-günlüğü), 2026-11-30). Satın alma tokenları sunucuda Google Play Developer API ile doğrulanır. Bunun için bir servis hesabı anahtarı gerekir; anahtarın oluşturulması ve sunucuya konması geliştiricide.
- **Abonelik durum değişiklikleri:** Play'in gerçek zamanlı bildirimleri (RTDN) Google Cloud Pub/Sub ister. Firebase/üçüncü taraf bulut kullanmama kararıyla gerilim var; alternatif, sunucunun aktif abonelikleri belirli aralıklarla API'den sorgulaması. Karar açık soru #24.
- **Jeton defteri sunucuda:** Jeton bakiyesi istemcide tutulursa kolayca değiştirilir. Her kazanma/harcama sunucuda bir satır; istemci yalnızca önbellek.
- **Aracılık (mediation):** AdMob'a başka ağlar (AppLovin, Unity, Meta vb.) eklemek eCPM'i genelde artırır. Ama her ağ yeni bir yurt dışı veri aktarımı demek (AdMob için kabul edilen KVKK riski her ağ için yeniden değerlendirilir, açık soru #25). Önerilen: G1–G2'de yalnızca AdMob; günlük oyuncu sayısı birkaç bini geçince değerlendirilir.
- **Gizlilik politikası ve Veri güvenliği formu:** Satın alma, abonelik ve yeni reklam türleri eklenince politika ve Play formu aynı sürümde güncellenir.
- **Vergi:** Play üzerinden satış ve abonelik geliri ile AdMob reklam gelirinin GVK 20/B istisnası kapsamına ikisinin de girip girmediği özelge başvurusunda ayrıca sorulmalı.
- **Fiyatlandırma:** Play'in ülkeye göre önerdiği fiyatlar başlangıç; Türkiye ve düşük gelirli pazarlarda (Hindistan, Brezilya, Endonezya) fiyatlar ayrıca düşürülür. Kur dalgalanmasında Türkiye fiyatları yılda en az bir kez gözden geçirilir.

## 10. Açık sorular (bu ek için)

#20, #22, #23 ve #24 karara bağlandı ([karar günlüğü](README.md#karar-günlüğü), 2026-12-02). Açık kalanlar [open-questions.md](open-questions.md)'de: #21, #25, #26, #27.

## 11. Uygulama durumu (2026-12-02)

Bütün gelir kalemleri kodda var; hiçbiri skor, deneme, hamle, seri dondurucu ya da sıralama avantajı satmıyor. Depolar: `ikizle-core` 0.3.0, `ikizle-api`, `ikizle-app`.

| Kalem | Uygulama | Not |
|---|---|---|
| Geçiş reklamı (§3.1) | Pratikte oyun bitince "Yeni oyun"da; Sefer'de seviye 10'dan sonra seviye geçişlerinde. İlk 2 gün yok, 2 oyunda ve 3 dakikada bir, ödüllüden sonra 3 dk yok, oturumda 6 | Kurallar `/api/v1/config` `ads` alanında; `interstitial: false` ile topluca kapanır. Reklamları kaldır ve Ikizle+'ta yok |
| Ödüllü reklam (§4.5) | Pratikte undo (oyun başına en fazla 5), pratikte devam (+10 hamle / +15 sn, oyun başına 1), arşiv (günde 1), Bot analizi (günde 1), seri onarma (ayda 1), jeton (+20, günde 3), Sefer'de +5 hamle | Ikizle+ oyuncusu ödülü reklamsız alır. Sunucu reklamın izlendiğine güvenir, sınırları kendisi tutar (açık soru #26) |
| Reklamları kaldır (§4.1) | Tek seferlik `remove_ads` | Play'de ürün geliştirici tarafından oluşturulur |
| Ikizle+ (§4.2) | `ikizle_plus` aboneliği, temel planlar `monthly` ve `yearly`, denemeli teklif | Abonelik 6 saatte bir Play API'den sorgulanır (#24) |
| Satın alma doğrulama (§9) | Sunucuda Play Developer API (servis hesabı JWT), onaylama ve tüketme sunucuda; haklar `/me`'de; "geri yükle" jetonu yeni hesaba taşır | Servis hesabı yoksa uç nokta 503, uygulama mağazayı göstermez |
| Bot analizi (§4.3) | `engine analyze`: ışın araması (deterministik oyunda ileri bakış). Botun skoru, en büyük kayıp, kaçırılan kombolar herkese; hamle hamle karşılaştırma Ikizle+ ya da reklamla | Analiz önbelleğe alınır; 60 hamlelik oyun ~2,5 sn |
| Arşiv (§5) | Gönderim süresi biten günler; son 7 gün herkese, eskisi Ikizle+ ya da günde bir reklamla (açılan gün kalıcı) | Sıralamaya ve seriye girmez; en iyi skor cihazda |
| İstatistik ve tekrar (§4.2) | Geçmiş: sıra, yüzdelik, kurala göre ortalama (ücretsizde son 7 gün). Kapanan günün ilk 10 oyununun tekrarı (Ikizle+) | Tekrar gün ve ek süre bitmeden açılmaz |
| Kozmetik (§4.4) | Kare temaları: klasik + okyanus, orman, gün batımı; tek tek, üçlü paket, 1.500 jeton ya da Ikizle+ | Yalnızca kare paleti değişir; paylaşım kartı temaları yok (paylaşım şimdilik metin) |
| Jeton (§4.6) | Sunucuda defter. Kazanma: günlük bitirme +20, 7 günlük seri +50, Sefer yıldızı +10, reklam +20, paketler (500 / 1.200 / 3.000). Harcama: +5 hamle 100, çekiç 80, karıştır 60, sıradaki 2/4 40, tema 1.500 | Aynı neden ve kimlik iki kez yazılmaz |
| Sefer (§5.1) | 200 seviye; kurallar sırayla öğretilir, sonra karışık; ilk 20 kolay, sonra her 7 seviyede bir zor. Hedefler (kare, puan, taş) ve yıldız eşikleri `engine adventure` ile zorluk botundan | Seviyeler uygulamaya gömülü; ilerleme sunucuyla eşitlenir; sonuç doğrulanmaz (açık soru #27). Can/enerji yok. İngilizce adı "Journey" |
| Haftalık etkinlik ve sezon kartı (§5.2) | ISO haftası, haftanın kuralı (klasik dışı kurallar sırayla); puan = skor ÷ 10 (oyun başına 60, günde 300); 10 basamak; ücretli yol haftalık `season_pass` (tüketilir) ile, son basamakta dönüşümlü tema | Sıralama yok |

**Geliştiricide (Play Console ve sunucu):** ürünler (`remove_ads`, `ikizle_plus` + `monthly`/`yearly` + 7 günlük deneme teklifi, `theme_ocean`, `theme_forest`, `theme_sunset`, `theme_pack`, `coins_small`, `coins_medium`, `coins_large`, `season_pass`), Play Console'da servis hesabına finansal veri ve sipariş izni, sunucuda `IKIZLE_PLAY_SERVICE_ACCOUNT_FILE`, AdMob'da geçiş reklam birimi (`gecis`, oluşturuldu), lisans testçileri. Gizlilik politikası ve Veri güvenliği formu (satın alma, yeni reklam türleri) aynı sürümde güncellenir.

## Kaynaklar

- [Meta, oyun gelir modeli en iyi uygulamaları (reklamları kaldır kalıbı)](https://developers.facebook.com/documentation/games/monetize/best-practices)
- [Unity, mobil oyun gelir modelleri rehberi](https://unity.com/resources/mobile-game-monetization-guide)
- [Unity, satın almadan hibrit modele](https://unity.com/blog/iap-to-hybrid-monetization) (uygulama içi satın alma etkileşimi DAU'nun %1–3'ü)
- [AppMagic, hibrit-casual bulmacada başarısızlık teklifleri](https://appmagic.rocks/blog/fail-offers)
- [AppsFlyer, uygulama pazarlama ve gelir raporu](https://www.appsflyer.com/resources/reports/app-marketing-monetization-report/) (2026 başı: reklam geliri %14, mağaza satın alma geliri %29 büyüdü; reklamların satın almayı yiyebileceği uyarısı)
- [Playio, mobil oyun eCPM karşılaştırmaları 2026](https://blog.playio.co/mobile-game-ecpm-benchmarks-2026) ve [ödüllü reklam karşılaştırmaları 2026](https://blog.playio.co/rewarded-ad-benchmarks-2026)
- [Business of Apps, eCPM](https://businessofapps.com/?p=85258) (Türkiye geçiş reklamında üst pazarlar listesinde)
- [NYT Games: 2026'da ücretsiz ve aboneli oyunlar](https://www.thewordfinder.com/blog/?p=2000), [Nieman Lab, NYT aile aboneliği](https://www.niemanlab.org/2025/09/the-new-york-times-launches-a-family-subscription-with-separate-wordles-for-everyone/), [Digiday, NYT oyun aboneliği](https://digiday.com/media/the-next-level-for-us-the-new-york-times-eyes-longer-play-sessions-for-games-in-subscription-drive/)
- [Puzzmo, App Store sayfası](https://apps.apple.com/app/id6714482734) (Puzzmo Plus yıllık 39,99 $, aylık 3,99 $)
- [2248: Number Puzzle 2048, App Store sayfası](https://apps.apple.com/us/app/2248-linked-number-puzzle/id1356679402) (reklamları kaldır, jetonla paketli 7,99–19,99 $)
- [Android Developers Blog, 1 doların altında fiyatlandırma (Türkiye dahil)](https://android-developers.googleblog.com/2021/03/sub-dollar-pricing-expansion-in-20.html)
