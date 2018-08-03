<p align="center">
  <img src="iris_model.jpg">
</p>

Gazebo simülasyonunda İris çok rotorlu İHA'sı aerodinamik hesaplamalarına göre kontrol edilmektedir. Gazebo'da hazır bulunan iris modelini kullanılıyor. Bu model için geliştirilmiş sadece ArduCopter eklentisi var. Bu sebeple kendi kontrolcümüzü geliştirdik.

Kontrolcü `geometry_msgs/Twist` tipinde mesajları `<uav_name>_control` ROS konusunda dinler. `Twist` veri tipi doğrusal ve açısal olmak üzere iki alanda hız komutları vermeyi sağlar. Kontrolcü dört pervaneye verilecek ana hızı `linear.z` (doğrusal z ekseni) alanından alır. Pervanelere verilen bu hız komutu belirli bir seviyeyi geçtiğinde (yaklaşık 440-460) İHA havalanmaya başlar. İHA'nın hareketini açısal hız alanına verilen değerler belirler.
* x ekseninde hareket etmek için `angular.y` (açısal y eksenine) değer verilir.
* y ekseninde hareket etmek için `angular.x` (açısal x eksenine) değer verilir.
* kendi ekseninde dönebilmek için `angular.z` (açısal z eksenine) değer verilir.

x eksenindeki hareket İHA'nın dünyadaki pozunun y eksenindeki açısal değerine göre yapılır. İHA'yı y ekseninde belirli bir açıda(_roll değeri_) tutmak, İHA'nın x yönünde hareket etmesini sağlar. Bu hareket giderek hızlanır. Bu sebeple kontrolcüye komutların bu hızlanmayı dikkate alacak şekilde gönderilmesi gerekir.

y eksenindeki hareket İHA'nın dünyadaki pozunun x eksenindeki açısal değerine göre yapılır. İHA'yı x ekseninde belirli bir açıda (_pitch değeri_) tutmak, İHA'nın y ekseninde hareket etmesini sağlar. Bu hareket giderek hızlanır. Bu sebeple kontrolcüye komutların bu hızlanmayı dikkate alacak şekilde gönderilmesi gerekir.

z eksenindeki hareket İHA'nın dünyadaki pozunun z eksenindeki açısal değerine göre yapılır. İHA'nın z eksenindeki pozu girilen değere eşit olana kadar İHA etrafında döner. x ve y eksenindeki hareketlerin aksine burada verilen açısal değer (_yaw değeri_) İHA'nın giderek hızlanmasını sağlamaz.

Geliştirilen alt seviye kontrolcü çok motorlu İHA kontrol prensiplerine göre her bir motorun hızını ayrı ayrı kontrol edip kendisine gelen açısal pozisyonlara İHA'yı ulaştırmaya çalışır. Modeldeki ve yaptığımız kalibrasyondaki hatalardan dolayı mükemmel kontrol söz konusu değildir. Mesela, x, y ve z ekseninde 0 açısal değerleri verip z ekseninde 460 doğrusal değer verildiğinde İHA'nın düz şekilde havalanmasını bekleriz. Bahsettiğimiz hatalardan dolayı bu mümkün değildir. Yani kalkışa başladığındaki x ve y pozisyonları havada kaldığı sürece değişecektir. Geliştirdiğimiz alt seviye kontrolcü her adımda kullanıcıdan gelen poz komutuyla İHA'nın mevcut pozu arasındaki hataları hesaplayıp bu hataları giderecek motor komutlarını üretmeye çalışmaktadır.

Detaylar için örnek takım kodlarından [iris_controller.py](https://github.com/teknofest-suruiha/suruiha_sample_team/blob/master/sample_team/src/sample_team/iris_controller.py) ve simülasyon alt seviye kontrolcüsü için [iris_controller.cpp](https://github.com/teknofest-suruiha/suruiha/blob/master/suruiha_gazebo_plugins/src/controllers/iris_controller.cpp) incelenebilir.