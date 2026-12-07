# Zig Projesi Geliştirme Ödevi — Issue #37590 Çözümü

Bu depo, `codeberg.org/ziglang/zig` projesi üzerinde açık kaynak katkı ve hata giderme (patch) akışı kapsamında hazırlanmıştır.

## İncelenen Sorun
* **Issue:** `#37590` — *std.mem.swap takes noalias pointers, so swapping a location with itself is illegal behavior, and std.sort does it*
* **Sorunun Nedeni:** `lib/std/mem.zig` dosyasındaki `std.mem.swap` fonksiyonu `noalias` işaretçi kısıtlaması almaktadır. Ancak `std.sort` gibi algoritmalar bir elemanı kendisiyle takas etmeye (`a == b`) çalıştığında bu kısıtlama ihlal edilmekte ve `ReleaseSafe` derleme modunda hatalı davranışa yol açmaktadır.

## Yapılan Değişiklikler
* **Düzenlenen Dosya:** `lib/std/mem.zig` (`pub fn swap`)
  * Fonksiyon parametrelerindeki `noalias` kısıtlamaları kaldırıldı.
  * Aynı bellek adreslerinin takas edilmesini önlemek için fonksiyon başına `if (a == b) return;` kontrolü eklendi.
* **Patch Dosyası:** Yapılan değişikliğin yama çıktısı `fix-mem-swap.patch` dosyası olarak depoya eklendi.
