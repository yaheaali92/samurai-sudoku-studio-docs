Bulmacalar ve algoritmalar

# Samuray Sudoku Stüdyosu

[العربية](../ar/public-1.0.0.md) · [English](../en/public-1.0.0.md) · Türkçe

Klasik Sudoku’da tek tahta, Samuray Sudoku’da örtüşen beş tahta. Stüdyo, iki türde de oynamayı, bulmaca üretmeyi veya içe aktarmayı ve çözüm adımlarını incelemeyi sağlar.

[Siteyi Ziyaret Et](https://samurai-sudoku-studio.pages.dev/studio/)

- **Diller** — Arapça · İngilizce · Türkçe
- **Platformlar** — Web · Android · Windows
- **Sürüm** — 1.0.0

![Oynama ve bulmaca hazırlama seçeneklerinin yer aldığı Türkçe Samuray Sudoku Stüdyosu arayüzü](https://yahyaalali.com/images/work/samurai-studio-visual/tr-home.webp)

[Telefon ekran görüntüsünü aç](https://yahyaalali.com/images/work/samurai-studio-visual/tr-home-phone.webp)

## Görsel kimlik

![Overlap](../../media/overlap-annotated.svg)

Overlap simgesinde buz mavisi dört köşe ızgarası orta tahtayla örtüşür. Kehribar ortak hücreler, beş Sudoku tahtasını tek bir Samuray bulmacasında birleştirir.

1. **Köşe tahtaları** — Dört köşe ızgarası orta ızgarayla örtüşür.
2. **Ortak hücreler** — Her hücre iki ızgaranın kurallarına uyar.

## Stüdyo arayüzleri

Oynamak için bir tahta seçin veya kendi bulmacanızı hazırlayın. Samuray’da merkez tahta her köşeyle bir kutuyu paylaşır. Ortak hücreler iki tahtanın kurallarına da uyar.

![Oyun tahtası](https://yahyaalali.com/images/work/samurai-studio-visual/tr-play.webp)

### Oyun tahtası

Rakamları girin ve çakışmaları görün. İpucu alın veya daha sonra devam etmek için ilerlemenizi kaydedin.

![Bulmaca hazırlama](https://yahyaalali.com/images/work/samurai-studio-visual/tr-prepare.webp)

### Bulmaca hazırlama

Rakamları yazın, yapıştırın veya dosya açın. Görselden okunan rakamları tahtayı kullanmadan önce denetleyip düzeltebilirsiniz.

![Yeni bulmaca üretme](https://yahyaalali.com/images/work/samurai-studio-visual/tr-create.webp)

### Yeni bulmaca üretme

Tahtayı ve zorluğu seçin. Üretilen bulmacayı oynayın, çözün veya kaydedin. Uygulama ulaşılan zorluğu gösterir.

### Bir dakikada Sudoku kuralları

Boş hücreleri 1–9 arasındaki rakamlarla doldurun. Her rakam bir satırda, sütunda ve 3×3 kutuda yalnızca bir kez yer alabilir. Samuray’da beş tahta örtüşür. Kehribar renkli her ortak hücrede iki tahtanın kurallarına da uyan tek bir değer vardır.

Ortak hücreler

![Bir dakikada Sudoku kuralları](../../media/samurai-grid-tr.svg)

Beş 9×9 tahta dört 3×3 kutuda örtüşür. Toplam 369 farklı hücre vardır.

## Eşzamanlı çözüm ve performans analizi

Birden fazla arama, aynı bulmacaya farklı hücrelerden başlar. Stüdyo, denetimden geçen ilk tamamlanmış çözümü kabul eder ve kaydı incelemenizi sağlar. Bulmacanın tek çözümü olup olmadığı ayrıca denetlenir.

### Aramalar başlar

Her deneme, ortak hücreler dahil, tahtanın tam bir kopyasında çalışır.

### Çözüm denetlenir

Çözücü tahtanın tamamlandığını ve Sudoku kurallarına uyduğunu denetler.

### Adımlar yeniden oynatılır

Bir arama seçip hangi rakamın denendiğini ve hangi seçimin geri alındığını görün.

![Arama kaydını yeniden oynatma](https://yahyaalali.com/images/work/samurai-studio-visual/tr-race.webp)

[Telefon ekran görüntüsünü aç](https://yahyaalali.com/images/work/samurai-studio-visual/tr-race-phone.webp)

### Arama kaydını yeniden oynatma

Arama bittiğinde ekranda tahta ve kaydedilen hamleler görünür.

![Çözüm ayarlarını karşılaştırma](https://yahyaalali.com/images/work/samurai-studio-visual/tr-performance.webp)

[Telefon ekran görüntüsünü aç](https://yahyaalali.com/images/work/samurai-studio-visual/tr-performance-phone.webp)

### Çözüm ayarlarını karşılaştırma

Aynı bulmacayı farklı arama işçisi sayılarıyla yineleyin. Ortanca süreyi, dağılımı ve başarılı denemeleri karşılaştırın. Daha fazla işçi çözümü uzatabilir.

### Çözücü, iş parçacığı yarışı ve performans

**Performans Analizi** aynı bulmacayı seçilen çalışan sayılarıyla tekrar çözer. Geçen sürenin ortancasını, çeyrekler arası aralığı ve başarılı ölçüm sayısını gösterir. Tarayıcı süreleri başlatma ve koordinasyonu içerir. Daha fazla çalışan daha yavaş olabilir. İlk çözümün bulunması tek çözüm kanıtı değildir.

## Teknolojiler ve katkılar

### Stüdyo nasıl çalışır

#### Flutter arayüzü

oyun, bulmaca hazırlama ve arama sonuçlarını Arapça, İngilizce ve Türkçe olarak bir araya getirir.

#### Python bulmaca motoru

tahta kurallarını denetler, bulmaca üretir, denenen sayıları ve geri alma adımlarını kaydeder.

#### Platform çalışma ortamları

Android’de Chaquopy, Windows’ta CPython aracılığıyla Python’u yerel olarak çalıştırır. Web’de motor Pyodide ile tarayıcı işçilerinde çalışır ve karşılaştırma sürelerine işçilerin hazırlanması ve koordinasyonu da dahildir.

Stüdyo çözüm adımlarını incelemeye ve aynı bulmacada arama yöntemlerini karşılaştırmaya imkân verir. Sürüm rehberi motor testlerini, Web, Android ve Windows doğrulamalarını ve ölçümlerin sınırlarını açıklar.

- [Sürüm doğrulaması ve kanıtlar](#dil-kimlik-ve-doğrulama)
- [Performans ölçüm yöntemi ve sınırları](#çözücü-iş-parçacığı-yarışı-ve-performans)
- Geliştiren [Yahya Ali Alali](https://yahyaalali.com/tr/profile/)

### Dil, kimlik ve doğrulama

Motorun **172 testi** ve Flutter statik analizi başarıyla tamamlandı. Windows taşınabilir uygulaması, gerçek telefondaki üretim Android APK’sı ve HTTPS üzerinden yayımlanan Web sürümü odaklı olarak doğrulandı. Telefon denemesi üç dili, oyunu, kaydı, JSON dışa aktarımını, üretimi, beş çalışanlı yarışı, karşılaştırmayı ve görüntü incelemesini kapsadı. Web denemesi uyarlanmış dil düzenini, kayıt ve geri yüklemeyi, çözümü, tekrar oynatmayı ve Worker karşılaştırmasını kapsadı. Windows ve Android paketleri oturum açmadan indirilerek doğrulandı.

Bir Android Samuray karşılaştırmasında 1 ve 5 çalışan için onar tekrar yapıldı. Bir çalışan için gözlenen en düşük ortanca **33,275 ms** idi. Sonuç, kullanılan bulmaca, ayarlar ve telefonla sınırlıdır.

### SHA-256

| Dağıtım paketi | SHA-256 |
| --- | --- |
| Windows taşınabilir x64 ZIP | `4dad5e82da940f51cb18424935eef13443836a2458cd28eef2a0cbca6c82e56c` |
| Android üretim ARM64 APK | `2608f82181a97cbaff9e6591487258d4c5ea030146f241ac137034178a7dc10c` |
| Web sürüm arşivi | `293adfd345013ec4d816147e7b9cfcefca0da55a72a707921e4c5ade90ab4bbd` |

## Proje bağlantıları

Stüdyo hesap veya abonelik gerektirmez. Oturumlar cihazda veya tarayıcıda kalır. Bulmacaları taşımak için dışa ve içe aktarmayı kullanın. Proje rehberinde platform gereksinimleri ve kaynak koda erişim açıklanır.

- [Siteyi Ziyaret Et](https://samurai-sudoku-studio.pages.dev/studio/)
- [Uygulamayı İndir · Android](https://drive.usercontent.google.com/download?id=1JvGXecLo9f-Q-SdSTe-UMPcuSV28EmF4&export=download&confirm=t)
- [Uygulamayı İndir · Windows](https://drive.usercontent.google.com/download?id=1WzlzjYQOFeXU4qd9bE0Rkdo1A98ljtwP&export=download&confirm=t)
- [GitHub Belgeleri](https://github.com/yaheaali92/samurai-sudoku-studio-docs/blob/main/docs/tr/public-1.0.0.md)

[Projelere dön](https://yahyaalali.com/tr/works/)

| Platform | Gereksinimler ve sürüm durumu |
| --- | --- |
| Web | Cloudflare Pages Free üzerinde yayında. Python motoru Pyodide aracılığıyla cihazda çalışır. |
| Windows | Arşivin tamamını yazılabilir bir klasöre açın ve `samurai_studio.exe` dosyasını çalıştırın. Authenticode durumu `NotSigned`. |
| Android | ARM64, en az API 24. v2 ve v3 üretim imzası. Android 10 çalıştıran Samsung SM-G965F üzerinde denendi. |

## Kullanım ve yerel kayıt

1.0.0 sürümünü web’de kullanabilir veya Android ve Windows için hesap ya da abonelik olmadan indirebilirsiniz.

Web uygulamasını açıp dosyalarını yüklemek, sürümü indirmek veya desteklendiği yerde HTTPS bağlantısından bulmaca aktarmak için internet gerekir. Android ve Windows sürümlerinde kurulumdan sonra oynama ve çözme işlemleri cihazda çalışır.

Oturumlar kullandığınız tarayıcıda veya cihazda kalır. Otomatik eşitleme yoktur. Bulmacayı taşımak için JSON gibi uyumlu bir biçimde dışa aktarın ve dosyayı diğer cihazda açın. Site verilerini silmek web kayıtlarını siler.

## Açık belgeler ve kaynak koda erişim

Herkes bu kılavuzu okuyabilir, web sürümünü deneyebilir veya yukarıdaki Windows ve Android sürümlerini indirebilir. Kaynak kodunun tamamı özel bir GitHub deposunda tutulur. Erişimi proje sahibi değerlendirir.

[Kaynak koduna erişim iste](https://yahyaalali.com/tr/contact/) · [Portföydeki proje sayfası](https://yahyaalali.com/tr/works/samurai-sudoku/)
