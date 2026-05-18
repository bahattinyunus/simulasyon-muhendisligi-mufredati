# 🌐 Modül 2: Yüksek Performanslı Sistem Geliştirme

Gerçek zamanlı ve yüksek doğruluğa sahip simülasyonların arkasındaki sihirli değnek, yazılımın donanım kaynaklarını en verimli şekilde kullanabilmesidir. Bu modül; C++20 standartlarında düşük gecikmeli (low-latency) sistem geliştirmeyi, CUDA ve Compute Shader'lar ile GPU paralel programlamayı ve DDS tabanlı dağıtık simülasyon sistem mimarilerini kapsar.

---

## 🏎️ 1. Modern C++ ile Düşük Gecikmeli (Low-Latency) Sistemler

Simülasyon motorları, her saniye 60 ila 1000 kare (Frame) fiziksel güncelleme yapmak zorundadır. Bu da her bir güncelleme döngüsünün milisaniyeler, hatta mikrosaniyeler mertebesinde tamamlanması gerektiği anlamına gelir.

### A. Bellek Yönetimi ve Cache Dostu Mimari
Standart heap bellek ayrımı (`new`/`delete` veya `malloc`/`free`) deterministik değildir; işletim sisteminin bellek yönetim tablosunda gezinmesine yol açar. Bu durum, simülasyon döngülerinde anlık gecikmelere sebep olur.

#### Özel Bellek Ayrıştırıcılar (Custom Allocators)
1. **Arena (Linear) Allocator:** Devasa tek bir bellek bloğu başlangıçta ayrılır. Her bellek talebinde bir işaretçi (offset pointer) ileri kaydırılır. Döngü sonunda tüm bellek tek seferde sıfırlanır ($O(1)$ karmaşıklıkta ayırma ve temizleme).
2. **Pool Allocator:** Aynı boyuttaki nesneler için önceden ayrılmış hücrelerden oluşur. Bellek sızıntısı ve fragmantasyon olmadan nesneler hızlıca oluşturulur ve silinir.

#### Cache Locality ve Entity Component System (ECS)
CPU, RAM'den veri okurken sadece istenen değişkeni değil, komşu verileri de içeren bir **Cache Line** (genellikle 64 bayt) bloğunu L1/L2 cache belleğe yükler.
- **Nesne Yönelimli Tasarım (OOD):** Cisimlerin (Entity) pozisyon, hız, kütle, mesh gibi tüm verilerini tek bir sınıfta toplar. Farklı cisimler heap üzerinde dağınık adreslerde bulunur. Pozisyon güncellemesi yapılırken CPU her nesne için RAM'e gitmek zorunda kalır (**Cache Miss**).
- **Veri Yönelimli Tasarım (DOD):** Pozisyonlar ardışık bir dizide (`std::vector<Vector3> positions`), hızlar başka bir ardışık dizide tutulur. Pozisyon güncelleme döngüsünde CPU, tek bir cache line ile 4-5 cismin pozisyon verisini doğrudan L1 cache'e çeker ve maksimum hızda çalışır (**Cache Hit**). Bu mimarinin endüstri standardı ismi **Entity Component System (ECS)**'dir.

---

### B. AVX-512 & SSE SIMD Vektörizasyonu (Donanım Seviyesinde Paralellik)
Tek Komut, Çoklu Veri (SIMD - Single Instruction Multiple Data), modern CPU işlemcilerinin tek bir saat çevriminde birden fazla veri çiftini paralel işlemesini sağlayan donanımsal vektör register mimarisidir. 

- **Compiler Auto-Vectorization:** Modern derleyiciler basit döngüleri optimize edebilir ancak karmaşık fiziksel modellerde otomatik vektörizasyon başarısız olur.
- **SIMD Intrinsics:** İşlemci mimarisine (AVX-512 veya SSE) özel montaj (assembly) komutlarını C++ içinden doğrudan çağırarak 512-bit genişliğindeki register'lar üzerinde tek çevrimde 16 adet tek duyarlıklı (float) sayıyı paralel toplayabiliriz.

```cpp
#include <immintrin.h> // Intel AVX-512 kütüphanesi
#include <vector>

void parallelVectorAddAVX512(const float* a, const float* b, float* c, size_t size) {
    // 512-bit register'lar 16 adet 32-bit float taşır. (512 / 32 = 16)
    size_t i = 0;
    for (; i + 15 < size; i += 16) {
        // 1. 16 float veriyi a ve b adreslerinden register'lara yükle
        __m512 regA = _mm512_load_ps(&a[i]);
        __m512 regB = _mm512_load_ps(&b[i]);
        
        // 2. Tek bir saat çevriminde 16 paralel toplama yap
        __m512 regC = _mm512_add_ps(regA, regB);
        
        // 3. Sonucu c adresine geri yaz
        _mm512_store_ps(&c[i], regC);
    }
    
    // Kalan elemanları (size % 16 != 0) klasik döngüyle çöz
    for (; i < size; ++i) {
        c[i] = a[i] + b[i];
    }
}
```

---

### C. C++17 Standart Paralel Politikaları (`std::execution`)
C++17, standart şablon algoritmalarına (Standard Template Library - STL) donanım seviyesinde otomatik paralelleştirme sağlayan **Execution Policies** yapısını getirmiştir. Sıfır kilit maliyetiyle multithreading yapılmasını sağlar.

```cpp
#include <algorithm>
#include <execution> // std::execution için
#include <vector>

struct PhysicsObject {
    float x, y, z;
    float vx, vy, vz;
};

void updatePhysicsParallel(std::vector<PhysicsObject>& objects, float dt) {
    // std::execution::par_unseq: Hem paralel (multithreading) hem de vektörel (SIMD) koşturmayı zorlar
    std::for_each(std::execution::par_unseq, objects.begin(), objects.end(), [dt](PhysicsObject& obj) {
        obj.x += obj.vx * dt;
        obj.y += obj.vy * dt;
        obj.z += obj.vz * dt;
    });
}
```

- `std::execution::seq`: Klasik tek iş parçacıklı ardışık çalışma.
- `std::execution::par`: Çoklu iş parçacığı (Multi-threaded) üzerinde paralel çalışma.
- `std::execution::par_unseq`: Çoklu iş parçacığı + SIMD vektörizasyonunun bir arada kullanılması (Maximum donanım verimi).

---

### D. C++20 Concepts ile Compile-Time Optimizasyonu
C++20 ile gelen **Concepts**, şablon tiplerini derleme zamanında kısıtlamamızı ve doğrulamamızı sağlar.

```cpp
#include <concepts>

template<typename T>
concept NumericFloat = std::floating_point<T>;

template<NumericFloat PrecisionType>
class PhysicsSolver {
public:
    PrecisionType solve(PrecisionType position, PrecisionType velocity, PrecisionType dt) {
        return position + velocity * dt;
    }
};
```

---

### E. Lock-Free Çoklu İş Parçacıklı (Multithreading) Programlama
Geleneksel mutex kilitleri, işletim sisteminin iş parçacığını uyku moduna alıp uyandırmasına yol açar. Lock-free programlama, donanım seviyesinde desteklenen atomik işlemlerle (Atomic Operations) kilit kullanmadan paralel veri paylaşımı sağlar.

---

## ⚡ 2. GPU Programlama: Devasa Paralellik (CUDA)

Milyonlarca parçacığın veya akışkan hücresinin simülasyonu, işlemcilerin (CPU) çok çekirdekli yapısını da aşar. Bu noktada Grafik İşlemciler (GPU) devreye girer.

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

### A. CUDA İş Parçacığı Hiyerarşisi ve Warp Scheduling
- **Thread, Block, Grid:** CUDA donanım hiyerarşisi.
- **Warp Scheduling:** Her bloktaki thread'ler **Warp** adı verilen 32'şerli gruplar halinde zamanlanır.
- **Warp Divergence:** `if-else` dallanmalarında warp içindeki thread'ler farklı kollara ayrılırsa, GPU bu iki yolu ardışık (serialized) çalıştırır. Performans düşer.

### B. CUDA İleri Seviye Donanım Yöntemleri
Simülasyon doğruluğunu ve karmaşıklığını en üst seviyeye çıkarmak için kullanılan CUDA mimari yöntemleri:

#### 1. Dinamik Paralellik (CUDA Dynamic Parallelism)
Klasik CUDA mimarisinde kernel'lar sadece CPU (Host) üzerinden tetiklenebilir. **Dynamic Parallelism** ise bir GPU kernel'ının kendi içinden başka bir GPU kernel'ını doğrudan başlatmasını sağlar.
- **Kullanım Alanı:** Adaptif Hücresel Ağ Yapıları (Adaptive Mesh Refinement - AMR). Akışkan simülasyonlarında girdapların veya türbülansın yoğunlaştığı bölgelerde, GPU ana kernel'ı kendi içinden alt çözücü kernel'larını tetikleyerek o bölgedeki mesh yapısını dinamik olarak alt kırılımlara böler. CPU-GPU arası veri git-gel maliyeti sıfıra iner.

#### 2. Cooperative Groups (Grid Seviyesinde Senkronizasyon)
Geleneksel CUDA kernel'larında kullanılan `__syncthreads()` sadece tek bir **Block** içindeki thread'leri senkronize edebilir. Farklı bloklardaki thread'lerin birbirini beklemesi donanımsal olarak imkansızdı ve CPU'ya geri dönmek gerekiyordu. **Cooperative Groups**, tüm GPU'daki (tüm Grid) thread'leri aynı anda senkronize etmemizi sağlar.

```cuda
#include <cooperative_groups.h>
namespace cg = cooperative_groups;

__global__ void gridSynchronizedKernel(float* data, int numElements) {
    // Tüm grid grubunu (tüm bloklardaki thread'leri) elde et
    cg::grid_group grid = cg::this_grid();
    
    int idx = blockIdx.x * blockDim.x + threadIdx.x;
    if (idx >= numElements) return;
    
    // 1. Birinci aşama hesaplamalarını yap
    data[idx] = data[idx] * 2.0f;
    
    // 2. Grid seviyesinde global senkronizasyon (Tüm bloklar bu satıra gelene kadar bekler)
    grid.sync();
    
    // 3. İkinci aşama hesaplamaları (Artık tüm verinin güncellendiği garantidir)
    if (idx > 0) {
        data[idx] += data[idx - 1]; // Kilit veya CPU kesmesi olmadan güvenli komşuluk erişimi
    }
}
```

#### 3. Birleşik Bellek ve Ön Yükleme (Unified Memory Prefetching)
Unified Memory (`cudaMallocManaged`), CPU ve GPU'nun aynı bellek adresini (`Managed Pointer`) paylaşmasını sağlar. Donanım, veriyi ihtiyaç anında arka planda taşır. Ancak ilk erişimde **Page Fault** gecikmeleri yaşanır. **Prefetching** komutu ile simülasyon döngüsü başlamadan önce verinin GPU belleğine (VRAM) asenkron olarak önceden aktarılması sağlanarak sayfa hatası gecikmeleri tamamen ortadan kaldırılır:
```cpp
float* data;
cudaMallocManaged(&data, size * sizeof(float));

// Kernel çalışmadan önce veriyi GPU donanımına ön yükle (Prefetch)
int deviceId = 0;
cudaMemPrefetchAsync(data, size * sizeof(float), deviceId, stream);

// Kernel artık sıfır sayfa hatası (Page Fault) gecikmesiyle doğrudan VRAM hızında çalışır
myKernel<<<blocks, threads, 0, stream>>>(data);
```

---

## 🌐 3. Sistem Mimarisi ve Dağıtık Simülasyon

### A. OMG DDS (Data Distribution Service) ve RTPS
DDS, endüstriyel nesnelerin interneti (IIoT) ve gerçek zamanlı dağıtık simülasyonlar için peer-to-peer haberleşme standardıdır.
- **RTPS (Real-Time Publish-Subscribe):** DDS'in alt katmanda UDP/IP üzerinden çalışan kablolu protokolüdür.
- **QoS (Quality of Service) Profilleri:** Reliability, Durability, Deadline.

### B. DDS Security Kriptografi Detayları (AES-GCM-GMAC)
DDS Security standardı, dağıtık simülasyon düğümlerinin veri akışını güvenli hale getirmek için **AES-GCM (Galois/Counter Mode)** ve **GMAC (Galois Message Authentication Code)** şifreleme algoritmalarını entegre eder:

- **Eklenti Türü:** `builtin.security.cryptography.aes_gcm_gmac`
- **Çalışma Mekanizması:** Simülasyon ağında yayınlanan her bir veri paketi (örneğin uçağın koordinatları), **AES-256-GCM** kullanılarak simetrik şifrelemeye tabi tutulur. Aynı zamanda paketin arkasına eklenen **GMAC** kodu ile paketin yolda değiştirilmediği (data integrity) ve paketi gönderen düğümün kimliği doğrulanır.
- **Yapılandırma:**
  - *Sifreleme Standardı:* XML bazlı `DomainParticipant` profillerinde `<cryptography_plugin>` parametreleri ile asimetrik ECDSA anahtar değişimi yapıldıktan sonra tüm canlı veri akışı donanım hızlandırmalı simetrik AES-GCM-GMAC ile şifrelenir.

---

## 🛠️ Pratik Proje: CUDA & C++ ile Lock-Free N-Body Simülasyonu

Bu projede, uzaydaki $N$ adet gök cisminin birbirine uyguladığı kütleçekim kuvvetini ve yörüngelerini GPU üzerinde paralel olarak simüle eden bir **N-Body Çözücü** tasarlayacağız.

### 1. Matematiksel Model
Her bir $i$ parçacığına etki eden toplam çekim kuvveti:
$$F_i = \sum_{j \neq i}^N G \frac{m_i m_j}{(||r_j - r_i||^2 + \epsilon^2)^{3/2}} (r_j - r_i)$$

### 2. GPU Mimari Tasarımı
Bu problem $O(N^2)$ karmaşıklıktadır. CPU üzerinde $N=10.000$ parçacık için saniyede 1 kare üretmekte zorlanırken, GPU üzerinde her bir çekirdeğe bir parçacığın hesaplama yükünü vererek saniyede 60+ kare gerçek zamanlı hız elde edeceğiz. Shared Memory kullanarak global bellek erişimini optimize edeceğiz.

```cpp
#include <cuda_runtime.h>
#include <device_launch_parameters.h>
#include <iostream>

#define BLOCK_SIZE 256
#define SOFTENING_SQ 0.0001f
#define G 6.674e-11f

typedef float4 Particle;

__global__ void nBodyKernel(Particle* d_particles, float3* d_velocities, int numParticles, float dt) {
    int idx = blockIdx.x * blockDim.x + threadIdx.x;
    if (idx >= numParticles) return;

    Particle p_me = d_particles[idx];
    float3 v_me = d_velocities[idx];
    float3 accel = make_float3(0.0f, 0.0f, 0.0f);

    __shared__ Particle sh_particles[BLOCK_SIZE];

    for (int tile = 0; tile < (numParticles + BLOCK_SIZE - 1) / BLOCK_SIZE; ++tile) {
        int shared_idx = tile * BLOCK_SIZE + threadIdx.x;
        if (shared_idx < numParticles) {
            sh_particles[threadIdx.x] = d_particles[shared_idx];
        } else {
            sh_particles[threadIdx.x] = make_float4(0.0f, 0.0f, 0.0f, 0.0f);
        }
        __syncthreads();

        #pragma unroll
        for (int j = 0; j < BLOCK_SIZE; ++j) {
            float3 r;
            r.x = sh_particles[j].x - p_me.x;
            r.y = sh_particles[j].y - p_me.y;
            r.z = sh_particles[j].z - p_me.z;

            float distSq = r.x * r.x + r.y * r.y + r.z * r.z + SOFTENING_SQ;
            float invDistCube = 1.0f / (distSq * sqrtf(distSq));
            
            float s = sh_particles[j].w * invDistCube;
            
            accel.x += r.x * s;
            accel.y += r.y * s;
            accel.z += r.z * s;
        }
        __syncthreads();
    }

    v_me.x += accel.x * G * dt;
    v_me.y += accel.y * G * dt;
    v_me.z += accel.z * G * dt;

    p_me.x += v_me.x * dt;
    p_me.y += v_me.y * dt;
    p_me.z += v_me.z * dt;

    d_particles[idx] = p_me;
    d_velocities[idx] = v_me;
}
```

---

## 📚 4. Kaynaklar ve Sektörel Okuma Listesi

### Temel Kitaplar
1. **Effective Modern C++** - *Scott Meyers*.
2. **C++ Concurrency in Action (2nd Edition)** - *Anthony Williams* (Multithreading ve C++ bellek modelleri).
3. **CUDA by Example** - *Jason Sanders and Edward Kandrot*.
4. **Professional C++ (5th Edition)** - *Marc Gregoire*.

### Endüstri Standartları
- **OMG DDS Security Specification v1.1:** Kriptografik AES-GCM-GMAC eklentilerinin teknik mimari kılavuzu.
- **IEEE 1516-2010 HLA Standard.**

---

## 👨‍💻 Bölüm Egzersizleri
1. **AVX-512 Karşılaştırması:** C++'ta 10 Milyon elemanlı iki dizinin toplamasını hem klasik `for` döngüsüyle (Compiler Auto-vectorization kapalıyken) hem de AVX-512 intrinsics kullanarak yazın. Çalışma sürelerini karşılaştırıp raporlayın.
2. **Dynamic Parallelism Analizi:** GPU üzerinde dinamik bölünen (Adaptive Mesh Refinement) bir akışkan çözücünün kernel çağrı şemasını ve bellek paylaşım yollarını gösteren bir mimari akış şeması hazırlayın.
3. **Cooperative Groups:** Cooperative groups yapısının, `__syncthreads()` ile çözülemeyen hangi fiziksel sınır koşulu (boundary value propagation) problemlerini çözebileceğini teorik olarak açıklayın.
