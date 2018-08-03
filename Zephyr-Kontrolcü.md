<p align="center">
  <img src="zephyr_model.jpg">
</p>

Zephyr yarışmada kullanılacak sabit kanatlı İHA modelidir. Gazebo simülatöründe bulunan aerodinamik prensiplere göre çalışan model kullanılmıştır. Bu model için kendi alt seviye kontrolcümüzü geliştirdik. Bu alt seviye kontrolcü İHA'yı kontrol etmek için `<uav_name>_control` ROS konusuna gelen `geometry_msgs/Twist` tipindeki mesajları işlemektedir. `Twist` mesajında doğrusal x ekseninde verilen değer sabit kanatlı İHA'nın pervanesinin hızını belirler. 

Açısal x ekseninde (_pitch_ değeri) verilen değer alt seviye kontrolcü tarafından sağ ve sol kanatların pozisyonları kontrol edilerek ulaşılır. Bu değer İHA'nın yükselme veya alçalma açısını belirler.

Açısal y ekseninde (_roll_ değeri) verilen değer alt seviye kontrolcü tarafından sağ ve sol kanatların pozisyonları kontrol edilerek ulaşılır. Bu değer İHA'nın sağa veya sola dönüşünü sağlar.

Sabit kanatlı İHA'lar çok motorlu İHA'ların aksine havada bir pozisyonda bulunamazlar. Eğer belirli bir pozisyon aralığında sabitlenmek istenirlerse _loiter_ hareketi yapmaları yani kendi etrafında dönmeleri gerekir. Ayrıca x ve y eksenindeki değişiklikler çok büyük olduğunda İHA'nın dengesi bozulabilir. Bu sebeple İHA'yı kontrol ederken bu geçişleri mümkün olduğunca yumuşak yapamaya özen göstermek gerekir. Eğer bir şekilde İHA dengesini yitirip çakılırsa ve tekrar kalkış yapamayacak şekilde (mesela terst) düşerse o İHA senaryo boyunca bir daha kullanılamayabilir ve bu tamamen takımların sorumluluğundadır.

Detaylar için örnek takım kodundaki [zephyr_controller.py](https://github.com/teknofest-suruiha/suruiha_sample_team/blob/master/sample_team/src/sample_team/zephyr_controller.py) ve alt seviye kontrolcü için [zephyr_controller](https://github.com/teknofest-suruiha/suruiha/blob/master/suruiha_gazebo_plugins/src/controllers/zephyr_controller.cpp) incelenebilir.