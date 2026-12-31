# Görev 1: Rota Planlama ve Karar Kuralları

## 1. Kampüs Çizge (Graph) Yapısı
Kampüs, **yönsüz ve ağırlıksız (her bağlantının maliyeti 1 adım)** bir çizge (graph) olarak modellenmiştir.

* **Düğümler (Noktalar):** `G` (Giriş), `D` (Danışma), `A` (Asansör), `K` (Kütüphane), `L` (Laboratuvar), `O` (Öğrenci İşleri)
* **Çift Yönlü Bağlantılar (Kenarlar):**
  * `G – D` (1 adım)
  * `G – A` (1 adım)
  * `D – K` (1 adım)
  * `D – O` (1 adım)
  * `A – L` (1 adım)
  * `A – O` (1 adım)
  * `K – L` (1 adım)
* **Senaryo (Çift Numaralı Öğrenci Grubu):**
  * **Başlangıç:** `G` (Giriş)
  * **Hedef:** `K` (Kütüphane)
  * **Kapalı Bağlantı:** `D – K` (Danışma – Kütüphane)

---

## 2. En Kısa Rota Hesaplamaları

### A. Tüm Bağlantılar Açıkken En Kısa Rota
Başlangıç düğümü `G`'den hedef düğüm `K`'ye giden tüm geçerli (döngüsüz) yollar incelendiğinde:

| Sıra | Rota | Bağlantılar | Adım Sayısı | Durum |
| :---: | :--- | :--- | :---: | :--- |
| 1 | `G → D → K` | G–D, D–K | **2** | **En kısa rota** |
| 2 | `G → A → L → K` | G–A, A–L, L–K | 3 | Alternatif |
| 3 | `G → A → O → D → K` | G–A, A–O, O–D, D–K | 4 | Uzun rota |
| 4 | `G → D → O → A → L → K` | G–D, D–O, O–A, A–L, L–K | 5 | Uzun rota |

* **En Kısa Rota:** `G → D → K`
* **Toplam Adım Sayısı:** **2 adım**

### B. `D – K` Bağlantısı Kapalıyken Alternatif En Kısa Rota
`D – K` bağlantısı kapalı olduğunda bu kenarı içeren rotalar geçersiz hâle gelir:

| Sıra | Rota | Bağlantılar | Adım Sayısı | Durum |
| :---: | :--- | :--- | :---: | :--- |
| 1 | ~~`G → D → K`~~ | D–K kapalı | — | Geçersiz |
| 2 | ~~`G → A → O → D → K`~~ | D–K kapalı | — | Geçersiz |
| 3 | **`G → A → L → K`** | G–A, A–L, L–K | **3** | **Alternatif en kısa rota** |
| 4 | `G → D → O → A → L → K` | G–D, D–O, O–A, A–L, L–K | 5 | Geçerli ama uzun |

* **Alternatif En Kısa Rota:** `G → A → L → K`
* **Toplam Adım Sayısı:** **3 adım**

---

## 3. BFS ve DFS Algoritmalarının Karşılaştırması

| Ölçüt | BFS (Breadth-First Search / Genişlik Öncelikli) | DFS (Depth-First Search / Derinlik Öncelikli) |
| :--- | :--- | :--- |
| **Çalışma Mantığı** | Başlangıç düğümünden başlayarak önce 1 adımlı, sonra 2 adımlı, ardından 3 adımlı komşuları katman katman tarar. | Bir dal boyunca gidebildiği en derin noktaya kadar ilerler, çıkmaza girince geri döner (backtracking). |
| **Veri Yapısı** | Kuyruk (Queue – FIFO: İlk giren ilk çıkar) | Yığın (Stack – LIFO: Son giren ilk çıkar) veya özyineleme |
| **En Kısa Yol Garantisi** | Tüm kenar ağırlıkları eşit (1 adım) olduğunda **kesinlikle en kısa yolu bulur.** | En kısa yolu **garanti etmez.** |
| **D–K Kapalıyken Örnek İzleme** | Seviye 0: `G` → Seviye 1: `D, A` → Seviye 2: `O, L` → Seviye 3: **`K` (`G → A → L → K`, 3 adım)** | `G → D → O → A → L → K` dalına girerse **5 adımlı** rotayı ilk olarak bulabilir. |

**Gerekçeli Sonuç:** Bu kampüs probleminde tüm bağlantıların maliyeti eşit (1 adım) olduğu için hedefe ulaşılan ilk yolun en az adım sayısına sahip olmasını matematiksel olarak garanti eden **BFS (Genişlik Öncelikli Arama)** algoritması DFS'e göre kesinlikle daha uygundur.

---

## 4. IF–THEN Karar Kuralları

### Kural 1: Bağlantının Kapalı Olması Durumu
* **IF** (Eğer) hesaplanan en kısa rota üzerinde bulunan herhangi bir bağlantı `kapalı` durumdaysa (ör. `D – K` bağlantısı kapalıysa),
* **THEN** (O hâlde) ilgili bağlantıyı kampüs grafından geçici olarak çıkar, BFS algoritmasını yeniden çalıştır ve kullanıcıya en kısa alternatif rotayı adım sayısı ve kapalılık gerekçesiyle birlikte sun.

**Senaryomdaki Çalışma Şekli:**  
Kullanıcı `G` (Giriş) noktasından `K` (Kütüphane) noktasına gitmek istediğinde sistem ilk olarak 2 adımlı `G → D → K` rotasını değerlendirir. `D – K` bağlantısının kapalı olduğu tespit edildiğinde bu kural tetiklenir; `D – K` kenarı devre dışı bırakılarak BFS tekrar çalıştırılır. Sistem kullanıcıya şu çıktıyı üretir:  
> *"Danışma – Kütüphane (D–K) bağlantısı şu anda kapalıdır. Alternatif en kısa rota olarak G → A → L → K (3 adım) güzergâhını kullanabilirsiniz."*

### Kural 2: Kullanıcının Hedef Bilgisini Belirtmemesi Durumu
* **IF** (Eğer) kullanıcının mesajında kampüs haritasında tanımlı bir hedef düğüm (`G, D, A, K, L, O`) yer almıyorsa veya hedef belirsizse,
* **THEN** (O hâlde) rastgele bir rota önerme; kullanıcıya kampüsteki mevcut noktaları listeleyerek gitmek istediği yeri netleştirmesini isteyen açıklayıcı bir soru sor ve isterse en yakın yardım noktası olan Danışma'ya (`D`) yönlendirme teklif et.

**Senaryomdaki Çalışma Şekli:**  
Kullanıcı *"Bir yere gitmem gerekiyor ama nereye gideceğimi tam bilmiyorum. Bana yol göster."* dediğinde hedef alanı boş/belirsiz olduğu için bu kural tetiklenir. Sistem tahmin yürütmez ve şu yanıtı verir:  
> *"Size doğru yolu tarif edebilmem için gitmek istediğiniz noktayı belirtir misiniz? Kampüsümüzde Danışma (D), Asansör (A), Kütüphane (K), Laboratuvar (L) ve Öğrenci İşleri (O) bulunmaktadır. İsterseniz sizi öncelikle Giriş'ten 1 adım uzaklıktaki Danışma (D) noktasına yönlendirebilirim."*
