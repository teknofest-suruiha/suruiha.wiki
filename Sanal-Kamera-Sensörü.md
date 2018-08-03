İHA'ların üzerinde yere dönük bir kamera vardır. Normalde bu kameralardan görüntü alınıp resim işleme algoritmaları kullanılabilir ama bu yarışmanın amacı sürü algoritmalarını yarıştırmak olduğu için sanal bir kamera modülü geliştirdik. Bu sanal kamera görüş alanına giren nesneleri İHA'nın sensör ROS konusuna mesaj olarak gönderir. Gönderilen mesajın tipi `UAVSensorMessage`'dür. Bu mesajın `types`, `names` ve `poses` adında alan listeleri vardır.
* `types`, işaretsiz tam sayı listesi veri tipindedir.
* `names`, metin dizisi listesi veri tipindedir.
* `poses`, `geometry_msgs/Pose` listesi veri tipindedir.

Sanal kameranın görüş alanı hesaplanırken, önce İHA'nın sanal kameranın çalışma yüksekliğinde olup olmadığı hesaplanır. Eğer İHA çalışma yüksekliğindeyse sanal kameranın _frustum_'u hesaplanır. _Frustum_ hesaplanırken kameranın görüş alanı parametresi uzak ve yakın kırpma parametreleriyle birlikte hesaplanır. _Frustum_ içerisinde kalan modeller hesaplanıp mesaj olarak İHA'ya gönderilir. Örnek _Frustum_ aşağıdaki resimde görülebilir:
<p align="center">
  <img src="http://www.lighthouse3d.com/wp-content/uploads/2011/04/vf.gif">
</p>

İHA sensör mesajlarını `<uav_name>_sensor` konusundan dinler. Mesela İHA'nın adı `zephyr0` ise sensör mesajları `zephyr0_sensor` konusundan dinlenecektir.

Sanal kamera sensörünün çalışma yüksekliği aralığını senaryo parametrelerinden `min_height` ve `max_height` olarak alır. Sensör simülasyondaki modelleri ancak bu yükseklik aralığındaysa algılayacaktır.

Detaylar için [uav_sensor.cpp](https://github.com/teknofest-suruiha/suruiha/blob/master/suruiha_gazebo_plugins/src/uav_sensor/uav_sensor.cpp) dosyasına bakılabilir.