# GDD: Günlük Birleştirme Bulmacası (çalışma adı)

| | |
|---|---|
| Sürüm | v0.1, ilk taslak |
| Tarih | 2026-11-27 |
| Platform | Android (Flutter), sonra iOS |
| Durum | Taslak. Her bölüm gözden geçirilip onaylanacak. |

Bu dokümanda **v0** ile işaretlenen sayılar başlangıç önerisidir. Kesin değerler prototipte oynanarak ayarlanacak.

## Bölümler

| # | Dosya | Konu |
|---|---|---|
| 00 | [00-vision.md](00-vision.md) | Vizyon, oyun sütunları, hedef kitle, pazar ve rakipler |
| 01 | [01-core-rules.md](01-core-rules.md) | Tahta, hareket, birleştirme, kare üretimi, skor, günün kuralları |
| 02 | [02-daily-and-competition.md](02-daily-and-competition.md) | Günlük döngü, sıralamalar, meydan okuma, lig, seri, paylaşım, hile önleme |
| 03 | [03-ux-ui.md](03-ux-ui.md) | Ekran akışı, wireframe'ler, kontroller, tutorial, erişilebilirlik |
| 04 | [04-art-audio.md](04-art-audio.md) | Görsel dil, animasyon, ses |
| 05 | [05-tech-overview.md](05-tech-overview.md) | Mimari, paket yapısı, backend, veri modeli, doğrulama |
| 06 | [06-monetization-analytics.md](06-monetization-analytics.md) | Gelir modeli, reklam kuralları, eventler, KPI'lar |
| 07 | [07-scope-roadmap.md](07-scope-roadmap.md) | MVP kapsamı, kapsam dışı, kilometre taşları |
| 08 | [08-learning-roadmap.md](08-learning-roadmap.md) | Kilometre taşlarına bağlı öğrenme planı |
| — | [open-questions.md](open-questions.md) | Açık kararlar |

## Karar günlüğü

| Tarih | Karar | Gerekçe |
|---|---|---|
| 2026-11-27 | Teknoloji olarak **Flutter** seçildi | Tek kod tabanıyla Android ve iOS. 2D ve UI ağırlıklı bir oyun için uygun. Geliştirme Mac'te yapıldığı için iOS simülatöründe de erken test edilebilir. |
| 2026-11-27 | Çıkış sırası **önce Android, tutarsa iOS** | Play Console tek seferlik 25$, Apple yıllık 99$. Talep önce düşük maliyetle doğrulanır. |
| 2026-11-27 | **Gerçek zamanlı 1v1 2048 fikrinden vazgeçildi** | Pazarda zaten var (2048 Multiplayer, 2048 Showdown, 2048 Fight) ve hiçbiri öne çıkmamış. Yeni bir oyunda eşleşecek oyuncu bulunamama riski çok yüksek. Teknik maliyeti en yüksek seçenek. |
| 2026-11-27 | **Günlük bulmaca + asenkron rekabet** (A seçeneği) seçildi | Bulmaca, 2026'da anlamlı büyüyen tek büyük tür. Herkes aynı bulmacayı oynadığı için rakip beklemek gerekmiyor. Paylaşım ile organik büyüme mümkün. 4–8 haftalık MVP'ye uygun. |
| 2026-11-27 | İleride **roguelite + ghost PvP** (B seçeneği) moduna büyüme hedefi | Tekrar izleme altyapısı (hamle listesi) ghost PvP'nin temeli olur. Bu pahalı iş, oyuncu kitlesi kanıtlandıktan sonra yapılır. |
| 2026-11-27 | GDD, koddan **ayrı bir depoda** (`project-2048ish-gdd`) Markdown olarak tutulacak | Tasarım dokümanı kod geçmişinden bağımsız versiyonlanır ve ayrıca paylaşılabilir. Kod `project-2048ish` deposunda. |
| 2026-11-27 | Ürün "2048" adını ve görünümünü kullanmayacak | Mekanik türün ortak malı ama isim ve görünüm değil. Mağazada yüzlerce klondan ayrışmak için de gerekli. |
