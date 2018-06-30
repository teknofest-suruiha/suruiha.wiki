## Kullanılacak sistem ve programlar
* Ubuntu 16.04 64-bit
* ROS kinetic
* Gazebo9
* Bu depoda yayınlanan kodlar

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




