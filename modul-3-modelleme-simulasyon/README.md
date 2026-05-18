# 🌐 Modül 3: Modern Modelleme ve Simülasyon

Bu modül; karmaşık sistemlerin ajan tabanlı (Agent-Based) modellenmesini, robotik ve otonom araç simülasyonlarının mimarisini (ROS2, Gazebo, CARLA), fiziksel sensör modellerini ve yapay zeka modellerini eğitmek amacıyla kullanılan sentetik veri üretim metodolojilerini (Sim-to-Real) kapsar.

---

## 👥 1. Ajan Tabanlı Modelleme (Agent-Based Modeling - ABM)

Ajan tabanlı modelleme, bağımsız kararlar alabilen bireysel aktörlerin (ajanların) birbirleriyle ve çevreleriyle olan etkileşimleri sonucunda sistem düzeyinde nasıl karmaşık ve beklenmeyen kolektif davranışların (emergence) ortaya çıktığını simüle eder.

### A. Craig Reynolds Boids Algoritması (Sürü Simülasyonu)
Kuş sürülerinin veya balık okullarının kolektif hareketini modellemek için Craig Reynolds tarafından geliştirilen ve donanım seviyesinde paralel olarak koşan üç temel kurala dayalı vektörel algoritmadır.

Her bir $i$ ajanı için anlık ivmelenme (yönlendirme kuvveti - $F_i^{steer}$) şu kuralların ağırlıklı toplamıdır:
$$F_i^{steer} = w_{sep} v_i^{sep} + w_{ali} v_i^{ali} + w_{coh} v_i^{coh}$$

#### 1. Ayrılma (Separation)
Ajanların birbirine çok yaklaşarak çarpışmasını engeller. Yerel komşuluk yarıçapı $r_{sep}$ içindeki komşu ajanlar $j$ ile $i$ arasındaki vektörel itme:
$$v_i^{sep} = -\sum_{j \neq i, ||r_j - r_i|| < r_{sep}} \frac{r_j - r_i}{||r_j - r_i||^2}$$

#### 2. Hizalanma (Alignment)
Ajanların yerel komşularıyla aynı yöne doğru hareket etmesini sağlar. $r_{ali}$ yarıçapındaki komşuların ortalama hız vektörüne yönelim:
$$v_i^{ali} = \left( \frac{1}{N_{local}} \sum_{j \neq i, ||r_j - r_i|| < r_{ali}} v_j \right) - v_i$$

#### 3. Uyum (Cohesion)
Ajanların sürüden kopmamasını, yerel komşularının kütle merkezine doğru yönelmesini sağlar:
$$v_i^{coh} = \left( \frac{1}{N_{local}} \sum_{j \neq i, ||r_j - r_i|| < r_{coh}} r_j \right) - r_i$$

---

### B. A* Arama ve Dijkstra Algoritmaları (Ajan Yol Bulma Matematiği)
Simülasyon ortamlarındaki ajanların, bir graf (grid veya yol ağı) üzerinde başlangıçtan hedefe doğru en kısa yolu bulması için kullanılan deterministik arama algoritmalarıdır.

#### Dijkstra Maliyet Fonksiyonu
Sadece başlangıç noktasından mevcut $n$ düğümüne kadar olan birikimli yol maliyetini ($g(n)$) minimize eder:
$$f(n) = g(n)$$

#### A* Arama Maliyet Fonksiyonu
A* arama yöntemi, Dijkstra'ya ek olarak mevcut düğümden hedefe olan tahmini mesafeyi gösteren bir sezgisel (heuristic - $h(n)$) fonksiyon entegre eder:
$$f(n) = g(n) + h(n)$$

**Kullanılan Sezgisel Formülleri:**
1. **Manhattan Mesafesi (Manhattan Distance - Izgara hareketlerinde):**
   $$h(n) = |x_n - x_{goal}| + |y_n - y_{goal}|$$
2. **Öklid Mesafesi (Euclidean Distance - Serbest 2B/3B yönlerde):**
   $$h(n) = \sqrt{(x_n - x_{goal})^2 + (y_n - y_{goal})^2}$$

*Admissibility (Kabul Edilebilirlik):* A* algoritmasının her zaman en kısa yolu bulabilmesi için, $h(n)$ sezgisel değerinin gerçek optimum maliyetten ($h^*(n)$) asla büyük olmaması gerekir ($h(n) \le h^*(n)$).

---

### C. Helbing Sosyal Kuvvet Modeli (Social Forces Model - Yaya Kalabalık Simülasyonu)
Ajanların (yayaların) fiziksel temas olmadan birbirlerinden, engellerden ve hedeflerden nasıl kaçındıklarını Newtonian dinamiklerle açıklayan diferansiyel modeldir:

$$m_i \frac{d\mathbf{v}_i}{dt} = \mathbf{f}_i^{des} + \sum_{j \neq i} \mathbf{f}_{ij}^{rep} + \sum_{w} \mathbf{f}_{iw}^{wall}$$

Burada:
- $\mathbf{f}_i^{des} = m_i \frac{v_i^0 \mathbf{e}_i - \mathbf{v}_i}{\tau}$: Yayanın kendi hedef yönüne ($e_i$) doğru gitme isteği (relaxation time $\tau$ parametresiyle).
- $\mathbf{f}_{ij}^{rep} = A_i e^{(r_{ij} - d_{ij})/B_i} \mathbf{n}_{ij}$: Diğer yayalardan ($j$) kaçınma amaçlı üstel itme kuvveti.
- $\mathbf{f}_{iw}^{wall}$: Duvarlardan ve engellerden kaçınmayı sağlayan itici fiziksel kuvvet.

---

### D. Hücresel Otomat (Cellular Automata) ve Salgın Modellemesi
- **Conway's Game of Life Kuralları**
- **SIR (Susceptible-Infectious-Recovered) Salgın Modeli**

---

## 🤖 2. Otonom Sistem Simülasyonları

Otonom araçların ve robotların gerçek dünyada test edilmesi yüksek maliyetli ve tehlikelidir. Simülasyon ortamları, bu sistemlerin kontrol algoritmalarının güvenle geliştirilmesini sağlar.

### A. ROS2 (Robot Operating System) ve tf2 Kütüphanesi
- **Düğüm Tipleri ve Yaşam Döngülü Düğümler (Lifecycle Nodes)**
- **tf2 Koordinat Dönüşüm Ağacı**

---

### B. Robot Kinematik Tanımlama Standartları (URDF ve SDF)
Robotların eklemleri (joints) ve uzuvları (links) arasındaki geometrik ve dinamik ilişkileri simülatörlere bildirmek için kullanılan XML tabanlı döküman standartlarıdır.

- **URDF (Unified Robot Description Format):** ROS ekosisteminde standarttır. Temel kinematik ağaç (acyclic tree) yapılarını destekler.
- **SDF (Simulation Description Format):** Gazebo tarafından geliştirilmiştir. Kapalı devre kinematik halkaları (closed-loop joints) ve çoklu robot dünyalarını tek bir dosyada tanımlayabilir.

#### Örnek Bir Eklem (Joint) URDF XML Yapısı:
```xml
<robot name="simple_manipulator">
  <link name="base_link">
    <inertial>
      <mass value="10.0"/>
      <inertia ixx="0.1" ixy="0.0" ixz="0.0" iyy="0.1" iyz="0.0" izz="0.1"/>
    </inertial>
  </link>

  <link name="arm_link">
    <inertial>
      <mass value="2.0"/>
      <inertia ixx="0.02" ixy="0.0" ixz="0.0" iyy="0.02" iyz="0.0" izz="0.02"/>
    </inertial>
  </link>

  <joint name="joint_1" type="revolute">
    <parent link="base_link"/>
    <child link="arm_link"/>
    <origin xyz="0 0 0.5" rpy="0 0 0"/>
    <axis xyz="0 0 1"/>
    <limit lower="-1.57" upper="1.57" effort="10.0" velocity="1.0"/>
    <dynamics damping="0.1" friction="0.05"/>
  </joint>
</robot>
```

---

### C. Durum Tahmini ve Genişletilmiş Kalman Filtresi (EKF - Extended Kalman Filter)
Otonom robotların simülasyon döngüsünde, tekerlek enkoderlerinden gelen Odometri verileri ile IMU/GPS sensör verileri birleştirilerek robotun gerçek konumu tahmin edilir. Doğrusal olmayan (non-linear) dinamik sistemler için EKF denklemleri iki adımdan oluşur:

```
                  +--------------------------------+
                  |    Predict (Tahmin Adımı)      |
                  |  - f(x_k-1, u_k) ile tahmin et |
                  |  - Kovaryansı P_k|k-1 hesapla  |
                  +--------------------------------+
                                  |
                                  v
                  +--------------------------------+
                  |    Update (Güncelleme Adımı)   |
                  |  - Kalma Kazancı K_k hesapla   |
                  |  - x_k|k ve P_k|k'yı güncelle  |
                  +--------------------------------+
```

#### 1. Tahmin (Predict) Adımı:
Sistemin non-linear durum geçiş fonksiyonu $f$ ve Jacobian matrisi $F_k = \frac{\partial f}{\partial x}$ olmak üzere:
$$\hat{x}_{k|k-1} = f(\hat{x}_{k-1|k-1}, \mathbf{u}_k)$$
$$P_{k|k-1} = F_k P_{k-1|k-1} F_k^T + Q$$

Burada $P$ hata kovaryans matrisi, $Q$ ise sistem gürültü kovaryansıdır.

#### 2. Güncelleme (Update) Adımı:
Ölçüm fonksiyonu $h$, sensör gürültüsü $R$ ve Jacobian matrisi $H_k = \frac{\partial h}{\partial x}$ olmak üzere:
$$\tilde{\mathbf{y}}_k = \mathbf{z}_k - h(\hat{x}_{k|k-1}) \quad \text{(Ölçüm Artığı)}$$
$$S_k = H_k P_{k|k-1} H_k^T + R$$
$$K_k = P_{k|k-1} H_k^T S_k^{-1} \quad \text{(Kalman Kazancı)}$$
$$\hat{x}_{k|k} = \hat{x}_{k|k-1} + K_k \tilde{\mathbf{y}}_k \quad \text{(Durum Güncelleme)}$$
$$P_{k|k} = (I - K_k H_k) P_{k|k-1} \quad \text{(Kovaryans Güncelleme)}$$

---

### D. Fizik Motorları (Gazebo & CARLA) ve Sensör Modelleme
- **Fizik Çözücü Algoritmaları**
- **LiDAR Sensör Işın İzleme (Ray-Casting) Matematiği**

---

## 🖼️ 3. Sentetik Veri Üretimi ve Sim-to-Real Köprüsü

- **Domain Randomization (Alan Rastgeleleştirmesi)**
- **Domain Adaptation ve CycleGAN**

---

## 🛠️ Pratik Proje: ROS2 & LiDAR Tabanlı Otonom Engel Kaçınma Simülasyonu

Bu projede, simüle edilmiş bir robotun LiDAR verilerini dinleyen ve önünde bir engel gördüğünde robotu güvenli yöne döndüren bir ROS2 Python düğümü tasarlayacağız.

```python
import rclpy
from rclpy.node import Node
from sensor_msgs.msg import LaserScan
from geometry_msgs.msg import Twist

class ObstacleAvoidanceNode(Node):
    def __init__(self):
        super().__init__('obstacle_avoidance_node')
        
        self.subscription = self.create_subscription(
            LaserScan,
            '/scan',
            self.lidar_callback,
            10
        )
        
        self.publisher_ = self.create_publisher(Twist, '/cmd_vel', 10)
        self.safe_distance = 1.0
        self.get_logger().info('Otonom Engel Kaçınma Düğümü Başlatıldı.')

    def lidar_callback(self, msg):
        num_rays = len(msg.ranges)
        front_rays = msg.ranges[int(num_rays*5/12) : int(num_rays*7/12)]
        
        valid_ranges = [r for r in front_rays if msg.range_min < r < msg.range_max]
        
        if not valid_ranges:
            return

        min_front_dist = min(valid_ranges)
        self.get_logger().info(f'Ön Engel Mesafesi: {min_front_dist:.2f} m')

        twist_msg = Twist()
        if min_front_dist < self.safe_distance:
            twist_msg.linear.x = 0.0
            twist_msg.angular.z = 0.5
            self.get_logger().warn('!!! ENGEL TESPİT EDİLDİ !!! Dönülüyor...')
        else:
            twist_msg.linear.x = 0.3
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
1. **An Introduction to Agent-Based Modeling** - *Uri Wilensky and William Rand*.
2. **Springer Handbook of Robotics** - *Bruno Siciliano and Oussama Khatib*.
3. **Probabilistic Robotics** - *Sebastian Thrun, Wolfram Burgard, and Dieter Fox* (Kalman Filtreleri ve EKF durum tahmini için dünya standardı başucu kitabı).

---

## 👨‍💻 Bölüm Egzersizleri
1. **Boids Sınır Koşulları:** Sürü simülasyonunda yansıma (reflective boundary) veya periodic boundary işlemlerinin vektör matematiğini tasarlayın.
2. **EKF Jacobian Hesabı:** Basit bir diferansiyel sürüşlü (differential drive) robotun kinematik modeli için $F_k$ Jacobian matrisini kağıt üzerinde el ile hesaplayın.
3. **Helbing Simülasyonu:** Helbing sosyal kuvvet modelini 2B yaya geçiş problemi üzerinde simüle eden mini bir Python kodu tasarlayın (Matplotlib animasyonu ile).
