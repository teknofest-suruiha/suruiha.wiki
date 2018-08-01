Senaryo parametreleri senaryo çalıştırıldığında otomatik olarak ROS parametre sunucusuna yüklenir. Detaylı bilgi için [Senaryonun Çalıştırılması](Senaryonun-Çalıştırılması) sayfasına bakınız. Daha sonra çalıştırılan İHA ROS düğümlere parametre sunucusundan bu parametrelere ulaşabilir. Detaylı bilgi için [Örnek Takım](Örnek-Takım) sayfasının ilgili kısmına bakınız.

Parametreler ve değer aralıkları:
* `num_uavs` 1'den N'e kadar tam sayı. Senaryoda kaç tane İHA'nın kullanılacağını belirler.
* `comm_distance` 0'dan N'ye kadar reel sayı. Birimi metredir. İki İHA'nın haberleşebilmesi için aralarında olması gereken en büyük uzaklıktır. Eğer iki İHA bu mesafeden daha uzaksa birbirlerine, gönderdikleri mesajlar birbirlerine ulaşmayacaktır.
* `area_size` sözlük (dict) tipinde bir parametre ve `width` ve `height` diye iki tane anahtarı var. Bu anahtarlar 500 ve 10000 arasında tam sayı değeri alıyor ve birimleri metre. `width`, senaryoda aranması gereken alanın x eksenindeki toplam mesafesini ifade eder. `height`, senaryoda aranması gereken alanın y eksenindeki toplam mesafesini ifade eder.
* `runway` sözlük (dict) tipinde bir parametre ve `left_bottom` ve `right_top` olmak üzere iki anahtarı var. Bu anahtarlar da sözlük tipinde değer tutuyorlar. Bu değerin `x` ve `y` olmak üzere iki tane parametresi var. Bu parametrelerin tipi reel sayı ve birimi metredir. Alabileceği değerler -5000 ile 5000 arasındadır.
* `uavs` liste tipinde bir parametre ve her eleman sözlük tipinde değer ifade ediyor. Bu sözlüğün `index`, `type`, `sensor` ve `battery` diye anahtarları vardır.
  * `index` anahtarı 0 ile N arasında tam sayı alır. Özellikleri verilen İHA'nın indeksini verir.
  * `type` anahtarın işaret ettiği değer sadece iki değişik sözcük dizisi alabiliyor; `zephyr` ve `iris`. 
  * `sensor` anahtarı başka bir sözlük tipinde parametreye işaret eder. Bu değerin `min_height` ve `max_height` adında iki tane anahtarı vardır. Bu değerler 0 ile 5000 arasında değişen reel sayıdır. Birimi metredir. Bu İHA'nın hangi yükseklikteyken nesneleri tanıyabileceğini belirtir.
  * `battery_capacity` anahtarı bu İHA'nın pil kapasitesini gösterir. 100 ile 10000 arasındadır. Her İHA tipinin pil tüketim çarpanları tüm yarışma boyunca sabit kalacağı için her takım bu sayıyı kullanıp her İHA'nın yaklaşık ne kadar süre havada kalabileceğini hesaplayabilir.

## Örnek Senaryo yaml dosyası
```yaml
num_uavs: 2
comm_distance: 10000
area_size: {
  width: 1000,
  height: 1000
}
runway: {
  left_bottom: {
    x: 980,
    y: -1000
  },
  right_top: {
    x: 1000,
    y: -800
  }
}
uavs: [
  {
  index: 0,
  type: 'zephyr',
  sensor: {
    min_height: 30,
    max_height: 100
  },
  battery_capacity: 1000
  },
  {
  index: 0,
  type: 'iris',
  sensor: {
    min_height: 30,
    max_height: 100
  },
  battery_capacity: 1000
  },
  {
  index: 1,
  type: 'zephyr',
  sensor: {
    min_height: 50,
    max_height: 100
  },
  battery_capacity: 1000
  },
  {
  index: 1,
  type: 'iris',
  sensor: {
    min_height: 10,
    max_height: 100
  },
  battery_capacity: 1000
  }
]
```