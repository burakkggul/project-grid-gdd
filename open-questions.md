# Açık sorular

Karar verilen soru buradan silinir ve [karar günlüğüne](README.md#karar-günlüğü) taşınır.

| # | Soru | Seçenekler | Öneri | Ne zaman |
|---|---|---|---|---|
| 7 | Gün sınırı | 00:00 UTC / yerel gece yarısı | 00:00 UTC (tek global sıralama) | M2 |
| 8 | Ülke bilgisi kaynağı | Cihaz bölge ayarı / IP | Cihaz bölge ayarı (gizlilik dostu) | M2 |
| 9 | Görünen ad politikası | Serbest + filtre / yalnızca hazır adlar | Serbest + filtre, varsayılan rastgele ad | M2 |
| 11 | Zorluk botu hedef aralığı | ±%25 / daha dar | ±%25 (`v0`, uygulandı). Bot medyanları dar dağıldığı için bant şimdilik yalnızca aykırı tahtaları eliyor; gerçek oyuncu verisi gelince referanslar ve bant yeniden ayarlanır. | Kapalı test (M4) |
| 13 | iOS'ta "Apple ile giriş" gerekecek mi? | Google ile giriş sunulursa Apple kuralları gereği büyük ihtimalle evet | v1.2'de kontrol edilecek | v1.2 |
| 15 | Meydan okuma linki ve App Links için alan adı | `gulbyte.com` altında yol (ör. `gulbyte.com/ikizle/c/<id>`) / oyuna özel alan adı | `gulbyte.com` altında yol: ek alan adı gerekmiyor. `/.well-known/assetlinks.json` sitenin nginx'inde zaten servis edilebiliyor, `/c/` yolu Spring'e yönlendirilir. Bkz. [05 §6](05-tech-overview.md#6-deep-link-ve-meydan-okuma-linki). | M2 |
| 18 | Web'deki meydan okuma sayfası hangi teknolojiyle yapılacak? | Flutter web (uygulamanın aynısı) / `core` + hafif Dart→JS sayfa / Next.js (arayüz React, kurallar `core`'un JS'e derlenmiş hâlinden) | M3'te ölçülerek seçilecek. Linke tıklayan kişi için açılış hızı kritik; Flutter web'in ilk yüklemesi birkaç MB. Hafif sayfa ya da Next.js daha hızlı ama ikinci bir arayüz demek. Hangisi seçilirse seçilsin kurallar `core`'dan gelir (`dart compile js` / wasm); kuralları TypeScript'te yeniden yazmak tek motor kararına aykırı. | M3 başı |
| 19 | Web'de oynanan skor nereye yazılır? | Yalnızca meydan okuma karşılaşmasına / sıralamaya da | Yalnızca karşılaşmaya ("Ayşe ile 1–0"). Sıralamaya ve seriye girmez, çünkü web'de hesap yok. Uygulamayı yükleyen oyuncuya karşılaşma aktarılır. Dikkat: web'de günün bulmacası tekrar tekrar denenebilir (gizli sekme), bu uygulamadaki resmî denemeden önce prova imkânı verir. Aynı açık uygulamada yeniden kurulumla da var; [02 §9](02-daily-and-competition.md#9-hile-önleme) ile birlikte ele alınacak. | M3 |
| 20 | Play Games Services eklenecek mi? | Ekleme / yalnızca başarımlar / giriş + sıralama + başarımlar | Şimdilik ekleme. Kimlik için Google ile bağlama yeterli; PGS kimliği web'deki meydan okuma sayfasında ve iOS'ta işe yaramaz, sıralamalar zaten bizim sunucumuzda (günün kuralı, ülke, arkadaş). Başarımlar v1.1'de KPI'lara göre yeniden değerlendirilir. Play Console 2026-11-30'da kurulum öneriyor. | v1.1 |
