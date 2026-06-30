# Öğrenci Performans Analizi — Kısa Rapor

**Öğrenci No:** 1306230025 &nbsp;|&nbsp; **Ad Soyad:** Yiğit Erzen
**Tema:** Eğitim & Öğrenci Performansı &nbsp;|&nbsp; **Tarih:** Temmuz 2026

---

## 1. Problem Tanımı

Ortaöğretim öğrencilerinin akademik başarısı; bireysel çalışma alışkanlıkları, aile yapısı, sosyoekonomik
koşullar ve yaşam tarzı gibi pek çok faktörden etkilenir. Bu çalışmanın amacı, gerçek bir öğrenci veri seti
üzerinde uçtan uca bir veri bilimi iş akışı uygulayarak şu soruları yanıtlamaktır:

1. Çalışma süresi ve geçmiş başarısızlıklar final notunu ne kadar etkiliyor?
2. Alkol tüketimi ve devamsızlık akademik başarı ile ilişkili mi?
3. Ailesel/sosyoekonomik faktörler başarıyı nasıl etkiliyor?
4. Bir öğrencinin geçer not alıp almayacağı, davranışsal ve demografik özelliklerden tahmin edilebilir mi?

Pratik motivasyon: Bu faktörlerin anlaşılması, **risk altındaki öğrencilerin erken tespiti** ve hedefli
müdahale (ek ders desteği, danışmanlık vb.) için kullanılabilir.

## 2. Kullanılan Veri Seti ve Kaynağı

- **Veri seti:** UCI Student Performance — `student-por.csv` (Portekizce dersi).
- **Boyut:** 649 öğrenci, 33 değişken (demografik, sosyal, okul kaynaklı bilgiler + 3 dönem notu G1–G3, 0–20).
- **Hedef değişken:** `G3` (final notu) ve bundan türetilen ikili `gecti` (G3 ≥ 10).
- **Kaynak:** UCI Machine Learning Repository, Dataset ID 320 (Cortez & Silva, 2008).
- **Lisans:** Creative Commons Attribution 4.0 International (CC BY 4.0).

## 3. Yöntem

Çalışma, standart bir veri bilimi iş akışını izler:

1. **Veri yükleme:** `;` ayraçlı CSV'nin pandas ile okunması.
2. **Temizleme:** (a) *Eksik veri* — veri seti orijinalde eksiksiz olduğundan, gereksinimi gerçekçi biçimde
   göstermek için iki sütuna tohumlu (~%5) yapay eksik eklenip medyan/mod ile dolduruldu (şeffaf biçimde
   belgelendi). (b) *Tip dönüşümleri* — ikili kategorik sütunlar 0/1'e, nominal sütunlar `category` tipine
   çevrildi. (c) *Yinelenen kayıt* kontrolü. (d) *Aykırı değer* analizi (IQR ile `absences`).
3. **EDA:** Temel istatistikler ve beş farklı görsel türü (histogram, ısı haritası, kutu grafiği, çubuk
   grafik, saçılım).
4. **Modelleme:** Geçer/kalma sınıflandırması için Random Forest; stratified train/test ayrımı,
   `class_weight="balanced"`, DummyClassifier taban çizgisi ile karşılaştırma.
5. **Yorumlama:** Bulguların tema bağlamında değerlendirilmesi.

## 4. Bulgular

### 4.1 Final Notu Dağılımı
Notlar yaklaşık normal dağılır; ortalama ≈ 11.9 ve öğrencilerin **%84.6'sı** geçme sınırının (10) üstündedir.
Sol kuyrukta final notu 0 olan 15 öğrenci dikkat çeker.

![G3 dağılımı](figures/01_g3_histogram.png)

### 4.2 Araştırma Sorusu 1 — Çalışma Süresi ve Başarısızlıklar
`failures` (geçmiş başarısızlık) final notu ile **en güçlü negatif** ilişkiye sahiptir (korelasyon ≈ **-0.39**):
başarısız olunan ders sayısı arttıkça ortalama not belirgin biçimde düşer. `studytime` ise **pozitif ama daha
zayıf** bir etkiye sahiptir (≈ **0.25**).

![RQ1](figures/06_rq1_studytime_failures.png)

### 4.3 Araştırma Sorusu 2 — Alkol Tüketimi ve Devamsızlık
İş günü (`Dalc`, ≈ -0.21) ve hafta sonu (`Walc`, ≈ -0.18) alkol tüketimi final notu ile **negatif** ilişkilidir.
`absences` (devamsızlık) ile ilişki ise **zayıftır** (≈ -0.09) — bu veri setinde devamsızlığın nota etkisi
sınırlıdır; alkol tüketimi daha belirgin bir risk faktörüdür.

### 4.4 Araştırma Sorusu 3 — Ailesel/Sosyoekonomik Faktörler
**Yükseköğrenim isteği** (`higher`) olan öğrencilerin ortalama notu belirgin biçimde yüksektir. **Anne ve baba
eğitim düzeyi** arttıkça ortalama not düzenli olarak yükselir; **internet erişimi** olanlar bir miktar daha
başarılıdır. `schoolsup` (okul ek desteği) alanların ortalaması daha düşüktür — bu bir **seçilim etkisidir**
(destek zaten zorlanan öğrenciye verilir), nedensellik değildir.

![RQ3](figures/08_rq3_aile.png)

### 4.5 Modelleme — Geçer/Kalma Tahmini (Araştırma Sorusu 4)
Random Forest modeli, ara notlar (`G1`,`G2`) **hariç** tutularak kuruldu (aksi halde **veri sızıntısı** oluşur).
Sonuçlar:

| Model | Test Doğruluğu |
|-------|----------------|
| Taban çizgi (her zaman "geçer") | **0.847** |
| Random Forest (davranışsal/demografik) | **0.828** |
| Random Forest (G1+G2 **dahil** — sızıntılı) | **0.908** |

Model doğruluğu taban çizginin **hafif altındadır**. Bu, **doğruluk paradoksunun** tipik bir örneğidir: sınıf
dengesizliği (~%85 geçen) nedeniyle her zaman "geçer" demek yüksek doğruluk verir ama **tek bir riskli öğrenciyi
bile yakalayamaz** (kalan sınıfı recall = 0). Modelimiz ise az da olsa riskli öğrencileri yakalar (kalan recall
≈ 0.16). Dolayısıyla asıl önemli ölçüt genel doğruluk değil, **azınlık (kalan) sınıfının duyarlılığıdır**.

![Özellik önemleri](figures/10_feature_importance.png)

Modelin en önemli özellikleri `failures`, `school`, `higher`, `absences` ve `Walc`'dir — bu, EDA ve araştırma
sorularındaki bulguları **bağımsız olarak doğrular**. G1/G2 dahil edildiğinde doğruluğun 0.91'e fırlaması,
sızıntının neden tehlikeli olduğunu açıkça gösterir.

## 5. Sınırlamalar

1. **Eksik verinin yapaylığı:** Veri seti orijinalde eksiksizdi; eksik veri adımı gerçekçi senaryo için tohumlu
   olarak üretildi (gerçek bulgular etkilenmedi).
2. **Korelasyon ≠ nedensellik:** Tüm bulgular ilişkiseldir; deneysel olmadığı için nedensel çıkarım yapılamaz.
3. **Sınıf dengesizliği:** Öğrencilerin ~%85'i geçtiği için "kalan" sınıfını tahmin etmek zordur.
4. **Genellenebilirlik:** Veriler yalnızca Portekiz'deki iki okulun Portekizce dersine aittir.
5. **`G3 = 0` durumları:** Dönemi tamamlamamış olabilecek öğrenciler analize dahildir.

## 6. Öğrenilenler ve Sonuç

Bu projede veri toplama, temizleme (eksik veri, aykırı değer, tip dönüşümü), çok yönlü EDA, araştırma
sorularının sayısal yanıtlanması ve yorumlanabilir bir sınıflandırma modeli içeren uçtan uca bir iş akışı
uygulandı. En önemli iki metodolojik ders: **(1) veri sızıntısını fark etmek** (ara notların dışlanması) ve
**(2) dengesiz veride taban çizgi ile karşılaştırmanın ve azınlık sınıfı duyarlılığının**, tek başına
doğruluktan neden daha anlamlı olduğunu görmek. Tema bağlamında en güçlü bulgular: geçmiş başarısızlıklar,
yükseköğrenim motivasyonu, alkol tüketimi ve ebeveyn eğitim düzeyi öğrenci başarısının başlıca belirleyicileridir.
