# YZP105-Akilli-Kampus-Rehberi

## 1. Çalışmanın Amacı
Bu çalışma, bir üniversite kampüsünde ziyaretçilere yol gösteren, yön tabelalarını tanıyan ve kullanıcı sorularını yanıtlayan bir yapay zekâ asistanının karar verme süreçlerini analiz etmek, model güvenilirliğini değerlendirmek ve prompt mühendisliği tekniklerini test etmek amacıyla hazırlanmıştır.

Proje kapsamında aşağıdaki dört temel görev gerçekleştirilmiştir:
1. **Rota Planlama ve Karar Kuralları:** Çizge (graph) tabanlı en kısa yol analizi, BFS/DFS algoritma karşılaştırması ve IF–THEN kural tasarımı.
2. **Model Analizi:** Yön tabelası tanıma modelinin Accuracy, Precision ve güven eşiği (%80) değerlendirmesi.
3. **Prompt Mühendisliği Deneyleri:** Basit, yapılandırılmış ve iteratif olarak iyileştirilmiş promptların gerçek çıktılarla karşılaştırılması.
4. **Bireysel Değerlendirme:** Görüntü işleme, LLM mimarisi, veri gizliliği, halüsinasyon önleme ve insan kontrolü konularının değerlendirilmesi.

---

## 2. Öğrenci Grubu ve Senaryo Bilgileri
* **Öğrenci Numarası Son Rakamı:** Çift
* **Başlangıç Noktası:** `G` (Giriş)
* **Hedef Nokta:** `K` (Kütüphane)
* **Kapalı Bağlantı:** `D – K` (Danışma – Kütüphane)
* **Kullanılan Yapay Zekâ Aracı:** Gemini

---

## 3. Depo İçeriği ve Dosya Yapısı
| Dosya / Klasör | Açıklama |
| :--- | :--- |
| `README.md` | Çalışmanın amacı, senaryo bilgileri ve depo rehberi. |
| `rota_ve_kurallar.md` | Görev 1: Rota hesaplamaları, BFS/DFS karşılaştırması ve IF–THEN karar kuralları. |
| `model_analizi.md` | Görev 2: Tabela tanıma modelinin metrik hesaplamaları ve güven skoru analizi. |
| `prompt_deneyleri.md` | Görev 3: Üç farklı prompt deneyi, gerçek yapay zekâ yanıtları ve karşılaştırmalar. |
| `bireysel_degerlendirme.md` | Görev 4: Kavramsal, teknik ve etik değerlendirme sorularının yanıtları. |
| `kanitlar/` | Deney süreçlerine ait isteğe bağlı ekran görüntüleri. |

---

## 4. Teslim Notları
* Çalışma bireysel olarak hazırlanmıştır.
* Yapay zekâdan alınan tüm çıktılar değiştirilmeden kaydedilmiş, kişisel analiz ve değerlendirmeler ilgili bölümlerde ayrıca belirtilmiştir.
