Yarışmanın kazananı senaryodan alınan puanların ölçeklendirilmesiyle belirlenecektir. Puan hesaplamada kullanılacak üç ayrı faktör var; teröristlerin yerinin tespit edilmesi, teröristlerin takip edilmesi ve İHA'lar tarafından toplam gözlemlenen alan. Her bir puan alanını 0'la 100 arasında bir puan alınacak ve son puan hesabında her puan alanı kendisi için belirlenen ağırlıkla çarpılacaktır. Şu an oluşturulan test senaryoları için puan ağırlıklarımız şu şekildedir:
```
Terörist yerinin tespit edilmesi : 0.4
Teröristlerin takip edilmesi:      0.4
Gözlemlenen alan:                  0.3
```

Takımlar anlık puanlarını `/score` ROS konusundan alırlar. Bu konudan `UAVScore` tipinde mesaj gelir. `UAVScore` mesajının `area_score`, `detection_score`, `tracking_score` ve `total_score` alanları vardır. Bu alanların tipi reel sayıdır. Takımların senaryo başarıları `total_score` üzerinden hesaplanacaktır.

## Teröristlerin Yerlerinin Tespit Edilmesi
Yarışma senaryolarında simülasyonun belirli bir anında bir veya birden çok terörist bir binadan hareket etmeye başlayacaklardır. Bu hareket anında İHA'lar kullandıkları sanal kamera sensörleri ile teröristlerin harekete başladıkları binayı tespit edip yer kontrol sistemine bildirmeleri gerekmektedir. Yanlış bildirimler takımların ceza puanı almasına yol açacaktır. Alınan cezalar takımın aldığı toplam puan ile çarpılıp doğru tespit ile aldığı puanın da daha düşmesine yol açacaktır. Puan hesaplaması teröristler harekete geçtikten sonra başlayacak ve ne kadar erken tespit edilirse alınan puan o kadar yüksek olacaktır.

Puan hesaplamasında kullanılan değişkenler ve `test0` isimli senaryoda kullanılan değerleri şu şekildedir:
```
start_time (st): 50000
false_detection_penalty (fdp): 0.1
base_score (bs): 10
time_to_detect (ttd): 200000
```
Puan hesaplama formülümü:
<p align="center">
  <img src="terrorist_detection_score.png">
</p>
<p align="center">
  <img src="terrorist_detection_penalty_calculation.png">
</p>

* _fdc_ kısaltması yanlış tespit sayısını gösterir. _fdp_ 0.1 değerinde olduğu için 10 kere yanlış tespit mesajı alınırsa bu alandan alınacak puan sıfır olacaktır.

Detaylar için [detection_score.cpp](https://github.com/teknofest-suruiha/suruiha/blob/master/suruiha_gazebo_plugins/src/score_calculator/detection_score.cpp) dosyasına bakılabilir.

## Teröristlerin Takip Edilmesi
Teröristler hareket etmeye başladıktan sonra varacakları yere kadar İHA'ların teröristleri takip etmesini bekliyoruz. Takip esnasında sanal kamera tarafından yer üzerinde pozisyonu alınan her teröristin yer control sistemine bildirilmesini bekliyoruz. Gelen mesajlar yer kontrol sistemi tarafından takip edilen teröristlerin izlediği yolu tutuyor. Teröristlerin ilk hareket anından varacakları yere kadar izledikleri patikalar puanlama modülü tarafından kaydediliyor. Daha sonra bu iki patika arasındaki fark [dinamik zaman bükmesi algoritmasıyla](https://en.wikipedia.org/wiki/Dynamic_time_warping) hesaplanıyor. Bu fark ne kadar azsa takım o kadar yüksek puan alıyor. Bu patika farkı hesaplaması senaryoda takip edilmesi gereken tüm teröristler için yapılıyor.

Puan hesaplama formülü:

<p align="center">
  <img src="terrorist_tracking_score.png">
</p>

* _maxCost_ _i_ ninci teröristin simülasyonda takip ettiği gerçek patika vektörünün uzunluklarının toplamına eşittir. Bu aslında teröristin sürekli (0, 0) noktasında bulunduğunu söyleyen bir takımın performansına eşittir.
* _cost_ _i_ ninci terörist için hesaplanan simülasyonda kaydedilen gerçek patika ile İHA'ların bildirdiği patika arasındaki uzaklığı ifade eder. Takip başarısı yüksek bir İHA için bu değer küçük olacak. Başarısız bir İHA takımı için bu değer büyük olacaktır.
* _TC_ terörist sayısını verir. Her terörist için 100 üzerinden hesapladığımız takip puanını toplam terörist sayısına bölerek ortalama performansımızı hesaplıyoruz.

Detaylar için [tracking_score.cpp](https://github.com/teknofest-suruiha/suruiha/blob/master/suruiha_gazebo_plugins/src/score_calculator/tracking_score.cpp) ve [dtw.cpp](https://github.com/teknofest-suruiha/suruiha/blob/master/suruiha_gazebo_plugins/src/score_calculator/dtw.cpp) dosylarına bakılabilir.

## Gözlemlenen Alan
İHA'ların üzerinde bulunan sanal kameranın yerde kapsadığı alanlar hesaplanıyor ve bu alanlar simülasyondaki haritadan oluşuturulan ayrık bir harita üzerinde işaretleniyor. Ayrık harita `nav_msgs/OccupancyGrid` veri tipiyle gösteriliyor. Takımın gözlemlenen alan puanı bu gözlemlenen alanın toplam alana oranı olarak 0 la 100 arasında bir değer olarak hesaplanıyor. Bir bölge birden çok İHA tarafından tekrar tekrar gözlemlense dahi puana etkisi olmamaktadır. Puan hesabı için bir bölgenin bir kere herhangi bir İHA tarafından gözlenmesi yetmektedir. Ayrık harita simülasyondaki alanın `resolution` parametresine göre bölütlenmesiyle oluşuyor. Mesela 1000 metreye 1000 metre genişliğindeki bir alanı, `resolution` parametresi 0.5 olacak şekilde bölütlersek 2000x2000 boyutunda bir matris ile (yani 4 milyon hücre ile) gösteriyoruz. Her adımda İHA'ların sanal sensörlerinin gördüğü alanlar hesaplanıp ayrık haritada işaretlenecek hücreler hesaplanıyor ve daha önce işaretlenmemişse işaretleniyor.

Puan hesaplamasında kullanılan değişkenler ve `test0` isimli senaryoda kullanılan değerleri şu şekildedir:
```
width (w): 1000
height (h): 1000
resolution (r): 1.0
```
Puan hesaplama formülü:
<p align="center">
  <img src="occupancy_area_score.png">
</p>

* _W_ alanın genişliğini, _H_ alanın yüksekliğini belirtiyor. _cell_ fonksiyonu _i_ ve _j_ indeksiyle gösterilen hücrenin değerini verir. Henüz gözlemlenememiş hücrenin değeri 0, gözlemlenmiş hücrenin değeri 100 olur.

Detaylar için [area_coverage_score.cpp](https://github.com/teknofest-suruiha/suruiha/blob/master/suruiha_gazebo_plugins/src/score_calculator/area_coverage_score.cpp), [geometry.cpp](https://github.com/teknofest-suruiha/suruiha/blob/master/suruiha_gazebo_plugins/src/score_calculator/geometry.cpp) ve [coordinate_conversions.cpp](https://github.com/teknofest-suruiha/suruiha/blob/master/suruiha_gazebo_plugins/src/score_calculator/coordinate_conversions.cpp) dosylarına bakabilirsiniz.


