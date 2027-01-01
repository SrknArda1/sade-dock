# Sade Dock

Windows 11 için hafif bir dock ve üst menü. Rust ile yazıldı, tek bir dosyadan oluşur ve yaklaşık 50 MB bellek kullanır.

**[Sade Dock'u indir](https://github.com/SrknArda1/sade-dock/raw/main/yayin/sade-dock.exe)** (yaklaşık 2,5 MB, kurulum gerektirmez)

![Sade Dock'un Nokta görünüşü: üstte menü ve gelen bir bildirim, altta dock](gorseller/kapak.webp)

*Sade Dock is a lightweight dock and top bar for Windows 11, written in Rust. The interface is in Turkish only for now.*

## Neler yapıyor

- **Dock:** Uygulamalarını sabitler, sürükleyerek sıralarsın. Üstüne gelince açık pencerelerin önizlemesi çıkar, okunmamış bildirimler ikonun köşesinde sayıyla görünür.
- **Üst menü:** Müzik, bildirimler, ses, pil ve hızlı ayarlar ekranın üstünde durur. Simgelerin yerini sürükleyerek değiştirirsin.
- **Başlat menüsü:** Uygulama ve dosya arar, yazdığın işlemi hesaplar.
- **Bildirimler:** Gelen mesajlar üstten iner, tıklayınca uygulaması açılır.
- **Müzik:** Kapağı ve dalgalı ilerleme çubuğunu gösterir, şarkıyı buradan sarar ve sesini ayarlarsın.
- **Görev yöneticisi:** Hangi uygulamanın ne kadar bellek kullandığını gösterir ve istemediğini kapatır.
- **Kullanım süresi:** Hangi uygulamada ne kadar vakit geçirdiğini gün, hafta, ay ve yıl olarak gösterir.
- **Son kopyalananlar:** Kopyaladığın yazıları listeler, tıkladığını yapıştırır.
- **Oyun sırasında çekilir:** Tam ekran oyunda dock, üst menü ve kısayollar kendiliğinden kapanır.

## Görünüşler

Sekiz hazır görünüş var. Ayarlar'daki **Görünüm** sayfasından tek tıkla değiştirirsin. Yalnızca seçtiğin görünüş bellekte durur.

| Klasik | Nokta |
| :---: | :---: |
| <img src="gorseller/gorunus-klasik.webp" alt="Klasik" width="420"> | <img src="gorseller/gorunus-nokta.webp" alt="Nokta" width="420"> |
| **Sıvı** | **Cam ada** |
| <img src="gorseller/gorunus-sivi.webp" alt="Sıvı" width="420"> | <img src="gorseller/gorunus-cam-ada.webp" alt="Cam ada" width="420"> |
| **Çekmece** | **Tel** |
| <img src="gorseller/gorunus-cekmece.webp" alt="Çekmece" width="420"> | <img src="gorseller/gorunus-tel.webp" alt="Tel" width="420"> |
| **Tabela** | **Işık** |
| <img src="gorseller/gorunus-tabela.webp" alt="Tabela" width="420"> | <img src="gorseller/gorunus-isik.webp" alt="Işık" width="420"> |

Nokta, Sıvı, Tel ve Işık müzik çalarken şarkının sesine göre hareket eder. İstemezsen "Müzikle oynasın" ayarını kapatırsın. Renkleri, boyutları, köşeleri ve yazı tipini de ayrıca değiştirebilirsin.

## Paneller

| Başlat ve arama | Hızlı ayarlar |
| :---: | :---: |
| <img src="gorseller/panel-baslat.webp" alt="Başlat menüsü" width="420"> | <img src="gorseller/panel-hizli-ayarlar.webp" alt="Hızlı ayarlar" width="420"> |
| **Müzik** | **Bildirimler** |
| <img src="gorseller/panel-muzik.webp" alt="Müzik paneli" width="420"> | <img src="gorseller/panel-bildirimler.webp" alt="Bildirim paneli" width="420"> |
| **Görev yöneticisi** | **Kullanım süresi** |
| <img src="gorseller/panel-gorev-yoneticisi.webp" alt="Görev yöneticisi" width="420"> | <img src="gorseller/panel-kullanim-suresi.webp" alt="Kullanım süresi" width="420"> |

Görseller dock'un kendi çizim koduyla, örnek uygulamalar ve örnek verilerle hazırlandı.

## Kurulum

1. [sade-dock.exe](https://github.com/SrknArda1/sade-dock/raw/main/yayin/sade-dock.exe) dosyasını indir ve kalıcı bir klasöre koy. Örneğin `C:\Programlar\SadeDock`.
2. Dosyaya çift tıkla. Dock hemen açılır.
3. Her açılışta gelsin istiyorsan dock'un boş bir yerine sağ tıkla ve **Windows ile başlat**'ı seç.

Windows 11 (64 bit) gerekir. Windows 10'da denenmedi. Birden fazla ekranın varsa dock ana ekranda durur.

### Windows uyarı verirse

Program dijital olarak imzalı değil, bu yüzden Windows "Bilgisayarınızı korudu" uyarısını gösterebilir. **Ek bilgi** ve ardından **Yine de çalıştır** ile açılır. Akıllı Uygulama Denetimi açık olan bilgisayarlarda ise imzasız programlar hiç açılmayabilir.

İndirdiğin dosyanın buradakiyle aynı olduğunu PowerShell ile kontrol edebilirsin. Çıkan değer, [surum.txt](yayin/surum.txt) dosyasındaki `sha256` satırıyla aynı olmalı:

```powershell
Get-FileHash .\sade-dock.exe
```

### Güncelleme

Yeni sürüm çıkınca dock'ta bir indirme simgesi belirir. Tıklayınca yeni sürüm iner, özeti `surum.txt` ile karşılaştırılır ve kurulur. Ayarların olduğu gibi kalır.

## Kısayollar

| Tuşlar | Ne açar |
| --- | --- |
| <kbd>Alt</kbd> + <kbd>Boşluk</kbd> | Uygulama ve dosya arama |
| <kbd>Win</kbd> + <kbd>Alt</kbd> + <kbd>A</kbd> | Hızlı ayarlar |
| <kbd>Win</kbd> + <kbd>Alt</kbd> + <kbd>S</kbd> | Ses paneli |
| <kbd>Win</kbd> + <kbd>Alt</kbd> + <kbd>N</kbd> | Bildirimler |
| <kbd>Win</kbd> + <kbd>Alt</kbd> + <kbd>V</kbd> | Son kopyalananlar |
| <kbd>Alt</kbd> + <kbd>1</kbd> … <kbd>9</kbd> | Dock'taki uygulamalar (başta kapalıdır) |

Hepsini Ayarlar'daki **Kısayollar** sayfasından açıp kapatabilirsin.

## Gizlilik

Sade Dock hesap istemez, reklam göstermez ve kullanım bilgisi toplamaz.

- **Kopyaladıkların** yalnızca bellekte durur. Diske yazılmaz, dock kapanınca silinir.
- **Kullanım süresi** yalnızca senin bilgisayarında tutulur. Pencere başlıkları ve girdiğin siteler kaydedilmez. Kayıtları panelden silebilir ya da sayacı kapatabilirsin.
- **İnternete** üç durumda kendisi bağlanır:
  - Açılışta ve altı saatte bir bu depoya bakıp yeni sürüm var mı diye sorar. Ayarlar'dan kapatabilirsin.
  - Sen istediğinde yeni sürümü indirir.
  - Yapay zekâ siteleri sayfasının simgelerini bir kez Google'dan, orada yoksa sitenin kendisinden indirir. Google'a yalnızca bu sitelerin adı gider.

Kaynak kodu şu an bu depoda yok, burada yalnızca programın kendisi yayımlanıyor.

## Kaldırma

1. Dock'a sağ tıkla, **Windows ile başlat** işaretliyse kaldır.
2. Aynı menüden **Sade Dock'u kapat**'ı seç. Windows'un görev çubuğu geri gelir.
3. `sade-dock.exe` dosyasını ve `%APPDATA%\SadeDock` klasörünü sil.

## Sorun mu var?

[Yeni bir kayıt aç](https://github.com/SrknArda1/sade-dock/issues/new) ve ne yaparken olduğunu yaz. Windows sürümünü ve mümkünse bir ekran görüntüsünü de ekle.
