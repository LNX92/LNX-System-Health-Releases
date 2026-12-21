# LNX System Health

Windows 10 ve 11 için bilgisayar bakım uygulaması: hız, temizlik, güncellemeler, sağlık ve güvenlik. Bu depoda yalnız kurulum dosyaları durur; uygulama yeni sürümleri buradan denetler.

**[Son sürümü indir](https://github.com/LNX92/LNX-System-Health-Releases/releases/latest)**

Her sürümün notlarında dosyanın SHA-256 değeri yazar. Uygulama, indirdiği kurulum dosyasını GitHub'daki özetle karşılaştırmadan çalıştırmaz.

## Ne yapar

Bir teknisyen gibi çalışır:

- **Önce ölçer:** her kontrol salt okunurdur; bulgular kanıtıyla ve önem sırasıyla gösterilir
- **Dört alan:** kararlılık, hız, temizlik, güncellemeler ve güvenlik; tek bir sağlık puanı
- **Önerir, sen seçersin:** güvenli adımlar önerilir, geri kalanı sen işaretlersin; geri alınamayan adım ayrıca onay ister
- **Korur:** değişiklikten önce geri yükleme noktası ve önce-yaz günlüğü; her adım Geçmiş sayfasından geri alınabilir
- **Doğrular:** uygulamadan sonra yeniden ölçer, önceki ve sonraki hâli yan yana gösterir
- **Güncellemeler:** yeni sürümü altı saatte bir denetler, siz tıklayınca kurar; ayarlardan kapatılabilir

Kayıt defteri temizliği, "RAM hızlandırma", toplu hizmet kapatma, Defender/Windows Update/UAC'yi kapatma gibi işler bilerek yoktur.

## Sınırlar

Değişiklik yapmak yönetici izni ister. Standart hesapta program salt okunur çalışır ve yalnız bulguları gösterir.

## Gereksinimler

Windows 10 (1809 ve sonrası) veya 11, 64 bit. Kurulum yönetici izni ister. Dosyalar imzalı değildir; SmartScreen ilk açılışta uyarabilir.
