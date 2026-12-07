# Zig Projesi Geliştirme Ödevi — Issue #37590 ve #37829 Çözümleri

Bu depo, `codeberg.org/ziglang/zig` projesi üzerinde açık kaynak katkı ve hata giderme (patch) akışı kapsamında hazırlanmıştır.

---

## 1. İncelenen Sorun: Issue #37590
* **Issue:** `#37590` — *std.mem.swap takes noalias pointers, so swapping a location with itself is illegal behavior, and std.sort does it*
* **Sorunun Nedeni:** `lib/std/mem.zig` dosyasındaki `std.mem.swap` fonksiyonu `noalias` işaretçi kısıtlaması almaktadır. Ancak `std.sort` gibi algoritmalar bir elemanı kendisiyle takas etmeye (`a == b`) çalıştığında bu kısıtlama ihlal edilmekte ve `ReleaseSafe` derleme modunda hatalı davranışa yol açmaktadır.
* **Yapılan Değişiklikler (`lib/std/mem.zig` - `pub fn swap`):**
  * Fonksiyon parametrelerindeki `noalias` kısıtlamaları kaldırıldı.
  * Aynı bellek adreslerinin takas edilmesini önlemek için fonksiyon başına `if (a == b) return;` kontrolü eklendi.
* **Patch Dosyası:** `fix-mem-swap.patch`

---

## 2. İncelenen Sorun: Issue #37829
* **Issue:** `#37829` — *std.http.Client leaks the Authorization Header during Cross-Origin Redirects*
* **Sorunun Nedeni:** `lib/std/http/Client.zig` dosyasındaki `redirect` fonksiyonu, farklı bir alan adına (domain) yönlendirme yapıldığında `privileged_headers` alanını temizlemekte ancak ayrı olarak tutulan `r.headers.authorization` başlığını sıfırlamayı unutmaktadır. Bu durum kimlik doğrulama bilgisinin yönlendirilen hedefe sızmasına neden olmaktadır.
* **Yapılan Değişiklikler (`lib/std/http/Client.zig` - `redirect`):**
  * `if (!keep_privileged_headers)` bloğunun içerisine `r.headers.authorization = .omit;` satırı eklenerek yönlendirme sırasında `Authorization` başlığının temizlenmesi sağlandı.
* **Patch Dosyası:** `fix-http-auth-redirect.patch`
