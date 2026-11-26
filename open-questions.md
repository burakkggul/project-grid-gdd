# Açık sorular

Karar verilen soru buradan silinir ve [karar günlüğüne](README.md#karar-günlüğü) taşınır.

| # | Soru | Seçenekler | Öneri | Ne zaman |
|---|---|---|---|---|
| 1 | Ürün adı | Mergeday, Doubly, Pairly, Fuse Daily, Katla, … | Play Store'da, alan adında ve marka aramasında müsait olanlar arasından seçilecek | M2'den önce (alan adı için) |
| 2 | Hamle bütçesi | 50 / 60 / 70 | 60 (`v0`) | M1 eğlence testi |
| 3 | Kombo formülü yeterince ödüllendirici mi? | `(k+1)/2` / daha dik | `(k+1)/2` (`v0`) | M1 |
| 4 | Başlangıç kare olasılıkları | %90 / %10 veya farklı | %90 / %10 (`v0`) | M1 |
| 5 | Günün kuralları takvimi sabit mi, seed'le mi seçilsin? | Sabit hafta / rastgele | Sabit hafta (alışkanlık yaratır) | M1 |
| 6 | Sunucuda doğrulama nerede çalışacak? | Cloud Run (Dart) / Cloud Functions + dart2js / Supabase | Cloud Run (Dart) | M2 başı |
| 7 | State yönetimi | Riverpod / Bloc / sade `ChangeNotifier` | Riverpod | M1 başı |
| 8 | Gün sınırı | 00:00 UTC / yerel gece yarısı | 00:00 UTC (tek global sıralama) | M2 |
| 9 | Ülke bilgisi kaynağı | Cihaz bölge ayarı / IP | Cihaz bölge ayarı (gizlilik dostu) | M2 |
| 10 | Görünen ad politikası | Serbest + filtre / yalnızca hazır adlar | Serbest + filtre, varsayılan rastgele ad | M2 |
| 11 | Taş kırma bonusu ve taş canı | 32 puan, 2 can (`v0`) | Prototipte ayarlanacak | M1 |
| 12 | Zorluk botu hedef aralığı | ±%25 / daha dar | ±%25 (`v0`) | M2 |
| 13 | Google ile giriş zorunlu mu? | Anonim + isteğe bağlı bağlama / zorunlu | Anonim + isteğe bağlı | M2 |
| 14 | iOS'ta "Apple ile giriş" gerekecek mi? | Google ile giriş sunulursa Apple kuralları gereği büyük ihtimalle evet | v1.2'de kontrol edilecek | v1.2 |
