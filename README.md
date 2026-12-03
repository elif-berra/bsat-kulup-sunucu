# Bilişim Kulübü Sunucusu

**Ad Soyad:** Elif Berra Bozkurt 
**Port:** 8072

## Yapılan Adımlar

- **Adım 1:** Sistemin bellek, disk, işlemci çekirdek sayısı ve ağ arayüzü bilgilerini komutlarla inceleyip `1-makine.txt` dosyasına kaydettim.
- **Adım 2:** `kulup` grubunu oluşturup kendi kullanıcımı gruba ekledim; `/srv/kulup` klasörünü açıp sahiplik ve `775` izinlerini ayarladım.
- **Adım 3:** Nginx web sunucusunu kurdum, yapılandırma dosyasından portu `8072` ve kök dizini `/srv/kulup` olarak değiştirip servisi etkinleştirdim.
- **Adım 4:** Duyuruları tutan `duyurular.txt` dosyasını ve bunları HTML sayfasına dönüştüren `duyuru.sh` betiğini yazdım; betiğin 5 dakikada bir çalışması için `cron` görevi ekledim.
- **Adım 5:** `ss` ve `curl` komutlarıyla `8072` portunun dinlendiğini ve `200 OK` yanıtı döndüğünü doğrulayıp sayfayı tarayıcıda görüntüledim.
- **Adım 6:** Başarılı (`200`) ve bulunamayan (`404`) sayfa istekleri oluşturup Nginx erişim günlüklerinin (`access.log`) son satırlarını kaydettim.
- **Adım 7:** `/srv/kulup` klasörünü tarih damgalı `.tar.gz` arşivi olarak `~/yedek` klasörüne yedekledim ve arşiv içeriğini açmadan listeledim.

## Yapay Zekâ Kullanımı

WSL/Ubuntu kurulum adımlarında, komutların ne işe yaradığını anlamada, Nginx ayar dosyasını düzenlerken karşılaştığım noktalarda ve adımların sırasını doğrulamada rehberlik amacıyla yapay zekâdan yararlandım.
