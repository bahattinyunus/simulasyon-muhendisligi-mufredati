# 🌐 Modül 1: Paradigma Kırıcı Temel Bilimler

Bu modül, modern ve yapay zeka tabanlı simülasyon mühendisliğinin sarsılmaz temelini oluşturan ileri düzey matematik, teorik fizik ve fizik tabanlı makine öğrenmesi (PINNs) konularını kapsar. Amacımız, hazır simülasyon yazılımlarının arayüzlerine bağımlı kalmak yerine, fiziksel olayları en alt katmanda modelleyebilecek matematiksel olgunluğa ve çözücü (solver) tasarlama yetkinliğine ulaşmaktır.

---

## 📈 1. İleri Matematik: Simülasyonun Dili

Fiziksel dünyadaki tüm sürekli olaylar, bilgisayar ortamında ayrıklaştırılmak (discretization) ve matris işlemlerine dönüştürülmek zorundadır. Bu nedenle, üst düzey simülasyonlar için doğrusal cebir ve optimizasyon teorisi hayati önem taşır.

### A. Lineer Cebir ve Boyut İndirgeme
Büyük boyutlu simülasyon sistemlerinde (örneğin akışkanlar dinamiği veya yapısal analiz) serbestlik derecesi (DoF - Degree of Freedom) milyonlara ulaşır. Bu sistemleri çözülebilir kılmak için boyut indirgeme (Dimensionality Reduction) yöntemleri uygulanır.

#### Singüler Değer Ayrışımı (SVD - Singular Value Decomposition)
Herhangi bir $A \in \mathbb{R}^{m \times n}$ matrisi, aşağıdaki şekilde ayrıştırılabilir:
$$A = U \Sigma V^T$$

Burada:
- $U \in \mathbb{R}^{m \times m}$: $AA^T$ matrisinin özvektörlerinden oluşan ortogonal bir matristir (sol tekil vektörler).
- $V \in \mathbb{R}^{n \times n}$: $A^T A$ matrisinin özvektörlerinden oluşan ortogonal bir matristir (sağ tekil vektörler).
- $\Sigma \in \mathbb{R}^{m \times n}$: Köşegen elemanları $A$'nın tekil değerleri (singular values) olan ve $\sigma_1 \ge \sigma_2 \ge \dots \ge \sigma_r > 0$ şeklinde sıralanan yarı-pozitif tanımlı köşegen matristir.

**Simülasyondaki Kullanımı (Proper Orthogonal Decomposition - POD):** Devasa veri setlerini içeren simülasyon adımlarında, en büyük $k$ adet tekil değer seçilerek $A_k = \sum_{i=1}^k \sigma_i u_i v_i^T$ yaklaşımı yapılır. Bu sayede simülasyonun fiziksel doğruluğu %99 korunurken, hesaplama ve bellek maliyeti milyonlarca kat azaltılır.

---

### B. Galerkin Zayıf Form Yöntemi (Sonlu Elemanlar Analizi - FEM Temeli)
Sürekli fiziksel problemleri yöneten diferansiyel denklemler (Güçlü Form - Strong Form) bilgisayarda doğrudan çözülemez. Galerkin yöntemi, diferansiyel denklemleri integrallenebilir bir zayıf forma (Weak Form) dönüştürerek çözümü mümkün kılar.

Bir sınır değer problemi ele alalım:
$$\mathcal{A}(u) - f = 0 \quad \text{bölgede } \Omega$$
$$u = 0 \quad \text{sınırda } \partial\Omega$$

Burada $\mathcal{A}$ bir diferansiyel operatördür. Bu denklemi test fonksiyonu ($v$) ile çarparak tüm bölgede integre ederiz (**Ağırlıklı Kalanlar Metodu - Weighted Residuals**):
$$\int_{\Omega} (\mathcal{A}(u) - f)v \, d\Omega = 0 \quad \forall v \in \mathcal{V}$$

Kısmi entegrasyon (Green teoremi) uygulayarak diferansiyel mertebesini düşürürüz ve zayıf formu elde ederiz:
$$a(u, v) = L(v)$$

Galerkin yaklaşımında, sonsuz boyutlu $\mathcal{V}$ uzayı yerine sonlu boyutlu $\mathcal{V}_h$ alt uzayını seçeriz. $u$ ve $v$ fonksiyonlarını baz fonksiyonları ($\phi_i$) cinsinden ayrıklaştırırız:
$$u_h(x) = \sum_{j=1}^n u_j \phi_j(x), \quad v_h(x) = \phi_i(x)$$

Bu yerleştirme sonucunda diferansiyel denklemimiz çözülebilir doğrusal bir denklem sistemine dönüşür:
$$K \mathbf{u} = \mathbf{F}$$

Burada:
- $K_{ij} = a(\phi_j, \phi_i)$: Rijitlik Matrisi (Stiffness Matrix)
- $F_i = L(\phi_i)$: Yük Vektörü (Force Vector)
- $\mathbf{u}$: Çözülmek istenen bilinmeyen katsayılar vektörü.

---

### C. Optimizasyon Teorisi ve Kısıtlı Optimizasyon
Simülasyon sistemleri genellikle bir enerji fonksiyonunu minimize etmeye veya bir sistemi dengeye (equilibrium) getirmeye çalışır.

#### Karush-Kuhn-Tucker (KKT) Koşulları
Eşitsizlik kısıtlarına sahip genel bir optimizasyon problemi ele alalım:
$$\min_x f(x)$$
$$\text{kısıtlar: } g_i(x) \le 0, \quad i=1,\dots,m$$
$$h_j(x) = 0, \quad j=1,\dots,p$$

Bu problemin yerel optimum noktası $x^*$ için Lagrange fonksiyonu:
$$\mathcal{L}(x, \lambda, \nu) = f(x) + \sum_{i=1}^m \lambda_i g_i(x) + \sum_{j=1}^p \nu_j h_j(x)$$

Burada $x^*$ noktasının optimum olması için **KKT Koşullarını** sağlaması gerekir:
1. **İstasyonerlik (Stationarity):** $\nabla_x \mathcal{L}(x^*, \lambda^*, \nu*) = 0$
2. **Primal Uygunluk (Primal Feasibility):** $g_i(x^*) \le 0$ ve $h_j(x^*) = 0$
3. **Dual Uygunluk (Dual Feasibility):** $\lambda_i^* \ge 0$
4. **Tamamlayıcı Gevşeklik (Complementary Slackness):** $\lambda_i^* g_i(x^*) = 0$

**Simülasyondaki Kullanımı:** Kontak mekaniğinde (iki katı cismin birbirinin içine geçememesi durumu) sınır kısıtlarının modellenmesi tamamen KKT sistemlerinin her simülasyon adımında çözülmesiyle gerçekleştirilir.

---

### D. Tensör Kalkülüsü ve Einstein Toplam Konvansiyonu
Fiziksel alanlar (stres tensörleri, akışkan hız gradyanları vb.) koordinat sistemlerinden bağımsız tensörel ifadelerle modellenir.

#### Einstein Toplam Konvansiyonu
Tekrarlanan indislerin otomatik olarak toplanacağını varsayan gösterim şeklidir. Örneğin, iki vektörün iç çarpımı ve matris-vektör çarpımı:
$$x \cdot y = x_i y_i = \sum_{i=1}^n x_i y_i$$
$$y_i = A_{ij} x_j = \sum_{j=1}^n A_{ij} x_j$$

#### Metrik Tensör ($g_{ij}$)
Uzaydaki eğriliği ve mesafe ölçümünü tanımlayan temel yapıdır. İki komşu nokta arasındaki diferansiyel yay uzunluğu kare ifadesi:
$$ds^2 = g_{ij} dx^i dx^j$$

**Simülasyondaki Kullanımı:** Yapısal analizde sonlu gerinim teorisi (Finite Strain Theory) ve hiperelastik malzeme modellerinin (örneğin Neo-Hookean malzeme) formülasyonu tamamen metrik tensörler ve koordinat transformasyonları üzerine kuruludur.

---

## 🌌 2. Fizik: Evrenin Kuralları

Klasik mühendislik yaklaşımları Newtonian mekaniğe ($F=ma$) dayanırken, gelişmiş simülasyon motorları enerjinin korunumu ilkelerine dayanan analitik mekanik formülasyonlarını kullanır.

### A. Navier-Stokes Akışkanlar Dinamiği Denklemleri (CFD Temeli)
Akışkanların (sıvılar ve gazlar) hareketini açıklayan, kütlenin ve momentumun korunumu yasalarına dayanan diferansiyel denklem setidir. Sıkıştırılamaz bir Newtonian akışkan için vektörel formülasyon:

$$\rho \left( \frac{\partial \mathbf{u}}{\partial t} + \mathbf{u} \cdot \nabla \mathbf{u} \right) = -\nabla p + \mu \nabla^2 \mathbf{u} + \mathbf{f}$$
$$\nabla \cdot \mathbf{u} = 0 \quad \text{(Süreklilik Denklemi)}$$

Burada:
- $\rho$: Akışkan özkütlesi (density)
- $\mathbf{u}$: 3 boyutlu hız vektör alanı ($[u_x, u_y, u_z]^T$)
- $p$: Basınç alanı
- $\mu$: Dinamik viskozite katsayısı
- $\mathbf{f}$: Yerçekimi gibi dış hacimsel kuvvetler (body forces)
- $\mathbf{u} \cdot \nabla \mathbf{u}$: **Konvektif İvmelenme** terimidir; doğrusal olmayan (non-linear) yapısıyla türbülanslı akışların ve kaotik girdapların temel sebebidir.

---

### B. Lagrange ve Hamilton Mekaniği
Newtonian mekanik, çoklu kısıtlara sahip sistemlerde kısıt kuvvetlerini tek tek hesaplamak zorunda olduğu için son derece verimsizdir. Analitik mekanik ise bu kısıt kuvvetlerini sistemin serbestlik derecesine indirgeyerek yok eder.

#### Lagrange Mekaniği
Sistemin kinetik enerjisi $T(q, \dot{q})$ ve potansiyel enerjisi $V(q)$ olmak üzere, **Lagrangian ($L$)** fonksiyonu:
$$L = T - V$$

**Euler-Lagrange Denklemi:**
$$\frac{d}{dt} \left( \frac{\partial L}{\partial \dot{q}_i} \right) - \frac{\partial L}{\partial q_i} = Q_i$$

#### Hamilton Mekaniği
Lagrangian'ın genelleştirilmiş hızlar yerine genelleştirilmiş momentumlar ($p_i = \frac{\partial L}{\partial \dot{q}_i}$) cinsinden tanımlanmış halidir. **Hamiltonian ($H$)** fonksiyonu:
$$H(q, p) = \sum_i p_i \dot{q}_i - L$$

**Hamilton Kanonik Denklemleri:**
$$\dot{q}_i = \frac{\partial H}{\partial p_i}, \quad \dot{p}_i = -\frac{\partial H}{\partial q_i}$$

---

### C. Nümerik İntegrasyon Hiyerarşisi (Sayısal Çözücüler)
Zamanda adım adım koşan simülasyonların doğruluğu, seçilen nümerik integrasyon algoritmasına bağlıdır.

| Çözücü Yöntemi | Matematiksel Mertebe | Semplektik mi? (Enerji Korur mu?) | Kararlılık Limiti | Tercih Edildiği Alanlar |
| :--- | :---: | :---: | :--- | :--- |
| **Semplektik Euler (Symplectic Euler)** | 1. Derece | **Evet** | Düşük | Gezegen yörünge simülasyonları, uzun süreli kararlı sistemler |
| **Velocity Verlet** | 2. Derece | **Evet** | Orta | Moleküler Dinamik (MD) simülasyonları, atomik çarpışmalar |
| **Runge-Kutta-Fehlberg (RKF45)** | 4-5. Derece (Adaptif) | Hayır | Çok Yüksek (Hata kontrollü) | Kaotik veya hızlı tetiklenen sistemler (Double Pendulum, hidrolik şoklar) |

**Adaptif Adım Boyutu Hata Denetimi (RKF45):** 4. ve 5. derece Runge-Kutta çözümlerinin farkı alınarak yerel kesme hatası ($e_{n+1}$) hesaplanır. Eğer bu hata hedeflenen toleranstan büyükse, simülasyon adım boyutu ($\Delta t$) otomatik olarak küçültülür:
$$e_{n+1} = |y_{n+1} - z_{n+1}| \le \text{Tol}$$

---

### D. Katı Hal Fiziği ve Moleküler Dinamik
Malzemelerin mikroskobik düzeydeki davranışlarını simüle etmek, makroskobik mekanik özelliklerin tahmin edilmesini sağlar.

#### Lennard-Jones Potansiyeli
İki nötr atom arasındaki etkileşim enerjisini modelleyen yarı-ampirik potansiyel:
$$V_{LJ}(r) = 4\epsilon \left[ \left(\frac{\sigma}{r}\right)^{12} - \left(\frac{\sigma}{r}\right)^6 \right]$$

**Simülasyondaki Kullanımı:** Moleküler Dinamik (MD) simülasyonlarında, milyonlarca atomun hareketi Verlet integrasyonu kullanılarak bu potansiyel üzerinden hesaplanır.

---

## 🧠 3. AI Tabanlı Fizik (Physics-Informed Neural Networks - PINNs)

Geleneksel simülasyonlar (FEM, FVM, CFD), uzayı hücrelere (mesh) bölerek diferansiyel denklemleri çözer. Devasa boyutlu 3D mesh yapıları yüksek bellek ve CPU yükü getirir. PINNs, bu denklemleri çözmek için yapay sinir ağlarını (Artificial Neural Networks) kullanan devrimsel bir yaklaşımdır.

```
+---------------------------------------------------------+
|                  PINN Giriş Verisi (x, y, z, t)         |
+---------------------------------------------------------+
                             |
                             v
               +---------------------------+
               |   Yapay Sinir Ağı (ANN)   |
               +---------------------------+
                             |
                             v
               +---------------------------+
               | Tahmin Edilen Alan: u(x,t)|
               +---------------------------+
                             |
       +---------------------+---------------------+
       |                                           |
       v                                           v
+-------------------------------+           +-------------------------------+
| Deneysel / Gözlem Veri Kaybı  |           | Fiziksel PDE Kaybı            |
|       (MSE_data)              |           | (Otomatik Diferansiyelleme)   |
+-------------------------------+           +-------------------------------+
       |                                           |
       +---------------------+---------------------+
                             |
                             v
               +---------------------------+
               |  Toplam Kayıp: L_PINN     |
               +---------------------------+
```

### A. Matematiksel Formülasyon
Bir diferansiyel denklem sistemi (PDE) ele alalım:
$$u_t + \mathcal{N}[u] = 0, \quad x \in \Omega, \quad t \in [0, T]$$
Sınır koşulu (Boundary Condition): $\mathcal{B}[u] = 0, \quad x \in \partial\Omega$

PINN, bu sistemi çözmek için parametreleri $\theta$ olan bir sinir ağı $u_\theta(x, t)$ tanımlar.

### B. Kayıp Fonksiyonunun Yapısı
PINN sinir ağı, geleneksel ağlar gibi sadece etiketli veri ile eğitilmez. Fizik yasaları (PDE) ağın kayıp (loss) fonksiyonuna doğrudan dahil edilir:
$$\mathcal{L}_{PINN}(\theta) = \mathcal{L}_{data}(\theta) + \lambda_{PDE} \mathcal{L}_{PDE}(\theta) + \lambda_{BC} \mathcal{L}_{BC}(\theta)$$

---

### C. Fourier Sinir Operatörleri (FNO) ve DeepONet (Operatör Öğrenimi)
PINN'lerin en büyük dezavantajı **instance-specific** olmalarıdır. Yani sınır koşulu veya diferansiyel katsayılar değiştiğinde, sinir ağının en baştan eğitilmesi gerekir. **Fourier Neural Operators (FNO)** ve **DeepONet** ise diferansiyel denklemlerin kendisini değil, parametrelerden çözüm alanlarına eşleme yapan **Matematiksel Operatörleri** öğrenir.

#### Fourier Neural Operator (FNO) Matematiksel Temeli
FNO, uzaysal özellikleri Hızlı Fourier Dönüşümü (FFT) ile frekans uzayına taşır, burada global evrişim (convolution) işlemlerini filtre matrisleri ile yaptıktan sonra tekrar uzay boyutuna geri döner:
$$v^{(l+1)}(x) = \sigma \left( W v^{(l)}(x) + \mathcal{F}^{-1} \left( R \cdot \mathcal{F}(v^{(l)}) \right)(x) \right)$$

Burada:
- $\mathcal{F}$ ve $\mathcal{F}^{-1}$: İleri ve ters Fourier dönüşümleri
- $R$: Frekans uzayında öğrenilebilir karmaşık parametreler matrisi (düşük frekans modlarını filtreler)
- $W$: Doğrusal bir artık (residual) bağlantı matrisi
- $\sigma$: Doğrusal olmayan aktivasyon fonksiyonu.

**Avantajı:** FNO bir kez eğitildikten sonra, çözünürlükten bağımsız (resolution-independent) olarak, mesh boyutuna takılmadan milisaniyeler içerisinde karmaşık Navier-Stokes akışkan çözümlerini tahmin edebilir.

---

## 🛠️ Pratik Proje: Çift Sarkaç Hamilton Dinamiği Simülasyonu

Bu projede, analitik mekaniğin en kaotik problemlerinden biri olan **Çift Sarkaç (Double Pendulum)** sistemini Hamilton Denklemleri ve 4. Derece Runge-Kutta (RK4) integratörü kullanarak simüle edeceğiz.

```
       O  (Sabit Nokta)
       \
        \  l1
         \
          (m1)  q1
           \
            \  l2
             \
              (m2)  q2
```

### 1. Matematiksel Altyapı
Sistemin genelleştirilmiş koordinatları açısal pozisyonlardır: $q = [\theta_1, \theta_2]^T$.
Kinetik ($T$) ve Potansiyel ($V$) enerjiler:
$$T = \frac{1}{2}(m1+m2)l_1^2 \dot{\theta}_1^2 + m_2 l_1 l_2 \dot{\theta}_1 \dot{\theta}_2 \cos(\theta_1 - \theta_2) + \frac{1}{2}m_2 l_2^2 \dot{\theta}_2^2$$
$$V = -(m_1+m_2)g l_1 \cos\theta_1 - m_2 g l_2 \cos\theta_2$$

Genelleştirilmiş momentumlar $p_{\theta_1} = \frac{\partial L}{\partial \dot{\theta}_1}$ ve $p_{\theta_2} = \frac{\partial L}{\partial \dot{\theta}_2}$ hesaplandıktan sonra Hamilton Denklemleri oluşturulur:
$$\dot{\theta}_1 = \frac{\partial H}{\partial p_1}, \quad \dot{\theta}_2 = \frac{\partial H}{\partial p_2}$$
$$\dot{p}_1 = -\frac{\partial H}{\partial \theta_1}, \quad \dot{p}_2 = -\frac{\partial H}{\partial \theta_2}$$

### 2. Python ile Çözücü Tasarımı
Aşağıdaki Python kod şablonunu bilgisayarınızda çalıştırarak kaotik faz uzayını simüle edin.

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import solve_ivp

# Fiziksel Parametreler
g = 9.81
l1, l2 = 1.0, 1.0
m1, m2 = 1.0, 1.0

def hamiltonian_derivatives(t, y):
    """
    y = [theta1, theta2, p1, p2]
    Dönüş değerleri: [d_theta1, d_theta2, d_p1, d_p2]
    """
    t1, t2, p1, p2 = y
    
    # Yardımcı Değişkenler
    delta = t1 - t2
    denom1 = l1 * l2 * (m1 + m2 * np.sin(delta)**2)
    
    # Pozisyonların Zamana Göre Türevi (dot_theta)
    d_theta1 = (l2 * p1 - l1 * p2 * np.cos(delta)) / (l1**2 * l2 * (m1 + m2 * np.sin(delta)**2))
    d_theta2 = (l1 * (m1 + m2) * p2 - l2 * m2 * p1 * np.cos(delta)) / (l1 * l2**2 * m2 * (m1 + m2 * np.sin(delta)**2))
    
    # Momentumların Zamana Göre Türevi (dot_p)
    A1 = p1 * p2 * np.sin(delta) / (l1 * l2 * (m1 + m2 * np.sin(delta)**2))
    A2 = (l2**2 * m2 * p1**2 + l1**2 * (m1 + m2) * p2**2 - 2 * l1 * l2 * m2 * p1 * p2 * np.cos(delta)) * np.sin(2 * delta) / (2 * l1**2 * l2**2 * (m1 + m2 * np.sin(delta)**2)**2)
    
    d_p1 = -(m1 + m2) * g * l1 * np.sin(t1) - A1 + A2
    d_p2 = -m2 * g * l2 * np.sin(t2) + A1 - A2
    
    return [d_theta1, d_theta2, d_p1, d_p2]

# Başlangıç Koşulları (Radyan ve Açısal Momentum)
# theta1_0 = 90 derece, theta2_0 = 90 derece, momentumlar = 0
y0 = [np.pi / 2, np.pi / 2, 0.0, 0.0]
t_span = (0, 20)
t_eval = np.linspace(0, 20, 2000)

# Runge-Kutta 45 Entegratörü ile Çözüm
sol = solve_ivp(hamiltonian_derivatives, t_span, y0, t_eval=t_eval, method='RK45')

# Pozisyonların Kartezyen Koordinatlara Dönüştürülmesi
x1 = l1 * np.sin(sol.y[0])
y1 = -l1 * np.cos(sol.y[0])
x2 = x1 + l2 * np.sin(sol.y[1])
y2 = y1 - l2 * np.cos(sol.y[1])

# Çizim
plt.figure(figsize=(10, 8))
plt.plot(x2, y2, label="Alt Sarkaç Yörüngesi", color='purple', alpha=0.7)
plt.plot(x1, y1, label="Üst Sarkaç Yörüngesi", color='cyan', alpha=0.5)
plt.title("Hamilton Dinamiği ile Çift Sarkaç Kaotik Yörüngesi")
plt.xlabel("X Pozisyonu (m)")
plt.ylabel("Y Pozisyonu (m)")
plt.legend()
plt.grid(True)
plt.show()
```

---

## 📚 4. Kaynaklar ve Akademik Okuma Listesi

### Temel Kitaplar
1. **Linear Algebra and Its Applications** - *Gilbert Strang* (SVD ve Matris Ayrışımları için başucu eseri).
2. **Classical Mechanics (3rd Edition)** - *Herbert Goldstein* (Lagrange, Hamilton teorileri ve kanonik dönüşümler için dünya standardı).
3. **Convex Optimization** - *Stephen Boyd and Lieven Vandenberghe* (Optimizasyon teorisi, kısıtlı optimizasyon ve KKT analizi için nihai kaynak).
4. **Deep Learning** - *Ian Goodfellow, Yoshua Bengio, and Aaron Courville* (PINN yapılarına geçmeden önce derin öğrenmenin temellerini anlamak için).

### Akademik Makaleler
* Raissi, M., Perdikaris, P., & Karniadakis, G. E. (2019). **Physics-informed neural networks: A deep learning framework for solving forward and inverse problems involving nonlinear partial differential equations.** *Journal of Computational Physics*, 378, 686-707.
* Li, Z., et al. (2020). **Fourier Neural Operator for Parametric Partial Differential Equations.** *arXiv preprint arXiv:2010.08895*. (FNO modelini tanıtan çığır açıcı çalışma).

---

## 👨‍💻 Bölüm Egzersizleri
1. **SVD Uygulaması:** Python'da numpy kullanarak 1000x1000 boyutunda rastgele bir matris üretin. Bu matrise SVD uygulayın. Sadece en büyük 10 tekil değeri ($\sigma_1 \dots \sigma_{10}$) kullanarak orijinal matrise yaklaşın. Orijinal matris ile yaklaşılan matris arasındaki Frobenius Norm hatasını hesaplayın.
2. **PINN Analizi:** Zamana bağlı 1B Isı Denklemi ($u_t - \alpha u_{xx} = 0$) için $\mathcal{L}_{PDE}$ terimini kağıt üzerinde açıkça yazın.
3. **Galerkin Ayrıklaştırma:** $u'' + u = 0, u(0)=0, u(1)=0$ diferansiyel denklemi için zayıf formu kağıt üzerinde adım adım türetin.
