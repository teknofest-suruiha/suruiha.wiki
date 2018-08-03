## Senaryo Parametreleri
Senaryo parametreleri Gazebo simülatörünü çalıştıran betik tarafından ROS parametre sunucusuna yüklüyor. _Parametre sunucusu hakkında detaylı bilgilere şuradan ulaşılabilir. [http://wiki.ros.org/Parameter Server](http://wiki.ros.org/Parameter%20Server)_

Örnek takım kodunda bulunan `src/sample_team/scenario.py` modülü parametre sunucusundan mevcut çalışan senaryoya ait parametreleri alıyor.

## İHA Seçimi
`run_uav.launch` takımın ROS düğümünü çalıştırır. Takımın ROS düğümü senaryoda listelenen İHA'lardan birisini kontrol etmeyi seçer. İHA seçilirken parametre olarak sağlanan `uav_index` parametresine göre hangi İHA'yı seçeceğini belirler. `uav_index` parametresini ROS düğümünde şu şekilde alınıyor;
```python
import sys
uav_index = int(sys.argv[1])
```
Takımın ROS düğümü ya `iris` ya da `zephyr` İHA'larından birini seçer. Seçilen İHA tipini `uav_index` ile birleştirip kontrol edeceği İHA'yı belirler. Mesela `uav_index`'in değeri `1` olsun. O halde ya `zephyr1` yada `iris1` İHA'sını kontrol etmesi gerekiyor.