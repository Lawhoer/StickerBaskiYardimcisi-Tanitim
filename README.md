# Sticker Baskı Yardımcısı

PDF ve resimlerdeki stickerları otomatik bulan, kesim çizgisi ve beyaz kenar ekleyen, kâğıda dizen ve baskıya hazır PDF çıkaran bir Android uygulaması. İnternet gerektirmez, bütün işlemler telefonda yapılır.

> Bu repo yalnızca tanıtım içindir, kaynak kodu paylaşılmıyor.

![Kâğıda dizilmiş stickerlar](screenshots/yerlesim-koyu.png)

## Tanıtım videosu

[![Uygulamanın hızlandırılmış tanıtımı](videos/onizleme.webp)](videos/tanitim.mp4)

Yukarıdaki önizleme hızlandırılmıştır. Tamamı: [tanitim.mp4](videos/tanitim.mp4) (yaklaşık 2 dakika, sessiz)

## Nasıl çalışır?

1. **Yükleme:** Üzerinde birçok sticker olan bir PDF ya da resim seçilir. Uygulama stickerları tek tek ayırır ve arka planı temizler.
2. **Kesim:** Her stickerın çevresine beyaz kenar ve kesim çizgisi eklenir. Gerekirse fırçayla elle düzeltilir.
3. **Yerleşim:** Kâğıt boyutu ve kopya sayısı seçilir, stickerlar kâğıda otomatik dizilir.
4. **Baskı:** Kesim çizgisini ayrı bir renk olarak taşıyan, gerçek ölçülü PDF kaydedilir ve paylaşılır.

## Özellikler

- **Otomatik algılama:** Tolerans, birleştirme, en küçük boyut ve kenar onarma ayarlanabilir.
- **Kesim çizgisi:** Şekle göre ya da dikdörtgen kesim, ayarlanabilir kenar boşluğu ve yumuşatma.
- **Fırça:** İstenmeyen çıkıntıları silme, girintileri doldurma.
- **Kategoriler:** Stickerları elle ya da baskın renklerine göre otomatik gruplama.
- **Yerleşim:** Sabitleme, kopya ekleme, ölçekleme, geri alma ve belirli stickerların dizileceği alanlar çizme.
- **Baskı PDF'i:** Toplam mürekkep sınırı ayarlanabilen CMYK ya da RGB çıktı.
- **PNG çıktısı:** Tek sticker ya da hepsi bir arada ZIP olarak.
- **Projeler:** Telefona kaydetme, otomatik yedek ve tek dosyayla başka telefona taşıma.

## Teknik zorluklar ve çözümler

### Stickerları bulma

1. **Arka planla aynı renkteki ayrıntılar**

   Beyaz arka planı renge bakarak silmek, stickerın içindeki beyazları da siler. Bu yüzden temizlik sayfanın kenarından başlayıp içeri doğru yayılır. Çizimin çevrelediği açık renkli bölgeler yerinde kalır.

2. **Gürültülü ve bozuk kenarlar**

   JPEG gürültüsü açık renkli kenarlarda delikler açar ve zeminde kırıntılar bırakır. Her pikselin kararı komşularıyla birlikte verilir, kopan kenarlar onarılır, çok küçük kırıntılar atılır.

3. **Tek ayarın her resme uymaması**

   Gölgeli bir fotoğraf yüksek tolerans ister, soluk renkli bir sticker ise düşük. Tolerans bu yüzden hem dosyaya hem tek bir stickera özel ayarlanabilir. Tek sticker yeniden algılanırken komşularının pikselleri dışarıda tutulur.

### Kesim ve baskı

4. **Pürüzsüz kesim çizgisi**

   Her pikselin çizime uzaklığı hesaplanır ve kesim çizgisi istenen uzaklıktan geçirilir. Çizgi piksellerin arasından geçebildiği için basamaklı görünmez, fazla noktaları da sadeleştirilir.

5. **Girintiyi taşırmadan doldurma**

   Doldur fırçası boyanan yerin tamamını değil, yalnızca girintinin içini doldurur. İki yanı aynı doğru üzerindeki kenarlarda boşluk dümdüz kapatılır. Çizime dokunulmaz, yalnızca kesim şekli değişir.

6. **Kesim makinesinin okuyabildiği PDF**

   Kesim çizgisi resmin içine çizilmez. PDF'te `CutContour` adlı ayrı bir spot renkte, vektör olarak durur. Renk adı kullanılan makineye göre değiştirilebilir.

7. **Ekran renginden baskı rengine geçiş**

   Gri ve siyah tonlar dört mürekkebin karışımı yerine yalnızca siyahla basılır. Toplam mürekkep, seçilen sınırı aşarsa renkler oranları korunarak azaltılır.

8. **Elle yapılan düzeni bozmadan dizme**

   Yeniden dizerken sabitlenen stickerlar yerinde kalır, çizilen alanlar kendi kategorileriyle dolar, kalanlar boş yerlere yerleşir. Alana sığmayanlar kaybolmaz, dışarıda dizilir ve kullanıcıya bildirilir.

### Hız ve bellek

9. **Telefonda ağır görüntü işleme**

   Algılama, çizim hesapları ve CMYK dönüşümü arka plan işçilerine dağıtılır, böylece birkaç çekirdek birlikte çalışır. 171 stickerlı, 7 sayfalık bir PDF ile bilgisayarda ölçülen süreler:

   | İşlem | Önce | Sonra |
   | --- | --- | --- |
   | PDF açma | 20,9 sn | 11,1 sn |
   | Proje açma | 16,7 sn | 6,8 sn |
   | Baskı PDF'i hazırlama | 35,1 sn | 7,5 sn |

10. **Hızlanırken sonucun değişmemesi**

    Arka plandaki tuval, aynı resmi birkaç piksel farklı çizebiliyordu. Bu yüzden çizim ana tarafta kaldı, yalnızca saf hesaplar işçilere taşındı. Testler iki yolun birebir aynı sonucu verdiğini denetler.

11. **Büyük PDF'lerde bellek**

    Aynı anda işlenen toplam piksel sınırlıdır. Bellek yine de biterse ve web görünümü çökerse uygulama kendini yeniden açar, otomatik yedek açılış ekranında bekler.

12. **Hızlı proje kaydı**

    Sticker resimleri bir kez yazılır. Sonraki kayıtlar ve otomatik yedekler yalnızca yeni ya da değişen resimleri ekler.

### Android ve güvenlik

13. **Büyük dosyaları web tarafından telefona yazma**

    Dosyayı küçük metin parçalarına çevirip aktarmak yavaştı ve arayüzü donduruyordu. Artık büyük parçalar arka planda, geçici kopya oluşturmadan doğrudan İndirilenler klasörüne yazılır.

14. **Kaydırma ile taşımanın karışması**

    Aynı parmak hareketi hem sayfayı kaydırabilir hem stickerı taşıyabilir. Kısa dokunuş seçer, sürükleme kaydırır, uzun basma taşır. Fırça kullanırken ikinci parmak değerse başlayan iz geri alınır ve yakınlaştırmaya geçilir.

15. **Dışarıdan gelen dosyalar**

    İçe aktarılan projedeki değerler tek tek doğrulanır, bozuk dosya reddedilir. İçerik güvenliği kuralları uygulamanın kendi betikleri dışında kod çalışmasını engeller, PDF okuyucunun kod üretme özelliği de kapalıdır.

16. **Eski projelerin açılmaya devam etmesi**

    Kayıt biçimi değiştiğinde eski projeler açılışta yeni biçime taşınır. Daha yeni bir sürümle kaydedilmiş proje ise bozulmadan, güncelleme uyarısıyla geri çevrilir.

## Ekran görüntüleri

Görüntülerdeki ve videodaki stickerlar bu tanıtım için çizilmiş örneklerdir. Ekranlar uygulamanın karanlık temasında, telefon ekranı boyutunda alındı, telefon çerçevesi ve koyu kâğıt zemini tanıtım için eklendi. Uygulamada kâğıt beyaz görünür.

| Projeler | Bulunan stickerlar ve kategoriler |
| --- | --- |
| ![Projeler](screenshots/projeler-koyu.png) | ![Bulunan stickerlar ve kategoriler](screenshots/stickerlar-koyu.png) |

| Sticker ayarları | Fırçayla düzenleme |
| --- | --- |
| ![Sticker ayarları](screenshots/sticker-detayi-koyu.png) | ![Fırçayla düzenleme](screenshots/firca-koyu.png) |

| Yerleşim ve baskı ayarları | Baskı PDF'i |
| --- | --- |
| ![Yerleşim ve baskı ayarları](screenshots/yerlesim-ayarlari-koyu.png) | ![Baskı PDF'i](screenshots/baski-pdf-koyu.png) |

## Teknolojiler

- C#, .NET 9
- .NET MAUI (Android, HybridWebView)
- JavaScript, HTML, CSS
- Web Workers, IndexedDB
- pdf.js, JSZip

## Geliştiren

[Eren Akıncı](https://github.com/Lawhoer)
