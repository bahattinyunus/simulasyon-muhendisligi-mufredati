# 🌐 Modül 2: Yüksek Performanslı Sistem Geliştirme

Gerçek zamanlı ve yüksek doğruluğa sahip simülasyonların arkasındaki sihirli değnek, yazılımın donanım kaynaklarını en verimli şekilde kullanabilmesidir. Bu modül; C++20 standartlarında düşük gecikmeli (low-latency) sistem geliştirmeyi, CUDA ve Compute Shader'lar ile GPU paralel programlamayı ve DDS tabanlı dağıtık simülasyon sistem mimarilerini kapsar.

---

## 🏎️ 1. Modern C++ ile Düşük Gecikmeli (Low-Latency) Sistemler

Simülasyon motorları, her saniye 60 ila 1000 kare (Frame) fiziksel güncelleme yapmak zorundadır. Bu da her bir güncelleme döngüsünün milisaniyeler, hatta mikrosaniyeler mertebesinde tamamlanması gerektiği anlamına gelir.

### A. Bellek Yönetimi ve Cache Dostu Mimari
Standart heap bellek ayrımı (`new`/`delete` veya `malloc`/`free`) deterministik değildir; işletim sisteminin bellek yönetim tablosunda gezinmesine (heap fragmentation, system calls) yol açar. Bu durum, simülasyon döngülerinde anlık gecikmelere (lag spikes) sebep olur.

#### Özel Bellek Ayrıştırıcılar (Custom Allocators)
1. **Arena (Linear) Allocator:** Devasa tek bir bellek bloğu başlangıçta ayrılır. Her bellek talebinde bir işaretçi (offset pointer) ileri kaydırılır. Döngü sonunda tüm bellek tek seferde sıfırlanır ($O(1)$ karmaşıklıkta ayırma ve temizleme).
2. **Pool Allocator:** Aynı boyuttaki nesneler için önceden ayrılmış hücrelerden (slots) oluşur. Bellek sızıntısı ve fragmantasyon olmadan nesneler hızlıca oluşturulur ve silinir.

```
Arena Allocator (Tek yönlü bellek işaretçi ilerletimi):
+-------------------------------------------------------------+
| Blok 1 (O1) | Blok 2 (O2) | Blok 3 (O3) | Boş Alan...       | -> [Özgür Bellek]
+-------------------------------------------------------------+
^                                         ^
Start                                     Offset (Buradan devam eder)
```

#### Cache Locality ve Entity Component System (ECS)
CPU, RAM'den veri okurken sadece istenen değişkeni değil, komşu verileri de içeren bir **Cache Line** (genellikle 64 bayt) bloğunu L1/L2 cache belleğe yükler.
- **Nesne Yönelimli Tasarım (OOD - Object-Oriented):** Cisimlerin (Entity) pozisyon, hız, kütle, mesh gibi tüm verilerini tek bir sınıfta toplar (`class PhysicsObject`). Farklı cisimler heap üzerinde dağınık adreslerde bulunur. Pozisyon güncellemesi yapılırken CPU her nesne için RAM'e gitmek zorunda kalır (**Cache Miss**).
- **Veri Yönelimli Tasarım (DOD - Data-Oriented):** Pozisyonlar ardışık bir dizide (`std::vector<Vector3> positions`), hızlar başka bir ardışık dizide (`std::vector<Vector3> velocities`) tutulur. Pozisyon güncelleme döngüsünde CPU, tek bir cache line ile 4-5 cismin pozisyon verisini doğrudan L1 cache'e çeker ve maksimum hızda çalışır (**Cache Hit**). Bu mimarinin endüstri standardı ismi **Entity Component System (ECS)**'dir.

---

### B. C++20 Concepts ile Compile-Time Optimizasyonu
Klasik C++ şablonları (Templates) çok güçlüdür ancak hatalı tipler gönderildiğinde anlaşılması imkansız derleyici hataları üretir ve çalışma zamanı optimizasyonlarında kısıtlıdır. C++20 ile gelen **Concepts**, şablon tiplerini derleme zamanında kısıtlamamızı ve doğrulamamızı sağlar.

```cpp
#include <concepts>

// Sadece kayan noktalı sayıları (float, double) kabul eden bir konsept
template<typename T>
concept NumericFloat = std::floating_point<T>;

// Fizik çözücü sınıfı sadece float veya double tipleriyle derlenebilir
template<NumericFloat PrecisionType>
class PhysicsSolver {
public:
    PrecisionType solve(PrecisionType position, PrecisionType velocity, PrecisionType dt) {
        return position + velocity * dt; // Sıfır maliyetli soyutlama (Zero-cost abstraction)
    }
};
```

---

### C. Lock-Free Çoklu İş Parçacıklı (Multithreading) Programlama
Geleneksel mutex kilitleri (`std::mutex`, `std::lock_guard`), işletim sisteminin iş parçacığını (thread) uyku moduna alıp uyandırmasına (context switch) yol açar. Bu işlem mikro saniyeler düzeyinde gecikmeye sebep olur. Lock-free programlama, donanım seviyesinde desteklenen atomik işlemlerle (Atomic Operations) kilit kullanmadan paralel veri paylaşımı sağlar.

#### Compare-And-Swap (CAS) Operasyonu
İşlemci seviyesinde çalışan atomik bir komuttur. Bellekteki bir değerin, beklenen değerle aynı olup olmadığını kontrol eder; aynıysa yeni değerle değiştirir:
```cpp
#include <atomic>

struct Node {
    int data;
    Node* next;
};

std::atomic<Node*> head;

void push(int data) {
    Node* new_node = new Node{data, nullptr};
    // CAS kullanarak kilit olmadan kafayı (head) güncelliyoruz
    new_node->next = head.load();
    while(!head.compare_exchange_weak(new_node->next, new_node)) {
        // compare_exchange_weak başarısız olursa, new_node->next güncel kafa ile güncellenir ve tekrar denenir
    }
}
```

---

## ⚡ 2. GPU Programlama: Devasa Paralellik (CUDA)

Milyonlarca parçacığın, akışkan hücresinin veya otonom ajanın simülasyonu, işlemcilerin (CPU) çok çekirdekli yapısını da aşar. Bu noktada devreye binlerce çekirdeğe sahip Grafik İşlemciler (GPU) girer.

```
       CPU (Az Çekirdek - Karmaşık Kontrol)      GPU (Binlerce Çekirdek - Paralel Hesap)
       +----------------------------------+      +----------------------------------+
       |   [Core 1]  |  [Core 2] (ALU)    |      | [ALU] [ALU] [ALU] [ALU] [ALU]    |
       |   +---------+-----------+        |      | [ALU] [ALU] [ALU] [ALU] [ALU]    |
       |   | L1/L2 Cache | Control |      |      | [ALU] [ALU] [ALU] [ALU] [ALU]    |
       +---+-------------+---------+------+      +------+-------------+-------------+
       |             L3 Cache             |      |    Shared Memory   |   Control   |
       +----------------------------------+      +----------------------------------+
```

### A. CUDA İş Parçacığı Hiyerarşisi (Thread Hierarchy)
CUDA programlamada donanım hiyerarşisi şu şekilde modellenir:
1. **Thread:** Tek bir matematiksel işlemi gerçekleştiren en küçük birim.
2. **Block:** Bir grup Thread'in bir araya gelmesiyle oluşur (Maksimum 1024 thread/block). Bir bloktaki thread'ler kendi aralarında **Shared Memory** kullanarak veri paylaşabilir ve senkronize olabilir.
3. **Grid:** Blokların bir araya gelmesiyle oluşan devasa yapıdır.

Derleme sırasında kernel fonksiyonu çağrılırken bu hiyerarşi belirtilir:
`kernel_name<<<numBlocks, threadsPerBlock>>>(args);`

### B. Warp Scheduling ve Warp Divergence
GPU donanımında, her bloktaki thread'ler **Warp** adı verilen 32'şerli gruplar halinde fiziksel çekirdeklere (Streaming Multiprocessors - SM) zamanlanır.
- **Single Instruction, Multiple Data (SIMD/SIMT):** Bir warp içindeki 32 thread, tek bir saat çevriminde aynı makine komutunu farklı veriler üzerinde çalıştırır.
- **Warp Divergence:** Eğer kod içinde `if-else` gibi bir dallanma varsa ve warp içindeki bazı thread'ler `if` bloğuna, bazıları `else` bloğuna girerse; GPU bu iki yolu ardışık olarak (serialized) çalıştırır. Performans %50 veya daha fazla oranda düşer.
- **Çözüm:** Simülasyon kodlarında GPU üzerinde çalışacak kernel'larda dinamik dallanmalardan (dynamic branching) kaçınılmalı veya dallanmalar warp sınırlarına (32 thread katları) göre tasarlanmalıdır.

### C. Bellek Optimizasyonları: Coalescing ve Bank Conflicts
GPU'nun global belleği (VRAM) çok geniştir ancak gecikmesi yüksektir. Maksimum bant genişliğine ulaşmak için bellek erişim kurallarına uyulmalıdır.

#### Coalesced Memory Access (Birleşik Bellek Erişimi)
Bir warp içindeki 32 ardışık thread, global bellekten ardışık adreslerdeki verilere (örneğin 32 adet ardışık `float` sayı) eriştiğinde, GPU bu erişimi tek bir bellek işleminde birleştirir (**Coalesced**). Eğer erişim adresi dağınık ise, GPU 32 farklı bellek işlemi yapmak zorunda kalır ve hız dramatik şekilde düşer.

#### Shared Memory ve Bank Conflicts
Shared Memory, L1 cache hızında çalışan, blok düzeyinde paylaşımlı özel bellek alanıdır. Donanım düzeyinde shared memory, ardışık 32-bit (4 bayt) kelimeler halinde organize edilmiş **32 adet bağımsız Bellek Bankasına (Memory Banks)** bölünmüştür.
- Eğer 32 thread, 32 farklı bankaya aynı anda erişirse hiçbir gecikme yaşanmaz.
- Eğer birden fazla thread, aynı bankanın farklı adreslerindeki verilere erişmeye çalışırsa **Shared Memory Bank Conflict** oluşur. Erişimler sıraya alınır ve donanım yavaşlar.
- **Çözüm:** Shared memory dizilerine erişim indisleri (stride) dikkatle seçilmeli, adım aralıklarının (stride) tek sayılar olması sağlanarak bank conflict'lerin önüne geçilmelidir.

---

## 🌐 3. Sistem Mimarisi ve Dağıtık Simülasyon

Çok büyük ölçekli simülasyonlar (örneğin yüzlerce uçağın, İHA'nın ve kara aracının katıldığı ortak askeri taktik simülasyonları) tek bir bilgisayarın kapasitesini aşar. Bu durumda simülasyon bileşenlerinin ağ üzerinde dağıtık olarak çalışması gerekir.

```
+-----------------------------------+        +-----------------------------------+
|     Uçuş Simülatörü (Federate)    |        |    Radar Simülatörü (Federate)    |
|   - Pozisyon yayınlar: [x,y,z]    |        |   - Pozisyon dinler, radar çizer  |
+-----------------------------------+        +-----------------------------------+
                  |                                            |
                  +---------------------+----------------------+
                                        | (UDP Multicast / RTPS)
                                        v
+--------------------------------------------------------------------------------+
|                   DDS (Data Distribution Service) Veri Yolu                    |
+--------------------------------------------------------------------------------+
```

### A. OMG DDS (Data Distribution Service) ve RTPS
DDS, endüstriyel nesnelerin interneti (IIoT) ve gerçek zamanlı dağıtık simülasyonlar için Object Management Group (OMG) tarafından tanımlanmış, merkezi olmayan (decentralized), peer-to-peer haberleşme standardıdır.
- **RTPS (Real-Time Publish-Subscribe):** DDS'in alt katmanda UDP/IP üzerinden çalışan kablolu protokolüdür. Broker (aracı sunucu) gerektirmez; tüm düğümler (nodes) ağda birbirini otomatik olarak keşfeder (Automatic Discovery).
- **QoS (Quality of Service) Profilleri:** Her veri akışına özel kurallar tanımlanabilir:
  - *Reliability:* Verinin kesin gitmesi mi gerekiyor (Reliable - TCP benzeri) yoksa en hızlı şekilde güncellenmesi mi önemli (Best Effort - UDP benzeri).
  - *Durability:* Yeni bağlanan bir düğüm geçmiş verileri alsın mı (Transient Local/Persistent) yoksa sadece yeni verileri mi dinlesin (Volatile).
  - *Deadline:* Belirli bir verinin (örneğin kalp atışı sinyali) en geç ne sıklıkta gelmesi gerektiğini garanti eder.

### B. HLA (High Level Architecture - IEEE 1516) ve DIS (IEEE 1278)
Askeri ve sivil havacılık simülasyonlarında küresel olarak kabul görmüş diğer standartlar:
1. **HLA (High Level Architecture):** Simülasyon bileşenlerine **Federate**, tüm simülasyona **Federation** denir. Bileşenler arasındaki veri akışı **RTI (Run-Time Infrastructure)** adı verilen bir yazılım katmanı üzerinden koordine edilir. Zaman senkronizasyonu (Time Management) ve nesne yönetimi çok sıkıdır.
2. **DIS (Distributed Interactive Simulation):** Durum bazlı paketlerin (PDU - Protocol Data Units) ağ üzerinden doğrudan UDP paketleriyle fırlatılması esasına dayanır. HLA'ya göre daha basittir ancak ölçeklenebilirliği sınırlıdır.

### C. Siber Güvenlik: Sim-in-the-Middle Savunmaları
Simülasyon ağları kritik fiziksel verileri (örneğin bir askeri uçağın radar kesit alanını veya bir nükleer santral dijital ikizinin vana basınçlarını) taşıdığından doğrudan saldırı hedefidir.
- **Sim-in-the-Middle Saldırısı:** Araya giren bir saldırganın ağdaki uçak koordinatlarını değiştirerek simülasyonu sabote etmesi.
- **DDS Security:** Standardın güvenlik katmanı üç ana saç ayağı üzerine kuruludur:
  - *Kimlik Doğrulama (Authentication):* PKI (X.509 sertifikaları) ile sadece yetkili simülatörlerin ağa katılımı sağlanır.
  - *Erişim Kontrolü (Access Control):* Hangi simülatörün hangi konuya (Topic) veri yazabileceği XML izin dosyalarıyla tanımlanır.
  - *Kriptografik Güvenlik:* Paketler ağ düzeyinde AES-GCM şifreleme motoru ile şifrelenir ve imzalanır.

---

## 🛠️ Pratik Proje: CUDA & C++ ile Lock-Free N-Body Simülasyonu

Bu projede, uzaydaki $N$ adet gök cisminin birbirine uyguladığı kütleçekim kuvvetini ve yörüngelerini GPU üzerinde paralel olarak simüle eden bir **N-Body Çözücü** tasarlayacağız.

### 1. Matematiksel Model
Her bir $i$ parçacığına etki eden toplam çekim kuvveti:
$$F_i = \sum_{j \neq i}^N G \frac{m_i m_j}{(||r_j - r_i||^2 + \epsilon^2)^{3/2}} (r_j - r_i)$$

Burada:
- $G$: Evrensel çekim sabiti.
- $\epsilon$: İki parçacık birbirine çok yaklaştığında kuvvetin sonsuza gitmesini engelleyen yumuşatma (softening) parametresi.

### 2. GPU Mimari Tasarımı
Bu problem $O(N^2)$ karmaşıklıktadır. CPU üzerinde $N=10.000$ parçacık için saniyede 1 kare üretmekte zorlanırken, GPU üzerinde her bir çekirdeğe bir parçacığın hesaplama yükünü vererek saniyede 60+ kare gerçek zamanlı hız elde edeceğiz. Shared Memory kullanarak global bellek erişimini optimize edeceğiz.

```cpp
#include <cuda_runtime.h>
#include <device_launch_parameters.h>
#include <iostream>

#define BLOCK_SIZE 256
#define SOFTENING_SQ 0.0001f
#define G 6.674e-11f

// Parçacık Yapısı (Cache-friendly olması için float4 yapısında)
// x, y, z -> Pozisyon, w -> Kütle
typedef float4 Particle;

__global__ void nBodyKernel(Particle* d_particles, float3* d_velocities, int numParticles, float dt) {
    int idx = blockIdx.x * blockDim.x + threadIdx.x;
    if (idx >= numParticles) return;

    Particle p_me = d_particles[idx];
    float3 v_me = d_velocities[idx];
    float3 accel = make_float3(0.0f, 0.0f, 0.0f);

    // Shared Memory kullanımı ile Global Bellek (VRAM) yükünü azaltıyoruz
    __shared__ Particle sh_particles[BLOCK_SIZE];

    for (int tile = 0; tile < (numParticles + BLOCK_SIZE - 1) / BLOCK_SIZE; ++tile) {
        // Her blok kendi local Shared Memory alanına parçacık verilerini çeker (Coalesced Access)
        int shared_idx = tile * BLOCK_SIZE + threadIdx.x;
        if (shared_idx < numParticles) {
            sh_particles[threadIdx.x] = d_particles[shared_idx];
        } else {
            sh_particles[threadIdx.x] = make_float4(0.0f, 0.0f, 0.0f, 0.0f);
        }
        __syncthreads(); // Blok içindeki tüm thread'lerin veriyi yüklemesini bekliyoruz

        // Kayıtlı parçacıklar arasındaki etkileşimi hesaplıyoruz
        #pragma unroll // Derleyiciye döngüyü açarak register kullanımını optimize etmesini söylüyoruz
        for (int j = 0; j < BLOCK_SIZE; ++j) {
            float3 r;
            r.x = sh_particles[j].x - p_me.x;
            r.y = sh_particles[j].y - p_me.y;
            r.z = sh_particles[j].z - p_me.z;

            float distSq = r.x * r.x + r.y * r.y + r.z * r.z + SOFTENING_SQ;
            float invDistCube = 1.0f / (distSq * sqrtf(distSq));
            
            float s = sh_particles[j].w * invDistCube; // mass * invDistCube
            
            accel.x += r.x * s;
            accel.y += r.y * s;
            accel.z += r.z * s;
        }
        __syncthreads(); // Sonraki tile'a geçmeden önce senkronizasyon
    }

    // Pozisyon ve Hız Güncelleme (Euler-Cromer)
    v_me.x += accel.x * G * dt;
    v_me.y += accel.y * G * dt;
    v_me.z += accel.z * G * dt;

    p_me.x += v_me.x * dt;
    p_me.y += v_me.y * dt;
    p_me.z += v_me.z * dt;

    // Sonuçları yazma
    d_particles[idx] = p_me;
    d_velocities[idx] = v_me;
}
```

---

## 📚 4. Kaynaklar ve Sektörel Okuma Listesi

### Temel Kitaplar
1. **Effective Modern C++** - *Scott Meyers* (C++11/14/17 akıllı işaretçiler, move semantiği ve tip çıkarımları için eşsiz kaynak).
2. **C++ Concurrency in Action (2nd Edition)** - *Anthony Williams* (Multithreading, C++ bellek modeli ve lock-free algoritmaların kutsal kitabı).
3. **CUDA by Example** - *Jason Sanders and Edward Kandrot* (GPU programlamaya sıfırdan başlamak için harika bir kılavuz).
4. **Professional C++ (5th Edition)** - *Marc Gregoire* (C++20 standartları ve modüler yazılım tasarımı için).

### Endüstri Standartları
- **OMG DDS Specification v1.4:** Dağıtık veri yollarının standardı ve QoS profillerinin teknik dökümanı.
- **IEEE 1516-2010 HLA Standard:** Yüksek seviyeli dağıtık simülasyon entegrasyon kuralları.

---

## 👨‍💻 Bölüm Egzersizleri
1. **Cache Miss Testi:** 10.000 adet parçacık içeren bir simülasyon döngüsünü hem OOD (Object-Oriented: sınıf dizisi) hem de DOD (Data-Oriented: bileşen dizileri) olarak C++'ta yazın. Çalışma sürelerini mikrosaniye düzeyinde ölçerek karşılaştırın. Cache line etkisini yorumlayın.
2. **Warp Divergence Analizi:** Bir CUDA kernel fonksiyonunda `idx % 2 == 0` dallanması ile `(idx / 32) % 2 == 0` dallanmasının warp scheduling üzerindeki etkilerini çizerek ve teorik olarak açıklayın. Hangisinde warp divergence oluşmaz?
