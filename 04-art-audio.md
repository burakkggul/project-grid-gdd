# 04 · Sanat ve ses

## 1. Görsel yön
**Hedef his: "Sabah gazetesindeki bulmaca kadar sakin, şeker kadar tatlı."** Günlük bir ritüel olduğu için göz yormayan, kalabalık olmayan, ama birleşme anında tatmin eden bir stil.

- **2048'den ayrışma:** Bej ve turuncu tonlu, düz kare taşlar **kullanılmaz**. Kendi paletimiz, kendi şekil dilimiz ve kendi yazı karakterimiz olacak.
- **Kare şekli:** Yuvarlatılmış "çakıl taşı" formu, hafif iç gölge, tepeden yumuşak ışık. Değer büyüdükçe kare biraz daha "değerli" görünür: mat → parlak → cam → ışıldayan.
- **Palet:** Algısal olarak düzgün bir renk rampası (ör. OKLCH tabanlı). Düşük değerler soğuk ve sakin (mavi/yeşil), yüksek değerler sıcak ve canlı (sarı → mercan → mor). Renk körlüğü testinden geçmesi şart ([03 §6](03-ux-ui.md#6-erişilebilirlik)).
- **Özel öğeler:**
  - **Duvar:** Zemine gömülü koyu blok, kareden açıkça farklı malzeme.
  - **Taş:** Gri, pürüzlü doku. Canı 1'e inince çatlak görünür.
  - **Joker:** Pembe → turuncu → nane → mavi geçişli zemin ve beyaz yıldız. Sayı paletindeki hiçbir renge benzemez.
  - **×2 işareti:** Karenin köşesinde küçük bir rozet.
- **Tipografi:** **Nunito** (SIL OFL lisanslı, Google Fonts). Rakamları okunaklı ve yuvarlak.
- **Tasarım dosyası:** [Figma – UI v0](https://www.figma.com/design/ixI8VPqmYvvjmIwihuMAey): renk ve boşluk değişkenleri, yazı stilleri, Tile ve Button bileşenleri, Home / Game / Result ekranları.
- **Tema:** Açık ve koyu tema ilk günden var. Sistem ayarına uyulur.
- **Uygulama ikonu:** Birleşen iki çakıl taşı motifi. "2048" yazısı yok.

## 2. Görsel efektler (juice)
Bu tür oyunlarda tatmin hissinin büyük kısmı efektlerden gelir. Bütün efektler görüntü, ses ve titreşimin **aynı anda** vurduğu tek bir an olarak tasarlanır.

### 2.1 İlkeler
1. **Efekt, değerle büyür.** 2+2 sessiz ve hafiftir, 256'ya ulaşmak küçük bir kutlamadır. Bu kademe oyuncuyu büyük birleşmeleri kovalamaya iter.
2. **Hiçbir efekt oyuncuyu bekletmez.** Girdi tamponu ([03 §3](03-ux-ui.md#3-kontroller)) sayesinde hızlı oyuncu animasyonu kesip bir sonraki hamleye geçebilir. Yarıda kalan efekt anında son karesine atlar.
3. **Sakinlik korunur.** Bu bir günlük ritüel. Büyük efektler nadir anlara saklanır, ekran sürekli parlamaz.
4. **Hareketi azalt:** Sistem ayarı veya oyun içi ayar açıksa parçacıklar, sarsıntı ve parlama kapanır; kayma ve pop kısalır.
5. **Performans:** Orta seviye Android cihazda 60 fps hedefi. Parçacıklar havuzdan kullanılır, ekranda aynı anda en fazla 40 parçacık bulunur.

### 2.2 Efekt kademeleri
| Kademe | Ulaşılan kare | Görsel | Ses | Titreşim (bkz. §3) |
|---|---|---|---|---|
| Sakin | 4 – 64 | Pop (ölçek 1,0 → 1,12 → 1,0) | "Tok-tık", pes | Hafif |
| Canlı | 128 – 512 | Pop + karenin renginde 6–10 parçacık + kısa parlama halkası | "Tok-tık", orta perde | Orta |
| Kutlama | 1024 ve üzeri | Güçlü pop + 16–24 parçacık + tahtada 120 ms hafif sarsıntı + ekran kenarında renkli parlama | "Tok-tık", en tiz | Güçlü, yükselen desen |

### 2.3 Olaylara göre efektler
| Olay | Süre | Görsel |
|---|---|---|
| Kayma | 100 ms, easeOutCubic | Kareler kayar, durunca 2 px'lik hafif "oturma" yaylanması |
| Birleşme | 120 ms | Kademe tablosuna göre pop + parçacık |
| Puan yazısı | 500 ms | Birleşen karenin üstünden "+16" yükselip kaybolur. Aynı hamledeki puanlar tek yazıda toplanır. |
| Kombo (k ≥ 2) | 600 ms | Tahtanın üstünde "Kombo ×1,5" rozeti. Her ek birleşmede rozet hafifçe büyür. |
| Yeni kare belirme | 120 ms | Ölçek 0 → 1, birleşmelerden 40 ms sonra |
| Duvara çarpma | 80 ms | Kare duvarın önünde 3 px geri seker |
| Taş hasarı | 150 ms | Taşta çatlak belirir, küçük toz parçacıkları |
| Taş kırılması | 300 ms | Taş 4–6 parçaya ayrılıp düşer ve kaybolur, "+32" yazısı çıkar |
| Joker birleşmesi | 250 ms | Jokerin renkli geçişi hedef kareye akar, yıldız parçacıkları saçılır |
| ×2 işaretli birleşme | 200 ms | Rozet birleşim karesine geçer ve kısa bir parlamayla büyüyüp küçülür, puan yazısı altın renkte çıkar |
| Geçersiz hamle | 80 ms | Tahta yatayda 4 px hafifçe sallanır |
| Son 10 hamle | — | Hamle sayacı vurgu rengine döner, son 3 hamlede hafifçe atar |
| Oyun sonu | 600 ms | Tahta kararır, skor sayarak yükselir, yüzdelik dilim "damga" gibi iner |
| Kişisel rekor / ilk %10 | 900 ms | Sonuç ekranında konfeti (hareketi azalt açıksa yalnızca rozet) |

## 3. Titreşim (haptik) tasarımı
Titreşim, efektin "dokunulan" yarısıdır. İyi kullanıldığında oyuna fiziksel bir ağırlık verir; kötü kullanıldığında sinir bozucu bir vızıltıya dönüşür.

### 3.1 İlkeler
1. **Görüntü ve sesle aynı karede.** Titreşim, birleşme pop'unun tepe noktasında ve sesin vurduğu anda tetiklenir.
2. **Hamle başına tek olay.** Bir hamlede birden fazla şey olursa en güçlü olay çalınır. Tek istisna kombo deseni.
3. **Değerle büyür.** Efekt kademeleriyle (§2.2) aynı üç basamak kullanılır.
4. **Sıradan kısa, nadir olan imzalı.** Her hamlede gelen titreşim 15 ms'yi geçmez ve hafiftir. Nadir büyük anlar (1024+, rekor, oyun sonu) kalp atışı ve deprem gibi tanınır **imza desenler** alır; bunlar da 800 ms'yi geçmez. Sürekli vızıltı yok.
5. **Kontrol oyuncuda.** Ayarlarda: Kapalı / Hafif / Normal / Güçlü. Ayrıca her hamlede gelen "hamle tıkı" ayrı bir anahtarla kapatılabilir.

### 3.2 Olay haritası
Android'de motor bir platform kanalıyla (`katla/haptics`) **doğrudan**, her adımın süresi ve gücü verilerek sürülür (`VibrationEffect.createWaveform`). Sistemin hazır dokunma efektleri (`performHapticFeedback`, Flutter `HapticFeedback`) kullanılmaz: HyperOS'ta (POCO X6 Pro) kayıtta "çalındı" görünüp hissedilmediler. Güç kontrolü olmayan cihazlarda açık adımlar tam güçle çalınır; Android dışında `HapticFeedback` yedeği kullanılır.

Desenler `süre(ms)@güç(0–255)` biçiminde; `—80` 80 ms sessizlik.

| Olay | Desen | Toplam |
|---|---|---|
| Geçerli hamle, birleşme yok | 8@70 | 8 ms |
| Geçersiz hamle | Yok | — |
| Sakin birleşme (4–64) | 12@95 → 12@155 (değerle artar) | 12 ms |
| Canlı birleşme (128–512) | 22@230, 25@70 (vuruş + sönen yankı) | 47 ms |
| Kombo (k ≥ 2) | k vuruş 16 ms, —74 arayla (sakin kademedeki birleşme notalarıyla aynı aralık), güç 120 → 170 → 215 → 255 (en fazla 4) | ≤ 286 ms |
| ×2 işaretli birleşme | **Kalp atışı:** 22@170 —85 34@255 | 141 ms |
| Son 3 hamle | Hafif kalp atışı: 16@90 —80 22@140 | 118 ms |
| Taş kırılması | Çatırdama: 18@255 —12 14@190 —18 12@140 —24 10@80 | 108 ms |
| Kutlama (1024+) | **Deprem:** 24 × 20 ms, hızlı yükselen, titreyerek sönen güç | 480 ms |
| Oyun sonu | İki yavaşlayan kalp atışı: 30@220 —110 45@255 —380 26@120 —140 38@150 | 769 ms |
| Kişisel rekor | Üç yükselen vuruş (18@140 —60 20@190 —50 24@255 —40) + kısa deprem (10 × 20 ms) | 452 ms |
| Joker birleşmesi | Şimdilik sakin birleşme gibi | — |

Hamle başına tek desen çalınır; birden fazla olay varsa sıralama: oyun sonu > deprem > taş > kombo > ×2 > canlı birleşme > son 3 hamle > sakin birleşme > kayma. Rekor deseni, rozetle birlikte hamlenin deseninden sonra çalınır.

### 3.3 Uygulama notları
- Flutter'ın `HapticFeedback` sınıfı yalnızca birkaç hazır seviye sunuyor. Zengin desenler için Android tarafında küçük bir **platform kanalı** (Kotlin) yazılır. Bu, mobil öğrenme açısından da iyi bir egzersiz ([08](08-learning-roadmap.md)).
- Zengin titreşim ilkelleri (`VibrationEffect.Composition`) bilerek kullanılmadı: test cihazı POCO X6 Pro hiçbirini desteklemiyor (`supportedPrimitives = []`). Dalga biçimi (waveform) her cihazda çalışıyor.
- Sistemde dokunma geri bildirimi kapalıysa oyunun varsayılanı da **Kapalı** olur.
- **Test cihazları:** En az bir iyi titreşim motorlu cihaz (ör. Pixel) ve bir ucuz cihaz. Ucuz cihazlarda motor ağır ve vızıltılı çalışır; orada desenler kısaltılır ve kombo deseni tek vuruşa indirilir.
- iOS'a geçince aynı harita Core Haptics ile karşılanır (v1.2).

## 4. Ses
- **Varsayılan:** Arka plan müziği yok, efektler açık. Günlük bulmaca oyuncuları genelde sessiz ortamda veya kulaklıksız oynar.
- **Efektler:** Ahşap ve mermer tıkırtısı gibi yumuşak, organik sesler.
  - Kayma: kısa ve hafif bir sürtünme.
  - Birleşme: neşeli bir odun **"tok-tık"**ı. Oynadıkça müzik: arkada I – vi – IV – V ilerleyişi döner, her birleşme o anki akorun bir notasını çalar. Kare değeri yüksekliği belirler (4 pes, 2048+ tiz); bir önceki notadan küçük adımla yürüyen notalar tercih edilir, küçük rastgelelik tekrarı kırar. Müzik La majörde başlar.
  - Müzik oyunun ilerleyişiyle heyecanlanır (hamle bütçesi; süreli oyunda geçen süre, ek süre müziği biraz geri sakinleştirir):

    | Kademe | Ne zaman | Müzik |
    |---|---|---|
    | Sakin | İlk %40 | Akor 4 hamlede bir değişir, birleşme başına bir nota (kombo: notalar 90 ms arayla) |
    | Canlı | %40–75 | Akor 2 hamlede bir, bir nota fazla, biraz daha tiz |
    | Coşku | %75'ten sonra | Ton bir basamak yukarı (Si majör), iki nota fazla |
    | Son düzlük | Son 3 hamle / son 10 sn | Gerilim akoru (V) sabit; oyun bitince ana akora çözülen kısa kapanış |

  - 128 ve 1024'e ilk ulaşıldığında kısa bir kutlama arpeji çalar.
  - Taş kırma: kuru çatlama sesi.
  - Oyun sonu: kısa ve sıcak bir akor.
- **Durum (MVP):** Yalnızca birleşme sesi ve ondan doğan müzik var. Ses: odun üstüne yumuşak bir "tok", 35 ms sonra bir beşli üstte küçük bir tahta blok "tık"ı. Kod ile sentezlenir (`tools/sfx/synth_merge.py`, 48 kHz): La ve Si majörün akor sesleri, E3–B5 arası 24 nota. Nota seçimi `app/lib/feedback/melody.dart`. Denenip beğenilmeyenler: notalı marimba, çan, kalimba, keçe piyano, vibrafon, baloncuk, jöle, su damlası, yankılı sürümler; düz pes "tok" beğenildi ama "daha neşeli" istendi; ilk müzik denemesi Do majördeydi, kullanıcı bir buçuk ton pesini seçti. Kulaklıkta tık olmaması için her ses yumuşak başlar, sıfıra yumuşak söner; script bunu yazmadan önce denetler. Kayma, taş kırma, geçersiz hamle ve buton sesleri v1.1'e kaldı. Ses aç/kapa düğmesi kural menüsünde.
- **Müzik (isteğe bağlı):** Ayarlardan açılabilen sakin bir lo-fi döngü (v1.1).
- **Kaynak:** Telifsiz veya CC0 lisanslı ses kütüphaneleri ya da kendi kayıtlarımız. Lisansı belirsiz hiçbir varlık kullanılmaz.

## 5. Varlık listesi (MVP)
- Kare seti: 2–8192 arası 13 seviye × açık/koyu tema
- Duvar, taş (2 durum), joker, ×2 rozeti
- Uygulama ikonu (adaptive icon: ön plan + arka plan katmanı)
- Mağaza görselleri: 1 özellik grafiği, 4–6 ekran görüntüsü
- Ses efektleri: 24 notalık birleşme sesi bankası; oyun sonu kapanışı bu notalarla (kayma, taş kırma, geçersiz hamle, buton: v1.1)

Kare görselleri büyük ihtimalle **kodla çizilir** (Flutter `CustomPainter` veya widget'lar). Böylece tema değiştirmek ve kozmetik paket eklemek kolaylaşır, uygulama boyutu küçük kalır.
