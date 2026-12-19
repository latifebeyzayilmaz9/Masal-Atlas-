Video Bağlantısı: [https://youtu.be/0LZKcCXk2jo](https://youtu.be/0LZKcCXk2jo)

(YouTube videoyu otomatik olarak düşük çözünürlükte açabilir. Video ayarlarından çözünürlük yükseltilebilir. Bu video projenin vize aşamasındaki sürümüne aittir.)

# Masal Atlası

**Geleneksel Türk Masallarını Keşfetmeye ve Analiz Etmeye Yönelik Etkileşimli Web Sitesi**

## Proje Hakkında

Masal Atlası, Anadolu'nun geleneksel masallarını dijital ortamda bir araya getiren etkileşimli bir web sitesi projesidir.

Proje, kullanıcıların masalları keşfetmesini, okumasını, masallar arasında kolayca gezinmesini ve masalların sözcük dünyasını incelemesini amaçlamaktadır.

Görsel tasarımında geleneksel Türk minyatür sanatı, tezhip motifleri ve eski masal kitaplarının estetiğinden ilham alınmıştır.

Projenin geliştirilme sürecinde HTML, CSS ve JavaScript ile oluşturulan web sitesine Python tabanlı metin analizi ve veri görselleştirme çalışmaları entegre edilmiştir. Böylece Masal Atlası, dijital bir masal arşivinin yanı sıra geleneksel Türk masallarının dilsel özelliklerinin keşfedilebildiği etkileşimli bir platforma dönüştürülmüştür.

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

### Metin Analizi ve Veri Görselleştirme

- Masalların toplam kelime sayılarının karşılaştırılması
- Benzersiz kelime sayılarının hesaplanması
- Kelime çeşitliliği oranlarının incelenmesi
- Genel ve masallara özgü kelime sıklığı analizi
- Kelime bulutları ile sözcüklerin görselleştirilmesi
- Masallar arası benzerlik analizi
- TF-IDF yöntemiyle masallara özgü anahtar kelimelerin belirlenmesi
- Masal seçimine göre dinamik olarak güncellenen etkileşimli analiz paneli

## Kullanılan Teknolojiler

**HTML5:** Web sitesinin yapısal içeriği, masal kartları, okuma ekranları ve metin analizi bölümleri.

**CSS3:** Renk paleti, tipografi, kart tasarımları, tezhip süslemeleri, analiz panelleri ve responsive düzen.

**JavaScript:** Masal seçimi, arama, sayfa içi gezinme, yazı boyutu kontrolleri, CSV verilerinin okunması ve analiz sonuçlarının dinamik olarak görüntülenmesi.

**Python:** Masal metinlerinin temizlenmesi, işlenmesi, analiz edilmesi ve görselleştirilmesi.

**Google Colab:** Python kodlarının geliştirilmesi, çalıştırılması ve analiz sonuçlarının oluşturulması.

**CSV:** Analiz sonucunda elde edilen verilerin saklanması ve web sitesine aktarılması.

**GitHub ve GitHub Pages:** Proje dosyalarının saklanması, sürüm kontrolü ve web sitesinin çevrim içi yayınlanması.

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

- `index.html`: Web sitesinin HTML yapısını içerir.
- `style.css`: Harici CSS dosyasıdır. Tüm görsel tasarım ve responsive kurallar burada yer alır.
- `script.js`: Harici JavaScript dosyasıdır. Etkileşimli özellikleri ve analiz verilerinin görüntülenmesini yönetir.
- `README.md`: Projenin açıklamasını ve kullanım bilgilerini içerir.
- `86230016_LatifeBeyzaYılmaz_vize.pdf`: Vize proje raporudur.
- `latex-kaynak/`: Vize raporunun LaTeX kaynak dosyalarını ve görsellerini içerir.
- `metin-analizi/`: Python tabanlı metin analizi çalışmalarını ve analiz çıktılarını içerir.
- `Masal_Atlasi_Metin_Analizi.ipynb`: Google Colab üzerinde hazırlanan Python analiz not defteridir.
- `analiz_sonuclari/`: Metin analizi sonucunda elde edilen CSV dosyalarını içerir.
- `grafikler/`: Analiz sonuçlarının grafiksel görselleştirmelerini içerir.
- `kelime_bulutlari/`: 12 masal için ayrı ayrı oluşturulan kelime bulutu görsellerini içerir.

## External CSS ve JavaScript Yapılandırması

Projenin ilk sürümünde HTML, CSS ve JavaScript kodları tek bir `index.html` dosyasında bulunmaktaydı.

Yeni düzenlemede kodlar üç ayrı dosyaya ayrılmıştır:

1. HTML içindeki `<style>` bölümünde bulunan CSS kuralları `style.css` dosyasına taşınmıştır.
2. HTML içindeki `<script>` bölümünde bulunan JavaScript kodları `script.js` dosyasına taşınmıştır.
3. Harici dosyalar HTML belgesine aşağıdaki bağlantılarla dahil edilmiştir.

**CSS bağlantısı:**

```html
<link rel="stylesheet" href="style.css">
```

**JavaScript bağlantısı:**

```html
<script src="script.js"></script>
```

Bu yapılandırmayla HTML, CSS ve JavaScript kodlarının birbirinden bağımsız şekilde düzenlenebilmesi ve bakımının kolaylaştırılması amaçlanmıştır.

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

Analiz sürecinin yeniden incelenebilmesi amacıyla Google Colab üzerinde hazırlanan `.ipynb` dosyası da proje deposuna eklenmiştir.

## Metin Analizinin Web Sitesine Entegrasyonu

Python ile gerçekleştirilen metin analizi çalışmalarının yalnızca Google Colab ortamında kalmaması ve kullanıcılar tarafından da keşfedilebilmesi amacıyla analiz sonuçları web sitesine entegre edilmiştir.

Web sitesine eklenen metin analizi bölümünde genel analiz sonuçları, grafikler ve masallara ilişkin görselleştirmeler sunulmaktadır.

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

## Görsel Tasarım ve Veri Görselleştirme

Web sitesinin mevcut görsel kimliğinin korunması amacıyla Python ile oluşturulan grafiklerde, kelime bulutlarında ve yeni analiz panellerinde ortak bir renk paleti kullanılmıştır.

- Bordo: `#763E40`
- Krem: `#F1E4CA`
- Altın: `#DDBB80`

Bu renkler aracılığıyla geleneksel masal kitabı estetiği ile modern veri görselleştirme yaklaşımının bir araya getirilmesi amaçlanmıştır.

## Testler

Harici CSS ve JavaScript dosyalarına geçişin ardından aşağıdaki özellikler yerel ortamda kontrol edilmiştir:

- Masalları Keşfet butonu
- Masal kartlarından okuma ekranına geçiş
- Masal arama ve filtreleme
- Önceki ve sonraki masal kontrolleri
- Yazı boyutu ayarları
- Masal illüstrasyonlarının görüntülenmesi

Bu testlerde herhangi bir sorunla karşılaşılmamıştır.

Metin analizi bölümünün entegrasyonunun ardından GitHub Pages üzerinden aşağıdaki özellikler de kontrol edilmiştir:

- Masal seçim menüsünün çalışması
- CSV dosyalarındaki verilerin okunması
- Kelime istatistiklerinin görüntülenmesi
- Anahtar kelimelerin masal seçimine göre güncellenmesi
- Kelime bulutlarının masal seçimine göre değişmesi
- Web sitesinde görüntülenen verilerin Python analiz sonuçlarıyla uyumu

Hüsnü Yusuf ve Kurnaz Kurt masalları üzerinden gerçekleştirilen canlı site testlerinde ilgili analiz verilerinin doğru şekilde görüntülendiği doğrulanmıştır.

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
