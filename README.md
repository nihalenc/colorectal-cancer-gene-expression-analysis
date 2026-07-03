# Kolorektal Kanser Gen İfadesi Analizi

Bu proje, **GSE41258** kolorektal kanser gen ifadesi veri seti üzerinde biyoinformatik analiz ve makine öğrenmesi tabanlı sınıflandırma adımlarını içermektedir.

Çalışmada tümör ve normal örnekler arasındaki gen ifade farklılıkları incelenmiş, aday genler ve gen modülleri belirlenmiş, fonksiyonel zenginleştirme analizi yapılmış ve farklı makine öğrenmesi modellerinin sınıflandırma performansları karşılaştırılmıştır.

## Projenin Amacı

Bu projenin temel amacı, kolorektal kanser örneklerini gen ifadesi verileri üzerinden analiz ederek:

- Tümör ve normal örnekler arasında anlamlı gen ifade farklılıklarını belirlemek,
- Biyolojik olarak önemli olabilecek genleri ve gen modüllerini incelemek,
- Hub genleri tespit etmek,
- Seçilen genlerin sağkalım ile ilişkisini değerlendirmek,
- GO enrichment analizi ile genlerin ilişkili olduğu biyolojik süreçleri yorumlamak,
- Gen ifade profillerinin tümör/normal sınıflandırmasındaki performansını karşılaştırmaktır.

## Veri Seti

Projede kullanılan veri seti:

- **Dataset:** GSE41258
- **Kaynak:** Gene Expression Omnibus (GEO)
- **Veri tipi:** Mikrodizi tabanlı gen ifade verisi
- **Konu:** Kolorektal kanser örnekleri ve normal doku örnekleri

Notebook içerisinde veri seti `GEOparse` kütüphanesi kullanılarak otomatik olarak indirilmektedir. Bu nedenle repo içine ayrıca ham veri dosyası eklenmemiştir.

## Kullanılan Analiz Adımları

Notebook içinde aşağıdaki analizler uygulanmıştır:

1. **Veri indirme ve metadata oluşturma**
2. **Tümör/normal örnek gruplarının belirlenmesi**
3. **Probe ID - gen sembolü anotasyonu**
4. **Normalizasyon ve highly variable gene seçimi**
5. **Diferansiyel gen ifadesi analizi**
6. **Volcano plot, boxplot ve violin plot görselleştirmeleri**
7. **Kaplan-Meier survival analizi**
8. **Cox regresyon analizi ve forest plot**
9. **WGCNA tabanlı gen modülü analizi**
10. **Hub gen belirleme**
11. **Cytoscape için ağ dosyalarının oluşturulması**
12. **GO enrichment analizi**
13. **Makine öğrenmesi ile tümör/normal sınıflandırması**
14. **Confusion matrix ve ROC-AUC değerlendirmesi**

## Makine Öğrenmesi Deneyleri

Sınıflandırma aşamasında üç farklı özellik seti kullanılmıştır:

- **Setup-1:** DGE sonucunda seçilen genler ve WGCNA hub genleri
- **Setup-2:** SelectKBest ile seçilen istatistiksel özellikler
- **Setup-3:** PCA ile çıkarılan bileşenler

Karşılaştırılan modeller:

- Random Forest
- Support Vector Machine
- Gradient Boosting

Modeller 5-fold stratified cross-validation ile değerlendirilmiştir.

## Kurulum

Projeyi yerel ortamda çalıştırmak için önce bir sanal ortam oluşturulması önerilir.

```bash
python -m venv .venv
```

Windows için:

```bash
.venv\Scripts\activate
```

macOS/Linux için:

```bash
source .venv/bin/activate
```

Ardından gerekli paketler yüklenebilir:

```bash
pip install -r requirements.txt
```

## Google Colab ile Çalıştırma

Notebook Google Colab ortamında da çalıştırılabilir. Colab üzerinde çalıştırırken notebook içindeki kurulum hücresi kullanılabilir:

```python
%pip install -q scipy statsmodels statannotations GEOparse gseapy lifelines networkx
```

Paket kurulumu sonrasında çalışma zamanı yeniden başlatılırsa NumPy/SciPy kaynaklı import hatalarının önüne geçilebilir.
Notebook hücreleri yukarıdan aşağıya sırayla çalıştırılmalıdır. Analiz akışı birbirine bağlıdır; bu nedenle ara hücrelerin atlanmaması gerekir.

## Üretilen Çıktılar

Notebook çalıştırıldığında aşağıdaki analiz çıktıları elde edilir:

- Normalizasyon öncesi/sonrası dağılım grafikleri
- Volcano plot
- Boxplot ve violin plot
- Kaplan-Meier eğrileri
- Cox regression forest plot
- WGCNA soft-threshold grafikleri
- Modül ve hub gen sonuçları
- Cytoscape edge/node dosyaları
- GO enrichment bar plot ve dot plot
- Model performans tablosu
- Confusion matrix grafikleri
- ROC eğrileri

