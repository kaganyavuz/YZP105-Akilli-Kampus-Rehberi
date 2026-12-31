# Görev 2: Tabela Tanıma Model Analizi

## 1. Test Sonuçları ve Sınıflandırma Tablosu
Kampüsteki yön tabelalarını tanımak için kullanılan yapay zekâ modelinin 6 test örneğine ait sonuçları aşağıda sınıflandırılmıştır. Sistemde **%80 ve üzeri** güven skoruna sahip tahminler otomatik kabul edilmekte, **%80 altındaki** tahminler ise insan kontrolüne gönderilmektedir.

| Örnek | Gerçek Sınıf | Tahmin Edilen Sınıf | Güven Skoru | Tahmin Durumu | K (Kütüphane) Sınıfına Göre | Sistem Kararı (%80 Eşiği) |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| Örnek 1 | `K` | `K` | %93 | Doğru | **TP** (Doğru Pozitif) | Otomatik kabul |
| Örnek 2 | `L` | `K` | %84 | **Yanlış** | **FP** (Yanlış Pozitif) | Otomatik kabul (**Yüksek güvenle yanlış!**) |
| Örnek 3 | `O` | `O` | %92 | Doğru | TN (Doğru Negatif) | Otomatik kabul |
| Örnek 4 | `K` | `L` | %55 | **Yanlış** | FN (Yanlış Negatif) | **İnsan kontrolüne gönderilir** |
| Örnek 5 | `L` | `L` | %95 | Doğru | TN (Doğru Negatif) | Otomatik kabul |
| Örnek 6 | `O` | `K` | %52 | **Yanlış** | **FP** (Yanlış Pozitif) | **İnsan kontrolüne gönderilir** |

* **Doğru Tahminler (3 adet):** Örnek 1, Örnek 3, Örnek 5
* **Yanlış Tahminler (3 adet):** Örnek 2, Örnek 4, Örnek 6

---

## 2. Accuracy (Doğruluk Oranı) Hesaplaması

$$\text{Accuracy} = \frac{\text{Doğru Tahmin Sayısı}}{\text{Toplam Örnek Sayısı}}$$

$$\text{Accuracy} = \frac{3}{6} = 0.50 = \mathbf{\%50}$$

**Değerlendirme:** Model test edilen 6 yön tabelasının yalnızca yarısını doğru tahmin edebilmiştir. Gerçek bir kampüs rehberliğinde %50 doğruluk oranı oldukça yetersizdir ve sık sık hatalı yönlendirmeye yol açar.

---

## 3. Hedef Sınıf `K` (Kütüphane) İçin Precision (Kesinlik) Hesaplaması

Çift numaralı öğrenci grubunun hedef sınıfı **`K` (Kütüphane)** olduğu için Precision metriği `K` sınıfı baz alınarak hesaplanmıştır.

$$\text{Precision}_K = \frac{TP_K}{TP_K + FP_K}$$

### Adım Adım Hesaplama:
1. **$TP_K$ (True Positive – Doğru Pozitif):** Gerçek sınıfı `K` olup modelin de `K` tahmin ettiği örnekler.
   * Örnek 1 (Gerçek: `K`, Tahmin: `K`) → **$TP_K = 1$**
2. **$FP_K$ (False Positive – Yanlış Pozitif):** Gerçek sınıfı `K` olmadığı hâlde modelin yanlışlıkla `K` tahmin ettiği örnekler.
   * Örnek 2 (Gerçek: `L`, Tahmin: `K`)
   * Örnek 6 (Gerçek: `O`, Tahmin: `K`)
   * Toplam → **$FP_K = 2$**
3. **Formülde Yerine Koyma:**
   $$\text{Precision}_K = \frac{1}{1 + 2} = \frac{1}{3} \approx 0.3333 = \mathbf{\%33.33}$$

**Değerlendirme:** Model bir tabelayı "Kütüphane (`K`)" olarak sınıflandırdığında bu tahminlerin yalnızca **%33,33'ü** (üçte biri) gerçekten doğrudur. Diğer üçte ikilik kısım başka noktaların (`L` ve `O`) yanlışlıkla `K` sanılmasından kaynaklanmaktadır.

---

## 4. İnsan Kontrolüne Gönderilecek Örnekler (%80 Güven Eşiği)

* **Otomatik Kabul Edilen Örnekler ($\ge \%80$):** Örnek 1 (%93), Örnek 2 (%84), Örnek 3 (%92), Örnek 5 (%95)
* **İnsan Kontrolüne Gönderilecek Örnekler ($< \%80$):**
  * **Örnek 4** (Gerçek: `K`, Tahmin: `L`, Güven skoru: **%55**)
  * **Örnek 6** (Gerçek: `O`, Tahmin: `K`, Güven skoru: **%52**)

---

## 5. Yüksek Güven Skorlu Yanlış Tahmin ve Gerekçesi

* **Tespit Edilen Örnek:** **Örnek 2** (Gerçek sınıf: `L`, Tahmin edilen sınıf: `K`, Güven skoru: **%84**)

Örnek 2, %80 eşiğinin üzerinde olduğu için insan kontrolüne takılmadan otomatik kabul edilmektedir. Buna rağmen **yanlıştır** ve ziyaretçiyi Laboratuvar (`L`) yerine Kütüphane (`K`) olarak yanlış yönlendirecektir.

### Yüksek Güven Skoru Neden Her Zaman Doğru Sonuç Anlamına Gelmez?
1. **Aşırı Özgüven (Overconfidence) ve Kalibrasyon Sorunu:** Yapay sinir ağları (özellikle softmax çıktıları), eğitim verisine aşırı uyum (overfitting) sağladıklarında veya model kalibrasyonu iyi yapılmadığında yanlış tahminler için bile %80–%95 gibi yüksek olasılık değerleri üretebilirler.
2. **Görsel Benzerlik ve Çevresel Etkenler:** Kampüsteki `L` ve `K` tabelaları benzer yazı tipine, renge veya çerçeveye sahip olabilir. Işık yansıması, gölge, bulanıklık veya kameranın bakış açısı modelin yanlış bir görsel detaya odaklanıp yüksek güvenle yanlış sınıf seçmesine neden olur.
3. **Veri Seti Dengesizliği:** Eğitim aşamasında modele `K` sınıfına ait görseller `L` sınıfına göre daha fazla gösterildiyse, model belirsiz durumlarda `K` sınıfını yüksek güvenle tercih etmeye meyilli olabilir.
4. **Olasılık ≠ Kesinlik:** Güven skoru, modelin *kendi içindeki* en baskın sınıfı diğer sınıflara göre ne kadar güçlü gördüğünü ifade eder; gerçek dünyada tahminin %100 doğru olduğunu garanti etmez.
