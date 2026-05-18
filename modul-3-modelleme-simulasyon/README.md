# 🌐 Modül 3: Modern Modelleme ve Simülasyon

Bu modül; karmaşık sistemlerin ajan tabanlı (Agent-Based) modellenmesini, robotik ve otonom araç simülasyonlarının mimarisini (ROS2, Gazebo, CARLA), fiziksel sensör modellerini ve yapay zeka modellerini eğitmek amacıyla kullanılan sentetik veri üretim metodolojilerini (Sim-to-Real) kapsar.

---

## 👥 1. Ajan Tabanlı Modelleme (Agent-Based Modeling - ABM)

Ajan tabanlı modelleme, bağımsız kararlar alabilen bireysel aktörlerin (ajanların) birbirleriyle ve çevreleriyle olan etkileşimleri sonucunda sistem düzeyinde nasıl karmaşık ve beklenmeyen kolektif davranışların (emergence) ortaya çıktığını simüle eder.

### A. Craig Reynolds Boids Algoritması (Sürü Simülasyonu)
Kuş sürülerinin veya balık okullarının kolektif hareketini modellemek için Craig Reynolds tarafından geliştirilen ve donanım seviyesinde paralel olarak koşan üç temel kurala dayalı vektörel algoritmadır.

```
       1. Separation (Ayrılma)       2. Alignment (Hizalanma)      3. Cohesion (Uyum)
             \   |   /                      \   \   \                     \  |  /
            <- (Ajan) ->                    (Ajan) --->                 --> (Ajan) <--
             /   |   \                      /   /   /                     /  |  \
```

Her bir $i$ ajanı için anlık ivmelenme (yönlendirme kuvveti - $F_i^{steer}$) şu kuralların ağırlıklı toplamıdır:
$$F_i^{steer} = w_{sep} v_i^{sep} + w_{ali} v_i^{ali} + w_{coh} v_i^{coh}$$

#### 1. Ayrılma (Separation)
Ajanların birbirine çok yaklaşarak çarpışmasını engeller. Yerel komşuluk yarıçapı $r_{sep}$ içindeki komşu ajanlar $j$ ile $i$ arasındaki vektörel itme:
$$v_i^{sep} = -\sum_{j \neq i, ||r_j - r_i|| < r_{sep}} \frac{r_j - r_i}{||r_j - r_i||^2}$$

#### 2. Hizalanma (Alignment)
Ajanların yerel komşularıyla aynı yöne doğru hareket etmesini sağlar. $r_{ali}$ yarıçapındaki komşuların ortalama hız vektörüne yönelim:
$$v_i^{ali} = \left( \frac{1}{N_{local}} \sum_{j \neq i, ||r_j - r_i|| < r_{ali}} v_j \right) - v_i$$

#### 3. Uyum (Cohesion)
Ajanların sürüden kopmamasını, yerel komşularının kütle merkezine (center of mass) doğru yönelmesini sağlar:
$$v_i^{coh} = \left( \frac{1}{N_{local}} \sum_{j \neq i, ||r_j - r_i|| < r_{coh}} r_j \right) - r_i$$

---

### B. Hücresel Otomat (Cellular Automata) ve Salgın Modellemesi
Ayrık uzay ve zamanda çalışan, komşuluk ilişkilerine göre durum değiştiren matematiksel ızgara sistemleridir.

#### Conway's Game of Life Kuralları
2B bir matriste her hücre Canlı (1) veya Ölü (0) olabilir. Durum geçişleri 8'li komşuluk sayısına ($N$) bağlıdır:
1. **Yalnızlık (Underpopulation):** Canlı hücrenin $N < 2$ komşusu varsa ölür (0).
2. **Hayatta Kalma:** Canlı hücrenin $N = 2$ veya $N = 3$ komşusu varsa canlı kalır (1).
3. **Aşırı Nüfus (Overpopulation):** Canlı hücrenin $N > 3$ komşusu varsa ölür (0).
4. **Üreme (Reproduction):** Ölü hücrenin tam olarak $N = 3$ komşusu varsa canlanır (1).

#### SIR (Susceptible-Infectious-Recovered) Salgın Modeli
Toplumdaki bireylerin durum geçişlerini diferansiyel denklemlerle modelleyen temel ABM yapısı:
$$\frac{dS}{dt} = -\beta \frac{S \cdot I}{N}$$
$$\frac{dI}{dt} = \beta \frac{S \cdot I}{N} - \gamma I$$
$$\frac{dR}{dt} = \gamma I$$

Burada $\beta$ bulaşma hızını, $\gamma$ ise iyileşme hızını temsil eder. Ajan tabanlı simülasyonda her ajan bu durumlardan birine sahiptir ve uzayda rastgele gezinirken temas halinde durum geçiş matrisine göre enfekte olur.

---

## 🤖 2. Otonom Sistem Simülasyonları

Otonom araçların ve robotların gerçek dünyada test edilmesi yüksek maliyetli ve tehlikelidir. Simülasyon ortamları, bu sistemlerin kontrol algoritmalarının güvenle geliştirilmesini sağlar.

### A. ROS2 (Robot Operating System) ve tf2 Kütüphanesi
ROS2, DDS veri yolu üzerinde koşan, otonom sistemler için standartlaştırılmış robotik ara yazılımıdır (middleware).

#### Düğüm (Node) Tipleri ve Yaşam Döngülü Düğümler (Lifecycle Nodes)
Güvenlik açısından kritik robotik uygulamalarda, düğümlerin durumları deterministik olmalıdır. ROS2 Lifecycle Nodes şu durumları yönetir:
- **Unconfigured (Yapılandırılmamış):** Düğüm belleğe yüklendi ancak kaynaklar ayrılmadı.
- **Inactive (Pasif):** Parametreler yüklendi, yayıncılar oluşturuldu ancak veri akışı durduruldu.
- **Active (Aktif):** Tüm veri döngüleri çalışıyor.
- **Finalized (Sonlandırılmış):** Kaynaklar serbest bırakıldı.

```
       [ Unconfigured ] ---------> (Configure) ---------> [ Inactive ]
              ^                                                 |
              | <------- (Cleanup) <------- (Activate) <--------+
              |                                                 v
              +----------------- (Deactivate) <--------- [ Active ]
```

#### tf2 Koordinat Dönüşüm Ağacı
Robotun üzerindeki sensörlerin, tekerleklerin ve haritanın koordinat sistemleri (frames) birbirine bağlı bir ağaç yapısında (`tf2 tree`) modellenir. Örneğin:
`/map -> /odom -> /base_link -> /laser_link`

Herhangi bir zaman diliminde lazer sensöründen alınan 2B nokta bulutu ($p_{laser}$), tf2 ağacı üzerindeki homojen dönüşüm matrisleri ($T_{B}^A$) çarpılarak doğrudan küresel harita koordinat sistemine ($p_{map}$) dönüştürülür:
$$p_{map} = T_{odom}^{map} \cdot T_{base\_link}^{odom} \cdot T_{laser\_link}^{base\_link} \cdot p_{laser}$$

Burada dönüşüm matrisleri kuaterniyonlar (quaternions: $x, y, z, w$) ile rotasyonu ve ötelemeyi ifade eder.

---

### B. Fizik Motorları (Gazebo & CARLA) ve Sensör Modelleme
Gerçekçi simülasyonlar, fizik motorlarının doğruluğuna dayanır.

#### Fizik Çözücü Algoritmaları
- **ODE (Open Dynamics Engine):** Rijit cisim dinamikleri için LCP (Linear Complementarity Problem) çözücülerini kullanır. Robot eklemleri ve temas mekaniklerinde son derece hızlıdır.
- **NVIDIA PhysX:** CARLA ve Isaac Sim tarafından kullanılır. GPU üzerinde binlerce cismin temas, sürtünme ve çarpışma fiziklerini gerçek zamanlı çözer.

#### LiDAR Sensör Işın İzleme (Ray-Casting) Matematiği
LiDAR sensörü simüle edilirken, sensör merkezinden dışarı doğru belirli açısal adımlarla ($\Delta\theta$, $\Delta\phi$) sanal lazer ışınları (Rays) fırlatılır. Her bir ışın için 3D sahnedeki üçgen mesh yapısıyla kesişim noktası (Ray-Triangle Intersection) hesaplanır. Kesişim noktası bulmak için **Möller-Trumbore Algoritması** kullanılır:
$$T(t) = (1-u-v)P_0 + uP_1 + vP_2$$

Hesaplanan mesafe $d = ||T(t) - P_{sensor}||$ değerine Gaussian sensör gürültüsü ($w \sim \mathcal{N}(0, \sigma^2)$) eklenerek gerçekçi nokta bulutu (Point Cloud) üretilir.

---

## 🖼️ 3. Sentetik Veri Üretimi ve Sim-to-Real Köprüsü

Simülasyonda eğitilen yapay zeka modelleri (örneğin kamera görüntülerinden şerit takip eden evrişimli sinir ağları) doğrudan gerçek dünyaya alındığında çalışmaz. Bu duruma **Sim-to-Real Gap (Simülasyondan Gerçeğe Uçurumu)** denir.

### A. Domain Randomization (Alan Rastgeleleştirmesi)
Simülasyondaki ortamın gerçek dünyaya mükemmel şekilde benzemesi imkansızdır. Biz de ortamı benzersiz kılmak yerine, fiziksel parametreleri ve görselleri yapay zekanın ezberleyemeyeceği kadar geniş bir aralıkta rastgele değiştiririz:
- **Görsel Alan:** Dokular (textures), ışık açıları, gölge yoğunlukları, kamera kontrast ve gürültü seviyeleri her sahnede rastgele atanır.
- **Fiziksel Alan:** Tekerlek sürtünme katsayıları ($\mu$), cisimlerin kütleleri ($m$), motor tork sınırları, sensör gecikmeleri rastgele değiştirilir.

Yapay zeka bu kaotik simülasyon dünyasında başarılı olmayı öğrendiğinde, gerçek dünyayı simülasyondaki milyonlarca rastgele durumdan "sadece biri" olarak algılar ve sorunsuz çalışır (**Robustness**).

### B. Domain Adaptation ve CycleGAN
Eğer fiziksel gerçeklik çok yüksek olmak zorundaysa, simülasyondan alınan sentetik görüntüler yapay sinir ağları ile gerçekçi görüntülere dönüştürülür. **CycleGAN (Çevrimsel Çekişmeli Üretici Ağlar)** kullanılarak simülasyon dünyası (Domain A) ile gerçek dünya (Domain B) arasında eşlenmemiş görsel transferi yapılır. Bu sayede simülasyon kameraları fotogerçekçi seviyeye çekilir.

---

## 🛠️ Pratik Proje: ROS2 & LiDAR Tabanlı Otonom Engel Kaçınma Simülasyonu

Bu projede, simüle edilmiş bir robotun LiDAR verilerini dinleyen ve önünde bir engel gördüğünde robotu güvenli yöne döndüren bir ROS2 Python düğümü tasarlayacağız.

```
                  +--------------------------------+
                  |  ROS2 Gazebo/Carla Simülatörü   |
                  +--------------------------------+
                            |               ^
   LiDAR Nokta Bulutu /scan |               | Tekerlek Hızları /cmd_vel
   (LaserScan Mesajı)       v               | (Twist Mesajı)
                  +--------------------------------+
                  |  ObstacleAvoidanceNode (Python)|
                  +--------------------------------+
```

### Python ROS2 Düğüm Şablonu

```python
import rclpy
from rclpy.node import Node
from sensor_msgs.msg import LaserScan
from geometry_msgs.msg import Twist

class ObstacleAvoidanceNode(Node):
    def __init__(self):
        super().__init__('obstacle_avoidance_node')
        
        # Lazer Tarama (LiDAR) Verisini Dinleme
        self.subscription = self.create_subscription(
            LaserScan,
            '/scan',
            self.lidar_callback,
            10
        )
        
        # Robot Tekerlek Hızlarını Yayınlama (Publish)
        self.publisher_ = self.create_publisher(Twist, '/cmd_vel', 10)
        
        self.safe_distance = 1.0  # Engel kaçınma sınırı (1 metre)
        self.get_logger().info('Otonom Engel Kaçınma Düğümü Başlatıldı.')

    def lidar_callback(self, msg):
        # LiDAR ışınlarının ön bölgeyi kapsayan kısmı (örneğin -30 ila +30 derece arası)
        # LaserScan verisindeki 'ranges' dizisi açısal sırayla mesafeleri tutar.
        num_rays = len(msg.ranges)
        front_rays = msg.ranges[int(num_rays*5/12) : int(num_rays*7/12)] # Ön 60 derecelik açı
        
        # Geçersiz (sonsuz veya sıfır) değerleri filtreleme
        valid_ranges = [r for r in front_rays if msg.range_min < r < msg.range_max]
        
        if not valid_ranges:
            return

        min_front_dist = min(valid_ranges)
        self.get_logger().info(f'Ön Engel Mesafesi: {min_front_dist:.2f} m')

        twist_msg = Twist()
        if min_front_dist < self.safe_distance:
            # Engel var! İleri hızı durdur ve kendi etrafında dön
            twist_msg.linear.x = 0.0
            twist_msg.angular.z = 0.5  # Sol tarafa dönme hızı (rad/s)
            self.get_logger().warn('!!! ENGEL TESPİT EDİLDİ !!! Dönülüyor...')
        else:
            # Yol temiz, düz git
            twist_msg.linear.x = 0.3  # İleri hız (m/s)
            twist_msg.angular.z = 0.0
            
        self.publisher_.publish(twist_msg)

def main(args=None):
    rclpy.init(args=args)
    node = ObstacleAvoidanceNode()
    try:
        rclpy.spin(node)
    except KeyboardInterrupt:
        pass
    finally:
        node.destroy_node()
        rclpy.shutdown()

if __name__ == '__main__':
    main()
```

---

## 📚 4. Kaynaklar ve Sektörel Okuma Listesi

### Temel Kitaplar
1. **An Introduction to Agent-Based Modeling** - *Uri Wilensky and William Rand* (Ajan tabanlı sistemler ve NetLogo/Python modelleri için referans kitap).
2. **Springer Handbook of Robotics** - *Bruno Siciliano and Oussama Khatib* (Robotik kinematiği, tf koordinat dönüşümleri ve sensör fizikleri için nihai el kitabı).
3. **Programming Robots with ROS2** - *Lentin Joseph* (ROS2 düğüm yapıları, mesajlar ve simülasyon entegrasyonu için pratik rehber).

### Akademik Çalışmalar ve Standartlar
- **ASAM OpenSCENARIO:** Otonom sürüş testleri için dinamik senaryo tanımlama standardı teknik dökümanı.
- **ASAM OpenDRIVE:** Yol ağlarının ve statik yol geometrilerinin XML tabanlı standardı.

---

## 👨‍💻 Bölüm Egzersizleri
1. **Boids Sınır Koşulları:** Sürü simülasyonunda ajanlar 2B uzayın sınırlarına geldiğinde yansıma (reflective boundary) veya ekranın diğer tarafından çıkma (periodic boundary) işlemlerinin vektör matematiğini tasarlayın.
2. **Möller-Trumbore Entegrasyonu:** Kağıt üzerinde veya Python'da bir doğrunun (ışın) bir üçgen mesh yüzeyi ile kesişip kesişmediğini belirleyen Möller-Trumbore algoritmasının matrisel formülasyonunu kodlayın.
