# Noel Ağacı — çalışma notları

Bu notlar, claude.ai sohbetinde yapılan işi Claude Code'da devam ettirmek için yazıldı.

## Proje

- Tek dosyalık sayfa: `public/index.html`. ASCII karakterlerle çizilen, dönen 3D Noel ağacı.
- Şarkı dosyanın içine base64 olarak gömülü (`<script id="song-data">`, dosyanın ~1,4 MB'ı). Dışarıdan hiçbir şey yüklemiyor.
- Çizim WebGL ile yapılıyor; WebGL yoksa canvas 2D'ye geçiyor.

## Bu turda yapılanlar (gotik / bordo tema)

1. **Şeritler:** biri koyu bordo `[88, 8, 30]` (parlama 0.2, pembe görünmesin diye düşük), diğeri antika altın ve koyu antrasit çizgili.
2. **Süsler:** ağırlıkla bordo; yanında füme cam, antika altın ve eski gümüş. Renkler `PAL` içinde: `burgundy`, `obsidian`, `antique`, `silver`, `emerald`.
3. **Hediyeler:** bordo, füme, zümrüt, antika altın, gümüş tonlarına çekildi.
4. **"Boşluk" düzeltmesi:** gölgedeki yapraklar ve koyu süsler neredeyse siyaha düşüp delik gibi görünüyordu. Ana döngüde, `if (b > 1.3) b = 1.3;` satırının hemen öncesine bir parlaklık alt sınırı eklendi:
   - yapraklar: yeşil kanal en az ~64 olacak şekilde parlatılıyor,
   - şerit, süs, hediye: `b` en az 0.65.
   Ağaç içindeki siyah görünen hücreler ~%13'ten %1'in altına indi.
5. **Giriş ekranı ("Başlamak için dokun"):** yıldız yerine bordo kareli (gingham) bir ASCII fiyonk. `#bow` içine küçük bir script ile çiziliyor (maske dizisi `M`; `L` kulaklar, `K` düğüm, `T` kuyruklar, küçük harf = kenar). Arka planda bordo parıltı, yazılar krem rengi ve bordo ışıltılı, süs çizgisi antika altın. Ses düğmesi de bordo.

Önceki (renkli) sürüm git geçmişinde duruyor.

## Sıradaki işler

- [x] **QR linki, adı görünmeden:** `pages.dev` bazı internet sağlayıcılarında Türkiye'de engelli olduğu için Cloudflare **Worker** (`workers.dev`) kullanılıyor. Ayar dosyası: `wrangler.jsonc` (Worker adı `christmas-tree`, dosyalar `public/` klasöründen sunuluyor). Hesabın workers.dev alt alan adı nötr bir isimle değiştirilmeli; adres `christmas-tree.<alt-alan-adi>.workers.dev` olur.
  - QR'ı statik (düz) QR üreten bir yerden, doğrudan workers.dev adresiyle oluştur.
- [ ] `<head>` içine `<meta name="robots" content="noindex">` ekle (sayfa gizli kalsın).
- [ ] Sekme gizlenince müziği durdur (`visibilitychange` ile `ac.suspend()` / `ac.resume()`).
- [ ] İsteğe bağlı: giriş ekranına "Mutlu Yıllar" gibi bir başlık.
- [ ] İsteğe bağlı: depoyu private yap (Cloudflare yine okuyabilir).
