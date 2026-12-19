**Video Bağlantısı:** https://youtu.be/0LZKcCXk2jo

(YouTube videoyu otomatik olarak düşük çözünürlükte açabilir. Video ayarlarından çözünürlük yükseltilebilir. Bu video projenin vize aşamasındaki sürümüne aittir.)

# Masal Atlası

**Geleneksel Türk Masallarını Keşfetmeye ve Analiz Etmeye Yönelik Etkileşimli Web Sitesi**

## Proje Hakkında

Masal Atlası, Anadolu'nun geleneksel masallarını dijital ortamda bir araya getiren etkileşimli bir web sitesi projesidir.

Proje, kullanıcıların masalları keşfetmesini, okumasını, masallar arasında kolayca gezinmesini, masalların sözcük dünyasını incelemesini ve karşılaştıkları kelimelerin anlamlarına ulaşmasını amaçlamaktadır.

Görsel tasarımında geleneksel Türk minyatür sanatı, tezhip motifleri ve eski masal kitaplarının estetiğinden ilham alınmıştır.

Projenin geliştirilme sürecinde HTML, CSS ve JavaScript ile oluşturulan web sitesine Python tabanlı metin analizi ve veri görselleştirme çalışmaları entegre edilmiştir. Ayrıca ortak navigasyon sistemi geliştirilmiş ve Türk Dil Kurumu sözlük servisi kullanılarak etkileşimli bir masal sözlüğü oluşturulmuştur.

Böylece Masal Atlası, dijital bir masal arşivinin yanı sıra geleneksel Türk masallarının dilsel özelliklerinin ve sözcük dünyasının keşfedilebildiği etkileşimli bir platforma dönüştürülmüştür.

## Projenin Özellikleri

### Masal Keşfi ve Okuma Deneyimi

- 12 geleneksel Türk masalından oluşan içerik koleksiyonu
- Masal kartları aracılığıyla içerik keşfi
- Masal isimlerine göre arama ve filtreleme
- Masallara özel okuma ekranı
- Önceki ve sonraki masala geçiş
- Yazı boyutunu büyütme ve küçültme
- Masallara eşlik eden illüstrasyonlar
- Mobil ve tablet ekranlarına uyumlu tasarım
- Tezhip motifleriyle oluşturulmuş dekoratif arayüz

### Navigasyon ve Sayfa Yönetimi

- Tüm sayfa görünümlerinde kullanılan ortak navigasyon menüsü
- Dört ana içerik bölümü arasında geçiş
- Aktif sayfanın navigasyon menüsünde görsel olarak belirtilmesi
- JavaScript tabanlı dinamik sayfa yönetimi
- URL hash yapısı ile sayfalar arasında gezinme
- Tarayıcının geri ve ileri gezinme işlevleriyle uyumlu sayfa geçişleri
- Sayfa tamamen yeniden yüklenmeden içerikler arasında geçiş
- Okuma ekranından masalların dizinine geri dönme

### Metin Analizi ve Veri Görselleştirme

- Masalların toplam kelime sayılarının karşılaştırılması
- Benzersiz kelime sayılarının hesaplanması
- Kelime çeşitliliği oranlarının incelenmesi
- Genel ve masallara özgü kelime sıklığı analizi
- Kelime bulutları ile sözcüklerin görselleştirilmesi
- Masallar arası benzerlik analizi
- TF-IDF yöntemiyle masallara özgü anahtar kelimelerin belirlenmesi
- Masal seçimine göre dinamik olarak güncellenen etkileşimli analiz paneli

### Masal Sözlüğü ve API Entegrasyonu

- Türk Dil Kurumu (TDK) sözlük servisi entegrasyonu
- Kullanıcının girdiği kelimenin anlamının sorgulanması
- Kelimenin farklı anlamlarının listelenmesi
- Sözlük servisinden gelen sözcük türü ve anlam bilgilerinin görüntülenmesi
- Türkçe karakterlere uyumlu kelime arama
- Enter tuşu veya arama butonu ile sorgulama
- Veri yüklenirken kullanıcıya bilgilendirme mesajı gösterilmesi
- Bulunamayan kelimeler için kullanıcıya geri bildirim verilmesi
- API bağlantı hatalarının ve zaman aşımının yönetilmesi
- Arama kutusu temizlendiğinde sonuçların otomatik olarak gizlenmesi
- Sayfa değişikliklerinde sözlük alanının sıfırlanması
- Geçersiz hale gelen önceki arama yanıtlarının ekranda gösterilmesinin engellenmesi

## Kullanılan Teknolojiler

- **HTML5:** Web sitesinin yapısal içeriği, navigasyon menüsü, masal kartları, okuma ekranları, metin analizi ve sözlük bölümleri.

- **CSS3:** Renk paleti, tipografi, kart tasarımları, tezhip süslemeleri, navigasyon menüsü, analiz panelleri, sözlük arayüzü ve responsive düzen.

- **JavaScript:** Masal seçimi, arama, sayfa yönetimi, URL hash kontrolü, yazı boyutu kontrolleri, CSV verilerinin okunması, API sorguları ve dinamik içerik yönetimi.

- **Python:** Masal metinlerinin temizlenmesi, işlenmesi, analiz edilmesi ve görselleştirilmesi.

- **Google Colab:** Python kodlarının geliştirilmesi, çalıştırılması ve analiz sonuçlarının oluşturulması.

- **CSV:** Analiz sonucunda elde edilen verilerin saklanması ve web sitesine aktarılması.

- **TDK Sözlük API:** Kullanıcı tarafından aranan Türkçe kelimelerin anlamlarının elde edilmesi.

- **Fetch API:** CSV dosyalarının okunması ve harici sözlük servisine HTTP isteklerinin gönderilmesi.

- **JSON:** Sözlük servisinden gelen verilerin JavaScript ile işlenmesi.

- **GitHub ve GitHub Pages:** Proje dosyalarının saklanması, sürüm kontrolü ve web sitesinin çevrim içi yayınlanması.

## Dosya Yapısı

```text
Masal-Atlas-
├── index.html
├── style.css
├── script.js
├── README.md
├── 86230016_LatifeBeyzaYılmaz_vize.pdf
├── latex-kaynak/
└── metin-analizi/
    ├── Masal_Atlasi_Metin_Analizi.ipynb
    ├── analiz_sonuclari/
    │   ├── genel_kelime_sikligi.csv
    │   ├── masal_anahtar_kelimeleri.csv
    │   ├── masal_benzerlik_matrisi.csv
    │   ├── masal_istatistikleri.csv
    │   └── masallara_ozgu_kelime_sikligi.csv
    ├── grafikler/
    └── kelime_bulutlari/
```

- **index.html:** Web sitesinin HTML yapısını ve tüm içerik bölümlerini içerir.
- **style.css:** Harici CSS dosyasıdır. Tüm görsel tasarım ve responsive kurallar burada yer alır.
- **script.js:** Harici JavaScript dosyasıdır. Etkileşimli özellikleri, sayfa geçişlerini, analiz verilerinin görüntülenmesini ve API işlemlerini yönetir.
- **README.md:** Projenin açıklamasını, teknik özelliklerini ve kullanım bilgilerini içerir.
- **86230016_LatifeBeyzaYılmaz_vize.pdf:** Vize proje raporudur.
- **latex-kaynak/:** Vize raporunun LaTeX kaynak dosyalarını ve görsellerini içerir.
- **metin-analizi/:** Python tabanlı metin analizi çalışmalarını ve analiz çıktılarını içerir.
- **Masal_Atlasi_Metin_Analizi.ipynb:** Google Colab üzerinde hazırlanan Python analiz not defteridir.
- **analiz_sonuclari/:** Metin analizi sonucunda elde edilen CSV dosyalarını içerir.
- **grafikler/:** Analiz sonuçlarının grafiksel görselleştirmelerini içerir.
- **kelime_bulutlari/:** 12 masal için ayrı ayrı oluşturulan kelime bulutu görsellerini içerir.

## External CSS ve JavaScript Yapılandırması

Projenin ilk sürümünde HTML, CSS ve JavaScript kodları tek bir index.html dosyasında bulunmaktaydı.

Yeni düzenlemede kodlar üç ayrı dosyaya ayrılmıştır:

1. HTML içindeki `<style>` bölümünde bulunan CSS kuralları style.css dosyasına taşınmıştır.
2. HTML içindeki `<script>` bölümünde bulunan JavaScript kodları script.js dosyasına taşınmıştır.
3. Harici dosyalar HTML belgesine aşağıdaki bağlantılarla dahil edilmiştir.

CSS bağlantısı:

```html
<link rel="stylesheet" href="style.css">
```

JavaScript bağlantısı:

```html
<script src="script.js"></script>
```

Bu yapılandırmayla HTML, CSS ve JavaScript kodlarının birbirinden bağımsız şekilde düzenlenebilmesi ve bakımının kolaylaştırılması amaçlanmıştır.

## Ortak Navigasyon ve Sayfa Geçiş Sistemi

Projenin geliştirilme sürecinde, kullanıcıların farklı içeriklere daha kolay ulaşabilmesi amacıyla ortak bir navigasyon sistemi oluşturulmuştur.

Web sitesi dört ana içerik bölümünden oluşmaktadır:

| Sayfa | İçerik |
|---|---|
| Ana Sayfa | Projenin tanıtımı ve keşif deneyiminin başlangıcı |
| Masallar | Masalların dizini, arama alanı ve masal kartları |
| Masalların İzinde | Python tabanlı metin analizi ve etkileşimli veri görselleştirmeleri |
| Masal Sözlüğü | TDK sözlük servisi üzerinden kelime anlamlarının sorgulanması |

### Dinamik Sayfa Yönetimi

Web sitesinin mevcut tek HTML dosyasından oluşan yapısı korunarak JavaScript aracılığıyla farklı sayfa görünümleri oluşturulmuştur.

Kullanıcı navigasyon menüsünden bir sayfa seçtiğinde ilgili içerik bölümü görünür hale getirilmekte, diğer içerik bölümleri ise gizlenmektedir.

Bu işlemler JavaScript ile oluşturulan `sayfaGoster()` fonksiyonu üzerinden yönetilmektedir.

Ayrıca aktif sayfanın navigasyon menüsünde farklı bir renk ve alt çizgi ile belirtilmesi sağlanmıştır.

Masal okuma ekranı da bu sisteme dahil edilmiş, kullanıcının masal okurken ortak navigasyon menüsüne erişmeye devam edebilmesi sağlanmıştır.

### URL Hash Yapısı

Sayfalar arasındaki geçişlerin tarayıcı adresiyle ilişkilendirilebilmesi amacıyla URL hash yapısı kullanılmıştır.

- Ana Sayfa: `#ana-sayfa`
- Masallar: `#masallar`
- Masalların İzinde: `#masal-analizi`
- Masal Sözlüğü: `#masal-sozlugu`

JavaScript içerisinde `window.location.hash` kullanılarak adres bilgisi kontrol edilmekte ve ilgili içerik görüntülenmektedir.

`hashchange` olayı aracılığıyla adres değişiklikleri takip edilmektedir. Böylece tarayıcının geri ve ileri gezinme işlevleri de sayfa geçiş sistemine dahil edilmiştir.

Bu yapı sayesinde tek HTML belgesi üzerinden, sayfanın tamamen yeniden yüklenmesine ihtiyaç duyulmadan farklı içeriklere erişilebilmektedir.

## Python ile Metin Analizi

Projenin geliştirilme sürecinde Masal Atlası'nda yer alan 12 geleneksel Türk masalı, Google Colab ortamında Python kullanılarak analiz edilmiştir.

Bu çalışmanın amacı, masalların yalnızca anlatısal içeriklerini değil, sözcük kullanımlarını, dilsel özelliklerini ve birbirleriyle olan benzerliklerini de incelemektir.

### 1. Verilerin Hazırlanması ve Metinlerin Temizlenmesi

Masal metinleri analiz edilebilir bir veri yapısına aktarılmıştır. Metinler temizlenmiş, kelimelerine ayrılmış ve Türkçe durak kelimeleri filtrelenmiştir.

Bu işlemle analizlerde masalların içeriğini daha belirgin şekilde yansıtan sözcüklerin öne çıkarılması amaçlanmıştır.

### 2. Kelime Sayısı ve Kelime Çeşitliliği Analizi

Her masal için toplam kelime sayısı, filtreleme sonrası kelime sayısı, benzersiz kelime sayısı ve kelime çeşitliliği oranı hesaplanmıştır.

Kelime çeşitliliği, durak kelimeleri filtrelendikten sonra kalan benzersiz kelime sayısının filtrelenmiş toplam kelime sayısına oranlanmasıyla elde edilmiştir.

Bu analiz sayesinde masalların uzunlukları ve sözcük çeşitlilikleri karşılaştırılabilmektedir.

### 3. Kelime Sıklığı Analizi

Masal koleksiyonunda genel olarak en sık kullanılan kelimeler ve her masala özgü kelime sıklıkları incelenmiştir.

Elde edilen veriler grafikler aracılığıyla görselleştirilmiştir.

### 4. Kelime Bulutları

Masallarda öne çıkan sözcüklerin görsel olarak keşfedilebilmesi için kelime bulutları oluşturulmuştur.

Her masal için ayrı bir kelime bulutu hazırlanmış ve görselleştirmelerde Masal Atlası'nın mevcut renk paleti kullanılarak görsel bütünlük korunmuştur.

### 5. Masallar Arası Benzerlik Analizi

Masalların sözcük kullanımları arasındaki benzerlikler incelenmiş ve elde edilen sonuçlar benzerlik matrisi aracılığıyla görselleştirilmiştir.

Bu çalışma, masallar arasındaki dilsel yakınlıkların karşılaştırılmasına olanak sağlamaktadır.

### 6. TF-IDF ile Anahtar Kelime Analizi

TF-IDF (Term Frequency – Inverse Document Frequency) yöntemi kullanılarak her masalı diğer masallardan ayıran karakteristik kelimeler belirlenmiştir.

Her masal için en yüksek TF-IDF skoruna sahip 10 anahtar kelime elde edilmiştir.

Bu yöntem sayesinde yalnızca sık kullanılan kelimeler değil, ilgili masal açısından ayırt edici olan sözcükler de incelenebilmektedir.

### 7. Analiz Sonuçlarının Dışa Aktarılması

Python ile elde edilen analiz sonuçları CSV formatında, grafikler ve kelime bulutları ise görsel dosyalar halinde kaydedilmiştir.

Analiz sürecinin yeniden incelenebilmesi amacıyla Google Colab üzerinde hazırlanan .ipynb dosyası da proje deposuna eklenmiştir.

## Metin Analizinin Web Sitesine Entegrasyonu

Python ile gerçekleştirilen metin analizi çalışmalarının yalnızca Google Colab ortamında kalmaması ve kullanıcılar tarafından da keşfedilebilmesi amacıyla analiz sonuçları web sitesine entegre edilmiştir.

Web sitesinde oluşturulan **Masalların İzinde** sayfasında genel analiz sonuçları, grafikler ve masallara ilişkin görselleştirmeler sunulmaktadır.

### Bir Masalın İzinde

Kullanıcıların masalları bireysel olarak inceleyebilmesi amacıyla “Bir Masalın İzinde” adlı etkileşimli analiz bölümü oluşturulmuştur.

Kullanıcı, seçim menüsünden 12 masaldan herhangi birini seçerek aşağıdaki verilere ulaşabilmektedir:

- Toplam kelime sayısı
- Benzersiz kelime sayısı
- Kelime çeşitliliği oranı
- Masala özgü 10 anahtar kelime
- Masala ait kelime bulutu

JavaScript aracılığıyla CSV dosyalarındaki analiz verileri okunmakta ve kullanıcının seçtiği masala göre ilgili içerikler dinamik olarak güncellenmektedir.

Bu bölüm sayesinde kullanıcılar masalları yalnızca okumakla kalmayıp masalların sözcük dünyalarını da etkileşimli olarak keşfedebilmektedir.

## Masal Sözlüğü ve TDK API Entegrasyonu

Masal Atlası'nın geleneksel Türk masallarını keşfetme deneyimini zenginleştirmek amacıyla projeye “Masal Sözlüğü” adlı yeni bir içerik bölümü eklenmiştir.

Geleneksel masallarda günümüzde daha az kullanılan veya anlamı bilinmeyen kelimelerle karşılaşılabilmektedir. Masal Sözlüğü, kullanıcıların bu kelimelerin anlamlarına web sitesi içerisinden ulaşabilmesini amaçlamaktadır.

### API Servisinin Kullanımı

Sözlük bölümünde Türk Dil Kurumunun çevrim içi sözlük servisinden yararlanılmıştır.

Kullanılan servis adresi:

```text
https://sozluk.gov.tr/gts?ara=kelime
```

Veri kaynağı: [Türk Dil Kurumu Güncel Türkçe Sözlük](https://sozluk.gov.tr/)

JavaScript Fetch API aracılığıyla kullanıcının aradığı kelime sözlük servisine gönderilmekte ve servisten dönen JSON verileri işlenerek web sitesinde görüntülenmektedir.

### Sözlük Arama Süreci

1. Kullanıcı arama kutusuna anlamını öğrenmek istediği kelimeyi yazar.
2. Anlamını Bul butonuna tıklar veya Enter tuşuna basar.
3. Girilen kelime temizlenir ve Türkçe karakterlere uygun biçimde küçük harfe dönüştürülür.
4. TDK sözlük servisine asenkron bir HTTP isteği gönderilir.
5. Servisten dönen JSON verileri JavaScript ile işlenir.
6. Kelimenin anlamları ve mevcut sözcük türü bilgileri kullanıcıya sunulur.

Bu işlemler sırasında sayfanın yeniden yüklenmesine gerek duyulmamaktadır.

### Dinamik İçerik Yönetimi

API üzerinden elde edilen kelime bilgileri JavaScript aracılığıyla dinamik HTML elemanlarına dönüştürülmektedir.

`createElement()`, `textContent`, `appendChild()` ve `replaceChildren()` gibi DOM işlemleri kullanılarak sonuç alanı oluşturulmakta ve güncellenmektedir.

Bir kelimenin birden fazla anlamı bulunması durumunda bu anlamlar ayrı maddeler halinde listelenmektedir.

### Hata Yönetimi ve Kullanıcı Geri Bildirimleri

Sözlük servisinin kullanımında oluşabilecek farklı durumlar için kullanıcı geri bildirimleri oluşturulmuştur.

- Kelime aranırken yüklenme mesajı gösterilmektedir.
- Sorgulama devam ederken arama butonu geçici olarak pasifleştirilmektedir.
- Kelime bulunamadığında kullanıcıya bilgilendirme mesajı sunulmaktadır.
- API bağlantı hataları kontrol edilmektedir.
- AbortController kullanılarak zaman aşımına uğrayan istekler sonlandırılmaktadır.
- Sorgulama tamamlandığında arama butonu yeniden aktif hale getirilmektedir.

Bu düzenlemelerle harici veri kaynağının kullanımından doğabilecek sorunların kullanıcı deneyimini olumsuz etkilemesinin azaltılması amaçlanmıştır.

### Sözlüğün Otomatik Sıfırlanması

Kullanıcı deneyimini iyileştirmek amacıyla sözlük bölümüne otomatik sıfırlama özelliği eklenmiştir.

Arama kutusu tamamen temizlendiğinde önceki aramaya ait sonuçlar silinmekte ve sonuç alanı gizlenmektedir.

Kullanıcı farklı bir sayfaya geçtiğinde sözlük arayüzü sıfırlanmakta, sözlük sayfasına yeniden döndüğünde temiz bir arama alanıyla karşılaşmaktadır.

Ayrıca devam eden asenkron sorgular için arama sürümü kontrolü uygulanmıştır. Böylece kullanıcı arama alanını temizledikten veya başka bir sayfaya geçtikten sonra önceki sorguya ait gecikmiş yanıtların yeniden görüntülenmesi engellenmektedir.

### Projeye Katkısı

Masal Sözlüğü, web sitesinin yalnızca masal okuma ve metin analizi işlevleriyle sınırlı kalmamasını sağlamaktadır.

Kullanıcıların geleneksel masallarda karşılaştıkları kelimelerin anlamlarını keşfedebilmeleri sayesinde proje, kültürel ve dilsel keşfi destekleyen bir platform niteliği kazanmaktadır.

## Görsel Tasarım ve Veri Görselleştirme

Web sitesinin mevcut görsel kimliğinin korunması amacıyla Python ile oluşturulan grafiklerde, kelime bulutlarında, navigasyon menüsünde, analiz panellerinde ve sözlük arayüzünde ortak bir renk paleti kullanılmıştır.

- **Bordo:** #763E40
- **Krem:** #F1E4CA
- **Altın:** #DDBB80

Tipografi, dekoratif detaylar, çerçeveler ve arayüz bileşenlerinde geleneksel masal kitabı estetiği korunmuştur.

Bu tasarım yaklaşımıyla geleneksel görsel anlatım, modern veri görselleştirme ve etkileşimli web deneyiminin bir araya getirilmesi amaçlanmıştır.

## Testler

Projenin farklı geliştirme aşamalarında mevcut özelliklerin korunması ve yeni eklenen işlevlerin doğru şekilde çalışması amacıyla yerel ortamda ve GitHub Pages üzerinde testler gerçekleştirilmiştir.

### 1. External CSS ve JavaScript Testleri

Harici CSS ve JavaScript dosyalarına geçişin ardından aşağıdaki özellikler yerel ortamda kontrol edilmiştir:

- Masalları Keşfet butonu
- Masal kartlarından okuma ekranına geçiş
- Masal arama ve filtreleme
- Önceki ve sonraki masal kontrolleri
- Yazı boyutu ayarları
- Masal illüstrasyonlarının görüntülenmesi

Bu testlerde herhangi bir sorunla karşılaşılmamıştır.

### 2. Metin Analizi Entegrasyon Testleri

Metin analizi bölümünün entegrasyonunun ardından GitHub Pages üzerinden aşağıdaki özellikler kontrol edilmiştir:

- Masal seçim menüsünün çalışması
- CSV dosyalarındaki verilerin okunması
- Kelime istatistiklerinin görüntülenmesi
- Anahtar kelimelerin masal seçimine göre güncellenmesi
- Kelime bulutlarının masal seçimine göre değişmesi
- Web sitesinde görüntülenen verilerin Python analiz sonuçlarıyla uyumu

Hüsnü Yusuf ve Kurnaz Kurt masalları üzerinden gerçekleştirilen canlı site testlerinde ilgili analiz verilerinin doğru şekilde görüntülendiği doğrulanmıştır.

### 3. Navigasyon ve Sayfa Geçiş Testleri

Ortak navigasyon sisteminin oluşturulmasının ardından aşağıdaki özellikler kontrol edilmiştir:

- Ana Sayfa, Masallar, Masalların İzinde ve Masal Sözlüğü bölümleri arasında geçiş
- Yalnızca seçilen içerik bölümünün görüntülenmesi
- Aktif sayfanın navigasyon menüsünde belirtilmesi
- URL hash yapısının çalışması
- Tarayıcı üzerinden geri ve ileri gezinme
- Masal kartlarından okuma ekranına geçiş
- Okuma ekranında ortak navigasyon menüsünün korunması
- Okuma ekranından masalların dizinine geri dönülmesi
- Önceki ve sonraki masal kontrollerinin çalışmaya devam etmesi

### 4. Masal Sözlüğü ve API Testleri

TDK sözlük servisi entegrasyonunun ardından aşağıdaki özellikler kontrol edilmiştir:

- Kelime arama işleminin gerçekleştirilmesi
- API üzerinden gelen kelime anlamlarının görüntülenmesi
- Farklı kelimeler için yeni sorguların yapılabilmesi
- Birden fazla anlamın listelenmesi
- Bulunamayan kelimeler için bilgilendirme mesajı gösterilmesi
- Arama kutusu temizlendiğinde sonuç alanının gizlenmesi
- Farklı bir sayfaya geçildiğinde sözlük alanının sıfırlanması
- Sözlük sayfasına yeniden dönüldüğünde önceki aramanın görüntülenmemesi

### 5. GitHub Pages Canlı Site Testleri

Güncellenen HTML, CSS ve JavaScript dosyaları GitHub deposuna yüklenmiş ve web sitesinin güncel sürümü GitHub Pages üzerinden kontrol edilmiştir.

Gerçekleştirilen son kontrollerde navigasyon sistemi, masal okuma deneyimi, etkileşimli metin analizi ve sözlük özelliklerinin çalıştığı doğrulanmıştır.

## Çalışma Ortamı ve Teknik Notlar

Web sitesinin güncel sürümüne GitHub Pages üzerinden erişilebilmektedir.

Metin analizi bölümünde kullanılan CSV dosyaları JavaScript Fetch API aracılığıyla okunmaktadır. Bu nedenle index.html dosyasının doğrudan bilgisayar üzerinden açılması durumunda tarayıcı güvenlik kısıtlamaları nedeniyle CSV verileri yüklenmeyebilir.

Projenin tüm özelliklerinin kullanılabilmesi için GitHub Pages üzerinden veya yerel bir HTTP sunucusu aracılığıyla çalıştırılması önerilmektedir.

Masal Sözlüğü bölümü harici bir API servisine bağlı olduğundan internet bağlantısı gerektirmektedir. Sözlük sonuçlarının görüntülenmesi ilgili servisin erişilebilirliğine bağlıdır.

## Web Sitesi

[Masal Atlası'nı ziyaret et](https://latifebeyzayilmaz9.github.io/Masal-Atlas-/)

Web sitesini kullanmak için yukarıdaki bağlantıya tıklayabilirsiniz.

## Python Metin Analizi Kaynak Dosyaları

[Metin analizi klasörünü incele](https://github.com/latifebeyzayilmaz9/Masal-Atlas-/tree/main/metin-analizi)

Python not defterine, CSV analiz sonuçlarına, grafiklere ve kelime bulutlarına bu klasör üzerinden ulaşılabilir.

## Proje Sunum Videosu

[Masal Atlası – YouTube Vize Sunum Videosu](https://youtu.be/0LZKcCXk2jo)

## Proje Bilgileri

**Hazırlayan:** Latife Beyza Yılmaz

**Öğrenci Numarası:** 86230016

**Ders:** Programlamaya Giriş

**Bölüm:** Görsel İletişim Tasarımı

**Akademik Yıl:** 2026–2027 Güz
