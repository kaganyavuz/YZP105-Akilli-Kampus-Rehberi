# Görev 4: Bireysel Değerlendirme

## 1. Tabela tanıma işlemi için hangi makine öğrenmesi türü kullanılabilir?
Kampüsteki yön tabelalarını tanıma işlemi için **Gözetimli Öğrenme (Supervised Learning)** türü kullanılır. Daha spesifik olarak bilgisayarlı görü (Computer Vision) altındaki **Görüntü Sınıflandırma (Image Classification)** veya **Nesne Tespiti (Object Detection)** yöntemleri tercih edilir. Model, önceden etiketlenmiş tabela fotoğrafları (`G, D, A, K, L, O`) üzerinde eğitilerek yeni gelen kamera görüntülerindeki tabelaların hangi noktaya ait olduğunu tahmin etmeyi öğrenir.

---

## 2. CNN ve aktarımlı öğrenme (Transfer Learning) bu sistemde nasıl kullanılabilir?
* **CNN (Evrişimli Sinir Ağları / Convolutional Neural Networks):** Görüntülerdeki kenar, köşe, renk kontrastı, ok işaretleri ve harf/yazı karakterleri gibi görsel özellikleri otomatik olarak çıkarır. Bu katmanlı yapı sayesinde tabela farklı açılardan veya farklı ışık koşullarında görüntülense bile doğru sınıflandırma yapılabilir.
* **Aktarımlı Öğrenme (Transfer Learning):** Bir CNN modelini sıfırdan eğitmek için yüz binlerce tabela fotoğrafı ve yüksek işlem gücü gerekir. Bunun yerine daha önce büyük veri setlerinde (örneğin ImageNet) eğitilmiş **ResNet, MobileNet veya YOLO** gibi hazır modellerin temel görsel algılama katmanları korunur. Yalnızca son sınıflandırma katmanı kampüsteki yön tabelası sınıflarına (`G, D, A, K, L, O`) uyarlanarak ince ayar (*fine-tuning*) yapılır. Böylece çok daha az veriyle hızlı ve yüksek doğruluklu bir sistem geliştirilir.

---

## 3. 1966 yılında geliştirilen ELIZA ile günümüzdeki büyük dil modelleri (LLM) arasındaki temel fark nedir?
* **ELIZA (1966):** Önceden elle yazılmış katı **kural ve anahtar kelime eşleştirme (pattern matching)** şablonlarına dayalıdır. Metnin anlamını kavramaz, bağlamı veya geçmiş cümleleri derinlemesine takip edemez ve yalnızca kalıp ifadeleri kullanıcıya geri yansıtır.
* **Günümüzdeki Büyük Dil Modelleri (LLM):** Milyarlarca parametreli **Transformer** mimarisi ve derin sinir ağları üzerinde devasa metin verileriyle eğitilmişlerdir. Bağlamı, dilin nüanslarını ve çok adımlı mantıksal ilişkileri anlayabilir; önceden kuralı yazılmamış yeni sorulara duruma özgü, akıcı ve mantıklı yanıtlar üretebilirler.

---

## 4. Kampüs rehberinde hangi durumlarda kural tabanlı sistemler tercih edilebilir?
Kesinlik, determinizm ve sıfır hata toleransı gerektiren durumlarda kural tabanlı sistemler üretken yapay zekâya göre daha güvenilirdir:
* **Kapalı Yol ve Bakım Kısıtları:** `IF D–K bağlantısı kapalı THEN D–K'yi rotadan çıkar ve BFS'i yeniden çalıştır.`
* **Harita Dışı Nokta Kontrolü:** Kullanıcının sorduğu yer `{G, D, A, K, L, O}` kümesinde yoksa kesin olarak reddetme ve Danışma'ya (`D`) yönlendirme.
* **Acil Durum ve Tahliye Protokolleri:** Yangın veya deprem anında değiştirilemez güvenlik rotalarının doğrudan uygulanması.
* **Güven Eşiği Filtrelemesi:** Model güven skoru `%80` altındaysa sonucu otomatik kabul etmeyip insan kontrolüne devretme.

---

## 5. Yapay zekânın yanlış yönlendirme yapması nasıl önlenebilir?
1. **RAG (Retrieval-Augmented Generation):** Modelin genel bilgisinden tahmin yürütmesini engellemek için yalnızca güncel ve doğrulanmış kampüs haritası veritabanından bilgi çekmesini sağlamak.
2. **Hibrit Mimari:** Doğal dil anlama görevini LLM'e verirken, en kısa rota hesabını **BFS** gibi matematiksel kesinliği olan deterministik algoritmalara yaptırmak.
3. **Kısıtlı Prompt ve Çıktı Doğrulama:** Modele *"yalnızca verilen noktaları kullan, uydurma"* kısıtlarını eklemek ve üretilen rotada kapalı veya tanımsız bağlantı olup olmadığını kontrol eden bir doğrulama katmanı kurmak.
4. **Güven Eşiği ve Kalibrasyon:** Tabela tanıma modelinin olasılık skorlarını kalibre etmek ve düşük güvenli tahminlerde kullanıcıyı doğrudan yönlendirmemek.

---

## 6. Kullanıcıların kişisel verilerini korumak için hangi önlemler alınmalıdır?
* **Veri Minimizasyonu:** Yönlendirme için zorunlu olmayan (ad-soyad, öğrenci numarası, kimlik bilgisi vb.) hiçbir kişisel veri toplanmamalıdır.
* **Anlık İşleme ve Anonimleştirme:** Yön tabelası tanımak için çekilen kamera görüntüleri ve konum verileri işlem tamamlanır tamamlanmaz silinmeli; arka planda görünen kişilerin yüzleri anonimleştirilmelidir.
* **Şifreli İletişim:** Kullanıcı ile sunucu arasındaki tüm veri akışı HTTPS/TLS protokolleriyle şifrelenmelidir.
* **Açık Rıza ve Şeffaflık:** Kamera, mikrofon veya konum erişimi öncesinde KVKK/GDPR uyumlu açık izin alınmalı ve verilerin ne amaçla kullanıldığı belirtilmelidir.

---

## 7. Gerçekleştirdiğiniz deneylerde karşılaştığınız en önemli hata nedir?
Bu çalışmada karşılaşılan en kritik iki hata türü şunlardır:
1. **Model Tarafında (Yüksek Güvenle Yanlış Tahmin):** Görev 2'deki **Örnek 2**'de model, gerçekte Laboratuvar (`L`) olan tabelayı **%84 güven skoruyla** Kütüphane (`K`) olarak tahmin etmiştir. Bu değer `%80` eşiğinin üzerinde olduğu için insan kontrolüne takılmadan otomatik kabul edilme ve ziyaretçiyi doğrudan yanlış yöne gönderme riski taşımaktadır.
2. **LLM Tarafında (Halüsinasyon Riski):** Görev 3'teki basit promptta kısıtlamalar ve doğrulama adımları açıkça verilmediğinde, model haritada bulunmayan "kantin" gibi mekânlar için tahminî veya uydurma yol tarifleri üretme eğilimi gösterebilmektedir.

---

## 8. Sistemin hangi durumlarda insan kontrolüne ihtiyaç duyacağını açıklayınız?
* **Düşük Güven Skorları:** Tabela tanıma modelinin güven skorunun **`%80`'in altında** kaldığı tüm durumlarda (Örnek 4: `%55` ve Örnek 6: `%52`).
* **Tanımsız Nokta ve Belirsiz Sorgular:** Kullanıcı haritada bulunmayan bir yeri (kantin vb.) sorduğunda veya art arda belirsiz ifadeler kullandığında.
* **Beklenmedik Fiziksel Engeller:** İnşaat, bakım veya arıza nedeniyle bilinen tüm geçerli rotalar kapandığında.
* **Acil Durumlar ve Özel Gereksinimler:** Sağlık sorunu, kayıp eşya, güvenlik ihlali veya engelli erişimi gibi kişiye özel ve kritik yönlendirme gerektiren durumlarda sistem mutlaka **Danışma personeline (insan kontrolüne)** devredilmelidir.
