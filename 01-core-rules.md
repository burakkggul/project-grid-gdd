# 01 · Çekirdek kurallar

Bu bölümün hedefi şu: iki kişi aynı bulmaca tanımı ve aynı hamle listesiyle oyunu kâğıt üzerinde ayrı ayrı oynadığında **aynı tahtaya ve aynı skora** ulaşmalı. İstemci ve sunucudaki oyun motoru bu metnin birebir uygulamasıdır.

`v0` ile işaretli sayılar prototipte ayarlanacak.

## 1. Bulmaca tanımı
Her bulmaca (günlük, pratik veya meydan okuma) şu verilerle tam olarak belirlenir:

| Alan | Tür | Örnek | Açıklama |
|---|---|---|---|
| `seed` | uint32 | `2891736401` | Bütün rastgeleliğin kaynağı |
| `size` | int | `4` | Tahta kenarı (N×N), 3 ile 8 arası |
| `moveBudget` | int | `60` | Kullanılabilecek geçerli hamle sayısı |
| `rules` | liste | `["walls"]` | Etkin günün kuralları (bkz. §8) |
| `walls` | hücre listesi | `[[1,2],[2,1]]` | Sabit duvarlar (satır, sütun), 0 tabanlı |
| `stones` | hücre listesi | `[]` | Başlangıç taşları |
| `rulesetVersion` | int | `1` | Kurallar değişirse eski oyunlar eski sürümle tekrar oynatılabilsin diye |

Motor geçersiz tanımları açık bir hatayla reddeder: tahta dışında kalan ya da iki kez verilen hücre, seed'in uint32 aralığı dışında olması, desteklenmeyen `rulesetVersion`.

## 2. Tahta ve öğeler
- Tahta N×N hücreden oluşur. Koordinat `(satır, sütun)`, `(0,0)` sol üst köşe.
- Bir hücre şunlardan biridir:
  - **Boş**
  - **Normal kare:** değeri `v ∈ {2, 4, 8, …}`, isteğe bağlı **×2 işareti** taşıyabilir.
  - **Joker (★):** değeri yoktur; tek bir normal kareyle birleşir.
  - **Taş:** değeri yoktur, hiçbir şeyle birleşmez, kayar. Canı vardır (başlangıçta 2).
  - **Duvar:** hareket etmez, hattı böler. Bütün oyun boyunca yerinde kalır.

## 3. Hamle
Oyuncu bir yön seçer: `U` (yukarı), `D` (aşağı), `L` (sol), `R` (sağ).

1. Tahta hareket yönüne göre **hatlara** bölünür: `L/R` için satırlar, `U/D` için sütunlar.
2. Her hat **duvarlarla segmentlere** ayrılır. Her segment bağımsız işlenir.
3. Her segmentte, duvar ve boşluk dışındaki öğeler **hareket yönünün önündeki uçtan başlanarak** sırayla bir listeye alınır. Örneğin `L` için soldan sağa, `R` için sağdan sola.
4. Liste baştan sona taranır:
   - `liste[i]` ile `liste[i+1]` **birleşebiliyorsa** (§4) ikisi birleşir, birleşim karesi oluşur ve `i += 2`.
   - Birleşemiyorsa `liste[i]` olduğu gibi kalır ve `i += 1`.
   - Bir hamlede oluşan birleşim karesi **aynı hamlede tekrar birleşemez** (tarama zaten bunu garanti eder).
5. Sonuçlar segmentin ön ucuna, aralarında boşluk kalmadan dizilir.
6. **Geçerlilik:** Hamle sonunda en az bir öğenin konumu veya içeriği değişmişse hamle geçerlidir. Geçersiz hamle bütçeden düşmez, kare üretmez, skora etki etmez. İstemci geçersiz hamleyi kısa bir sallanma animasyonuyla reddeder.
7. Geçerli hamleden sonra sırasıyla şunlar olur: skor hesabı (§5), taş hasarı (§6), yeni kare üretimi (§7), oyun sonu kontrolü (§9).

## 4. Birleşme tablosu

| A | B | Sonuç |
|---|---|---|
| Normal `v` | Normal `v` | Normal `2v` |
| Normal `v` | Normal `w` (`v≠w`) | Birleşmez |
| Normal `v` | Joker | Normal `2v` |
| Joker | Joker | Normal `4` |
| Taş | herhangi biri | Birleşmez |

- ×2 işareti birleşim karesine **geçer**: çiftte en az bir işaretli kare varsa birleşim karesi de işaretlidir. İki işaretli kare birleşirse sonuçta **tek** işaret kalır. Böylece işaretli kare büyüdükçe katıldığı her birleşmenin skorunu katlar (§5); "altın kareyi koru ve büyüt" stratejisi buradan gelir.
- Birleşim karesi, segmentte o çiftin ön uca yakın olanının yerine yerleşir (adım 5'teki sıkıştırma ile).

## 5. Skor
Geçerli her hamle için:

1. Hamledeki her birleşmenin **ham puanı** = birleşim karesinin değeri × işaret çarpanı. İşaret çarpanı, çiftteki ×2 işaretli kare sayısına göre 0 işaret için `1`, 1 işaret için `2`, 2 işaret için `4`.
2. `Σ` = hamledeki bütün ham puanların toplamı, `k` = hamledeki birleşme sayısı (bütün tahta genelinde).
3. **Hamle skoru** = `floor(Σ × (k + 1) / 2)`. Kombo çarpanı bu formülden gelir: k=1 için ×1, k=2 için ×1,5, k=3 için ×2, k=4 için ×2,5.
4. Taş kırma bonusu (§6) kombo çarpanına girmez ve ayrıca eklenir.
5. **Oyun skoru** = bütün hamle skorlarının toplamı.

**Eşitlik bozucular:** 1) daha büyük en büyük kare, 2) daha az kullanılmış hamle, 3) daha erken gönderim.

## 6. Taş hasarı
- Hamle sonunda, bu hamlede oluşmuş her birleşim karesinin **dik komşusu** (yukarı, aşağı, sol, sağ) olan her taş 1 can kaybeder.
- Bir taş tek hamlede en fazla 1 can kaybeder.
- Canı 0'a düşen taş tahtadan kalkar ve oyuncu **+32 puan** (`v0`) kazanır.

## 7. Yeni kare üretimi ve RNG

### 7.1 RNG
- Algoritma **Mulberry32**: 32-bit, durum tek bir uint32. `dart:math Random` **kullanılmaz**, çünkü algoritması platformlar ve sürümler arasında garanti değildir.
- Bütün işlemler 32-bit tamsayı ile yapılır (`& 0xFFFFFFFF`). Bu, Dart'ın JS hedefinde de aynı sonucu verir.

```
next():
  state = (state + 0x6D2B79F5) mod 2^32
  z = state
  z = imul32(z XOR (z >>> 15), z OR 1)
  z = z XOR (z + imul32(z XOR (z >>> 7), z OR 61))
  return z XOR (z >>> 14)            // uint32
```

- Üç bağımsız akış kullanılır:
  - **Q akışı** (kare içeriği): başlangıç durumu `seed`
  - **P akışı** (konum): başlangıç durumu `seed XOR 0x9E3779B9`
  - **K akışı** (bulmaca kurulumu, bkz. §8.1): başlangıç durumu `seed XOR 0x85EBCA6B`. Kurulum ayrı akıştan yapıldığı için duvar ve taş seçimi Q ile P'yi kaydırmaz.

### 7.2 Kare kuyruğu (Q)
- Oyunun j'inci üretimi (`j = 0, 1, 2, …`, başlangıç kareleri dahil) `Q[j]` içeriğini kullanır.
- `Q[j]` şöyle belirlenir:
  1. Önce günün kuralının özel yuvası kontrol edilir (§8). Örneğin Joker gününde `j % 12 == 11` ise `Q[j]` Joker'dir.
  2. Özel yuva değilse `u = Q.next()`. `u % 100 < 10` ise değer `4`, değilse `2` (`v0`: %90 ihtimalle 2, %10 ihtimalle 4).
  3. Özel yuva olsa bile, akışlar kaymasın diye her `j` için `Q.next()` **mutlaka bir kez** çağrılır.
- Ekranda **sıradaki kare** (`Q[j+1]`) önizlemesi gösterilir. Herkes aynı kuyruğu gördüğü için önizleme adil bir strateji aracıdır.

### 7.3 Konum (P)
- j'inci üretimde boş hücreler **satır öncelikli** sırayla listelenir (üst satır soldan sağa, sonra bir alt satır).
- `index = P.next() % boşHücreSayısı`. Kare o hücreye yerleşir.
- Not: Kuyruk herkes için aynıdır ama konum tahtanın durumuna bağlıdır. Farklı oynayan iki oyuncunun kareleri farklı yerlere düşebilir. Bu kasıtlıdır ve tamamen deterministiktir.

### 7.4 Başlangıç
1. `walls` ve `stones` yerleştirilir.
2. İki üretim yapılır (`j = 0, 1`).
3. Oyuncunun ilk hamlesi gelir. Geçerli her hamleden sonra bir üretim (`j = 2, 3, …`) yapılır.

Geçerli bir hamleden sonra en az bir boş hücre bulunması garantidir: tahta doluyken hamle ancak birleşmeyle geçerli olabilir ve birleşme hücre boşaltır.

### 7.5 Referans test vektörleri
`core` paketinin testlerinde sabit seed'ler için referans vektörler bulunacak: ilk 20 `Q.next()` ve `P.next()` değeri ve örnek hamle listeleri için beklenen tahta + skor. Telefon ve sunucu aynı `core` kodunu çalıştırdığı için ([05 §1](05-tech-overview.md#1-mimari)) bu testler ikisini birden güvenceye alır.

## 8. Günün kuralları (haftalık takvim, UTC günü)

| Gün | Kural | Tahta | Bütçe | Detay (`v0`) |
|---|---|---|---|---|
| Pazartesi | **Klasik** | 4×4 | 60 | Özel öğe yok |
| Salı | **Duvarlar** | 4×4 | 60 | 2 sabit duvar. Bulmaca üretici, merkez 2×2 bölgeden seçer. |
| Çarşamba | **Çarpan** | 4×4 | 60 | `j % 8 == 7` olan üretimler ×2 işaretli. Değer yine §7.2'deki 2/4 olasılığıyla belirlenir. |
| Perşembe | **Taşlar** | 4×4 | 60 | Başlangıçta 2 taş. Ayrıca `j % 15 == 14` olan üretimler taş. |
| Cuma | **Joker** | 4×4 | 60 | `j % 12 == 11` olan üretimler Joker |
| Cumartesi | **Büyük tahta** | 5×5 | 90 | Klasik kurallar |
| Pazar | **Karışık** | 4×4 | 70 | Salı–Cuma kurallarından 2 tanesi seed'le seçilir. Özel yuvalar çakışırsa öncelik sırası Taş > Joker > Çarpan. |

Pratik modunda oyuncu kuralı ve tahtayı kendisi seçebilir.

**Süreli oyun (yalnızca pratik):** Kural ve sınır bağımsızdır: her kural hamle bütçesiyle ya da süreyle oynanabilir (menüde "Hamle sınırı / 90 saniye" seçici). Süreli oyunda kuralın tahtası aynen kurulur, yalnızca hamle sınırı kalkar (motora `moveBudget = 9999` verilir). Süre 90 saniye; ilk geçerli hamleyle başlar, uygulama arka plana geçince durur. 128+ kare oluşturan hamle +2 sn, kombolu hamle (k ≥ 2) +1 sn kazandırır; ikisi birden olursa yalnızca +2 sn. Süre dolunca ya da tahta tıkanınca oyun biter. Geri alma yok. Rekor her kural ve sınır için ayrı tutulur (ör. `stones`, `stones.timed`). Süre istemcide tutulduğu ve hamle listesinden doğrulanamadığı için süreli oyun şimdilik günlük yarışmaya girmez.

### 8.1 Bulmaca kurulumu
Seed ve günün kuralından bulmaca tanımı (§1) şu sırayla kurulur. Bütün seçimler K akışından (§7.1) yapılır. Pratik modu bu kurulumu doğrudan kullanır. Günlük bulmacada sunucu da aynı kurulumu yapar, ardından zorluk botuyla eleme uygular ([02 §2](02-daily-and-competition.md#2-bulmaca-üretimi)).

**Seçim yöntemi:** Sıralı bir aday listesinden tekrarsız seçim yapılır. Her seçimde `i = K.next() % adaySayısı` hesaplanır, `aday[i]` alınır ve listeden çıkarılır.

1. **Karışık gün (Pazar):** Aday listesi `[walls, multiplier, stones, joker]`. Bu listeden 2 kural seçilir.
2. **Duvarlar** (kural etkinse): Merkez 2×2 bölgenin hücreleri satır öncelikli sırayla aday listesidir. 4×4 tahtada bunlar `(1,1) (1,2) (2,1) (2,2)`. Bu listeden 2 duvar seçilir.
3. **Başlangıç taşları** (kural etkinse): Duvar olmayan bütün hücreler, satır öncelikli sırayla aday listesidir. Bu listeden 2 taş seçilir.

Taş yeri seçilirken başlangıç kareleri henüz yoktur. Kareler, taşlar yerleştikten sonra P akışıyla boş hücrelere düşer (§7.4).

## 9. Oyun sonu
Oyun şu iki durumdan birinde biter:
- Hamle bütçesi biter (`kullanılan = moveBudget`), veya
- Hiçbir yönde geçerli hamle kalmaz (tıkanma). Kalan hamleler kaybolur, ek ceza yoktur.

Sonuç ekranında oyun skoru, en büyük kare, kullanılan hamle sayısı ve taş kırma sayısı gösterilir.

## 10. Örnekler (kâğıt üzerinde kontrol için)
Gösterim: `_` boş, `W` duvar, `★` Joker, `S` taş, `4x` ×2 işaretli 4. Her örnek tek bir satırı ve bu satırın hamledeki tek değişiklik olduğunu varsayar.

| # | Satır | Yön | Sonuç | Birleşmeler | Hamle skoru |
|---|---|---|---|---|---|
| 1 | `2 2 4 4` | L | `4 8 _ _` | 4, 8 (k=2, Σ=12) | floor(12×3/2) = **18** |
| 2 | `2 2 2 _` | L | `4 2 _ _` | 4 (k=1) | **4** |
| 3 | `2 2 2 _` | R | `_ _ 2 4` | sağdaki iki 2 birleşir: 4 (k=1) | **4** |
| 4 | `2 W 2 2` | L | `2 W 4 _` | 4 (k=1) | **4** |
| 5 | `★ 8 _ _` | R | `_ _ _ 16` | 16 (k=1) | **16** |
| 6 | `4x 4 _ _` | L | `8x _ _ _` | 8 × 2 = 16 (k=1), işaret 8'e geçer | **16** |
| 7 | `2 S 2 _` | L | `2 S 2 _` | Yok, değişiklik de yok | Geçersiz hamle |
| 8 | `_ 2 S 2` | L | `2 S 2 _` | Yok | **0** (geçerli: kareler kaydı) |
| 9 | `2 2 2 2` | L | `4 4 _ _` | 4, 4 (k=2, Σ=8) | floor(8×3/2) = **12** |
| 10 | `8x 8x 4 4x` | L | `16x 8x _ _` | 16 × 4 = 64, 8 × 2 = 16 (k=2, Σ=80); iki işaret tek işarete iner | floor(80×3/2) = **120** |

Örnek 8'de taş kayar ama birleşmez. Taş, önündeki ve arkasındaki kareler için normal bir öğe gibi davranır.

## 11. Tekrar oynatma ve doğrulama
Sunucu, gönderilen hamle dizisini (`"LLUR…"`) bulmaca tanımı üzerinde baştan oynatır ([05 §1](05-tech-overview.md#1-mimari)). Bu sırada şu kurallar geçerlidir:

- İstemci yalnızca geçerli hamleleri kaydeder. Bu yüzden dizide **tek bir geçersiz hamle**, bilinmeyen bir harf ya da **oyun bittikten sonra gelen bir hamle** bulunursa gönderimin tamamı reddedilir. Hatalı kısım atlanıp kalanı sayılmaz.
- Bitmemiş bir oyun da tekrar oynatılabilir. Sonuçta `finished: false` yazar. Yarıda bırakılmış bir günlük oyunun kabul edilip edilmeyeceğine sunucu karar verir.
- Çıktı alanları: skor, en büyük kare, kullanılan hamle, kırılan taş sayısı ve `finished`. `engine verify` komutunun girdi, çıktı ve çıkış kodları kod deposunun README dosyasında tanımlı.
