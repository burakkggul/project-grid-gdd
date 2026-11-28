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
| Sakin | 4 – 64 | Pop (ölçek 1,0 → 1,12 → 1,0) | Yumuşak "tık", değerle bir nota tizleşir | Hafif |
| Canlı | 128 – 512 | Pop + karenin renginde 6–10 parçacık + kısa parlama halkası | Daha dolgun "tık" + hafif çınlama | Orta |
| Kutlama | 1024 ve üzeri | Güçlü pop + 16–24 parçacık + tahtada 120 ms hafif sarsıntı + ekran kenarında renkli parlama | Kısa akor | Güçlü, yükselen desen |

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
4. **Kısa ve net.** Uzun vızıltı yok. Tek bir vuruş 20 ms'yi, bir desen 300 ms'yi geçmez.
5. **Kontrol oyuncuda.** Ayarlarda: Kapalı / Hafif / Normal / Güçlü. Ayrıca her hamlede gelen "hamle tıkı" ayrı bir anahtarla kapatılabilir.

### 3.2 Olay haritası
Android 11 ve üzeri, destekleyen cihazlarda **zengin titreşim ilkelleri** (`VibrationEffect.Composition`: TICK, LOW_TICK, CLICK, THUD, SPIN, QUICK_RISE, SLOW_RISE) kullanılır. Desteklemeyen cihazlarda Flutter'ın standart `HapticFeedback` çağrılarına düşülür.

| Olay | Zengin titreşim (Android 11+) | Yedek (`HapticFeedback`) |
|---|---|---|
| Geçerli hamle, birleşme yok | LOW_TICK, şiddet 0,3 | `selectionClick` |
| Geçersiz hamle | Yok | Yok |
| Sakin birleşme (4–64) | CLICK, şiddet 0,4 → 0,6 (değerle artar) | `lightImpact` |
| Canlı birleşme (128–512) | CLICK 0,8 + 30 ms sonra TICK 0,5 | `mediumImpact` |
| Kutlama (1024+) | THUD 1,0 + QUICK_RISE 0,7 | `heavyImpact` |
| Kombo (k ≥ 2) | k adet TICK, 50 ms arayla, şiddet artarak (en fazla 4); birleşme seslerinin notalarıyla eş zamanlı | k adet `lightImpact` (en fazla 3) |
| Taş kırılması | THUD 0,7 | `mediumImpact` |
| Joker birleşmesi | SPIN 0,6 | `mediumImpact` |
| ×2 işaretli birleşme | CLICK + 40 ms sonra CLICK (çift vuruş) | 2 × `lightImpact` |
| Son 3 hamle | Her hamlede LOW_TICK 0,5 | `selectionClick` |
| Oyun sonu | SLOW_RISE 0,6 + CLICK 1,0 | `heavyImpact` |
| Kişisel rekor / ilk %10 | QUICK_RISE + CLICK + CLICK | 2 × `heavyImpact` |
| Buton dokunuşu | TICK 0,3 | `selectionClick` |

### 3.3 Uygulama notları
- Flutter'ın `HapticFeedback` sınıfı yalnızca birkaç hazır seviye sunuyor. Zengin desenler için Android tarafında küçük bir **platform kanalı** (Kotlin) yazılır. Bu, mobil öğrenme açısından da iyi bir egzersiz ([08](08-learning-roadmap.md)).
- Platform kanalı açılışta cihazın hangi ilkelleri desteklediğini (`areAllPrimitivesSupported`) bir kez kontrol eder ve sonucu saklar.
- Sistemde dokunma geri bildirimi kapalıysa oyunun varsayılanı da **Kapalı** olur.
- **Test cihazları:** En az bir iyi titreşim motorlu cihaz (ör. Pixel) ve bir ucuz cihaz. Ucuz cihazlarda motor ağır ve vızıltılı çalışır; orada desenler kısaltılır ve kombo deseni tek vuruşa indirilir.
- iOS'a geçince aynı harita Core Haptics ile karşılanır (v1.2).

## 4. Ses
- **Varsayılan:** Arka plan müziği yok, efektler açık. Günlük bulmaca oyuncuları genelde sessiz ortamda veya kulaklıksız oynar.
- **Efektler:** Ahşap ve mermer tıkırtısı gibi yumuşak, organik sesler.
  - Kayma: kısa ve hafif bir sürtünme.
  - Birleşme: kare değeri yükseldikçe **pentatonik gamda bir nota yükselen** bir "tık". Kombolar kendiliğinden küçük melodiler oluşturur.
  - Taş kırma: kuru çatlama sesi.
  - Oyun sonu: kısa ve sıcak bir akor.
- **Müzik (isteğe bağlı):** Ayarlardan açılabilen sakin bir lo-fi döngü (v1.1).
- **Kaynak:** Telifsiz veya CC0 lisanslı ses kütüphaneleri ya da kendi kayıtlarımız. Lisansı belirsiz hiçbir varlık kullanılmaz.

## 5. Varlık listesi (MVP)
- Kare seti: 2–8192 arası 13 seviye × açık/koyu tema
- Duvar, taş (2 durum), joker, ×2 rozeti
- Uygulama ikonu (adaptive icon: ön plan + arka plan katmanı)
- Mağaza görselleri: 1 özellik grafiği, 4–6 ekran görüntüsü
- Ses efektleri: kayma, 13 birleşme notası, taş kırma, geçersiz hamle, oyun sonu, buton

Kare görselleri büyük ihtimalle **kodla çizilir** (Flutter `CustomPainter` veya widget'lar). Böylece tema değiştirmek ve kozmetik paket eklemek kolaylaşır, uygulama boyutu küçük kalır.
