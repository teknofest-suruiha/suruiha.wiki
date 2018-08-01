## ROS Geliştirme Ortamının Kurulması
* Yarışma deposu birkaç tane ROS paketinden oluşmaktadır. Bu sebeple önce ROS paketlerinin geliştirme ortamı olan ROS _catkin workspace_ oluşturmamız gerekiyor.
* ROS geliştirme ortamının terminalden ulaşılabilmesi için kurulum betiğini terminal'in başlangıç betiğine ekliyoruz.
  * `/home/teknofest/.bashrc` dosyasının sonuna aşağıdaki betiği ekliyoruz. Dosyayı kaydedip kapatıyoruz. Bizim Ubuntu kullanıcı adımız teknofest olduğu için patikamız bu şekilde oluyor. Sizin bilgisayarınızda `/home/<username>/.bashrc` şeklinde olacaktır.
```
source /opt/ros/kinetic/setup.bash
```

***
_Linux işletim sistemlerinde nokta ile başlayan dosya ve dizin isimleri o dosyanın gizli olmasını sağlar. Yani dosya yöneticisiyle`/home/teknofest/` dizinine gidip bakarsanız .bashrc dosyasını bulamazsınız. Dosyayı görmek için `View` veya `Görünüm` menüsünden gizli dosyaları göster seçeneği etkinleştirilmelidir. Daha sonra betik dosyası metin düzenleyici (gedit) programla değiştirilebilir._
***

* Yaptığımız değişikliğin etkin olabilmesi için mevcut terminali kapatıp yeni bir terminal açıyoruz.
* _catkin workspace_ için ev dizinimizde yeni bir klasör oluşturuyoruz.
```
mkdir -p ~/catkin_ws/src
```
* _catkin workspace_'i etkinleştirmek için workspace'deki tüm paketleri (şu an için herhangi bir paket yok) derlemek için aşağıdaki komutu yeni oluşturduğumuz dizinde (`catkin_ws`) çalıştırıyoruz.
```
catkin_make
```
## Yarışma Deposunun Kurulması
* `catkin_ws` altında `src` isimli bir dizin bulunuyor. Tüm yarışma paketleri bu dizin altında bulunacak. Yarışma paketlerini github'dan alabilmek için aşağıdaki komutla git kuruyoruz.
```
sudo apt-get install git
```
* `src` dizinine gidip yarışma paketlerini bu dizine çekiyoruz. İki tane yarışma deposu var. `suruiha` deposu simülasyon ortamı ile ilgili paketleri içerirken, `suruiha_sample_team` deposu takımların kodlarını geliştirmelerinde kolaylık sağlayacak örnek paketleri içeriyor.
```
cd /home/teknofest/catkin_ws/src
git clone git@github.com:teknofest-suruiha/suruiha.git
git clone git@github.com:teknofest-suruiha/suruiha_sample_team.git
```
* `/home/teknofest/catkin_ws/src` altında `suruiha` ve `suruiha_sample_team` diye iki dizin oluşacak. `suruiha` dizini altında yarışmada kullanılacak tüm simülasyon modülleri ve kodları bulunuyor. `suruiha_sample_team` dizini yarışma kodlarını geliştirme ve İHA'ları kontrol etmeye örneklik oluşturacak kodları içeriyor.
* Tüm kurulum ortamının doğru şekilde kurulduğunu test etmek için aşağıdaki komutla yarışma paketlerini derliyoruz. `catkin_make` komutundan sonra derleme mesajları göreceksiniz. Eğer bu aşamada bir hata alırsanız bir önceki kurulum adımlarından birinde bir sorun olmuştur. Aldığınız hata mesajını suruiha slack kanalından veya github'daki issue kısmında bildiriniz.
```
cd /home/teknofest/catkin_ws
catkin_make
```
* Bu adımla birlikte `/home/teknofest/catkin_ws` dizini altında `devel` ve `build` dizinleri oluşturuldu.
* ROS geliştirme ortamının bizim paketlerimizi bulabilmesi için başlangıç betiğinde ve ortam değişkeninde değişiklik yapmamız gerekiyor. Aşağıdaki iki komutu terminal başlangıç betiğinin `/home/teknofest/.bashrc` sonuna ekliyoruz.
```
source /home/teknofest/catkin_ws/devel/setup.bash
export ROS_PACKAGE_PATH=$ROS_PACKAGE_PATH:/home/teknofest/catkin_ws/src
```
* Ayrıca Gazebo simülasyonunun bizim geliştirdiğimiz simülasyon eklentilerini ve modellerini bulabilmesi için aşağıdaki ortam değişkenlerini başlangıç betiğine eklememiz gerekiyor.
```
export GAZEBO_MODEL_PATH=/home/teknofest/catkin_ws/src/suruiha/uav_description/gazebo_models/
export GAZEBO_PLUGIN_PATH=/home/teknofest/catkin_ws/devel/lib/
```
## Simülasyonun Çalıştırılması ve Testi
* Yarışma ortamında iki tane farklı İHA bulunuyor; sabit kanatlı uçak **zephyr** ve çoklu döner kanatlı **iris**. Bu İHA'ları test etmek için bir tane basit dünya bulunuyor. Geniş düz bir alan ve ufak bir kalkış pisti.
* İHA'ları uçurabilmek için takımlar her bir İHA için ayrı bir kontrolcü geliştireceklerdir. Biz test edebilmek için klavyeden girilen komutlarla İHA'ları kontrol edeceğiz.
* Aşağıdaki komutla runway dünyasını çalıştırıyoruz. Bu dünyada sadece 6 tane **zephyr** ve **iris** İHA'ları bulunuyor. Bu dünyanın amacı sadece İHA'ları uçurmak ve havadayken kontrol etmek olduğu için şu an için gerekli olmayan yarışma modülleri çalışmıyor.
* Bu komut simülatör ortamını ve uçağı kontrol etmek için gerekli olan ROS modüllerini çalıştırıyor.
```
roslaunch uav_gazebo runway.launch
```

***
_Gazebo simülatörü ilk defa çalıştığında model veritabanını internetten yüklediği için açılışı gecikebiliyor. Bu sebeple sabırla simülatör ekranının gelmesini bekleyin_
***
* **Zephyr** uçağını simülasyonda kontrol etmek ve uçurmak için terminalde aşağıdaki komutları çalıştırıyoruz.
```
 rosrun sample_team keyboard_controller.py _name:=zephyr0
```
* Böylece _zephyr0_ isimli uçağı uçarmak istediğimizi klavye kontrolcüsüne belirtmiş oluyoruz.
* `_name:=` argumanı `keyboard_controler.py` tarafından hangi İHA'nın kontrol edileceğini, pozunu hangi ROS konusundan alacağını ve uçağı kontrol etmek için hangi ROS konusunun kullanılacağını belirliyor.
* Uçağı uçurmak için `a` tuşuna basıp motoru çalıştırıyoruz. Motorun gücü belirli bir seviyeye geldiğinde uçak kalkış yapacaktır. (_Yaklaşık 400'den sonra uçak ilerlemeye başlayacak ve kalkış yapacaktır._) Daha sonra `q` ve `e` tuşlarıyla uçağın sağ veya sola yönelmesini kontrol ediyoruz. Burada önemli olan basılan tuşların çalışabilmesi için terminal ekranının aktif olması gerekiyor. Yoksa basılan tuşlar `keyboard_controller.py` programı tarafından işlenmiyor.

* **Iris** quadrotor'u klavye ile kontrol etmek için yeni bir terminal ekranında aşağıdaki komutu çalıştırıyoruz.
```
rosrun sample_team keyboard_controller.py _name:=iris0
```
* Quadrator'un kalkışını sağlamak için yine `a` tuşuyla tüm motorlara aynı kalkış gücünü veriyoruz. Kalkıştan sonra quadrotor'un hareketini `w` ve `s` veya `q` ve `e` tuşlarıyla yönlendirebilirsiniz. (_Kalkış için 450 hızına kadar çıkmak gerekiyor._)
* Quadrator'u kontrol ederken dikkat edilmesi gereken diğer bir husus da motor kuvvetidir. Eğer motor kuvveti aynı kalırsa quadrator sürekli olarak yükselmeye devam edecektir. Quadrotor'u belirli yükseklikte tutmak için motor gücünü yüksekliğe göre dinamik olarak ayarlamak gerekmektedir.