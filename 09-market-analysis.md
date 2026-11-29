# 09 · Pazar analizi (Kasım 2026)

[00 · Vizyon](00-vision.md#pazar-özeti-kasım-2026) bölümündeki kısa pazar özetini ayrıntılandırır. Amaç üç soruya cevap vermek: Bizim yaptığımızı yapan başka oyun var mı? Benzer oyunlar ne kadar büyüyebilmiş? Bu bilgiler tasarımı ve büyüme planını nasıl etkilemeli?

## Özet

1. **"Herkese aynı günlük 2048" fikri artık yeni değil.** Google Play'de bunu yapan en az dört bağımsız oyun var. Birinde haftalık lig ve sunucuda tekrar oynatarak skor doğrulama bile var. **Hiçbiri büyüyememiş:** indirme sayıları 5+ ile 500+ arasında.
2. **Büyük 2048 ve birleştirme oyunları on milyonlarca indirmeye ulaşmış** (2248: 50M+, M2 Blocks ve Androbaby 2048: 10M+). Ama hepsi sonsuz oyun ve yoğun reklam modelinde. Günlük ritüel ya da adil rekabet katmanları yok.
3. **Günlük bulmaca kalıcı bir kategori oldu.** NYT Games, LinkedIn ve Puzzmo bunun büyük örnekleri. Waffle gibi tek kişiyle başlayıp yüz binlerce günlük oyuncuya ulaşan bağımsız örnekler de var. Bunlar büyümelerini reklamdan değil, ağızdan ağıza yayılma ve paylaşımdan aldı.
4. **Türkiye'de günlük bulmaca neredeyse tamamen kelime oyunu.** Play'de "günlük bulmaca" aramasının ilk 25 sonucunda sayı ya da birleştirme oyunu yok.
5. **Sonuç:** Mekaniğimiz bizi korumuyor, rakipler aynı fikri zaten denedi. Asıl risk **dağıtım**. Bizi ayıracak şeyler günün kuralı, hamle bütçesi, sosyal katman ve cila. Büyüme planı MVP'nin parçası olmalı, sonraya bırakılmamalı.

## 1. Yöntem ve sınırlar

- **Tarih:** 28 Kasım 2026. Play Store verileri Türkiye mağazasından okundu.
- **Kaynaklar:** Google Play mağaza sayfaları ve aramaları, haber ve sektör yazıları. Kaynakların tamamı en altta.
- **Sınırlar:**
  - Play yalnızca indirme aralığı veriyor (ör. "10M+"). Gelir ve günlük aktif kullanıcı verisi yok.
  - AppMagic ve Sensor Tower gibi ücretli kaynaklara erişilmedi.
  - Mağaza açıklamaları geliştiricinin kendi beyanı, doğrulanmadı.
  - iOS App Store taranmadı.

## 2. Doğrudan rakipler: günlük, herkese aynı 2048

| Oyun (geliştirici) | İndirme | Model | Ne yapıyor | Bizimle örtüşme |
|---|---|---|---|---|
| **2048 League: Daily Puzzles** (Nenad Rakovic) | 500+ | Reklamsız. Kozmetik ve oyun parası. | 3×3 tahtada 20 kişilik haftalık lig gruplarında herkes aynı başlangıçla oynuyor. Sayılan her oyun tekrar oynatılarak doğrulanıyor. Ayrıca günlük sabit tahta bulmacası ("en az hamlede hedefe ulaş"), günlük görev, seri ve seri dondurucu var. Renk körü modu ve "hareketi azalt" ayarı da var. Son güncelleme 20.11.2026. | **En yakın rakip.** Lig, doğrulama, seri dondurucu ve erişilebilirlik bizim planımızla neredeyse aynı. Farkı: hamle bütçeli skor yok, günün kuralı yok, ülke ve arkadaş sıralaması yok. |
| **2048 Daily Merge: Number Game** (Néstor del Río) | 5+ | Reklam + reklam kaldırma satın alımı | Günde bir deneme. Herkese aynı kareler geliyor. Sonuç paylaşımı, seri ve geri alma var. | Günlük ritüel modelimizin aynısı. Kural çeşitliliği, sunucu ve sıralama yok. |
| **Tempo 2048: Daily Merge** (TLM Software Design) | 10+ | Reklam + satın alma | Altı bölümde 120 seviye. Bölümler sırayla yeni kural ekliyor: sabit sırayla gelen kareler, duvarlar, hedef hücreler, "donmuş kareler" (yanında birleşme olunca çözülüyor) ve hepsinin karışımı. Bir çözücü her seviyenin en az hamle sayısını hesaplıyor. Günlük meydan okuma tahtası tarihten üretiliyor (sunucu yok). Animasyon sırasında gelen hamle bekletiliyor. | Duvar ve donmuş kare bizim duvar ve taşımıza çok benziyor. Girdi tamponu da aynı fikir. Bu oyunda kurallar seviyelere bağlı, bizdeki gibi her gün değişmiyor. |
| **2048 – Puzzle & Time Attack** (Appventure.id) | 5+ | Reklam | Klasik mod ve süreye karşı mod. Her gün sıfırlanan günlük sıralama var, ama tahta herkese aynı değil. | Günlük sıralama fikri. Adil karşılaştırma yok. |
| **Palette 2048: Daily Art Puzzle** (kkiruk studio) | 50+ | Abonelik (arşiv ve büyük tahtalar) | Sayılar yerine ünlü bir tablonun renkleri birleştiriliyor. Her gün yeni bir tablo, cumartesi "gizemli tablo" günü. | Tematik günlük ritüel ve abonelikli arşiv. |
| **2048 Daily Battle** | — | — | Arama sonuçlarında "her gece yeni seed, küresel sıralama, günde 3 deneme" diye tanıtılıyordu. Mağaza sayfası artık açılmıyor (404). | Kaldırılmış ya da Türkiye'de yayında değil. |

**Ders:** Fikir, birkaç tek kişilik geliştiricinin kısa sürede ulaştığı "doğal bir sonraki adım". Bu oyunların çoğu kaliteli görünüyor (2048 League ile Tempo özenli), ama hiçbiri büyümedi. Yani **kalite ve mekanik tek başına yetmiyor**: dağıtım planı olmadan bu oyunların akıbetini paylaşma ihtimalimiz yüksek.

## 3. Dolaylı rakipler: büyük 2048 ve birleştirme oyunları

| Oyun (geliştirici) | İndirme | Puan (yorum) | Model |
|---|---|---|---|
| 2248 – Numbers Game 2048 (Inspired Square) | 50M+ | 4,8 (888 B) | Reklam + satın alma |
| 2048 Merge Games – M2 Blocks (Guru Puzzle Game) | 10M+ | 4,8 (359 B) | Reklam + satın alma |
| 2048 (Androbaby) | 10M+ | 4,6 (289 B) | Reklam |
| 2048 (Solebon LLC) | 1M+ | 4,2 (32 B) | Reklam |
| 2k48 – 4 puzzle modes (Loop Games) | 1M+ | 4,2 (12,6 B) | Reklam |

- **Kitle çok büyük ve sadık.** Basit bir ızgara bulmacası on milyonlarca indirmeye ulaşabiliyor.
- **Bu oyunların hiçbiri ritüel ya da rekabet üzerine kurulu değil.** Hepsi sonsuz oyun ve "kendi rekorunu kır" modelinde.
- **Reklam yoğunluğu şikâyet konusu.** Örneğin "2048 Blast" yorumlarında oyuncular reklam sıklığından şikâyet ediyor, geliştirici de dengeyi değiştireceğini yazmış. Bizim "oyun sırasında reklam yok" ilkemiz ([06](06-monetization-analytics.md)) burada bir artı.
- Kategori arama sonuçları "2048" kelimesiyle dolu. İsminde "2048" geçmeyen bir oyunun aramada öne çıkması zor ([karar günlüğü](README.md#karar-günlüğü): yalnızca açıklamada "2048 tarzı").

## 4. Mekanik emsaller

Bizim kurallarımızın her biri bu türde daha önce kullanılmış:

| Bizim kural | Emsal |
|---|---|
| Duvar | 2048 Apex (hareket etmeyen duvarlar), Tempo 2048 (duvar bölümü) |
| Taş (birleşmez, yanında birleşmeyle kırılır) | Tempo 2048 "donmuş kare" (yanında birleşmeyle çözülür) |
| Joker | 2048 Apex "Joker" (her kareyle birleşir), 2048 Power Compendium (her şeyle birleşen kareler) |
| Sıradaki kare önizlemesi | Threes! (bu türde ilk bilinen örnek) |
| Herkese aynı günlük tahta | Wordle modeli. 2048 Daily Merge, Tempo 2048, 2048 League |

**Ders:** Oyun mekanikleri telifle korunmuyor; bizi korumayan şey bize ait de değil. Ayrışma **mekaniklerin birleşiminden ve deneyimden** gelecek: her gün değişen kural, hamle bütçeli skor, adil ve doğrulanmış sıralama, meydan okuma linki, paylaşım kartı ve cila.

## 5. Günlük bulmaca pazarı

| Örnek | Ölçek | Model | Ders |
|---|---|---|---|
| **NYT Games** | 2024'te 10 milyonun üzerinde günlük oyuncu ve 1 milyonun üzerinde oyun abonesi. Play'de 10M+ indirme. | Wordle, Connections, Strands ve Pips ücretsiz. Mini, Tiles ve Letter Boxed 2025'te ücretli oldu. Oyun aboneliği yıllık yaklaşık 40 $. | Ücretsiz bir "giriş oyunu" aboneliği besliyor. Günlük alışkanlık asıl üründür. |
| **LinkedIn oyunları** | Kullanıcı sayısı açıklanmadı | Ücretsiz. 2026'da 8 günlük oyun (Queens, Tango, Zip, Mini Sudoku ve diğerleri). | Platformlar bile günlük mantık bulmacasını "her gün geri gelme" aracı olarak kullanıyor. |
| **Puzzmo** (Zach Gage) | Açıklanmadı | Ücretsiz + yıllık yaklaşık 40 $. Sıralamalar ve arşiv ücretli katmanda. | Sıralama ve arşiv, ödeme yapılabilecek özellikler. |
| **Waffle** | Yaklaşık 450 bin günlük oyuncu (haber), 170 milyondan fazla tamamlanmış oyun | Ücretsiz, web öncelikli | İki hafta sonu boyunca yazılmış bir yan proje. Reddit'te tek bir paylaşım ve ağızdan ağıza yayılmayla büyüdü. Bugün yaklaşık 10 kişilik bir stüdyo. |

**Wordle sonrası dersler:**
- **Günlük sınır, kıtlık hissi yaratıyor.** "Bir sonraki bulmaca" olmadığı için oyuncu oyunu bir oturumda tüketip bırakmıyor.
- **Doğrudan kopyalar çoğunlukla yüz bin oyuncu civarında kaldı.** Connections farklı bir mekanikle geldiği için büyüdü.
- **Elde tutma yoksa viral patlama geçici.** Wordle'ın günlük oyuncu sayısı zirveden birkaç hafta sonra belirgin biçimde düştü.
- **Bu türde web önemli.** Wordle ve Waffle web'de doğdu; link tıklanınca hiçbir şey yüklemeden oynanabiliyor. Mobil uygulama mağazası yüklemesi paylaşımın önünde bir engel ([karar günlüğü](README.md#karar-günlüğü)).

## 6. Türkiye

- **Pazar:** 2025'te Türkiye'de mobil oyun geliri %6 artışla 347 milyon dolar oldu. İndirmeler ise %4 düşüşle 1,8 milyara indi. Pazar yeni oyuncu kazanmaktan çok mevcut oyuncudan değer üretmeye kaymış.
- **Türk geliştiriciler bulmacada güçlü.** Türk geliştiricilerin dünya genelindeki oyun içi satın alma gelirinin %96,9'u bulmacadan geliyor (Dream Games, Peak Games). Bu oranın büyük kısmı iki şirkete ait.
- **"Günlük bulmaca" Türkçede kelime oyunu demek.** Arama sonuçlarının başında Çengel Bulmaca – Günlük (WizPie, 100 B+ indirme, 4,7), Kare Bulmaca, Words of Wonders, Everyday Puzzles (Fanatee, 10M+ küresel) ve küçük bir Wordle derlemesi olan Everydle (100+) var. **İlk 25 sonuçta sayı ya da birleştirme tabanlı günlük oyun yok.** Türkçe arayüz ve Türkiye sıralamasıyla bu boşluk küçük ama gerçek bir fırsat.

## 7. Gelir beklentisi

- **Türkiye'de reklam geliri düşük olur.** Türkiye'ye özel 2026 eCPM verisi bulunamadı. Küresel ödüllü video ortalaması 1.000 gösterim başına 8–18 $. Bölgesel tablolarda Orta Doğu Android yaklaşık 8,4 $, Latin Amerika yaklaşık 3,4 $. Kuzey Amerika'daki aynı reklam 4–5 kat daha değerli. Yalnızca Türkiye'deki reklam gelirinden anlamlı bir kazanç beklenmemeli; **İngilizce konuşan küresel kitle gelir için şart**.
- **Rakiplerin modelleri:**
  - Küçük rakipler: reklam + reklam kaldırma satın alımı.
  - 2048 League: reklamsız, kozmetik.
  - Palette 2048: abonelik.
  - Büyükler: yoğun reklam.

  Bizim planımız (kozmetik + oyunu bölmeyen isteğe bağlı ödüllü reklam, [06](06-monetization-analytics.md)) bunlarla uyumlu. Puzzmo ve NYT örnekleri, **arşiv ve gelişmiş sıralamaların** ileride abonelik ya da tek seferlik satın alma olabileceğini gösteriyor.

## 8. Tasarım ve plan için çıkarımlar

| # | Çıkarım | Önerilen eylem |
|---|---|---|
| 1 | Asıl risk dağıtım; rakiplerin hiçbiri 1.000 indirmeyi geçememiş. | Büyüme planını MVP'nin kapsamına al. Paylaşım kartı ve meydan okuma linki zaten MVP'de, onları en güçlü hâlleriyle bitir. Çıkış için bir topluluk planı yaz: kapalı testteki 12+ kişi, Reddit (r/puzzles, r/AndroidGaming), Türk toplulukları. |
| 2 | Bu türde web, paylaşımın önündeki engeli kaldırıyor. | Günün bulmacasının **web sürümünü** (`gulbyte.com/ikizle`) değerlendir. Motor saf Dart olduğu için Flutter web ile mümkün. **Karar (2026-11-28):** meydan okuma linki web'de oynanabilecek, web'de reklam yok ([karar günlüğü](README.md#karar-günlüğü)). |
| 3 | "Herkese aynı günlük 2048" bizi tek başına ayırmıyor. | Mağaza ve paylaşım metinlerinde **günün kuralını** ve **hamle bütçesini** öne çıkar ("Bugün: Duvarlar · 60 hamle"). Rakiplerin hiçbirinde her gün değişen kural yok. |
| 4 | En yakın rakip 2048 League lig, doğrulama ve seri dondurucuya zaten sahip. | Takip et. Bizim farkımız günlük ritüel + ülke/arkadaş sıralaması + meydan okuma linki. Lig v1.1'de kalabilir. |
| 5 | Türkçe günlük sayı oyunu boşluğu var. | Türkiye sıralamasını ve Türkçe metinleri ilk günden düzgün yap. Mağaza sayfasının Türkçe sürümü özenli olsun. |
| 6 | Aramada "2048" baskın. Bizim ilkemiz ürün adında "2048" kullanmamak. | Kısa açıklamada "2048 tarzı" ifadesine izin verilip verilmeyeceğine karar ver. **Karar (2026-11-28):** yalnızca açıklamada "2048 tarzı" ([karar günlüğü](README.md#karar-günlüğü)). |
| 7 | "Daily Merge" adı en az üç uygulamada geçiyor. | İsim seçerken (açık soru #1) "Merge" ve "Daily" kelimelerinin karışıklık yaratacağını hesaba kat. "Mergeday" adayı bu yüzden zayıfladı. |
| 8 | Türkiye'de reklam geliri düşük. | Gelir beklentisini küresel İngilizce kitleye göre kur. Reklam yoğunluğu yerine kozmetik ve isteğe bağlı ödüllü reklamda kal. |

## Kaynaklar

**Google Play (Türkiye mağazası, 28.11.2026):**
[2048 League](https://play.google.com/store/apps/details?id=com.nr21.app2048),
[2048 Daily Merge](https://play.google.com/store/apps/details?id=com.nestordelrio.fusiondiaria),
[Tempo 2048](https://play.google.com/store/apps/details?id=com.swtlm.merge2048game),
[2048 – Puzzle & Time Attack](https://play.google.com/store/apps/details?id=id.appventure.game2048),
[Palette 2048](https://play.google.com/store/apps/details?id=com.game.kkiruk.palette2048),
[2248](https://play.google.com/store/apps/details?id=com.inspiredsquare.jupiter),
[M2 Blocks](https://play.google.com/store/apps/details?id=merge.blocks.drop.number.puzzle.games),
[2048 (Androbaby)](https://play.google.com/store/apps/details?id=com.androbaby.game2048),
[2048 (Solebon)](https://play.google.com/store/apps/details?id=com.gabrielecirulli.app2048),
[2k48](https://play.google.com/store/apps/details?id=com.LoopGames.game2048),
[2048 Blast](https://play.google.com/store/apps/details?id=com.unicostudio.blast2048),
[Çengel Bulmaca – Günlük](https://play.google.com/store/apps/details?id=com.lucidberry.cengel),
[Everyday Puzzles](https://play.google.com/store/apps/details?id=com.fanatee.keep),
[Everydle](https://play.google.com/store/apps/details?id=com.everydle.app),
[NYT Games](https://play.google.com/store/apps/details?id=com.nytimes.crossword).

**Mekanik emsaller:** [2048 Apex](https://skich.app/games/2048-apex), [2048 Power Compendium](https://mathcookie17.github.io/The-2048-Power-Compendium).

**Günlük bulmaca pazarı:**
- [NYT Games (Wikipedia)](https://en.wikipedia.org/wiki/The_New_York_Times_Games)
- [Hangi NYT oyunları ücretsiz (2026)](https://www.thewordfinder.com/blog/which-nyt-games-are-free/)
- [NYT Games abonelik fiyatı](https://www.connectionshintz.com/blog/nyt-games-subscription-guide)
- [LinkedIn oyunları (Ekim 2026)](https://beebom.com/puzzle/all-linkedin-games-explained/)
- [Puzzmo duyurusu](https://digitaltrends.com/gaming/puzzmo-announcement-zach-gage-interview)
- [Waffle (mobilegamer.biz)](https://mobilegamer.biz/daily-word-game-studio-waffle-is-the-latest-small-dev-to-find-a-big-audience)
- [Waffle (PocketGamer.biz)](https://www.pocketgamer.biz/interview/82123/puzzle-game-waffle-garners-the-interest-of-amazon-prime/)
- [Wordle'ın büyüme ve elde tutma hikâyesi (MoEngage)](https://www.moengage.com/blog/wordle-viral-growth-story/)
- [Wordle kopyaları (InMobi)](https://www.inmobi.com/blog/clone-wars-wordle)

**Türkiye ve gelir:**
- [Türk oyun sektörü 2025 (Ekonomist)](https://www.ekonomist.com.tr/teknoloji/3-turcorn-cikaran-turk-oyun-sektoru-kuresel-piyasayi-salliyor-mobil-oyun-gelirleri-2-76-milyar-dolari-asti-78272)
- [Türkiye iç pazarı 347 M$ (GameDev.net)](https://gamedev.net/news/turkiyes-domestic-mobile-revenue-grew-6-to-347m-in-2025-r3836/)
- [AppMagic Türkiye 2026 raporu](https://appmagic.rocks/files/view/upload/Reports/Turkiye_Mobile_Gaming_Landscape_2026.pdf)
- [eCPM karşılaştırmaları 2026 (Playio)](https://blog.playio.co/mobile-game-ecpm-benchmarks-2026)
- [AdMob eCPM karşılaştırmaları (Playwire)](https://www.playwire.com/blog/admob-ecpm-benchmarks-what-publishers-should-expect)
