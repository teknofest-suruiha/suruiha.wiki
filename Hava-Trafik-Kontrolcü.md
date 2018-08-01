İHA'lar kalkış ve iniş için _Hava Trafik Kontrolü (HTK)_'ünden izin alması gerekiyor. HTK gelen talepleri ilk gelenden başlayarak değerlendiriyor. Takımlar kalkış ve iniş taleplerini `air_traffic_control` ROS servisine gönderdiği mesajlarla iletiyor. `air_traffic_control` ROS servisinin `sender` ve `command` istek alanları, `result` adında da cevap alanı var. Bu veri alanlarının tipi metin dizisidir. İHA'ların HTK gönderebileceği  `command` metin dizileri sadece şunlardan oluşabilir:
```
STATUS
TAKEOFF_REQUEST
LANDING_REQUEST
LANDING_POSE
``` 
Verilen komutlar HTK tarafından işleniyor ve `result` veri alanında aşağıdaki metin dizilerinden birisi veya poz verileri metin dizisi olarak geri dönülecek:
```
AVAILABLE
TAKEN
ALLOCATED_TO_LAND
ALLOCATED_TO_TAKEOFF
READY_TO_TAKEOFF
```
* Eğer `STATUS` komutu gelirse HTK, başka İHA pisti kullanıyorsa `TAKEN`, eğer pist servis mesajı gönderenenin kullanımına verilmişse `READY_TO_TAKEOFF` veya pist kullanıma açıksa `AVAILABLE` mesajı geri dönecek.
* Eğer `TAKEOFF_REQUEST` komutu gelirse HTK, pist başka İHA tarafından kullanılıyorsa `TAKEN`, eğer pist kullanılmaya uygunsa `ALLOCATED_TO_TAKEOFF` mesajı geri dönecek.
* Eğer `LANDING_REQUEST` komutu gelirse HTK, pist başka İHA tarafından kullanılıyorsa `TAKEN`, eğer kullanılmaya uygunsa `ALLOCATED_TO_LAND` mesajı geri dönecek.
* Eğer `LANDING_POSE` komutu gelirse HTK, pistin inişe başlanacağı noktasının dünyadaki pozunu metin dizisi olarak dönecek. Mesela `{x: 100, y:200, z:50, roll:0.1, pitch:0.4, yaw:1.2}` pozu şu şekilde metin dizisi olarak dönülecektir; `100 200 50 0.1 0.4 1.2`
***
Eğer bir İHA'ya pistin kullanımı verilmişse, diğer kalkış veya iniş yapmak isteyen İHA'lar kendilerin izin verilene kadar bekliyeceklerdir. Kendilerine izin verilip verilmediğini de belirli aralıklarla HTK'üne `TAKEOFF_REQUESt` veya `LANDING_REQUESt` komutu göndererek yapabilirler.

Kalkış yapmak isteyen İHA'lar `TAKEOFF_REQUEST` komutu gönderip olumlu cevap alınca, HTK o İHA'yı kalkış noktasına yerleştiriyor. Daha sonra İHA `STATUS` komutu gönderek İHA'nın kalkış noktasına HTK tarafından yerleştirilip yerleştirilmediğini öğreniyor. Eğer İHA kalkış yerindeyse, HTK `READY_TO_TAKEOFF` durum mesajını ilgili İHA'ya gönderiyor. Bu mesajı alan İHA'ya artık kalkışa hazır hale gelmiş oluyor. Kalkış yapan İHA'lar kalkış noktasından belirli uzaklığa ulaştıklarında, pist diğer İHA'lar tarafından kullanılabilir oluyor.

İniş yapan İHA'ların hızları belirli değerin altındaysa neredeyse duracak kadar yavaşlamışlarsa, yerden yükseklikleri belirli bir değerden azsa ve pist alanındaysalar iniş işleminin başarıyla gerçekleştiği kabul edilip HTK tarafından simülasyonun başındaki pozisyonuna yerleştiriliyor.


