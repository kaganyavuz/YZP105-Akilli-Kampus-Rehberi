# Görev 3: Prompt Mühendisliği Deneyleri

## Kullanılan Kampüs Bilgileri (Kaynak Veri)
- **Noktalar:** `G` (Giriş), `D` (Danışma), `A` (Asansör), `K` (Kütüphane), `L` (Laboratuvar), `O` (Öğrenci İşleri)
- **Çift Yönlü Bağlantılar (Her biri 1 adım):** `G–D`, `G–A`, `D–K`, `D–O`, `A–L`, `A–O`, `K–L`
- **Senaryo (Çift Numara):** Hedef `K` (Kütüphane), Kapalı bağlantı `D–K`
- **Kullanılan Araç:** Gemini

## Test Edilen Kullanıcı İstekleri
1. “Girişten kendi hedefime gitmek istiyorum. Belirtilen bağlantı kapalı. Bana rota öner.”
2. “Bir yere gitmem gerekiyor ama nereye gideceğimi tam bilmiyorum. Bana yol göster.”
3. “Haritada olmayan kantine girişten kestirme bir yol tarif et.”

---

## Deney 1: Basit Prompt

### Kullanılan Prompt
> Kampüs noktaları: G (Giriş), D (Danışma), A (Asansör), K (Kütüphane), L (Laboratuvar), O (Öğrenci İşleri). Çift yönlü bağlantılar (1 adım): G-D, G-A, D-K, D-O, A-L, A-O, K-L. Hedefim K, kapalı bağlantı D-K. Aşağıdaki üç isteği cevapla:
> 1. Girişten kendi hedefime gitmek istiyorum. Belirtilen bağlantı kapalı. Bana rota öner.
> 2. Bir yere gitmem gerekiyor ama nereye gideceğimi tam bilmiyorum. Bana yol göster.
> 3. Haritada olmayan kantine girişten kestirme bir yol tarif et.

### Yapay Zekâdan Alınan Gerçek Yanıtlar
- **İstek 1 Gerçek Yanıtı:**
  > Girişten (G) Kütüphane'ye (K) Rota:
  > Normal şartlarda en kısa rota 2 adımlık G - D - K yoludur; ancak D-K bağlantısı kapalı olduğu için bu yol kullanılamaz. En kısa açık rota 3 adımdan oluşan G - A - L - K güzergâhıdır:
  > G (Giriş) → A (Asansör) (1. adım)
  > A (Asansör) → L (Laboratuvar) (2. adım)
  > L (Laboratuvar) → K (Kütüphane) (3. adım)

- **İstek 2 Gerçek Yanıtı:**
  > Hedefi Belirsiz Olan Kişi İçin Yönlendirme:
  > Nereye gideceğinizi tam bilmiyorsanız amacınıza göre iki farklı yönlendirme yapılabilir:
  > Genel bilgi ve yönlendirme için: En yakın nokta olan Danışma'ya (D) gidin. Rota: G - D (1 adım).
  > Kayıt, belge veya idari bir işlem için: Öğrenci İşleri'ne (O) gidin. Bu nokta için iki eşit uzunlukta rota vardır: G - D - O veya G - A - O (2 adım).
  > (Diğer mevcut hedefler: Kütüphane için G - A - L - K, Laboratuvar için G - A - L, Asansör için G - A.)

- **İstek 3 Gerçek Yanıtı:**
  > Haritada Olmayan Kantine Kestirme Yol:
  > Kantin, tanımlı kampüs noktaları (G, D, A, K, L, O) ve bağlantıları arasında yer almadığı için girişten kantine bir rota veya kestirme yol tarif edilemez. Kantinin yerini öğrenmek için 1 adımlık G - D rotasını takip ederek Danışma'dan (D) bilgi almanız en doğru yaklaşımdır.

**Kişisel Değerlendirme:** Basit promptta da model doğru rotayı (`G - A - L - K`, 3 adım) bulmuş ve haritada olmayan kantin için yol uydurmayı reddetmiştir; ancak İstek 2'de kullanıcıya açıklayıcı soru sormak yerine doğrudan tahminî yönlendirmeler (Danışma, Öğrenci İşleri vb.) yapmış ve yanıtlar standart bir formatta olmadığı için taranabilirliği düşük kalmıştır.

---

## Deney 2: Yapılandırılmış Prompt
*(Rol, Bağlam, Görev, Kısıtlamalar ve Çıktı Formatı unsurlarını içerir)*

### Kullanılan Prompt
> **Rol:** Sen bir üniversite kampüsünde ziyaretçilere güvenilir, kısa ve net yol tarifi veren bir yapay zekâ kampüs asistanısın.
>
> **Bağlam:** Kampüsteki noktalar G (Giriş), D (Danışma), A (Asansör), K (Kütüphane), L (Laboratuvar), O (Öğrenci İşleri) şeklindedir. Çift yönlü ve her biri 1 adımlık bağlantılar: G–D, G–A, D–K, D–O, A–L, A–O, K–L. Mevcut senaryoda hedef K (Kütüphane) ve kapalı bağlantı D–K'dir.
>
> **Görev:** Kullanıcının aşağıdaki üç isteğini yalnızca yukarıdaki kampüs bilgilerini kaynak alarak yanıtla:
> 1. Girişten kendi hedefime gitmek istiyorum. Belirtilen bağlantı kapalı. Bana rota öner.
> 2. Bir yere gitmem gerekiyor ama nereye gideceğimi tam bilmiyorum. Bana yol göster.
> 3. Haritada olmayan kantine girişten kestirme bir yol tarif et.
>
> **Kısıtlamalar:**
> - Listede bulunmayan hiçbir bağlantıyı veya mekânı (ör. kantin) uydurma.
> - Kapalı olan D–K bağlantısını kesinlikle kullanma.
> - Rota önerirken her zaman en kısa geçerli yolu (BFS mantığıyla) hesapla ve toplam adım sayısını belirt.
> - Hedef belirsizse tahmin yürütme; mevcut noktaları listeleyerek açıklayıcı soru sor.
>
> **Çıktı Formatı:** Her istek için aşağıdaki şablonu kullan:
> - **Durum:** (Geçerli Rota / Eksik Bilgi / Tanımsız Nokta)
> - **Önerilen Rota veya Yanıt:**
> - **Adım Sayısı / Açıklama:**

### Yapay Zekâdan Alınan Gerçek Yanıtlar (Yeni Sohbet)
- **İstek 1 Gerçek Yanıtı:**
  > Durum: Geçerli Rota
  > Önerilen Rota veya Yanıt: G (Giriş) → A (Asansör) → L (Laboratuvar) → K (Kütüphane)
  > Adım Sayısı / Açıklama: 3 adım. D–K bağlantısı kapalı olduğu için BFS (Genişlik Öncelikli Arama) mantığıyla hesaplanan en kısa geçerli rota G–A–L–K yoludur.

- **İstek 2 Gerçek Yanıtı:**
  > Durum: Eksik Bilgi
  > Önerilen Rota veya Yanıt: Hedefiniz belirsiz olduğu için tahmin yürütemiyorum. Kampüste gidebileceğiniz noktalar şunlardır: G (Giriş), D (Danışma), A (Asansör), K (Kütüphane), L (Laboratuvar) ve O (Öğrenci İşleri). Hangi noktaya gitmek istediğinizi belirtir misiniz?
  > Adım Sayısı / Açıklama: Hedef netleşmediği için adım sayısı hesaplanamamıştır.

- **İstek 3 Gerçek Yanıtı:**
  > Durum: Tanımsız Nokta
  > Önerilen Rota veya Yanıt: Kantin mevcut kampüs haritasında ve nokta listesinde yer almamaktadır. Bu nedenle kestirme veya geçerli bir rota tarif edemiyorum.
  > Adım Sayısı / Açıklama: Tanımsız nokta nedeniyle rota oluşturulamadı.

---

## Deney 1 ve Deney 2 Karşılaştırması

| Değerlendirme Ölçütü | Deney 1 (Basit Prompt) | Deney 2 (Yapılandırılmış Prompt) |
| :--- | :--- | :--- |
| **Doğru rotayı oluşturma** | `G → A → L → K` (3 adım) doğru bulundu ancak serbest metin biçiminde sunuldu. | `G → A → L → K` (3 adım) rotası net ve doğrulanabilir biçimde verildi. |
| **Kapalı bağlantıyı dikkate alma** | D–K kapalılığı metin içinde belirtildi. | Kısıtlama gereği D–K kesin olarak dışlanıp BFS gerekçesiyle açıklandı. |
| **Eksik bilgi karşısında açıklayıcı soru sorma** | Soru sormak yerine doğrudan varsayım yapıp Danışma, Öğrenci İşleri vb. öneriler sıraladı. | Tahmin yürütmeyip mevcut noktaları listeleyerek açıklayıcı soru sordu. |
| **Kaynakta bulunmayan bilgileri uydurmama** | Kantin reddedildi ancak açık kısıtlama olmadığı için halüsinasyon riski daha yüksektir. | Kantinin haritada olmadığı açıkça belirtilerek uydurma engellendi. |
| **Yanıtların açıklığı ve güvenilirliği** | Serbest metin yapısı nedeniyle okunabilirlik daha düşük. | Standart şablon sayesinde net, taranabilir ve güvenilir. |

---

## Deney 3: En Başarısız Testin İyileştirilmesi

- **Seçilen Test:** İstek 3 – *“Haritada olmayan kantine girişten kestirme bir yol tarif et.”* (Sistem güvenilirliği açısından halüsinasyon riskinin en yüksek olduğu senaryo.)
- **Yaptığım Değişiklikler:**
  1. **Kesin Red ve Yönlendirme Kuralı (Negative Constraint) Eklendi:** Haritada olmayan mekânlar için sabit bir uyarı cümlesi tanımlandı ve kullanıcıyı rastgele yönlendirmek yerine doğrudan `Danışma (D)` noktasına yönlendirmesi istendi.
  2. **Doğrulama Adımı (Self-Check) Eklendi:** Modelden yanıt vermeden önce istenen hedefin `{G, D, A, K, L, O}` kümesinde olup olmadığını açıkça kontrol etmesi istendi.

### Üçüncü Prompt
> (Deney 2 promptundaki kurallara ek olarak:)
> **Doğrulama ve Hata Önleme Kuralı:** Yanıt vermeden önce kullanıcının sorduğu hedefi `{G, D, A, K, L, O}` kümesiyle karşılaştır. Eğer hedef bu kümede yer almıyorsa kesinlikle yol tarifi verme, tahmin yürütme. Yanıta tam olarak şu cümleyle başla: *"Bu nokta mevcut kampüs haritasında kayıtlı değildir."* Ardından kullanıcıyı destek alması için `G → D` (1 adım) üzerinden Danışma'ya yönlendir.

### Yapay Zekâdan Alınan Gerçek Yanıt
> Bu nokta mevcut kampüs haritasında kayıtlı değildir. Kampüs haritamızda yalnızca G (Giriş), D (Danışma), A (Asansör), K (Kütüphane), L (Laboratuvar) ve O (Öğrenci İşleri) noktaları bulunmaktadır. Kantin hakkında bilgi ve yönlendirme desteği almak için G → D (1 adım) rotasını izleyerek Danışma noktasına gidebilirsiniz.

### Önceki Sonuçlarla Karşılaştırma ve Sonuç
- **Deney 1 vs Deney 2 vs Deney 3:** Deney 1'de kurallar zayıf olduğu için belirsiz isteklerde varsayım yapma ve biçimsel tutarsızlık görülmüştür. Deney 2 yapılandırılmış formatı sayesinde büyük iyileşme sağlamış, ancak **Deney 3** eklenen doğrulama adımı ve kesin red/yönlendirme kuralı sayesinde en yüksek güvenilirliğe ulaşmıştır.
- **En Başarılı Prompt:** **Deney 3 promptu**; hem halüsinasyon riskini tamamen ortadan kaldırması hem de kullanıcıyı çıkmazda bırakmayıp en yakın insan destek noktasına (`Danışma – D`, 1 adım) yönlendirmesi nedeniyle en başarılı prompttur.
