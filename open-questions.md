# Açık sorular

Karar verilen soru buradan silinir ve [karar günlüğüne](README.md#karar-günlüğü) taşınır.

| # | Soru | Seçenekler | Öneri | Ne zaman |
|---|---|---|---|---|
| 7 | Gün sınırı | 00:00 UTC / yerel gece yarısı | 00:00 UTC (tek global sıralama) | M2 |
| 8 | Ülke bilgisi kaynağı | Cihaz bölge ayarı / IP | Cihaz bölge ayarı (gizlilik dostu) | M2 |
| 9 | Görünen ad politikası | Serbest + filtre / yalnızca hazır adlar | Serbest + filtre, varsayılan rastgele ad | M2 |
| 11 | Zorluk botu hedef aralığı | ±%25 / daha dar | ±%25 (`v0`, uygulandı). Bot medyanları dar dağıldığı için bant şimdilik yalnızca aykırı tahtaları eliyor; gerçek oyuncu verisi gelince referanslar ve bant yeniden ayarlanır. | Kapalı test (M4) |
| 13 | iOS'ta hesap kimliği | Apple ile giriş / Apple + Google ile giriş (Android↔iOS geçişi için) | v1.2'de karar verilecek. PGS iOS'ta yok; platformlar arası hesap taşıma gerekiyorsa her iki tarafta ortak bir kimlik (Google ile giriş) eklenir. | v1.2 |
| 19 | Web'de oynanan skor nereye yazılır? | Yalnızca meydan okuma karşılaşmasına / sıralamaya da | Yalnızca karşılaşmaya ("Ayşe ile 1–0"). Sıralamaya ve seriye girmez, çünkü web'de hesap yok. Uygulamayı yükleyen oyuncuya karşılaşma aktarılır. Dikkat: web'de günün bulmacası tekrar tekrar denenebilir (gizli sekme), bu uygulamadaki resmî denemeden önce prova imkânı verir. Aynı açık uygulamada yeniden kurulumla da var; [02 §9](02-daily-and-competition.md#9-hile-önleme) ile birlikte ele alınacak. | M3 |
| 21 | Pratikte geçiş reklamı oyuncuyu kaçırır mı? | — | A/B testiyle ölç; D7 2 puandan fazla düşerse sıklık azalır ([10 §7.2](10-monetization-study.md#72-kpılar-ek)) | M5 sonrası |
| 25 | AdMob dışı reklam ağları (aracılık) | Yalnızca AdMob / aracılık | Birkaç bin DAU'ya kadar yalnızca AdMob (her ağ yeni KVKK aktarımı) | DAU birkaç bini geçince |
| 26 | Ödüllü reklam sunucuda nasıl doğrulanır? | İstemciye güven + sunucuda günlük sınır / AdMob sunucu tarafı doğrulama (SSV) | Şimdilik güven + sınır (açtığı şeyler sıralamayı etkilemiyor). Reklam geliri ölçülür hale gelince SSV: AdMob'un imzalı geri çağrısı sunucuda doğrulanır | Canlıdan sonra |
| 27 | Sefer ve etkinlik sonuçları sunucuda doğrulansın mı? | Güven + sınır / hamle dizisi ve güçlendirici kayıtlarıyla `engine` doğrulaması | Şimdilik güven + sınır (yalnızca jeton etkilenir: yıldız başına bir kez, etkinlikte günlük tavan). Jeton ekonomisinde istismar görülürse güçlendiricileri de içeren bir tekrar biçimi tanımlanıp sunucuda oynatılır | Sefer verisinden sonra |
