# 02 · Günlük mod ve rekabet

## 1. Günlük döngü
- **Gün sınırı:** 00:00 UTC (Türkiye saatiyle 03:00). Herkes aynı anda aynı bulmacayı görür ve global sıralama tek bir güne bağlanır.
- Her güne artan bir **bulmaca numarası** verilir (`#1`, `#2`, …). Paylaşım kartında ve arşivde bu numara kullanılır.
- **Tek resmî deneme:** Sıralamaya yalnızca günün ilk oyunu girer. Bitirdikten sonra aynı bulmaca "sıralamasız tekrar" olarak oynanabilir.
- **Devam etme:** Resmî oyun yarıda kalırsa (uygulama kapanır, telefon çalar) hamle listesi yerelde saklanır ve oyun kaldığı yerden devam eder. Süre sınırı yoktur, ama oyunun gün bitmeden gönderilmesi gerekir. Gönderilmezse o ana kadarki hamlelerle otomatik gönderilir.
- **Bağlantı:** Günlük bulmacayı başlatmak için internet gerekir (seed sunucudan gelir). Başlatıldıktan sonra çevrimdışı oynanabilir; gönderim, bağlantı geldiğinde yapılır.

## 2. Bulmaca üretimi
1. Sunucu her gün için rastgele bir `seed` ve günün kuralına göre bulmaca tanımını üretir (bkz. [01 §1](01-core-rules.md#1-bulmaca-tanımı)).
2. **Zorluk doğrulama botu** (`core` motorunu kullanan, açgözlü + sınırlı derinlikte arama yapan bir bot) bulmacayı 50 kez farklı stratejilerle oynar.
3. Bot skorlarının medyanı o günün kuralı için belirlenen hedef aralıktaysa (`v0`: kurala özgü tarihsel medyanın ±%25'i) bulmaca kabul edilir. Değilse yeni seed denenir. Böylece aşırı kolay ya da tıkanan tahtalar elenir.
4. Bulmacalar 14 gün önceden üretilir ve **gizli tutulur**. Seed istemciye yalnızca o gün başladığında verilir.

## 3. Sıralamalar
| Sıralama | Kapsam | Not |
|---|---|---|
| **Global** | Günün bütün oyuncuları | İlk 100 ve oyuncunun etrafındaki ±10 kişi gösterilir |
| **Ülke** | Cihaz bölge ayarına göre | Konum izni istenmez |
| **Arkadaşlar** | Meydan okuma linkiyle veya arkadaş koduyla eklenenler | MVP'de rehbere erişim yok |

- Oyuncu sayısı azken sıra numarası moral bozabilir. Bu yüzden her zaman **yüzdelik dilim** gösterilir: "Bugün oyuncuların %83'ünden iyi".
- Görünen ad, kayıt sırasında seçilir ve küfür filtresinden geçer. Varsayılan ad rastgele ve zararsızdır (ör. "Mavi Kaplumbağa 42").

## 4. Meydan okuma (challenge) linki
- Oyuncu bitirdiği herhangi bir bulmaca için (günlük, arşiv, pratik) "Meydan oku" der. Uygulama `https://<alan-adı>/c/<id>` biçiminde bir link üretir ve sistem paylaşım menüsünü açar.
- Linki açan kişi:
  - Uygulama yüklüyse aynı bulmacaya gider (Android App Links).
  - Yüklü değilse bulmaca **tarayıcıda oynanır** (web'de reklam yok, [06 §4](06-monetization-analytics.md#web-sürümünde-reklam)). Sonuç ekranında karşılaştırma ve "Uygulamayı yükle" düğmesi çıkar. Play Store'dan kurulumdan sonra ilk açılışta meydan okuma yeniden açılır (deferred deep link, bkz. [05](05-tech-overview.md)). Web skoru yalnızca karşılaşmaya yazılır ([açık soru #19](open-questions.md)).
- Göndericinin skoru **alıcı oynamadan önce gösterilir** ("Ayşe 2.340 yaptı, geçebilir misin?"). Göndericinin hamleleri (ghost) ise ancak alıcı oynadıktan sonra izlenebilir.
- **Bugünün günlük bulmacası için link:** Alıcı kendi resmî denemesini yapar. Meydan okuma sonucu iki kişi arasındaki karşılaşma kaydına yazılır ("Ayşe ile 3–1").
- Meydan okumayı kabul eden kişi otomatik olarak arkadaş listesine eklenir (iki taraf da onaylarsa).

## 5. Haftalık lig (v1.1)
- **Kademeler:** Bronz → Gümüş → Altın → Elmas → Usta.
- **Gruplar:** Her hafta, aynı kademedeki oyuncular katılma sırasına göre 30 kişilik gruplara ayrılır.
- **Günlük lig puanı:** O günkü global yüzdelik dilim üzerinden hesaplanır: `floor(100 × yüzdelik)`, yani 0–100 arası. Böylece yüksek skorlu kurallar (ör. Büyük tahta günü) haftayı domine etmez.
- **Haftalık toplam:** Haftanın **en iyi 5 günü**. Bir iki gün kaçırmak cezalandırılmaz.
- **Hafta sonu (Pazartesi 00:00 UTC):** İlk 7 oyuncu üst kademeye çıkar, son 5 oyuncu alt kademeye iner (Bronz'da inme yok).
- Haftada hiç oynamayan oyuncu bir sonraki haftanın gruplarına alınmaz, kademesi korunur.

## 6. Seri (streak)
- Ardışık UTC günlerinde resmî denemeyi bitirmek seriyi 1 artırır.
- **Seri dondurucu:** Her 7 günlük seride 1 dondurucu kazanılır, en fazla 2 tane birikir. Kaçırılan gün otomatik olarak dondurucuyla kapatılır. Dondurucu **satılmaz**.
- Profilde mevcut seri ve en uzun seri görünür.

## 7. Paylaşım kartı
Metin + emoji formatı her mesajlaşma uygulamasında çalışır. Örnek:

```
<Oyun adı> #142 · Salı: Duvarlar
🟦🟩🟨🟧  2.340 puan
En büyük: 256 · İlk %12
<link>
```

- Emoji satırı, oyunun 4 çeyreğinde (her 15 hamlede bir) ulaşılan en büyük karenin rengini gösterir. Böylece kart oyunun "hikâyesini" anlatır ama çözümü vermez.
- v1.1'de ek olarak görsel kart (PNG) seçeneği gelecek.

## 8. Tekrar izleme (v1.1)
- Bir oyun yalnızca bulmaca tanımı + hamle dizisinden oluşur (ör. `LLURDL…`, 60 karakter). Saklaması ve izletmesi neredeyse bedavadır.
- Günlük bulmacanın en iyi oyunları **gün bittikten sonra** izlenebilir. Aynı gün izlenebilseydi oyuncular çözümü kopyalardı.
- Arkadaş tekrarları da aynı kurala tabidir. Tek istisna meydan okuma: alıcı kendi oyununu bitirince göndericinin oyununu izleyebilir.
- Bu altyapı v2'deki ghost PvP'nin temelidir.

## 9. Hile önleme
| Tehdit | Önlem |
|---|---|
| Sahte skor göndermek | İstemci skor göndermez, **hamle dizisi** gönderir. Sunucu oyunu aynı motorla yeniden oynatır ve skoru kendisi hesaplar. |
| Bulmacayı önceden bilmek | Seed gizli tutulur, yalnızca o gün verilir. |
| Tekrar tekrar deneyip en iyisini göndermek | Tek resmî deneme. Deneme, seed istendiği anda sunucuda "başladı" olarak kaydedilir. |
| Birden fazla hesap açmak | Engellemek zor. Hesap başına cihaz bağı ve Play Integrity API ile zorlaştırılır. Ayrıca yeni hesaplar ilk 3 gün global ilk 100'de gösterilmez. |
| Çözücü (solver) bot kullanmak | Tamamen engellenemez. Oyun süresi ve hamle başına süre kaydedilir, istatistiksel olarak aykırı olanlar işaretlenir. İlk 100'deki tekrarlar elle incelenebilir. |
| API'yi kötüye kullanmak | Kimlik doğrulaması zorunlu, oran sınırlama, Play Integrity API. |

Prensip: **Hiçbir hile önlemi dürüst oyuncuyu yavaşlatmaz.** Şüpheli skorlar silinmez, "doğrulanmadı" işaretiyle sıralamadan gizlenir.
