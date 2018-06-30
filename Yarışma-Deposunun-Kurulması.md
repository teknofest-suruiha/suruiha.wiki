* Yarışma deposu bir kaç tane ROS paketinden oluşmaktadır. Bu sebeple önce ROS paketlerinin geliştirme ortamı olan ROS _caktin workspace_ oluşturmamız gerekiyor.
## ROS Geliştirme Ortamının Kurulması
* ROS geliştirme ortamının terminalden ulaşılabilmesi için kurulum betiğini terminal'in başlangıç betiğine ekliyoruz.
  * `/home/teknofest/.bashrc` dosyasının sonuna aşağıdaki betiği ekliyoruz. Dosyayı kaydedip kapatıyoruz. Bizim Ubuntu kullanıcı adımız teknofest olduğu için patikamız bu şekilde oluyor. Sizin bilgisayarınızda `/home/<username>/.bashrc` şeklinde olacaktır.
```
source /opt/ros/kinetic/setup.bash
```
* Yaptığımız değişikliğin etkin olabilmesi için mevcut terminali kapatıp yeni bir terminal açıyoruz.
* _catkin workspace_ için ev dizininimizde yeni bir klasör oluşturuyoruz.
```
mkdir -p ~/catkin_ws/src
```
* _catkin workspace_'i etkinleştirmek için workspace'deki tüm paketleri (şu an için herhangi bir paket yok) derlemek için aşağıdaki komutu yeni oluşturduğumuz dizinde (`catkin_ws`) çalıştırıyoruz.
```
catkin_make
```
## Yarışma Deposunun Kurulması
* `catkin_ws` altında `src` isimli bir dizin bulunuyor. Tüm yarışma paketleri bu dizin altında bulunacak. Yarışma paketlerini github'dan alabilmek aşağıdaki komutla git kuruyoruz.
```
sudo apt-get install git
```
* `src` dizinine gidip yarışma paketlerini bu dizine çekiyoruz.
```
cd /home/teknofest/catkin_ws/src
git clone git@github.com:okanasik/suruiha.git
```
* `/home/teknofest/catkin_ws/src` altında `suruiha` diye bir dizin oluşacak. `suruiha` dizini altında yarışmada kullanılacak tüm simülasyon modülleri ve kodları bulunuyor.
* Tüm kurulum ortamının doğru şekilde kurulduğunu test etmek için aşağıdaki komutla yarışma paketlerini derliyoruz. `catkin_make` komutundan sonra derleme mesajları göreceksiniz. Eğer bu aşamada bir hata alırsanız bir önceki kurulum adımlarından birinde bir sorun olmuştur. Aldığınız hata mesajını suruiha slack kanalından veya github'daki issue kısmında bildiriniz.
```
cd /home/teknofest/catkin_ws
catkin_make
```
* Bu adımla birlikte `/home/teknofest/catkin_ws` dizini altında `devel` ve `build` dizinleri oluşturuldu.
* ROS geliştirme ortamının bizim paketlerimizi bulabilmesi için bir betiği başlangıca eklememiz ve ortam değişkeninde değişiklik yapmamız gerekiyor. Aşağıdaki iki komutu terminal başlangıç betiğinin `/home/teknofest/.bashrc` sonuna ekliyoruz.
```
source /home/teknofest/catkin_ws/devel/setup.bash
export ROS_PACKAGE_PATH=/home/teknofest/catkin_ws/src
```
* Gazebo simülasyonunun bizim geliştirdiğimiz simülasyon eklentilerini ve modellerini bulabilmesi için aşağıdaki ortam değişkenlerini başlangıç betiğine eklememiz gerekiyor.
```
export GAZEBO_MODEL_PATH=/home/teknofest/catkin_ws/src/suruiha/uav_description/gazebo_models/
export GAZEBO_PLUGIN_PATH=/home/teknofest/catkin_ws/devel/lib/
```
## Simülasyonun Çalıştırılması ve Testi
