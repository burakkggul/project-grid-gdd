# 00 · Vizyon

## Tek cümle
**Her gün herkese aynı birleştirme bulmacası: sınırlı hamle, tek resmî deneme. Dünyayla ve arkadaşlarınla aynı tahtada yarış.**

## Asansör konuşması
Kareleri kaydırıp eşlerini birleştirdiğin tanıdık bir bulmaca. Ama oyun sonsuz değil: her gün yeni bir tahta, bir hamle bütçesi ve günün kuralı geliyor (duvarlar, taşlar, jokerler...). Herkes aynı tohumla (seed) oynadığı için şans eşittir, fark yalnızca becerinden gelir. Oyun 3 dakika sürer. Sonunda dünyadaki yerini görür, sonucunu paylaşır ve arkadaşına "bunu geç" linki atarsın.

## Oyun sütunları (pillars)
Her tasarım kararı bu dört ilkeye göre tartılır. Bir özellik hiçbirine hizmet etmiyorsa kesilir.

1. **Adil rekabet.** Aynı seed, aynı kurallar, sunucuda doğrulanmış skor. Para ile avantaj satın alınmaz.
2. **Günde 3 dakika.** Kısa, tek oturumluk, alışkanlık yaratan bir ritüel. Oyuncunun vaktine saygı.
3. **Her gün yeni bir kıvrım.** Günün kuralı sayesinde tahta her gün farklı hissettirir, elle seviye üretmeye gerek kalmaz.
4. **Paylaşmaya değer.** Sonuç kartı ve meydan okuma linki, reklam bütçesi yerine büyüme motorudur.

## Hedef kitle
- **Birincil:** 18–45 yaş, günlük kelime ve sayı oyunu oynayan (Wordle / NYT Games tarzı), yolda ya da molada kısa oturumlar açan casual bulmaca oyuncuları.
- **İkincil:** Sıralama ve rekabetten hoşlanan "skor avcıları". Lig ve tekrar izleme onlar için.
- **Pazar:** Önce Türkiye ve İngilizce konuşan global kitle. Oyun ilk günden TR + EN olacak.
- **Cihaz:** Orta seviye Android telefonlar. Hafif uygulama, çevrimdışı pratik modu.

## Pazar özeti (Kasım 2026)
- Mobil oyun indirmeleri 2026'da yaklaşık %12 düştü, harcama hafif geriledi. Büyük kitleye para harcayarak ulaşmak giderek pahalılaşıyor.
- **Bulmaca**, yaklaşık %20 büyüme ve 8,1 milyar $ ile anlamlı büyüyen tek büyük tür.
- **Hibrit-casual bulmaca** en sıcak segment ama çok kalabalık. 2026'nın ilk yarısında 2.000'den fazla yeni oyun çıktı. Başarılı fikirler aylar içinde kopyalanıyor ve büyük yayıncılar yüksek reklam bütçeleriyle yarışıyor.
- **Sonuç:** Reklam bütçesi olmayan tek kişilik bir geliştirici için gerçekçi yol, organik paylaşım ve ritüel (günlük oyun) modeli.

Kaynaklar: [Singular](https://www.singular.net/blog/top-mobile-games/), [Gamemakers Q3 2026](https://www.gamemakers.com/p/q3-2026-mobile-games-report), [AppMagic H1 2026](https://appmagic.rocks/research/casual-report-H12026), [AppMagic Q3 2026 hibrit-casual](https://appmagic.rocks/research/Hybridcasual-Puzzles-Q32026).

## Rakipler ve emsaller

| Oyun / grup | Ne yapıyor | Bizim için ders |
|---|---|---|
| 2048 Multiplayer, 2048 Showdown, 2048 Fight | Gerçek zamanlı 2048 düellosu, ELO, ligler, battle royale | Mekanik + canlı PvP tek başına talep yaratmamış. Biz canlı PvP'ye değil ritüele oynuyoruz. |
| Wordle ve NYT Games | Herkese aynı günlük bulmaca, tek deneme, emoji ile paylaşım | Günlük ritüel ve paylaşım modelinin kanıtı. Bizim uyarlamamız: birleştirme mekaniği + skor sıralaması. |
| Block Blast ve benzeri ızgara bulmacaları | Basit ızgara, sonsuz oyun, reklam geliri | Basit ızgara bulmacalarının kitlesi çok büyük. Ama sonsuz oyun modeli ayrışmayı zorlaştırıyor. |
| 2048 League, 2048 Daily Merge, Tempo 2048 | Herkese aynı günlük/haftalık 2048 tahtası; birinde lig ve skor doğrulama da var | Fikir yeni değil ama hiçbiri büyüyemedi (5+–500+ indirme). Asıl risk dağıtım. Ayrıntı: [09 · Pazar analizi](09-market-analysis.md). |
| Hibrit-casual "flow/sort" oyunları | Trend mekanikler, yüksek reklam bütçesi | Bu yarışa girmiyoruz. |
| Super Auto Pets, Turnbound | Asenkron PvP: oyuncunun karşısına başka oyuncuların kaydı çıkıyor | v2'de ghost PvP için model. |

## Ayrışma noktası
"Birleştirme bulmacası" kalabalık bir alan ve "herkese aynı günlük 2048" fikrini deneyen küçük oyunlar da var ([09](09-market-analysis.md#2-doğrudan-rakipler-günlük-herkese-aynı-2048)). Biz şu dört şeyin **bir arada** olmasıyla ayrışıyoruz:
1. **Hamle bütçesi:** Oyun "ne kadar dayanırsın" değil, "60 hamlede ne kadar iyi oynarsın" sorusu.
2. **Herkese aynı seed:** Skorlar gerçekten karşılaştırılabilir.
3. **Günün kuralı:** Haftanın her günü farklı bir mekanik kıvrımı var.
4. **Sosyal katman:** Paylaşım kartı, meydan okuma linki ve haftalık lig.

## İsim
**Karar (2026-11-29): Ikizle** (Türkçe mağaza sayfasında "İkizle", logoda küçük harfle "ikizle"). "İkizini bul, eşle" demek; sondaki "-le" Wordle, Quordle gibi günlük bulmacaları çağrıştırıyor. Gerekçe ve kontroller [karar günlüğünde](README.md#karar-günlüğü).

İlk aday listesi: Ayrı bir alan adı şart değil: oyun, yayıncı markası **GulByte**'ın sitesinde `gulbyte.com/ikizle` altında yer alacak. Türkçe ve İngilizcede kolay okunan, "2048" içermeyen isimler:

| Aday | Not |
|---|---|
| **Mergeday** | "Günlük birleştirme" fikrini doğrudan anlatıyor |
| **Doubly** | Kısa, ikiye katlama mekaniğine gönderme |
| **Pairly** | Eşleştirme vurgusu, sevimli ton |
| **Fuse Daily** | Net ama jenerik |
| **Katla** | Türkçe "ikiye katla" ve "kat"; global telaffuzu kolay. **Elendi:** "Katla: 2048 Drop & Merge" iki mağazada da var. |
