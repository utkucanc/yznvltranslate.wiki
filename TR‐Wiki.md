# Novel Çeviri Aracı'na (kısaca NCA) hoş geldiniz!

Bu rehber, uygulamayı hiç kullanmamış, "API", "token" gibi terimlerle hiç muhatap olmamış biri bile takip edebilsin diye sıfırdan ve adım adım hazırlanmıştır. Uygulamanın arayüzü son sürümlerde tamamen yenilendi, bu yüzden eski wiki'yi unutun — aşağıdaki her adım güncel sürüme göredir.

---

## 1. NCA Nedir ve Ne İşe Yarar?

NCA, elinizdeki yabancı dildeki (İngilizce, Çince, Korece vb.) bir romanın ham metnini:

1. Sizin belirlediğiniz bölümlere ayırır,
2. **Yapay zeka** (Google Gemini, OpenAI uyumlu modeller) veya **klasik çeviri servisleri** (DeepL, Yandex Translate, Google Translate) ile Türkçeye çevirir,
3. Roman boyunca isimlerin ve terimlerin **hep aynı şekilde** çevrilmesini sağlar,
4. Tüm bölümleri birleştirip size telefonunuzda/tabletinizde okuyabileceğiniz bir **E-Kitap (EPUB)** veya düz metin (TXT) olarak teslim eder.

**Önemli bir not:** Eski sürümlerde NCA romanları internetten otomatik olarak da indirebiliyordu. Bu özellik kaldırıldı — artık ham metni siz temin edip (örneğin bir tarayıcı eklentisiyle indirip ya da doğrudan kopyalayıp) programa yapıştırıyorsunuz, bölümlere ayırma işini NCA sizin için yapıyor. Bunun nasıl yapılacağını aşağıda 5. bölümde anlatıyoruz.

---

## 2. Kurulum ve Programı Açma

Çoğu kullanıcı için en kolay yol, hazır paketi indirmektir:

- **Portable ZIP:** İndirip bir klasöre çıkarın, klasörün içindeki `CeviriUygulamasi.exe` dosyasına çift tıklayarak doğrudan çalıştırın. Kurulum gerekmez.
- **MSI Kurulum Dosyası:** Çift tıklayıp normal bir Windows programı gibi kurun, Başlat menüsünden açın.

Her ikisini de şu adresten indirebilirsiniz: **https://github.com/utkucanc/yznvltranslate/releases/latest**

> Kaynak koddan (Python ile) çalıştırmak isteyenler için: Python 3.13 kurup proje klasöründe `pip install -r requirements.txt` ardından `python main_window.py` komutlarını kullanabilirsiniz. Çoğu kullanıcının buna ihtiyacı yoktur.

![alt](https://github.com/utkucanc/yznvltranslate/blob/main/wikiimg/1.png?raw=true)

Program ilk açıldığında kısa bir yükleme ekranı gösterir; bu, programın arka planda hazırlık yaptığı anlamına gelir, donma değildir.

---

## 3. Ekranı Tanıyalım (Nerede Ne Var?)

![alt](https://github.com/utkucanc/yznvltranslate/blob/main/wikiimg/2.png?raw=true)

- **Dashboard:** Açılışta karşınıza çıkan ana sayfa. Tüm projelerinizin özetini, son aktiviteleri ve günlük istek/çeviri istatistik grafiğini burada görürsünüz.
- **Sol Menü (Sidebar):** Dashboard, Projeler, Terminoloji ve Metin Editörü sayfaları arasında geçiş yaptığınız yer. Eski sürümlerde Terminoloji ve Metin Editörü ayrı pencerelerde açılıyordu; artık Dashboard gibi ana ekranın **içinde** birer sayfa olarak açılıyorlar — pencere kalabalığı yok.
- **Proje Sayfası ve Sağ Detay Paneli:** Bir projeye tıkladığınızda o projenin bölüm/dosya listesini ortada, projeyle ilgili işlemleri (çeviriyi başlat, EPUB kaydet vb.) yapacağınız butonları sağ panelde görürsünüz.
- **En Üstteki Menüler:** Tema değiştirme, yapay zeka/API bağlantı ayarları, uygulama ayarları gibi genel işlemler buradan yapılır.

---

## 4. Yeni Bir Romana Başlamak (Yeni Proje)

1. Proje listesi sayfasında **"Yeni Proje"** butonuna tıklayın.
2. **Proje Adı:** Çevireceğiniz romanın adını yazın (örn. `Yuzuklerin_Efendisi`), boşluk bırakmamaya dikkat edin. **(Zorunlu.)**
3. Karşınıza çıkan diğer alanlar (API Key seçimi, Prompt seçimi, MCP kaynağı vb.) isteğe bağlıdır, boş bırakabilirsiniz — bunları nasıl dolduracağınızı aşağıdaki bölümlerde anlatıyoruz. Program, eksik olan bu ayarlar için sizi uyaracaktır ama proje oluşturmanıza engel olmaz.

![alt](https://github.com/utkucanc/yznvltranslate/blob/main/wikiimg/3.png?raw=true)



---

## 5. Roman Metnini Projeye Eklemek (Yapıştır ve Böl)

Artık NCA internetten otomatik indirme yapmıyor; ham metni siz temin edip programa veriyorsunuz. Adımlar:

1. Çevireceğiniz romanın ham metnini (yabancı dildeki hali) bir yerden kopyalayın — kaynak site, bir belge, fark etmez.
2. Proje sayfasında **"Bölüm Ekle / Parçala"** (Split) özelliğini açın ve kopyaladığınız metnin dosyasını buradan seçin.
3. Bölümlerin nereden başlayıp nerede bittiğini programın anlayabilmesi için bir **ayraç** (örn. her bölüm başlığının önüne konan sabit bir ifade veya "Bölüm" kelimesi) belirtmeniz gerekir. Bu ayracı **Ayarlar** üzerinden kendinize göre özelleştirebilirsiniz; varsayılan ayraç **## Bölüm - {num} ##** şeklindedir. ({num} bölüm numarasını temsil eder. Otomatik olarak algılayacaktır.)
4. **"Parçala"** butonuna bastığınızda program yapıştırdığınız uzun metni otomatik olarak ayrı ayrı bölüm dosyalarına böler ve bunlar proje listenizde tek tek görünmeye başlar.

![alt](https://github.com/utkucanc/yznvltranslate/blob/main/wikiimg/4.png?raw=true)

> İpucu: Tek seferde tüm romanı yapıştırmak zorunda değilsiniz — birkaç bölümü kopyalayıp yapıştırabilir, çeviriye başladıktan sonra yeni bölümler geldikçe aynı işlemi tekrarlayabilirsiniz.

---

## 6. Yapay Zekayı Programa Bağlamak (API Anahtarı)

Programın varsayılan çeviri motoru Google'ın "Gemini" yapay zekasıdır. Bunu kullanmak için ücretsiz bir API anahtarı almanız gerekir.

1. En üst menüden **"MCP Server Ayarları"**na tıklayın.
2. Tarayıcınızdan `aistudio.google.com` adresine gidip Google/Gmail hesabınızla giriş yapın.
3. "Get API Key" → "Create API Key" diyerek anahtarınızı oluşturup kopyalayın.
4. Bu anahtarı NCA'daki **"API Key Editörü"** ekranına, bir isim vererek (AD kısmına istediğiniz ismi, KEY kısmına kopyaladığınız anahtarı) ekleyin.

![alt](https://github.com/utkucanc/yznvltranslate/blob/main/wikiimg/5.png?raw=true)

> Not: Google'ın ücretsiz kullanım limiti vardır. "Kota aşıldı" (429) uyarısı alırsanız program birazcık bekler ve devam eder — çökme değildir. Birden fazla Gmail hesabından anahtar alıp eklerseniz, program bir anahtar yorulduğunda otomatik olarak diğerine geçer ve beklemeden devam eder.

### Alternatif: Klasik Çeviri Servisleri

Yapay zeka yerine (veya yanında) **DeepL**, **Yandex Translate** veya **Google Translate** de kullanabilirsiniz. Üst menüdeki ilgili ayarlar ekranından bu servisleri etkinleştirip, gerekiyorsa proxy (HTTP/HTTPS/SOCKS) bilgisi girebilirsiniz. Bu servisler genelde daha hızlı ama yapay zeka kadar "doğal" çeviri vermez; hız/kalite tercihinize göre seçim yapabilirsiniz.

---

## 7. Prompt Generator Nedir?

Yapay zekaya çeviri yaparken nasıl davranması gerektiğini söyleyen bir talimat metnine "prompt" denir. Kendiniz yazmak zorunda değilsiniz:

1. Proje sayfasında **"Prompt Generator"** butonuna tıklayın.
2. "Bölüm örnekleme sayısı" kutusuna kaç bölümün okunacağını yazın (varsayılan 2 yeterlidir — fazlası gereksiz yere token/kullanım harcar).
3. **"Prompt Üret"** butonuna basın; program size 3 farklı seçenek sunar (Birebir, Doğal, Dengeli).
4. Beğendiğinizi seçip **"Seçileni Kaydet ve Kullan"** butonuna tıklayın.

![alt](https://github.com/utkucanc/yznvltranslate/blob/main/wikiimg/6.png?raw=true)
![alt](https://github.com/utkucanc/yznvltranslate/blob/main/wikiimg/6-1.png?raw=true)


---

## 8. İsimler Değişmesin Diye: Terminoloji Sistemi

Yapay zeka bazen aynı karakter veya yer ismini bölümden bölüme farklı çevirebilir (örn. "Kılıç Şehri" bir yerde "Sword City" diğerinde "Kılıç Kent" olabilir). Bunu önlemenin yolu:

1. Sol menüden **Terminoloji** sayfasını açın — bu, romanınızın "kişisel sözlüğü"dür.
2. Terimleri elle tek tek eklemeniz gerekmez: **"YZ ile Terminoloji Çıkar"** butonuna tıklayıp hangi bölüm aralığının taranacağını belirtin, yapay zeka o bölümlerdeki önemli isim ve terimleri kendisi bulup sözlüğe ekler.
3. Çeviri başladığında program bu sözlüğe otomatik olarak bakar ve kayıtlı terimleri her seferinde aynı şekilde çevirir.

![alt](https://github.com/utkucanc/yznvltranslate/blob/main/wikiimg/7.png?raw=true)

> Not: Terminoloji çıkarma işlemi yapay zeka kullanım limitinizden harcama yapar, çok sık kullanmamaya dikkat edin.

---

## 9. Çeviriyi Başlatma

1. Proje sayfasındaki **"Çeviriyi Başlat"** butonuna basın.
2. Alttaki ilerleme çubuğu dolmaya, bölümlerin yanındaki durum yazısı "Çevriliyor..." olmaya başlar.
3. Program uzun metinleri kendi içinde küçük parçalara böler, böylece yapay zekanın metni uydurma ya da atlama ihtimali azalır.
4. Bölümün yanında "Tamamlandı" yazdığında o bölüm çevrilmiş demektir.

**Daha hızlı çeviri için Proje Ayarları'ndan:**
- **Asenkron Çeviri (Thread sayısı):** Birden fazla bölümü aynı anda çevirir. Örneğin `gemini-2.5` gibi modellerde 2, daha hafif modellerde (örn. `gemma` tabanlı) 10'a kadar çıkarabilirsiniz.
- **Toplu Çeviri (Batch Mode):** Birden fazla bölümü tek istekte birleştirip çevirir, günlük istek limitinizi daha verimli kullanmanızı sağlar.

![alt](https://github.com/utkucanc/yznvltranslate/blob/main/wikiimg/8.png?raw=true)

---

## 10. Otomatik Kalite Kontrolü

Çeviri bittiğinde program dosyaları kendiliğinden kontrol eder:

- Çevrilmiş metnin kaynak metinle **çok benzer** kalıp kalmadığını (yani hiç çevrilmemiş gibi durup durmadığını) kontrol eder.
- Metnin gerçekten hedef dile (örn. Türkçe) çevrilip çevrilmediğini otomatik dil tespitiyle doğrular.
- Beklenenden çok daha az satır içeren (yani yarım kalmış olabilecek) dosyaları işaretler.

Sorunlu görünen dosyalar listede ayrı bir işaretle gösterilir, böylece binlerce bölümü tek tek okumadan hangi dosyaların gözden geçirilmesi gerektiğini hemen görebilirsiniz.
![alt](https://github.com/utkucanc/yznvltranslate/blob/main/wikiimg/8-1.png?raw=true)

---

## 11. Küçük Hataları Düzeltmek (Metin Editörü)

Çevrilen bir dosyada gözünüze bir yazım hatası çarparsa, listede o dosyanın üzerine çift tıklayın. Program içinde açılan basit bir metin düzenleyici ile hatayı düzeltip kaydedebilirsiniz — ayrı bir program açmanıza gerek yok.

![alt](https://github.com/utkucanc/yznvltranslate/blob/main/wikiimg/9.png?raw=true)


**Bölüme Hızlı Gitmek:** Listede binlerce bölüm olsa bile, üstteki arama/git kutusuna bölüm numarasını yazarak o satıra anında atlayıp vurgulanmış halde görebilirsiniz — listeyi filtrelemenize gerek kalmaz.

---

## 12. Kitabı Bitirmek: EPUB/TXT Çıktısı Alma

1. Listeden çevirisi "Tamamlandı" olan bölümleri seçin.
2. Sağ paneldeki **"EPUB Olarak Kaydet"** (veya TXT) butonuna tıklayın.
3. Program seçtiğiniz bölümleri birleştirip tek bir dosya oluşturur. Dosya adı otomatik olarak `[ProjeAdı]-[İlkBölüm]-[SonBölüm].epub` şeklinde (örn. `TestProje-1-500.epub`) verilir, böylece hangi bölümlerin dahil olduğunu dosya adından anlarsınız.
4. Oluşan dosyayı proje listesinin üstünde bulup sağ tıklayarak klasörünü açabilirsiniz.

![alt](https://github.com/utkucanc/yznvltranslate/blob/main/wikiimg/10.png?raw=true)


---

## 13. Diğer Küçük Kullanışlı Detaylar

- **Dosya Silme:** Listede bir dosyaya sağ tıklayıp silmek istediğinizde program size bir onay penceresi gösterir, yanlışlıkla silme riski yoktur.
- **Eski Projeler:** Daha önceki bir sürümde oluşturduğunuz bir projeyi açtığınızda program arka planda otomatik olarak güncelleme yapar; siz herhangi bir şey yapmanıza gerek kalmadan proje olduğu gibi çalışmaya devam eder.
- **Tema:** Üst menüden karanlık/aydınlık tema arasında geçiş yapabilirsiniz.

---

## 14. Korkutucu Görünen Basit Sorunlar

**"429 Kota Aşıldı" uyarısı çıkıyor, program bozuldu mu?**
Hayır. Bu, Google'ın "bugün bana çok soru sordun, biraz yavaşla" demesidir. Program bunu anlar, birkaç dakika bekler ve kendiliğinden devam eder. Birden fazla API anahtarı eklerseniz bu bekleme neredeyse hiç yaşanmaz.

**Uygulama "Yanıt Vermiyor" gibi duruyor?**
Arka planda büyük bir işlem (örneğin uzun bir metnin bölünmesi ya da çok sayıda bölümün aynı anda çevrilmesi) devam ediyor olabilir. Programı kapatmayın, birkaç dakika bekleyin; iş bitince ekran normale döner.

**Python ile çalıştıranlar için:** Siyah terminal ekranında akan yazılar bir hata değil, programın "şunu yaptım, bunu kaydettim" diye tuttuğu normal bir kayıttır (log); kapatmadan arka planda bırakabilirsiniz.