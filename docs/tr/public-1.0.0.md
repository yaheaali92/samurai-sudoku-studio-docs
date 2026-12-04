# Samuray Sudoku Stüdyosu

[العربية](../ar/public-1.0.0.md) · [English](../en/public-1.0.0.md) · Türkçe

Sudoku oynamak, bulmaca üretmek ve çözmek için bağımsız bir uygulama. Hızlı bir oyun başlatabilir, kendi bulmacanızı açabilir veya çözücünün hangi adımları denediğini ve nerede geri döndüğünü izleyebilirsiniz. **1.0.0** sürümü (derleme **10**) üç platformda yayımlandı.

| Platform | Erişim | Gereksinimler ve sürüm durumu |
| --- | --- | --- |
| Web | [Tarayıcıda aç](https://samurai-sudoku-studio.pages.dev/studio/) | Cloudflare Pages Free üzerinde yayında. Python motoru Pyodide aracılığıyla cihazda çalışır. |
| Windows | [Taşınabilir x64 ZIP dosyasını indir](https://drive.google.com/file/d/1WzlzjYQOFeXU4qd9bE0Rkdo1A98ljtwP/view) | Arşivin tamamını yazılabilir bir klasöre açın ve `samurai_studio.exe` dosyasını çalıştırın. Authenticode durumu `NotSigned`. |
| Android | [İmzalı ARM64 APK dosyasını indir](https://drive.google.com/file/d/1JvGXecLo9f-Q-SdSTe-UMPcuSV28EmF4/view) | ARM64, en az API 24. v2 ve v3 üretim imzası. Android 10 çalıştıran Samsung SM-G965F üzerinde denendi. |

![Stüdyonun Türkçe ana ekranı](https://yahyaalali.com/images/work/samurai-studio-visual/tr-home.webp)

*Stüdyonun Türkçe ana ekranı*

Yayımlanan 1.0.0 Web uygulamasından ekran görüntüleri. Karşılaştırma görseli belirli bir bulmaca için yapılan tek bir ölçümü gösterir.

## Oyna, öğren ve üret

Klasik Sudoku tek bir 9×9 ızgaradan oluşur. Boş hücrelere 1–9 arasındaki rakamları yazın. Her satırda, sütunda ve 3×3 kutuda her rakam bir kez yer alır. Samuray Sudoku beş 9×9 ızgaradan ve 369 ayrı hücreden oluşur. Köşe ızgaraları merkezle dört kutuda örtüşür. Ortak bir hücre tek bir değer taşır ve iki ızgaranın kurallarına uyar.

Hızlı oyun veya yeni bir bulmaca için **Sudoku oyna** bölümünü kullanın. Etkileşimli ders kuralları anlatır. Tahta, oyuncunun girişlerini verilen rakamlardan ayırır. Doğru tamamlanan bir satır, sütun veya kutu kısa süre aydınlanır. Çakışmalar hemen gösterilir. Tek çözüm doğrulandıysa hatalı rakam da işaretlenebilir. Oyunu duraklatabilir, hamleyi geri alabilir, ipucu isteyebilir veya sonra sürdürmek için kaydedebilirsiniz.

**Kendi bulmacanı oluştur** bölümünde tahta türünü ve Kolay, Orta veya Zor seviyeyi seçin. Üretici, kurallara uygun dolu bir tahtadan başlayıp tek çözümün korunduğunu doğrulayarak verilenleri çıkarır. Kolay seviyede tek adaylı hücreler yeterlidir. Orta seviyede bir birimde yalnızca tek konuma sığan adaylar da gerekir. Zor seviyede bu iki kural çözümü tamamlamaya yetmez. Sonuçta ölçülen seviye gösterilir. Süre veya düğüm bütçesi dolarsa doğrulanmış tek çözümü olan, farklı seviyedeki bir bulmaca dönebilir. Aynı tohum, ayarlar ve üretici sürümüyle tamamlanan çalışmalar yeniden üretilebilir.

![Oyun tahtası ve çakışma uyarıları](https://yahyaalali.com/images/work/samurai-studio-visual/tr-play.webp)

*Oyun tahtası ve çakışma uyarıları*

![Yeni bulmaca üretme seçenekleri](https://yahyaalali.com/images/work/samurai-studio-visual/tr-create.webp)

*Yeni bulmaca üretme seçenekleri*

## Bulmaca aç, kaydet ve dışa aktar

**Bulmaca hazırla** bölümünde rakamları yazabilir, kopyalanmış tahtayı yapıştırabilir, örnek açabilir veya TXT, CSV, JSON, görüntü ya da PDF sayfası içe aktarabilirsiniz. Dosya seçicinin seçenekleri platforma göre değişir. Tam ekran görüntüsünde tahta algılanmazsa sınırlarını seçip yeniden okutun. Samuray için beş ızgarayı da kapsayın. Algılanan rakamları inceleyip belirsiz hücreleri düzeltin ve ardından tahtayı onaylayın. OCR bazı rakamları atlayabilir veya elle düzeltme gerektirebilir.

Oturumlar cihazda veya tarayıcının site depolamasında kalır. **Kayıtlı bulmacalar** bölümünden yeniden açılabilir. Görünüme bağlı olarak TXT, CSV, JSON, görüntü, PDF ve kayıtlı arama verisi dışa aktarılabilir. Windows taşınabilir sürümü verilerini açılan klasörde tutar. Site verilerini temizlemek tarayıcıdaki kayıtları kaldırır.

![Mevcut bir bulmacayı girme yolları](https://yahyaalali.com/images/work/samurai-studio-visual/tr-prepare.webp)

*Mevcut bir bulmacayı girme yolları*

## Çözücü, iş parçacığı yarışı ve performans

| Strateji | Arama yöntemi |
| --- | --- |
| Satır sırasıyla geri izleme | Sıradaki boş hücrede geçerli değerleri dener. Çıkmazda önceki seçime döner. |
| En az seçenekli hücre (MRV) | En az yasal adayı olan boş hücreyi seçer. Geçerli değerler bit maskeleriyle takip edilir. |
| MRV ve tek aday yayılımı | Dallanmadan önce zorunlu tek adayları doldurur. Çıkmazda bu atamaları da geri alır. |

Her yerel iş parçacığı, bulmacanın tamamının ayrı bir kopyasını farklı bir başlangıç hücresinden arar. Samuray başlangıç bölgeleri beş ızgaraya dağıtılabilir. Ortak hücrelerin kuralları korunur ve arama tahtanın tamamına yayılabilir. Bağımsız doğrulamayı geçen ilk tamamlanmış çözüm kazanır. Diğer iş parçacıkları durdurulabilir. Bir çalışan, arama düğümü yürüttüğünde katılımcı sayılır. Sunulan çalışan sayıları cihaz kaynakları ve platform politikasına bağlıdır.

**Arama yarışı**, kaydedilen atamaları ve geri dönüşleri oynatır. Duraklatabilir, adım ilerletebilir ve oynatma hızını değiştirebilirsiniz. İstenen, başlatılan ve arama yaptığı gözlenen çalışanlar ayrı gösterilir. Kazanan, kayda alınan çalışmaya aittir. Windows ve Android yerel Python iş parçacıklarını kullanır. Web Workers, yerel kayıt saatiyle eşzamanlı olmayan yalıtılmış Python ortamları çalıştırır.

**Performans Analizi** aynı bulmacayı seçilen çalışan sayılarıyla tekrar çözer. Geçen sürenin ortancasını, çeyrekler arası aralığı ve başarılı ölçüm sayısını gösterir. Tarayıcı süreleri başlatma ve koordinasyonu içerir. Daha fazla çalışan daha yavaş olabilir. İlk çözümün bulunması tek çözüm kanıtı değildir.
![Kaydedilmiş arama adımlarının yeniden oynatılması](https://yahyaalali.com/images/work/samurai-studio-visual/tr-race.webp)

*Kaydedilmiş arama adımlarının yeniden oynatılması*

![Aynı bulmaca için tarayıcı işçisi sayılarının karşılaştırılması](https://yahyaalali.com/images/work/samurai-studio-visual/tr-performance.webp)

*Aynı bulmaca için tarayıcı işçisi sayılarının karşılaştırılması*


```mermaid
flowchart LR
  UI["Flutter arayüzü"] --> Bridge["Platform köprüsü"]
  Bridge --> Win["Windows · CPython işlemi"]
  Bridge --> Droid["Android · Chaquopy"]
  Bridge --> Web["Web · Pyodide Workers"]
  Win --> Engine["Ortak Python motoru"]
  Droid --> Engine
  Web --> Engine
  Engine --> Results["Doğrulama, üretim, çözüm ve kayıt"]
```

Windows, yerel bir CPython süreciyle iletişim kurar. Android, gömülü Python motorunu Flutter platform kanalıyla çağırır. Web, çalışma zamanını ve Worker dosyalarını uygulamayla birlikte sunar. Web çalışması için gereken Python modülleri tarayıcıya teslim edilir.

## Dil, kimlik ve doğrulama

Küre simgesiyle Türkçe, Arapça ve İngilizce arasında geçiş yapın. Arapça arayüz sağdan sola düzenlenir. Uygulama üç dilde de 0–9 Batı rakamlarını ve sahibinin izniyle Times New Roman Regular ve Bold yazı tiplerini kullanır. Sistem dosya pencereleri cihazın dilini izler.

**Overlap** simgesi, gece tonunda bir zemin üzerinde kehribar merkeze örtüşen buz mavisi dört köşe ızgarasını gösterir. Örtüşmeler ortak Sudoku hücrelerini temsil eder. Onaylı renkler Midnight `#092A38`, Ice `#81C7DC` ve Amber `#FFD082`.

Motorun **172 testi** ve Flutter statik analizi başarıyla tamamlandı. Windows taşınabilir uygulaması, gerçek telefondaki üretim Android APK’sı ve HTTPS üzerinden yayımlanan Web sürümü odaklı olarak doğrulandı. Telefon denemesi üç dili, oyunu, kaydı, JSON dışa aktarımını, üretimi, beş çalışanlı yarışı, karşılaştırmayı ve görüntü incelemesini kapsadı. Web denemesi uyarlanmış dil düzenini, kayıt ve geri yüklemeyi, çözümü, tekrar oynatmayı ve Worker karşılaştırmasını kapsadı. Windows ve Android paketleri oturum açmadan indirilerek doğrulandı.

Bir Android Samuray karşılaştırmasında 1 ve 5 çalışan için onar tekrar yapıldı. Bir çalışan için gözlenen en düşük ortanca **33,275 ms** idi. Sonuç, kullanılan bulmaca, ayarlar ve telefonla sınırlıdır.

### SHA-256

| Dağıtım paketi | SHA-256 |
| --- | --- |
| Windows taşınabilir x64 ZIP | `4dad5e82da940f51cb18424935eef13443836a2458cd28eef2a0cbca6c82e56c` |
| Android üretim ARM64 APK | `2608f82181a97cbaff9e6591487258d4c5ea030146f241ac137034178a7dc10c` |
| Web sürüm arşivi | `293adfd345013ec4d816147e7b9cfcefca0da55a72a707921e4c5ade90ab4bbd` |

## Kullanım ve yerel kayıt

1.0.0 sürümünü web’de kullanabilir veya Android ve Windows için hesap ya da abonelik olmadan indirebilirsiniz.

Web uygulamasını açıp dosyalarını yüklemek, sürümü indirmek veya desteklendiği yerde HTTPS bağlantısından bulmaca aktarmak için internet gerekir. Android ve Windows sürümlerinde kurulumdan sonra oynama ve çözme işlemleri cihazda çalışır.

Oturumlar kullandığınız tarayıcıda veya cihazda kalır. Otomatik eşitleme yoktur. Bulmacayı taşımak için JSON gibi uyumlu bir biçimde dışa aktarın ve dosyayı diğer cihazda açın. Site verilerini silmek web kayıtlarını siler.

## Açık belgeler ve kaynak koda erişim

Herkes bu kılavuzu okuyabilir, web sürümünü deneyebilir veya yukarıdaki Windows ve Android sürümlerini indirebilir. Kaynak kodunun tamamı özel bir GitHub deposunda tutulur. Erişimi proje sahibi değerlendirir.

[Kaynak koduna erişim iste](https://yahyaalali.com/tr/contact/) · [Portföydeki proje sayfası](https://yahyaalali.com/tr/works/samurai-sudoku/)
