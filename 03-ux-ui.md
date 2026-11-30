# 03 · UX / UI

## 1. Ekran akışı

```
İlk açılış ──► Tutorial (3 adım) ──► İsim seç ──┐
                                                ▼
                     ┌──────────────── Ana ekran ─────────────────┐
                     │                    │            │          │
               Günün bulmacası          Pratik       Arşiv     Sıralama
                     │                    │            │          │
                     ▼                    ▼            ▼          │
                 Oyun ekranı ◄────────────┴────────────┘          │
                     │                                            │
                     ▼                                            │
                 Sonuç ekranı ──► Paylaş / Meydan oku / Sıralama ─┘

Meydan okuma linki ──► (yükleme yoksa Play Store) ──► Meydan okuma ekranı ──► Oyun ekranı
Profil / Ayarlar: ana ekranın sağ üst köşesinden
```

## 2. Wireframe'ler (kaba)

### Ana ekran
```
┌──────────────────────────────┐
│ 🔥 12 gün          👤  ⚙️    │
│                              │
│  ┌────────────────────────┐  │
│  │  #142 · SALI           │  │
│  │  Günün kuralı: Duvarlar│  │
│  │  [ mini tahta görseli ]│  │
│  │                        │  │
│  │      [  OYNA  ]        │  │
│  └────────────────────────┘  │
│  Sonraki bulmaca: 14:32:10   │
│                              │
│  [ Pratik ]     [ Arşiv ]    │
│  [ Sıralama ]   [ Lig ] (1.1)│
└──────────────────────────────┘
```
Bugünün bulmacası oynandıysa büyük kartta "OYNA" yerine skor, yüzdelik ve "Paylaş" görünür.

### Oyun ekranı
```
┌──────────────────────────────┐
│ ←   #142 Duvarlar      ⓘ     │
│                              │
│  SKOR 1.240     HAMLE 38/60  │
│  Sıradaki: [2]               │
│                              │
│  ┌──┬──┬──┬──┐               │
│  │ 2│  │ 8│  │               │
│  ├──┼──┼──┼──┤               │
│  │  │██│ 4│16│               │
│  ├──┼──┼──┼──┤               │
│  │ 4│ 2│██│  │               │
│  ├──┼──┼──┼──┤               │
│  │32│ 8│ 4│ 2│               │
│  └──┴──┴──┴──┘               │
│                              │
│  (kombo / taş kırma          │
│   bildirimi burada belirir)  │
└──────────────────────────────┘
```
- Tahta ekranın alt yarısında durur ve tek elle başparmakla oynanabilir.
- `ⓘ`, günün kuralını kısaca anlatan bir sayfa açar.
- Hamle sayacı son 10 hamlede renk değiştirir.

### Sonuç ekranı
```
┌──────────────────────────────┐
│        2.340 puan            │
│   Oyuncuların %88'inden iyi  │
│   En büyük: 256 · Taş: 0     │
│                              │
│   🟦🟩🟨🟧                    │
│                              │
│  [ Paylaş ]  [ Meydan oku ]  │
│  [ Sıralamayı gör ]          │
│  Tekrar izle: gün bitince    │
└──────────────────────────────┘
```

## 3. Kontroller
- **Kaydırma jesti:** Minimum mesafe 24 dp. Yön, baskın eksene göre belirlenir. Çapraz ve kararsız jestler yok sayılır.
- **Girdi tamponu:** Animasyon sırasında gelen **bir** hamle sıraya alınır, fazlası yok sayılır. Hızlı oyuncular beklemez, yanlışlıkla çift hamle de olmaz.
- **Geçersiz hamle:** Tahta 80 ms hafifçe sallanır, titreşim olmaz, bütçe düşmez.
- Geri alma (undo) **yalnızca pratik modunda** var.

## 4. Geri bildirim ve titreşim (haptics)
Bütün geri bildirim (görsel efekt, ses, titreşim) tek bir yerde tasarlanır: [04 §2 Görsel efektler](04-art-audio.md#2-görsel-efektler-juice) ve [04 §3 Titreşim tasarımı](04-art-audio.md#3-titreşim-haptik-tasarımı).

Ayarlar ekranında bulunanlar:
- Ses: açık / kapalı
- Titreşim: Kapalı / Hafif / Normal / Güçlü
- Hamle tıkı: açık / kapalı (her geçerli hamledeki hafif titreşim)
- Hareketi azalt: açık / kapalı (varsayılanı sistem ayarından gelir)

## 5. Tutorial
Metin okutmak yerine oynatarak öğretir. Dersler 3×3 mini tahtalarda oynanır; gerçek motor ve tahta görünümü kullanılır. Bir parmak, tahtanın en boş satırında ya da sütununda iz bırakarak kayar ve hangi hamlenin yapılacağını gösterir. Böylece kaydırmanın karenin üstünde olması gerekmediği de görülür. Öğretici üç yerde açılır:

- **İlk açılış (yalnızca temeller):** "Kaydır" (tek 2'yi herhangi bir yöne), "Eşleri birleştir" (2+2), "Kombo yap" (4-4 ve 2-2 tek hamlede), sonra "Hamlelerin sınırlı" (bütçe, yeni kare ve SIRADAKİ kutusu, oyun sonu). "BAŞLA" ile ana ekrana geçilir.
- **Bir kural ya da mod ilk kez açılınca:** Günün bulmacası başlatılırken ya da pratikte kural seçilince, henüz görülmemiş tanıtımlar oyundan önce gösterilir. Önce mod sayfaları gelir: Süreli, Büyük tahta, Karışık ("YENİ MOD"). Ardından oyundaki kuralların dersleri oynanır ("YENİ KURAL"): Duvarlar (önce aşağı, sonra birleştir), Çarpan (×2 işaretli kareyi birleştir), Taşlar (yanında iki birleşmeyle kır), Joker (★ ile 4'ü birleştir). Karışıkta oyundaki iki kuralın görülmemiş olanları anlatılır. Bitirilen ya da geçilen tanıtım bir daha çıkmaz (`tutorial.seen`). Süreli modda saat ilk hamlede başladığı için tanıtım süreden yemez.
- **Pratik ilk kez açılınca:** "Modunu seç" dersi ("PRATİK"). Pratik ekranının oynanır bir taklidi gösterilir: önce ⓘ düğmesine dokunulur, alttan seçici açılır. Sonra "90 saniye" seçilir, ardından bir kurala dokunulur ve başlık "Pratik · Duvarlar / Süreli" olur. Parmak her aşamada dokunulacak yere basar.
- **Ayarlar > "Nasıl oynanır":** Hepsi sırayla anlatılır: temeller, dört kural, hamle bütçesi, "Modlar" (günün bulmacası, pratik, süreli, büyük tahta, karışık) ve "Modunu seç". Bitirilince bütün tanıtımlar görülmüş sayılır.

Adımın hedefi tutunca "Harika!" rozeti yaylanarak çıkar ve sonraki adıma geçilir. Hedef tutmayan bir hamleden sonra "Baştan" düğmesi çıkar. Her an "Geç" ile atlanabilir. Hareket azaltma açıksa parmak yolun ortasında sabit durur. Analitik: `tutorial` kategorisinde `start` (ad: `basics`, `intro`, `all`), `step`, `complete`, `skip`.

## 6. Erişilebilirlik
- **Renk körlüğü:** Kareler yalnızca renkle ayırt edilmez. Sayı her zaman görünür, ayrıca her değer seviyesinin kendine ait bir köşe deseni vardır. Palet deuteranopia ve protanopia için test edilir.
- **Metin boyutu:** Sistem yazı ölçeğine uyulur, tahta sayıları otomatik küçülür.
- **Hareket azaltma:** Sistem ayarı açıksa parçacıklar ve sallanma kapatılır, kayma animasyonu kısalır.
- **Ekran okuyucu (TalkBack):** Tahta satır satır okunabilir. Hamleler erişilebilirlik eylemleriyle yapılabilir (v1.1).
- **Dokunma hedefleri** en az 48 dp.

## 7. Yerelleştirme
- İlk günden **Türkçe ve İngilizce**. Sayı biçimi yerele göre ("2.340" / "2,340").
- Bütün metinler ARB dosyalarında tutulur (Flutter `intl`). Kodda sabit metin olmaz.
