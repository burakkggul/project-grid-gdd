# Açık sorular

Karar verilen soru buradan silinir ve [karar günlüğüne](README.md#karar-günlüğü) taşınır.

| # | Soru | Seçenekler | Öneri | Ne zaman |
|---|---|---|---|---|
| 1 | Ürün adı | Mergeday, Doubly, Pairly, Fuse Daily, Katla, … | Play Store'da ve marka aramasında müsait olanlar arasından seçilecek. Ayrı bir alan adı şart değil, `gulbyte.com/<oyun>` kullanılabilir. Paket adı bundan bağımsız olarak `com.gulbyte.katla` seçildi. Not: "Katla" Endonezya'da bilinen bir Wordle uyarlamasının adı; görünen ad olarak seçilirse çakışma kontrol edilmeli. "Daily Merge" adı en az üç uygulamada geçtiği için "Mergeday" karışıklık riski taşıyor ([09 §8](09-market-analysis.md#8-tasarım-ve-plan-için-çıkarımlar)). | M2'den önce |
| 2 | Hamle bütçesi | 50 / 60 / 70 | 60 (`v0`) | M1 eğlence testi |
| 3 | Kombo formülü yeterince ödüllendirici mi? | `(k+1)/2` / daha dik | `(k+1)/2` (`v0`) | M1 |
| 4 | Başlangıç kare olasılıkları | %90 / %10 veya farklı | %90 / %10 (`v0`) | M1 |
| 5 | Günün kuralları takvimi sabit mi, seed'le mi seçilsin? | Sabit hafta / rastgele | Sabit hafta (alışkanlık yaratır) | M1 |
| 6 | State yönetimi | Riverpod / Bloc / sade `ChangeNotifier` | Riverpod | M1 başı |
| 7 | Gün sınırı | 00:00 UTC / yerel gece yarısı | 00:00 UTC (tek global sıralama) | M2 |
| 8 | Ülke bilgisi kaynağı | Cihaz bölge ayarı / IP | Cihaz bölge ayarı (gizlilik dostu) | M2 |
| 9 | Görünen ad politikası | Serbest + filtre / yalnızca hazır adlar | Serbest + filtre, varsayılan rastgele ad | M2 |
| 10 | Taş kırma bonusu ve taş canı | 32 puan, 2 can (`v0`) | Prototipte ayarlanacak | M1 |
| 11 | Zorluk botu hedef aralığı | ±%25 / daha dar | ±%25 (`v0`) | M2 |
| 12 | Google ile giriş zorunlu mu? | Anonim + isteğe bağlı bağlama / zorunlu | Anonim + isteğe bağlı | M2 |
| 13 | iOS'ta "Apple ile giriş" gerekecek mi? | Google ile giriş sunulursa Apple kuralları gereği büyük ihtimalle evet | v1.2'de kontrol edilecek | v1.2 |
| 14 | Prod sunucusunun konumu (KVKK) | Almanya (mevcut sunucular; KVKK standart sözleşme + bildirim gerekir) / Türkiye (kiralık, KVKK açısından en sade) | Hedef kitle önce Türkiye olduğu için prod Türkiye'de; staging ve GlitchTip Almanya'da. Matomo zaten Türkiye'de (`ua.burakgul.com.tr`). Kesin karar öncesi avukata kısa danışma. Bkz. [05 §4.4](05-tech-overview.md#44-veri-sorumluluğu-kvkk--gdpr). | M2'den önce |
| 15 | Meydan okuma linki ve App Links için alan adı | `gulbyte.com` altında yol (ör. `gulbyte.com/<oyun>/c/<id>`) / oyuna özel alan adı | `gulbyte.com` altında yol: ek alan adı gerekmiyor. `/.well-known/assetlinks.json` sitenin nginx'inde zaten servis edilebiliyor, `/c/` yolu Spring'e yönlendirilir. Bkz. [05 §6](05-tech-overview.md#6-deep-link-ve-meydan-okuma-linki). | M2 |
| 18 | Web'deki meydan okuma sayfası hangi teknolojiyle yapılacak? | Flutter web (uygulamanın aynısı) / `core` + hafif Dart→JS sayfa / Next.js (arayüz React, kurallar `core`'un JS'e derlenmiş hâlinden) | M3'te ölçülerek seçilecek. Linke tıklayan kişi için açılış hızı kritik; Flutter web'in ilk yüklemesi birkaç MB. Hafif sayfa ya da Next.js daha hızlı ama ikinci bir arayüz demek. Hangisi seçilirse seçilsin kurallar `core`'dan gelir (`dart compile js` / wasm); kuralları TypeScript'te yeniden yazmak tek motor kararına aykırı. | M3 başı |
| 19 | Web'de oynanan skor nereye yazılır? | Yalnızca meydan okuma karşılaşmasına / sıralamaya da | Yalnızca karşılaşmaya ("Ayşe ile 1–0"). Sıralamaya ve seriye girmez, çünkü web'de hesap yok. Uygulamayı yükleyen oyuncuya karşılaşma aktarılır. Dikkat: web'de günün bulmacası tekrar tekrar denenebilir (gizli sekme), bu uygulamadaki resmî denemeden önce prova imkânı verir. Aynı açık uygulamada yeniden kurulumla da var; [02 §9](02-daily-and-competition.md#9-hile-önleme) ile birlikte ele alınacak. | M3 |
| 20 | Günlük bulmaca süreli olmalı mı? | Hamle bütçesi (bugünkü) / süre / ikisi birden | Pratikte süreli oyun (90 sn) motivasyonu belirgin biçimde artırdı (ilk geri bildirim, 2026-11-28). Engel: sunucu yalnızca hamle listesini doğruluyor, süreyi doğrulayamıyor. Çözüm adayı: hamlelere zaman damgası, insan için imkânsız hızların reddi ([02 §9](02-daily-and-competition.md#9-hile-önleme)). Fun testinde başka oyuncularda da aynı etki görülürse karar verilecek. | M1 fun testi sonrası |
