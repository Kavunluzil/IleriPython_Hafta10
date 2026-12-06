# IleriPython_Hafta10
Hafta 10 Laboratuvarı – Listeler
Ders: Python ile Programlama  
Kurum: İstanbul Nişantaşı Üniversitesi  
Dönem: 2026–2027 Güz  
Öğrenci: Bedirhan Ündoğdu Yiğit  
Öğrenci No: 20244029085  
Teslim Tarihi: 06 / 12 / 2026
Ödevin amacı
Bu laboratuvar çalışmasında Python listeleri, liste metotları, liste kavramaları, arama algoritmaları ve sıralama algoritmaları uygulanmıştır. Her görev fonksiyonlara ayrılmış, fonksiyonlar sonuçlarını `return` ile döndürmüştür. Ödev yönergesine uygun olarak sözlük (`dict`) kullanılmamıştır.
Dosyalar
Dosya	İçerik
`hafta10\_gorev1.py`	Not istatistiği: ortalama, medyan, mod, aralık ve ortalama üstü notlar
`hafta10\_gorev2.py`	Türkçe harf frekansı ve yıldızlı histogram
`hafta10\_gorev3.py`	Doğrusal arama ve ikili arama karşılaştırması
`hafta10\_gorev4.py`	Kabarcık sıralaması ve seçmeli sıralama
`hafta10\_gorev5.py`	Sayısal Loto kuponu ve 10.000 çekiliş simülasyonu
`hafta10\_bonus.py`	Eratosten kalburu ile asal sayıları bulma
Görev 1 – Not istatistiği
Program notları tek satırda, boşluklarla ayrılmış şekilde alır. `ortalama()` aritmetik ortalamayı; `medyan()` sıralanmış bir kopyanın ortanca değerini; `mod()` `count()` metoduyla en çok tekrar eden notu; `aralik()` en büyük ve en küçük notun farkını hesaplar. `ortalama\_ustu()` liste kavraması kullanarak ortalamadan yüksek notları bulur.
Önemli nokta: Medyan hesaplanırken `sorted()` ile yeni bir liste oluşturulur. Böylece kullanıcının girdiği orijinal liste değiştirilmez. Mod değerlerinde eşit tekrar varsa ilk görülen değer seçilir.
Örnek girdi:
```text
72 85 90 64 85 47 93 78 55 81
```
Beklenen temel sonuç:
```text
n=10 ortalama=75.00 medyan=79.5 mod=85 aralık=46
Ortalamanın üstü: \[85, 90, 85, 93, 78, 81]
```
Görev 2 – Türkçe harf frekansı
Program `ALFABE` sabitini ve 29 elemanlı `\[0] \* 29` sayaç listesini kullanır. Büyük harfler Türkçe kurala göre küçültülür: önce `I → ı`, `İ → i` dönüşümü yapılır, ardından `lower()` uygulanır. Her karakterin alfabedeki yeri `find()` ile bulunur. Alfabe içinde bulunan harflerin sayaçları artırılır; boşluk ve noktalama gibi karakterler sayılmaz.
Histogramda en az üç kez geçen harfler alfabe sırasıyla yıldızlarla gösterilir. Son satır toplam harf sayısını ve en sık harfi belirtir.
PDF'deki örnek metin:
```text
Bilgisayar mühendisliği öğrencileri Python öğreniyor
```
Görev 3 – Arama yarışması
`lineer\_ara(liste, hedef)` sırayla bütün elemanları kontrol eder. `ikili\_ara(liste, hedef)` sıralı listede arama aralığını her adımda ikiye böler. İki fonksiyon da `(indeks, adım\_sayısı)` ikilisini döndürür. Hedef bulunamazsa indeks olarak `-1` döner.
Program `random.seed(2026)` ile tekrarlanabilir bir rastgele örnek oluşturur: 1 ile 1.000.000 arasından 100.000 farklı sayı seçilir ve sıralanır. 0, 5000, 10000, ... indekslerindeki 20 eleman iki algoritmayla aranır. Ardından listede olmayan `-5` değeri aranır.
PDF'deki beklenen adım sonuçları:
Arama	Doğrusal	İkili
20 aramanın ortalama adımı	47501.0	15.8
Bulunmayan -5 için adım	100000	16
Yorum: İkili arama sıralı listede arama alanını her adımda yaklaşık yarıya indirdiği için çok daha az adım kullanır. Doğrusal aramada ise hedef listenin sonlarına yakınsa çok sayıda eleman kontrol edilir.
Görev 4 – Kabarcık ve seçmeli sıralama
`kabarcik\_sirala()` komşu elemanları karşılaştırır ve sıraları yanlışsa yer değiştirir. Bir turda hiç takas yapılmadığında erken durur. `secmeli\_sirala()` her turda kalan bölümün en küçük elemanını seçerek başa alır. Seçmeli sıralamada yalnızca bulunan en küçük elemanın indeksi başlangıç indeksinden farklıysa takas yapılır.
İki fonksiyon da listeyi yerinde sıralar ve `(karşılaştırma, takas)` ikilisini döndürür. Örneklerin iki algoritma için ayrı kopyaları oluşturulur.
PDF'deki beklenen sayaçlar:
Başlangıç listesi	Kabarcık (karşılaştırma, takas)	Seçmeli (karşılaştırma, takas)
`\[5, 2, 9, 1, 7, 3]`	`(14, 8)`	`(15, 2)`
`\[1, 2, 3, 4, 5, 6]`	`(5, 0)`	`(15, 0)`
`\[6, 5, 4, 3, 2, 1]`	`(15, 15)`	`(15, 3)`
Görev 5 – Sayısal Loto simülasyonu
`kupon()` fonksiyonu `randint()` ile 1–49 arasında sayı üretir. `not in` ile tekrar kontrolü yaparak altı farklı sayı seçer, listeyi sıralar ve döndürür. Program kendi kuponunu oluşturduktan sonra 10.000 çekiliş yapar. Her çekilişteki ortak sayı adedi 0–6 aralığındaki yedi elemanlı sayaç listesine eklenir.
Teorik olasılık PDF'deki hiper-geometrik formüle göre hesaplanır:
[
P(k)=\frac{\binom{6}{k}\binom{43}{6-k}}{\binom{49}{6}}
]
Toplam olası 6 sayılık kupon sayısı:
[
\binom{49}{6}=13,983,816
]
Beklenen çekiliş adedi, her `k` değeri için `10.000 × P(k)` olarak hesaplanır. Rastgele simülasyonun gözlenen değerleri teorik beklentilerle birebir aynı olmak zorunda değildir; yakın değerler vermesi beklenir.
Bonus – Eratosten kalburu
Program `\[True] \* 101` listesiyle başlar. 0 ve 1 asal olmadıkları için `False` yapılır. 2'den başlayarak asal olduğu görülen sayıların kendisinden büyük katları `False` yapılır. Son aşamada `True` kalan 2–100 arası sayılar asal sayılardır. Sonuç 25 asal sayı olmalıdır.
Nasıl çalıştırılır?
ZIP dosyasını bir klasöre çıkarın.
Klasörü Visual Studio Code ile açın.
Terminali açın ve ilgili dosyayı çalıştırın. Örneğin:
```bash
python hafta10\_gorev1.py
python hafta10\_gorev2.py
python hafta10\_gorev3.py
python hafta10\_gorev4.py
python hafta10\_gorev5.py
python hafta10\_bonus.py
```
Python 3 kullanılması önerilir. Görev 1 ve 2 kullanıcıdan girdi alır; diğer görevler kendi örneklerini/simülasyonlarını çalıştırır.
Yönergeye uygunluk kontrolü
[x] Beş görev ayrı Python dosyalarına ayrılmıştır.
[x] Her dosyada ad, numara, tarih ve açıklama için yorum başlığı vardır.
[x] Fonksiyonlarda kısa açıklama yorumları/docstring'ler vardır.
[x] Sözlük (`dict`) kullanılmamıştır.
[x] Görev 3'te arama algoritmaları elle yazılmıştır; algoritmalar `in`, `index`, `sort` veya `sorted` kullanmaz.
[x] Görev 4'te iki sıralama algoritması elle yazılmıştır; karşılaştırma ve takas sayıları döndürülür.
[x] Görev 4'te örnek listeler ayrı kopyalar üzerinde sıralanır.
[x] Bonus sorusu ayrı dosyada verilmiştir.
Teslim hatırlatması: Ad-soyad ve öğrenci numarası alanlarını doldurun. Teslim dosyasının adını öğretmenin istediği biçimde `ogrenciNo\_hafta10.zip` yapın. Kodları teslim etmeden önce çalıştırın ve her fonksiyonun ne yaptığını açıklayabildiğinizden emin olun.
