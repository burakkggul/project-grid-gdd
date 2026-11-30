# Açık sorular

Karar verilen soru buradan silinir ve [karar günlüğüne](README.md#karar-günlüğü) taşınır.

| # | Soru | Seçenekler | Öneri | Ne zaman |
|---|---|---|---|---|
| 7 | Gün sınırı | 00:00 UTC / yerel gece yarısı | 00:00 UTC (tek global sıralama) | M2 |
| 8 | Ülke bilgisi kaynağı | Cihaz bölge ayarı / IP | Cihaz bölge ayarı (gizlilik dostu) | M2 |
| 9 | Görünen ad politikası | Serbest + filtre / yalnızca hazır adlar | Serbest + filtre, varsayılan rastgele ad | M2 |
| 11 | Zorluk botu hedef aralığı | ±%25 / daha dar | ±%25 (`v0`, uygulandı). Bot medyanları dar dağıldığı için bant şimdilik yalnızca aykırı tahtaları eliyor; gerçek oyuncu verisi gelince referanslar ve bant yeniden ayarlanır. | Kapalı test (M4) |
| 13 | iOS'ta hesap kimliği | Apple ile giriş / Apple + Google ile giriş (Android↔iOS geçişi için) | v1.2'de karar verilecek. PGS iOS'ta yok; platformlar arası hesap taşıma gerekiyorsa her iki tarafta ortak bir kimlik (Google ile giriş) eklenir. | v1.2 |
| 18 | Web'deki meydan okuma sayfası hangi teknolojiyle yapılacak? | Flutter web (uygulamanın aynısı) / `core` + hafif Dart→JS sayfa / Next.js (arayüz React, kurallar `core`'un JS'e derlenmiş hâlinden) | M3'te ölçülerek seçilecek. Linke tıklayan kişi için açılış hızı kritik; Flutter web'in ilk yüklemesi birkaç MB. Hafif sayfa ya da Next.js daha hızlı ama ikinci bir arayüz demek. Hangisi seçilirse seçilsin kurallar `core`'dan gelir (`dart compile js` / wasm); kuralları TypeScript'te yeniden yazmak tek motor kararına aykırı. **Ara adım (2026-12-01):** `/c/<id>` şimdilik yalnızca önizleme (gönderenin skoru, Open Graph, "Google Play'den yükle" / "Uygulamada aç"); kapalı testte herkesin uygulaması yüklü. Tarayıcıda oynama sonraki adım. | M3 sonu / M5 öncesi |
| 19 | Web'de oynanan skor nereye yazılır? | Yalnızca meydan okuma karşılaşmasına / sıralamaya da | Yalnızca karşılaşmaya ("Ayşe ile 1–0"). Sıralamaya ve seriye girmez, çünkü web'de hesap yok. Uygulamayı yükleyen oyuncuya karşılaşma aktarılır. Dikkat: web'de günün bulmacası tekrar tekrar denenebilir (gizli sekme), bu uygulamadaki resmî denemeden önce prova imkânı verir. Aynı açık uygulamada yeniden kurulumla da var; [02 §9](02-daily-and-competition.md#9-hile-önleme) ile birlikte ele alınacak. | M3 |
