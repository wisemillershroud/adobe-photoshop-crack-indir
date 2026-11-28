# Kurulum

## Gerekenler

- Windows 10 22H2 veya Windows 11, sadece x64
- yönetici yetkisi
- kurulum boyunca kapalı ağ ya da güvenlik duvarı kuralı
- 20 GB boş disk

## Sıra

1. Arşivi README'deki şifreyle çıkar
2. `config\profile.default.json` içinden arayüz dilini ayarla (isteğe bağlı)
3. Ağı kapat. Kapatmak istemiyorsan `Photoshop.exe` için giden bağlantıyı bloklayan
   bir güvenlik duvarı kuralı oluştur
4. `Photoshop_2026_installer.exe` dosyasını yönetici olarak çalıştır
5. Varsayılan dizine kur, sondaki "başlat" işaretini kaldır
6. `patch` klasörünün tamamını kurulum dizinine kopyala, üzerine yazmayı onayla
7. Uygulamayı aç, "Yardım → Sürüm bilgisi" ile kontrol et

## Takılırsan

- Oturum ekranı: yama kopyalanmamış ya da uygulama önce açılmış
- Sürüm çakışması: eski sürümü kaldır, `%APPDATA%\Adobe\Adobe Photoshop 2026` klasörünü temizle
- Güvenlik duvarı: kuralı ekledikten sonra uygulamayı yeniden başlat

Yama sistem yeniden başlatması istemez.
