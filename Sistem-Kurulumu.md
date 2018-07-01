## Kullanılacak sistem ve programlar
* Ubuntu 16.04 64-bit
* ROS kinetic
* Gazebo9
* Bu depoda yayınlanan kodlar

***
Bu sistemin VMWare Workstation programıyla hazırlanmış bir sanal makina olarak kurulmuş versiyonunu şu adresten [https://yadi.sk/d/0jjqnmqq3YdzU5](https://yadi.sk/d/0jjqnmqq3YdzU5) indirebilirsiniz. Sanal makinanın kullanıcı adı `teknofest` şifresi de `teknofest`. Bu sistemi çalıştırmak için VmWare Workstation Player programının bilgisayarınızda kurulu olması gerekmektedir. Windows işletim sistemleri için şu adresten [https://my.vmware.com/en/web/vmware/free#desktop_end_user_computing/vmware_workstation_player/14_0](https://my.vmware.com/en/web/vmware/free#desktop_end_user_computing/vmware_workstation_player/14_0) indirilebilir. Simulasyon ortamı kendi başına çok fazla kaynak tükettiği için sanal makina yerine kendi bilgisayarlarınıza kurulum yapmanız çalışma performansınızı daha fazla arttıracaktır.
***



### ROS Kinetic Kurulumu
* ROS depolarını Ubuntu'nun paket yöneticisine ekliyoruz. Bunun için Ubuntu'da terminal programını çalıştırıyoruz ve aşağıdaki komutu çalıştırıyoruz. Buradan sonra belirtilen komutlar terminal programında çalıştırılacak.

```
sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'
```

* Ubuntu paket yöneticisi tarafından kullanılan depo anahtarlarını alıyoruz.

```
sudo apt-key adv --keyserver hkp://ha.pool.sks-keyservers.net:80 --recv-key 421C365BD9FF1F717815A3895523BAEEB01FA116
```

* Yeni eklediğimiz depodaki paketlere ulaşmak için paket yöneticisini güncelliyoruz.

```
sudo apt-get update
```
* ROS paketlerini kuruyoruz.
```
sudo apt-get install ros-kinetic-desktop
```
### Gazebo9 Kurulumu
* Gazebo depolarını Ubuntu'nun paket yöneticisine ekliyoruz.
```
sudo sh -c 'echo "deb http://packages.osrfoundation.org/gazebo/ubuntu `lsb_release -cs` main" > /etc/apt/sources.list.d/gazebo-latest.list'
```
* Depo anahtarlarını kuruyoruz.
```
wget http://packages.osrfoundation.org/gazebo.key -O - | sudo apt-key add -
```
* Paket yöneticisini güncelliyoruz.
```
sudo apt-get update
```
* Kullanılacak Gazebo paketlerini kuruyoruz.
```
sudo apt-get install gazebo9 libgazebo9-dev
```
* Ayrıca ROS ve Gazebo simülasyonunun birlikte kullanılmasını sağlayan paketi gazebo_ros paketini kuruyoruz.
```
sudo apt-get install ros-kinetic-gazebo9-ros
```


