Takım kodlarını yarıştırmak için iki ayrı çalıştırma (_launch_) dosyası kullanıyoruz. Simülasyon senaryosunu çalıştırmak için `scenarios` ROS paketindeki `run_scenario.launch` dosyasını `scenario` parametresiyle çalıştırıyoruz. `scenario` parametresi yüklenecek senaryo _yaml_ dosyasını ve kullanılacak dünya (_*.world_) dosyasını belirler. Örnek bir kullanımı şu şekildedir:
```bash
roslaunch scenarios run_scenario.launch scenario:=test0
```
Bu komut `test0` isimli senaryonun parametrelerini ROS parametre sunucusuna yükler ve `test0` isimli simülasyon dünyasını `uav_gazebo` ROS paketindeki `worlds` dizininden bularak Gazebo'da çalıştırır.