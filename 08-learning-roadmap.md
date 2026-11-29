# 08 · Öğrenme yol haritası

Programlama biliyorsun ama mobil geliştirmede yenisin. Bu yüzden öğrenme, ayrı bir kurs olarak değil **her kilometre taşının gerektirdiği kadar** ilerler. Her konunun yanında "bunu bitirince şunu yapabiliyor olmalısın" hedefi var.

Ana kaynaklar: [dart.dev](https://dart.dev), [docs.flutter.dev](https://docs.flutter.dev), [Flutter codelab'leri](https://docs.flutter.dev/codelabs), [Spring Boot](https://spring.io/projects/spring-boot), [Play Console Yardım](https://support.google.com/googleplay/android-developer).

## M0 — Kurulum ve Dart (1. hafta)
| Konu | Hedef |
|---|---|
| Flutter SDK, Android Studio, Android emülatörü, `flutter doctor` | Boş bir uygulamayı emülatörde ve kendi telefonunda (USB hata ayıklama) çalıştırabilmek |
| Dart dili: null safety, sınıflar, `sealed` sınıflar, `enum`, koleksiyonlar, `async/await` | `core` paketini yazabilmek |
| Dart paketleri ve `pubspec.yaml`, `dart test` | Testleriyle birlikte bağımsız bir paket |
| Bit işlemleri ve 32-bit tamsayı aritmetiği | Mulberry32'yi doğru uygulamak |

## M1 — Flutter temelleri (2–3. hafta)
| Konu | Hedef |
|---|---|
| Widget ağacı, `StatelessWidget` / `StatefulWidget`, layout (`Row`, `Column`, `Stack`, `GridView`) | Tahtayı çizmek |
| Jestler (`GestureDetector`, kaydırma) | Kaydırma ile hamle yapmak |
| Animasyonlar: implicit animasyonlar, `AnimationController`, `Tween` | Kayma, pop ve belirme animasyonları |
| State yönetimi: `ChangeNotifier` (Riverpod gerekmedi) | Motor durumunu UI'dan ayırmak |
| Hot reload, DevTools, performans görünümü | 60 fps'te takılmadan oynatmak |
| Release modda derlenmiş APK'yı telefona yüklemek | Arkadaşlarına prototipi denetebilmek |

## M2 — Backend ve online (4–5. hafta)
| Konu | Hedef |
|---|---|
| Flutter'da HTTP istemcisi (`dio`), JSON modelleri, JWT'yi güvenli saklama ve yenileme | Uygulamanın Spring API'siyle konuşması |
| `dart compile exe`, Docker çok aşamalı build, Java'dan `ProcessBuilder` ile çağırma | Dart motorunun sunucuda doğrulama ve bulmaca üretimi yapması |
| Google ile giriş: Android Credential Manager (istemci) + ID token doğrulama (Spring) | Anonim hesabı Google hesabına bağlamak |
| Play Integrity API: istemcide token almak, sunucuda doğrulamak | Değiştirilmiş istemcileri ayırt etmek |
| Docker Compose, Caddy, PostgreSQL yedekleme, Redis sorted set | staging ve prod ortamlarını kendi sunucunda ayağa kaldırmak, hızlı sıralama |
| Hata ve yeniden deneme stratejileri | Çevrimdışıyken gönderimi sıraya almak |

Spring tarafını zaten bildiğin için bu aşamada yeni olan şeyler: mobil istemcinin sunucuyla konuşması, Google'ın mobil kimlik/güvenlik servisleri ve Dart programını Java'dan çağırmak.

## M3 — Platform entegrasyonları (6. hafta)
| Konu | Hedef |
|---|---|
| Android App Links, `assetlinks.json`, Flutter deep link yönlendirme (`go_router`) | Meydan okuma linkinin uygulamayı açması |
| Play Install Referrer | Yükleme sonrası meydan okumayı açmak |
| Yerelleştirme (ARB, `intl`) | TR/EN |
| Matomo'yu mobil uygulamadan kullanmak (`matomo_tracker`), `sentry_flutter` → GlitchTip | Event ve çökme takibi, kendi sunucularında |
| Platform kanalı (Kotlin): `VibrationEffect.Composition` | Zengin haptik desenleri ([04 §3](04-art-audio.md#3-titreşim-haptik-tasarımı)) |
| Android'e özel: `AndroidManifest.xml`, izinler, adaptive icon, splash | Uygulamanın "gerçek" görünmesi |

## M4–M5 — Yayın (7–9. hafta)
| Konu | Hedef |
|---|---|
| Uygulama imzalama: upload key, Play App Signing | İmzalı **AAB** üretmek |
| Sürümleme (`versionCode` / `versionName`) | Güncelleme yayınlayabilmek |
| Play Console: mağaza sayfası, içerik derecelendirmesi, Veri güvenliği formu, gizlilik politikası | İncelemeden geçmek |
| Test kanalları: dahili → kapalı → production | 12 testçi / 14 gün sürecini yönetmek |
| Android vitals, ANR, çökme raporları | Yayın sonrası sağlığı izlemek |

## v1.2 — iOS
| Konu | Hedef |
|---|---|
| Xcode, iOS simülatörü, CocoaPods / Swift Package Manager | Uygulamayı iOS'ta çalıştırmak (M1'den itibaren ara ara denenir) |
| Apple Developer Program, sertifikalar, provisioning profilleri, bundle ID | İmzalı build |
| App Store Connect, TestFlight | Beta dağıtımı |
| Universal Links (`apple-app-site-association`) | Meydan okuma linki iOS'ta |
| App Store İnceleme Kuralları, gizlilik etiketleri, Apple ile giriş şartı | İncelemeden geçmek |

**İpucu:** M1'den itibaren her hafta bir kez iOS simülatöründe de çalıştır. Platform farkları erken çıkar, v1.2 sürprizsiz geçer.
