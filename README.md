# Öğrenci Performans Analizi — Veri Bilimi Dönem Projesi

Bu proje, Portekiz'deki ortaöğretim öğrencilerine ait gerçek bir veri seti üzerinde uçtan uca bir veri
bilimi iş akışı uygulamaktadır: **veri yükleme → temizleme → keşifsel veri analizi (EDA) → araştırma
sorularının yanıtlanması → basit bir sınıflandırma modeli**. Çalışma "vibe coding" yöntemiyle, bir AI
kodlama asistanı birincil geliştirme ortağı olarak kullanılarak geliştirilmiştir; üretilen tüm çıktılar
gözden geçirilmiş, doğrulanmış ve yorumlanmıştır.

---

## 👤 Proje Ekibi

| Öğrenci No | Ad Soyad |
|------------|----------|
| 1306230025 | Yiğit Erzen |

*Çalışma şekli: Bireysel*

---

## 🎯 Tema ve Araştırma Soruları

**Tema:** Eğitim & Öğrenci Performansı

1. Çalışma süresi (`studytime`) ve geçmiş başarısızlıklar (`failures`) final notunu ne kadar etkiliyor?
2. Alkol tüketimi (`Dalc`, `Walc`) ve devamsızlık (`absences`) akademik başarı ile ilişkili mi?
3. Ailesel/sosyoekonomik faktörler (anne-baba eğitimi, internet erişimi, ders desteği) başarıyı nasıl etkiliyor?
4. *(Modelleme)* Bir öğrencinin geçer not alıp almayacağı (`G3 ≥ 10`) davranışsal ve demografik özelliklerden tahmin edilebilir mi?

---

## 📊 Veri Kaynağı ve Lisansı

- **Veri seti adı:** Student Performance Data Set (`student-por.csv` — Portekizce dersi, 649 öğrenci, 33 değişken)
- **Kaynak:** UCI Machine Learning Repository (Dataset ID: 320)
  - URL: https://archive.ics.uci.edu/dataset/320/student+performance
  - DOI: https://doi.org/10.24432/C5TG7T
- **Orijinal çalışma / atıf:** P. Cortez and A. Silva. *"Using Data Mining to Predict Secondary School
  Student Performance."* In A. Brito and J. Teixeira (Eds.), Proceedings of 5th FUture BUsiness TEChnology
  Conference (FUBUTEC 2008), pp. 5–12, Porto, Portugal, April 2008. EUROSIS.
- **Lisans:** Creative Commons Attribution 4.0 International (**CC BY 4.0**).
  Veri seti, kaynak gösterilmek kaydıyla serbestçe kullanılabilir, paylaşılabilir ve uyarlanabilir.

> Veri, `data/` klasöründe proje ile birlikte gelir. Tekrar indirmek isterseniz yukarıdaki UCI bağlantısını
> kullanabilirsiniz.

---

## 🗂️ Proje Yapısı

```
veri_bilimi_proje/
├── README.md                          # Bu dosya
├── requirements.txt                   # Python bağımlılıkları
├── .gitignore
├── ogrenci_performans_analizi.ipynb   # Ana notebook (tüm adımlar + çıktılar)
├── prompt_gunlugu.md                  # Geliştirmede kullanılan önemli promptlar
├── data/
│   ├── student-por.csv                # Ham veri (UCI)
│   └── student.txt                    # Değişken açıklamaları
└── rapor/
    ├── rapor.md                       # Raporun kaynak (Markdown) hâli
    ├── rapor.pdf                      # 3-5 sayfalık kısa rapor (teslim)
    └── figures/                       # Notebook tarafından üretilen grafikler
```

---

## ⚙️ Projeyi Çalıştırma Talimatları

**Gereksinim:** Python 3.10+ (geliştirme Python 3.13 ile yapılmıştır).

1. **Depoyu klonlayın:**
   ```bash
   git clone https://github.com/YigitErzen/veri_bilimi_proje.git
   cd veri_bilimi_proje
   ```

2. **(Önerilir) Sanal ortam oluşturun:**
   ```bash
   python -m venv .venv
   # Windows:
   .venv\Scripts\activate
   # macOS/Linux:
   source .venv/bin/activate
   ```

3. **Bağımlılıkları kurun:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Notebook'u açın ve çalıştırın:**
   ```bash
   jupyter notebook ogrenci_performans_analizi.ipynb
   ```
   Menüden **Kernel → Restart & Run All** ile tüm hücreleri baştan sona çalıştırabilirsiniz.
   Notebook, grafikleri otomatik olarak `rapor/figures/` klasörüne kaydeder.

> **Not:** Notebook çıktıları ve grafikleri zaten dosyaya gömülüdür; yeniden çalıştırmadan da inceleyebilirsiniz.

---

## 🧰 Kullanılan Kütüphaneler

| Kütüphane | Sürüm | Kullanım amacı |
|-----------|-------|----------------|
| pandas | 2.3.3 | Veri yükleme, temizleme, dönüştürme |
| numpy | 2.2.6 | Sayısal işlemler, rastgelelik |
| matplotlib | 3.10.6 | Temel görselleştirme |
| seaborn | 0.13.2 | İstatistiksel görselleştirme |
| scikit-learn | 1.7.2 | Modelleme (Random Forest, metrikler) |
| jupyter / notebook | 1.1.1 / 7.4.7 | Notebook ortamı |

---

## 🔑 Öne Çıkan Bulgular

- **Geçmiş başarısızlıklar (`failures`)** final notu ile en güçlü olumsuz ilişkiye sahip değişkendir (korelasyon ≈ -0.39).
- **Çalışma süresi** ve **yükseköğrenim isteği** başarıyı olumlu; **alkol tüketimi** ve **dışarı çıkma sıklığı** olumsuz etkiler.
- **Ebeveyn eğitim düzeyi** arttıkça öğrencinin ortalama notu düzenli olarak yükselir.
- Sınıflandırma modeli (Random Forest, ara notlar hariç) **doğruluk paradoksunu** ortaya koyar: dengesiz veride
  (öğrencilerin ~%85'i geçiyor) genel doğruluk yanıltıcıdır; asıl değerli olan riskli öğrencileri tespit etmektir.
  Ara notlar (`G1`,`G2`) dahil edildiğinde doğruluğun ~0.91'e fırlaması **veri sızıntısını** açıkça gösterir.

Ayrıntılı yorum ve sınırlamalar için `rapor/rapor.pdf` dosyasına bakınız.

---

## 🤖 AI Asistanı Kullanımı

Bu proje "vibe coding" yaklaşımıyla geliştirilmiştir. Geliştirme sürecinde kullanılan önemli promptların
kronolojik listesi `prompt_gunlugu.md` dosyasındadır. Kodun tamamı gözden geçirilmiş ve doğrulanmıştır.
