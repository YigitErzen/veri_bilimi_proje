# Prompt Günlüğü

Bu dosya, projenin "vibe coding" yöntemiyle geliştirilmesi sırasında AI kodlama asistanına verilen önemli
promptların kronolojik kaydıdır. Her madde, hangi geliştirme adımında kullanıldığını belirtir. Üretilen tüm
çıktılar tarafımdan gözden geçirilmiş, doğrulanmış ve gerektiğinde düzeltilmiştir.

---

### 1. Proje kurulumu ve tema seçimi
> "Veri bilimi dönem projesi yapacağım. 'Eğitim & Öğrenci Performansı' temasını seçtim. 2 günde
> bitebilecek, gerçek ve indirilebilir açık bir veri seti öner; veri yükleme, temizleme, EDA, en az 4
> görselleştirme, 3 araştırma sorusu ve basit bir model içermeli. Kapsamı dar tut, derinlik öncelikli."

**Adım:** Planlama / tema ve veri seti belirleme.

---

### 2. Veri setinin indirilmesi
> "UCI Student Performance veri setini (student-por.csv) internetten indirip `data/` klasörüne çıkar.
> Dosya yapısını ve kaç satır/sütun olduğunu, eksik veri olup olmadığını göster."

**Adım:** Veri toplama / yükleme.

---

### 3. İlk inceleme ve sütunların anlaşılması
> "Veri setindeki sütunların ne anlama geldiğini açıkla. Hedef değişken hangisi olmalı? G1, G2, G3
> arasındaki fark ne? Geçme sınırı kaç?"

**Adım:** Veri keşfi / değişken anlama.

---

### 4. Notebook iskeletinin oluşturulması
> "Türkçe açıklama (markdown) hücreleri ve yorumlu kod hücrelerinden oluşan tek bir .ipynb hazırla.
> Bölümler: kütüphaneler, veri yükleme, temizleme, EDA, araştırma soruları, modelleme, sonuçlar.
> Tekrar üretilebilirlik için rastgelelik tohumunu sabitle."

**Adım:** Notebook yapısının kurulması.

---

### 5. Eksik veri ve veri temizleme
> "Veri seti orijinalde eksiksiz. Ödevin 'eksik veri ile başa çıkma' gereksinimini karşılamak için
> 2-3 sütuna tohumlu (seeded) ve açıkça yorumlanmış şekilde yapay eksik değer ekle, sonra sayısal için
> medyan, kategorik için mod ile doldur. Bu adımı şeffafça belirt."

**Adım:** Veri temizleme — eksik veri.

---

### 6. Tip dönüşümleri
> "yes/no gibi ikili kategorik sütunları 0/1'e çevir; sex, address, famsize gibi sütunları uygun şekilde
> kodla; Mjob, Fjob, reason, guardian gibi çok kategorili nominal sütunları 'category' tipine çevir.
> Sıralı sayısal sütunları olduğu gibi bırak."

**Adım:** Veri temizleme — tip dönüşümleri.

---

### 7. Aykırı değer analizi
> "absences (devamsızlık) sütunundaki aykırı değerleri IQR yöntemiyle incele ve kutu grafiği ile göster.
> G3=0 olan öğrencileri değerlendir. Bu değerleri silmeli miyim, yoksa korumalı mıyım? Gerekçesini açıkla."

**Adım:** Veri temizleme — aykırı değerler.

---

### 8. EDA görselleştirmeleri
> "En az 4 farklı görsel türü üret: G3 için histogram, sayısal değişkenler için korelasyon ısı haritası,
> çalışma süresine göre kutu grafiği, anne eğitimine göre çubuk grafik ve devamsızlık-G3 saçılım grafiği.
> Her grafiği rapor için PNG olarak `rapor/figures/` altına kaydet."

**Adım:** Keşifsel veri analizi (EDA).

---

### 9. Araştırma sorularının analizle yanıtlanması
> "Üç araştırma sorusunu sırayla analiz et: (1) studytime ve failures'ın nota etkisi, (2) alkol tüketimi
> ve devamsızlığın etkisi, (3) ailesel faktörlerin etkisi. Her biri için groupby ortalamaları, korelasyonlar
> ve bir grafik üret; ardından bulguyu kısa bir paragrafla yorumla."

**Adım:** Araştırma sorularının yanıtlanması.

---

### 10. Modelleme ve veri sızıntısı uyarısı
> "Geçer/kalma (G3>=10) sınıflandırması için bir model kur. G1 ve G2 ara notları G3 ile neredeyse aynı;
> bunları özelliklerden çıkar yoksa veri sızıntısı olur. Random Forest kullan, nominal sütunları one-hot
> kodla, stratified train/test ayrımı yap ve sınıf dengesizliği için class_weight='balanced' kullan."

**Adım:** Modelleme.

---

### 11. Model değerlendirme ve taban çizgi
> "Modeli bir DummyClassifier (çoğunluk sınıfı) taban çizgisiyle karşılaştır. Accuracy, classification_report
> ve confusion matrix üret. Özellik önemlerini (feature importance) çubuk grafikle göster. Ayrıca G1/G2 dahil
> edilen bir model kurarak sızıntının doğruluğu nasıl yapay olarak artırdığını göster."

**Adım:** Model değerlendirme.

---

### 12. Sonuçların doğrulanması ve dürüst yorum (kritik düzeltme)
> "Modelin doğruluğu (0.83) taban çizginin (0.85) altında çıktı. Notebook'taki 'model taban çizgiyi geçiyor'
> ifadesi yanlış. Bunu 'doğruluk paradoksu' çerçevesinde dürüstçe yeniden yaz: dengesiz veride asıl önemli
> olan azınlık (kalan) sınıfının recall'u. En önemli özellikleri gerçek çıktıya göre düzelt (failures, school,
> higher, absences, Walc)."

**Adım:** Çıktıların doğrulanması ve yorumun düzeltilmesi.

---

### 13. Notebook'un uçtan uca çalıştırılması
> "Notebook'u baştan sona hatasız çalıştığından emin olmak için nbconvert ile çalıştır; çıktılar ve grafikler
> gömülü gelsin. Herhangi bir hata varsa düzelt."

**Adım:** Doğrulama / test.

---

### 14. Raporun hazırlanması
> "Bulgulara dayanan 3-5 sayfalık kısa bir rapor yaz (Türkçe): problem tanımı, veri seti ve kaynağı, yöntem,
> bulgular (grafiklerle), sınırlamalar ve öğrenilenler. Sayıları notebook'un gerçek çıktılarıyla tutarlı tut.
> PDF'e dönüştür."

**Adım:** Raporlama.

---

### 15. README ve teslim dosyalarının hazırlanması
> "README hazırla: ekip bilgisi (öğrenci no, ad soyad), çalıştırma talimatları, kullanılan kütüphaneler ve
> sürümleri, veri kaynağının adı ve lisansı (CC BY 4.0). requirements.txt ve .gitignore oluştur. Projeyi
> GitHub'a yüklemek için git komutlarını ver."

**Adım:** Dokümantasyon ve teslim hazırlığı.
