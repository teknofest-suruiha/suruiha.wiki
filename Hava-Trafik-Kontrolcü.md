İHA'larin kalkış ve iniş için _Hava Trafik Kontrolü (HTK)_'nden izin alması gerekir. HTK gelen talepleri ilk gelenden başlayarak değerlendirir. Takımlar kalkış ve iniş taleplerini `air_traffic_control` ROS servisine gönderdikleri mesajlarla iletir. `air_traffic_control` ROS servisinin `sender` ve `command` istek alanları, `result` adında da cevap alanı var. Bu veri alanlarının tipi metin dizisidir. İHA'ların HTK'ya gönderebileceği  `command` metin dizileri sadece şunlardan birisi olabilir:
```
STATUS
TAKEOFF_REQUEST
LANDING_REQUEST
LANDING_POSE
``` 
Verilen komutlar HTK tarafından işlenir ve `result` veri alanında aşağıdaki metin dizilerinden birisi veya iniş başlangıç poz verisi metin dizisi olarak geri dönülür:
```
AVAILABLE
TAKEN
ALLOCATED_TO_LAND
ALLOCATED_TO_TAKEOFF
READY_TO_TAKEOFF
LANDED
```
* Eğer `STATUS` komutu gelirse HTK, başka İHA pisti kullanıyorsa `TAKEN`, eğer pist mesajı gönderenin kullanımına verilmişse `READY_TO_TAKEOFF`, `ALLOCATED_TO_LAND`, `ALLOCATED_TO_TAKEOFF` veya `LANDED` mesajlarından birini geri döner. Eğer pist kullanıma açıksa `AVAILABLE` mesajını geri döner.
* Eğer `TAKEOFF_REQUEST` komutu gelirse HTK, pist başka İHA tarafından kullanılıyorsa `TAKEN`, eğer pist kullanılmaya uygunsa `ALLOCATED_TO_TAKEOFF` mesajı geri döner.
* Eğer `LANDING_REQUEST` komutu gelirse HTK, pist başka İHA tarafından kullanılıyorsa `TAKEN`, eğer kullanılmaya uygunsa `ALLOCATED_TO_LAND` mesajı geri döner.
* Eğer `LANDING_POSE` komutu gelirse HTK, pistin inişe başlanacağı noktasının dünyadaki pozunu metin dizisi olarak döner. Mesela `{x: 100, y:200, z:50, roll:0.1, pitch:0.4, yaw:1.2}` pozu şu şekilde metin dizisi olarak dönülür; `100 200 50 0.1 0.4 1.2`
***
Eğer bir İHA'ya pistin kullanımı verilmişse, diğer kalkış veya iniş yapmak isteyen İHA'lar kendilerine izin verilene kadar bekler. Kendilerine izin verilip verilmediğini de belirli aralıklarla HTK'ya `TAKEOFF_REQUEST` veya `LANDING_REQUEST` komutu göndererek yaparlar. Diğer bir yöntem de `STATUS` komutu gönderip `AVAILABLE` mesajı alana kadar beklemek.

Kalkış yapmak isteyen İHA'lar `TAKEOFF_REQUEST` komutu gönderip olumlu cevap alınca, HTK o İHA'yı kalkış noktasına yerleştirir. Daha sonra İHA `STATUS` komutu gönderek İHA'nın kalkış noktasına HTK tarafından yerleştirilip yerleştirilmediğini kontrol eder. Eğer İHA kalkış yerine getirilmişse, HTK `READY_TO_TAKEOFF`  mesajını geri döner. Bu mesajı alan İHA artık kalkışa hazır hale gelmiş olur. Kalkış yapan İHA'lar kalkış noktasından belirli uzaklığa ulaştıklarında, pist diğer İHA'lar tarafından kullanılabilir.

İniş yapan İHA'ların hızları belirli değerin altındaysa neredeyse duracak kadar yavaşlamışlarsa, yerden yükseklikleri belirli bir değerden azsa ve pist alanındaysalar iniş işleminin başarıyla gerçekleştiği kabul edilip HTK tarafından simülasyonun başındaki pozisyonuna yerleştirilir. (_Simülasyonun başında İHA'lar pistin en önünde sırayla dizili bulunurlar._)

HTK ile İHA'ların arasındaki mesajlaşmanın nasıl olabileceğine dair daha iyi fikir sahip olmak için [air_traffic_manager](https://github.com/teknofest-suruiha/suruiha_sample_team/blob/master/sample_team/src/sample_team/air_traffic_manager.py) modülü incelenebilir.


