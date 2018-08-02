Yarışma boyunca geliştirilen yarışma kodları o günün başında ve belirlenen saatlerde organizasyon ekibine teslim edilecek. Duruma göre gün içinde birden çok kod teslimi olabilir. Bu durumlar yarışmacılara duyurulacaktır.

Takımlar kodlarını bir USB bellek aracılığıyla ileteceklerdir. Takımların kodları **sadece bir tane** ROS paketinden oluşacaktır. Paket isimlerinin diğer takımlarla karışmaması için paketin ismi sadece takım adından oluşmalıdır. Takım isminde türkçeye özgü karakterler varsa bunlar en yakın latin karakterlere cevrilmeli ve birden çok kelimeden oluşuyorsa kelimeler arasında alt tire konulması gerekmektedir. Mesela takım ismi `Sürü Hazerfan` olsun paket adı `suru_hazerfan` olmalıdır. Takımlar organizasyona bir dizinden oluşan bu ROS paketini vereceklerdir. Takımın ROS paketinin içinde `launch` dizininde `run_uav.launch` isimli bir *launch* dosyası olacak. Yarışma esnasında bu *launch* dosyası senaryo `scenario` ve `uav_index` parametreleri ile o senaryoda izin verilen İHA sayısı kadar çalıştırılacaktır. Mesela iki tane İHA kullanılacak bir senaryoda aşağıdaki komutlar iki ayrı konsolda çalıştırılacaktır.
```
roslaunch roboakut run_uav.launch scenario:=two_uav_small_area uav_index:=0
roslaunch roboakut run_uav.launch scenario:=two_uav_small_area uav_index:=1
```
Bu örnekte takımın adı `roboakut` ve iki komut arasındaki farkın `uav_index` olduğuna dikkat edilmesi gerekiyor.

Takımlar `run_uav.launch` ile genel bir İHA kodu çalışacaktır. Bu kod senaryoya ait parametreleri okuyup hangi İHA'yı kontrol edeceğine karar verecek ve o İHA ile ilgili ROS konularını dinleyebilir ve mesaj gönderebilir olacaktır. Mesela yukardaki örneği düşünürsek ilk komutla çalıştırılan ROS düğümü `iris0` ve ikinci komutla çalıştırılan ROS düğümü `zephyr1` isimli İHA'yı kontrol edebilir. İstediği İHA türünü seçebilir ama İHA'ların indekslerini `uav_index` parametresinden alması gerekmektedir.

## Bağımlılıklar
Eğer geliştirilen takım kodunun kullandığı paket veya kütüphaneler kurulum adımında olmayan ROS paketleri veya sistem kütüphaneleri içeriyorsa bunların organizasyon ekibine bildirilmesi ve **kullanılabileceğine dair onay alınması gerekmektedir**. Bu paketlerin Ubuntu 16.04 paket yöneticisindeki tam adının tespit edilip tam adıyla bildirilmesi gerekmektedir. Eğer açık kaynaktan kurulan veya Ubuntu 16.04 paket yöneticisinde olmayan paketler varsa kaynak kodları ve detaylı derleme ve kurulum adımları organizasyon ekibine ulaştırılması gerekmektedir. Bu bağımlılıkların kullanıp kullanılmayacağına dair bir karar süresi olacağı için en yakın zamanda organizasyon ekibine bildirilip onay alınması onay alındıktan sonra geliştirmelere devam edilmesi gerekmektedir. Organizasyon ekibi daha önceden bildirilmeyen bağımlılıkları yarışma bilgisayarında sağlamama hakkına sahiptir.

Takım kodlarının yapısı hakkında daha detaylı bilgiler için [Örnek Takım](Örnek-Takım) sayfasına bakınız.
