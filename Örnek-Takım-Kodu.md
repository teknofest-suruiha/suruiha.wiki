Örnek yarışma takım kodları şu depoda bulunuyor: [https://github.com/teknofest-suruiha/suruiha_sample_team](https://github.com/teknofest-suruiha/suruiha_sample_team)

## Senaryo Parametreleri
Senaryo parametreleri Gazebo simülatörünü çalıştıran _launch_ dosyası ([run_scenario.launch](https://github.com/teknofest-suruiha/suruiha/blob/master/scenarios/launch/run_scenario.launch)) tarafından ROS parametre sunucusuna yükleniyor. _Parametre sunucusu hakkında detaylı bilgilere şuradan ulaşılabilir. [http://wiki.ros.org/Parameter Server](http://wiki.ros.org/Parameter%20Server)_

Örnek takım kodunda bulunan [scenario.py](https://github.com/teknofest-suruiha/suruiha_sample_team/blob/master/sample_team/src/sample_team/scenario.py) modülü parametre sunucusundan mevcut çalışan senaryoya ait parametreleri alır.

## İHA Seçimi
`run_uav.launch` takımın ROS düğümünü çalıştırır. Takımın ROS düğümü senaryoda listelenen İHA'lardan birisini kontrol etmeyi seçer. İHA seçilirken parametre olarak sağlanan `uav_index` parametresine göre hangi İHA'yı seçeceğini belirler. `uav_index` parametresini ROS düğümünde şu şekilde alınır;
```python
import sys
uav_index = int(sys.argv[1])
```
Takımın ROS düğümü ya `iris` ya da `zephyr` İHA'larından birini seçer. Seçilen İHA tipini `uav_index` ile birleştirip kontrol edeceği İHA'yı belirler. Mesela `uav_index`'in değeri `1` olsun. O halde ya `zephyr1` yada `iris1` İHA'sını kontrol etmesi gerekiyor.

[uav_controller.py](https://github.com/teknofest-suruiha/suruiha_sample_team/blob/master/sample_team/scripts/uav_controller.py) İHA seçimine bir örnektir. Bu örnek kodda `uav_controller` modülü gelen indeks parametresi çiftse `zephyr` seçiyor tekse `iris` seçiyor.

## Hava Trafik Yöneticisi
İHA'ların kalkış ve iniş yapabilmeleri için _Hava Trafik Kontrolcüsünden_ onay almaları gerekmektedir. Bunun için `/air_traffic_control` ROS servisine `AirTraffic` servis mesajı tipinde mesaj gönderirler. Her ROS servis mesajının `request` ve `response` diye iki alanı olur. `request` alanı `sender` ve `command` isminde iki alandan oluşuyor. Bu alanların veri tipi metin dizisi. `response` alanı metin dizisi tipindeki `result` alanına sahiptir. [air_traffic_manager.py](https://github.com/teknofest-suruiha/suruiha_sample_team/blob/master/sample_team/src/sample_team/air_traffic_manager.py) modülü tüm iletişimi basitleştirir. Mesela kalkış yapmak isteyen İHA bu modülün `takeoff_request` metodunu çağırır. Eğer bu method `True` dönerse İHA kalkış için izin almış ve kalkışa hazır demektir.

Aynı şekilde iniş yapmak isteyen İHA bu modülün `landing_request` metodunu çağırır. Metod `True` dönerse İHA iniş için onaylanmış demektir. Ayrıca iniş pozunu öğrenmek için de bu modülün `get_landing_pose` metodu çağırılır. Bu method iki tane 6 boyutlu liste geri döner. Bu listelerin ilki inişe başlanacak pozisyonu ve ikincisi inişin sonlanması gereken pozisyonu verir. Bu liste elemanlarının sırası şu şekildedir `x y z pitch roll yaw`.

## Haberleşme Modülü
İHA'lar birbirleriyle haberleşmek için direk olarak mesaj gönderemezler. Mesajlar yayınlama (_broadcast_) yöntemiyle gönderilir. Mesaj yayınlamak isteyen İHA `/comm_request` ROS konusuna `UAVMessage` tipinde bir mesaj gönderir. Haberleşme modülü ([comm_manager](https://github.com/teknofest-suruiha/suruiha/blob/master/suruiha_gazebo_plugins/src/comm_manager/comm_manager.cpp)) kendisine gelen mesajı alır ve gönderen İHA'nın haberleşme mesafesine giren İHA'lara bu mesajı yayınlar. İHA'lar bu mesajları kendi ROS mesaj dinleme kanallarından alırlar.

Örnek takım kodunda bulunan [comm_manager.py](https://github.com/teknofest-suruiha/suruiha_sample_team/blob/master/sample_team/src/sample_team/comm_manager.py) modülü belirli aralıklarla kendi pozisyonunu yayınlar ve kendisine diğer İHA'lardan gelen son poz mesajını saklar. `UAVMessage` mesaj tipinin `msg` alanı metin dizisi tipindedir. Dolayısıyla hangi veri tipinde mesaj göndermek istersek isteyelim göndermek istediğimiz mesajı önce metin dizisine dönüştürmemiz ve daha sonra mesajı alan tarafından da tekrar gerçek veri tipine dönüştürülmesi gerekir. Bu örnek kodda biz pozu metin dizisine dönüştürüp tekrar poz tipine dönüştürülmesi çok basit şekilde yapılmıştır. Daha karmaşık mesajlar göndermek için daha gelişmiş yöntemler kullanmak gerekir. Mesela gelen mesaj metin dizisinin başında bu mesajda kaç tip veri olduğunu söyleyen bir rakam ve her mesaj tipinin başında o mesajın karakter olarak uzunluğunu söyleyen bir rakam kullanmak gerekebilir.

## Puan Modülü
İHA takımı anlık olarak mevcut puanını `/score` ROS konusundan dinler. ROS konusunda yayınlanan mesajların tipi `UAVScore`'dur. `UAVScore`, `area_score`, `detection_score`, `tracking_score` ve `total_score` alanlarına sahiptir. Bu alanların veri tipi reel sayıdır. Her bir alan 0 ile 100 arasında değer alır. Bu değerler [score_calculator](https://github.com/teknofest-suruiha/suruiha/blob/master/suruiha_gazebo_plugins/src/score_calculator/score_calculator.cpp) modülü tarafından belirli aralıklarla hesaplanarak yayınlanır. Örnek takım kodunda [score_manager](https://github.com/teknofest-suruiha/suruiha_sample_team/blob/master/sample_team/src/sample_team/score_manager.py) puan ROS konusunu dinleyip mevcut puanı diğer modüllere sunar.

## Terörist Tanıma
İHA takımının terörist tanıma ve takip etmeden puan alabilmesi için puanlama modülünün dinlediği ROS konularına mesaj göndermesi gerekir. 

Simülasyon terörist tanıma puanlama modülü `terrorist_detection` ROS konusunu dinler. Bu konu `std_msgs/String` veri tipinde mesaj almaktadır. Terörist tanıma puanlamanın amacı teröristlerin çıktığı binayı hareket etmeye başladıkları süreden itibaren en erken haber vermeye göre puanlanır. Yanlış bildirimler alınacak puanın düşmesine yol açar.

Simülasyon terörist takip puanlama modülü `terrorist_tracking` ROS konusunu dinler. Bu konu `UAVTracking` tipinde mesajlar alır. `UAVTracking` tipi `names` ve `poses` liste tipinde alanlara sahiptir. İHA takımı gördüğü terröstlerin model ismini ve pozisyonunu puanlama modülüne gönderir. İHA takımının gönderdiği terörist patikası simülasyondaki asıl patika ile _dinamik zaman bükmesi_ algoritmasıyla karşılaştırılır. Modül, iHA takımından gelen patikanın gerçek patikaya olan yakınlığı oranında puan hesaplar.

Örnek kodda [terrorist_detector.py](https://github.com/teknofest-suruiha/suruiha_sample_team/blob/master/sample_team/src/sample_team/terrorist_detector.py) modülü gelen sensörden gelen mesajları değerlendirerek. Terörist tanıma ve takip modüllerinin puanlaması için gerekli mesajları gönderir.

## Görev Planlayıcısı
Örnek kodda çok basit bir görev planlayıcısı modülü ([task_planner.py](https://github.com/teknofest-suruiha/suruiha_sample_team/blob/master/sample_team/src/sample_team/task_planner.py)) çalışmaktadır. Bu modül en basit şekliyle durum tabanlı bir planlıyıcıdır. Önce kalkış durumunda göre İHA'nın kalkış yapmasını sağlar. Sonra kalkış durumu tamamlanınca görev noktalarını takip etme durumuna geçer. İHA'yı o İHA tipi için geliştirdiğimiz örnek üst seviye kontrolcüyü ([zephyr_controller.py](https://github.com/teknofest-suruiha/suruiha_sample_team/blob/master/sample_team/src/sample_team/zephyr_controller.py) [iris_controller.py](https://github.com/teknofest-suruiha/suruiha_sample_team/blob/master/sample_team/src/sample_team/iris_controller.py)) kullanarak yapar. Bu örnek görev yöneticisi tüm görev noktalarını gezince inişe geçer. Takımların gözlemlenen alanı mümkün olduğunca arttırmak için İHA'ların havada kalması önemlidir. Bu duruma tek istisna pil durumudur. Eğer İHA'nın pili bitmeye yakınsa iniş yapıp pilini değiştirip tekrar görevine devam etmesi gerekir.

## Zephyr Üst Seviye Kontrolcüsü
Zephyr tipinde İHA'yı kontrol etmek için bir tane basit bir üst seviye kontrolcü ([zephyr_controller.py](https://github.com/teknofest-suruiha/suruiha_sample_team/blob/master/sample_team/src/sample_team/zephyr_controller.py)) geliştirdik. Bu üst seviye kontrolcü sayesinde görev planlaması yaparken uçağın kalkışı ve havada kalması gibi detaylarla uğraşmıyoruz. Bu kontrolcüye İHA'nın yapması gereken görevi söylüyoruz tüm her şey modül tarafından gerçekleştiriliyor. *Bu kontrolcünün amacı takımlara örnek oluşturmasıdır. Bundan daha iyi çalışan kontrolcüler geliştirmek mümkündür.*

Bu kontrolcü kullanılarak İHA'nın kalkışı, inişi, bir pozisyona ve yüksekliğe gitmesi mümkün olmaktadır.

## Iris Üst Seviye Kontrolcüsü
Iris tipinde İHA'yı kontrol etmek için üst seviye kontrolcü ([iris_controller.py](https://github.com/teknofest-suruiha/suruiha_sample_team/blob/master/sample_team/src/sample_team/iris_controller.py)) geliştirdik. Bu üst seviye kontrolcü sayesinde alt seviye detaylarla uğraşmadan İHA'ya görev seviyesinde komutlar verebiliyoruz. *Bu kontrolcünün amacı takımlara örnek oluşturmasıdır. Bundan daha iyi çalışan kontrolcüler geliştirmek mümkündür.*

Bu kontrolcü kullanılarak İHA'nın kalkışı, inişi, bir pozisyona ve yüksekliğe ulaşması ve belirli bir pozisyon ve yükseklikte sabit kalması mümkün olmaktadır.