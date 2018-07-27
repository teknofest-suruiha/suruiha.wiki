Yarışma boyunca geliştirilen yarışma kodları o günün başında ve belirlenen saatlerde organizasyon ekibine teslim edilecek. Duruma göre gün içinde birden çok kod teslimi olabilir. Bu durumlar yarışmacılara duyurulacaktır.

Takımlar kodlarını bir USB bellek aracılığıyla ileteceklerdir. Takımların kodları **sadece bir tane** ROS paketinden oluşacaktır. Paket isimlerinin diğer takımlarla karışmaması için paketin ismi sadece takım adından oluşmalıdır. Takım isminde türkçeye özgü karakterler varsa bunlar en yakın latin karakterlere cevrilmeli ve birden çok kelimeden oluşuyorsa kelimeler arasında alt tire konulması gerekmektedir. Mesela takım ismi `Sürü Hazerfan` olsun paket adı `suru_hazerfan` olmalıdır. Takımlar organizasyona bir dizinden oluşan bu ROS paketini vereceklerdir. Takımın ROS paketinin içinde `launch` dizininde `run_uav.launch` isimli bir *launch* dosyası olacak. Yarışma esnasında bu *launch* dosyası senaryo `scenario` ve `uav_index` parametreleri ile o senaryoda izin verilen İHA sayısı kadar çalıştırılacaktır. Mesela iki tane İHA kullanılacak bir senaryoda aşağıdaki komutlar iki ayrı konsolda çalıştırılacaktır.
```
roslaunch roboakut run_uav.launch scenario:=two_uav_small_area uav_index:=0
roslaunch roboakut run_uav.launch scenario:=two_uav_small_area uav_index:=1
```
Bu örnekte takımın adı `roboakut` ve iki komut arasındaki farkın `uav_index` olduğuna dikkat edilmesi gerekiyor.

Takımlar `run_uav.launch` ile genel bir İHA kodu çalışacaktır. Bu kod senaryoya ait parametreleri okuyup hangi İHA'yı kontrol edeceğine karar verecek ve o İHA ile ilgili ROS konularını dinleyebilir ve mesaj gönderebilir olacaktır. Mesela yukardaki örneği düşünürsek ilk komutla çalıştırılan ROS düğümü `iris0` ve ikinci komutla çalıştırılan ROS düğümü `zephyr1` isimli İHA'yı kontrol edebilir.

Takım kodlarının yapısı hakkında daha detaylı bilgiler için [Örnek Takım](Örnek-Takım) sayfasına bakınız.
