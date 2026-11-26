# 04 · Sanat ve ses

## 1. Görsel yön
**Hedef his: "Sabah gazetesindeki bulmaca kadar sakin, şeker kadar tatlı."** Günlük bir ritüel olduğu için göz yormayan, kalabalık olmayan, ama birleşme anında tatmin eden bir stil.

- **2048'den ayrışma:** Bej ve turuncu tonlu, düz kare taşlar **kullanılmaz**. Kendi paletimiz, kendi şekil dilimiz ve kendi yazı karakterimiz olacak.
- **Kare şekli:** Yuvarlatılmış "çakıl taşı" formu, hafif iç gölge, tepeden yumuşak ışık. Değer büyüdükçe kare biraz daha "değerli" görünür: mat → parlak → cam → ışıldayan.
- **Palet:** Algısal olarak düzgün bir renk rampası (ör. OKLCH tabanlı). Düşük değerler soğuk ve sakin (mavi/yeşil), yüksek değerler sıcak ve canlı (sarı → mercan → mor). Renk körlüğü testinden geçmesi şart ([03 §6](03-ux-ui.md#6-erişilebilirlik)).
- **Özel öğeler:**
  - **Duvar:** Zemine gömülü koyu blok, kareden açıkça farklı malzeme.
  - **Taş:** Gri, pürüzlü doku. Canı 1'e inince çatlak görünür.
  - **Joker:** Yıldızlı, hafif döner parıltı.
  - **×2 işareti:** Karenin köşesinde küçük bir rozet.
- **Tipografi:** Rakamları çok okunaklı, yuvarlak bir sans-serif. Lisansı mobil uygulamada kullanmaya izin veren açık kaynak bir font (ör. Google Fonts üzerindeki SIL OFL lisanslılar arasından).
- **Tema:** Açık ve koyu tema ilk günden var. Sistem ayarına uyulur.
- **Uygulama ikonu:** Birleşen iki çakıl taşı motifi. "2048" yazısı yok.

## 2. Animasyon hissi (juice)
| Öğe | Süre | Eğri |
|---|---|---|
| Kayma | 100 ms | easeOutCubic |
| Birleşme "pop" | 120 ms | Ölçek 1,0 → 1,15 → 1,0 |
| Yeni kare belirme | 120 ms | Ölçek 0 → 1, hafif gecikmeyle |
| Skor artışı | 300 ms | Sayı sayarak yükselir |
| Oyun sonu | 600 ms | Tahta kararır, skor kartı alttan kayar |

Kural: Hiçbir animasyon oyuncuyu bekletmez. Girdi tamponu ([03 §3](03-ux-ui.md#3-kontroller)) sayesinde hızlı oyuncu animasyonu kesip bir sonraki hamleye geçebilir.

## 3. Ses
- **Varsayılan:** Arka plan müziği yok, efektler açık. Günlük bulmaca oyuncuları genelde sessiz ortamda veya kulaklıksız oynar.
- **Efektler:** Ahşap ve mermer tıkırtısı gibi yumuşak, organik sesler.
  - Kayma: kısa ve hafif bir sürtünme.
  - Birleşme: kare değeri yükseldikçe **pentatonik gamda bir nota yükselen** bir "tık". Kombolar kendiliğinden küçük melodiler oluşturur.
  - Taş kırma: kuru çatlama sesi.
  - Oyun sonu: kısa ve sıcak bir akor.
- **Müzik (isteğe bağlı):** Ayarlardan açılabilen sakin bir lo-fi döngü (v1.1).
- **Kaynak:** Telifsiz veya CC0 lisanslı ses kütüphaneleri ya da kendi kayıtlarımız. Lisansı belirsiz hiçbir varlık kullanılmaz.

## 4. Varlık listesi (MVP)
- Kare seti: 2–8192 arası 13 seviye × açık/koyu tema
- Duvar, taş (2 durum), joker, ×2 rozeti
- Uygulama ikonu (adaptive icon: ön plan + arka plan katmanı)
- Mağaza görselleri: 1 özellik grafiği, 4–6 ekran görüntüsü
- Ses efektleri: kayma, 13 birleşme notası, taş kırma, geçersiz hamle, oyun sonu, buton

Kare görselleri büyük ihtimalle **kodla çizilir** (Flutter `CustomPainter` veya widget'lar). Böylece tema değiştirmek ve kozmetik paket eklemek kolaylaşır, uygulama boyutu küçük kalır.
