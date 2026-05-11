# Box-Cox-Transformation-Python
Python kullanarak Box-Cox dönüşümü ile veri normalleştirme analizi ve istatistiksel doğrulama.

Bu proje, sağa çarpık (right-skewed) bir veri setinin istatistiksel analizlere uygun hale getirilmesi için **Box-Cox Dönüşümü** kullanılarak normalleştirilmesi sürecini içermektedir.

## 📌 Proje Özeti
İstatistiksel analizlerde (T-Testi, ANOVA, SEM vb.) verinin normal dağılım göstermesi temel bir varsayımdır. Bu çalışmada, Python'un `scipy.stats` kütüphanesi kullanılarak en uygun $\lambda$ (lambda) parametresi hesaplanmış ve veri seti normalize edilmiştir.

## 🛠️ Kullanılan Teknolojiler
* **Python 3.x**
* **Pandas:** Veri yönetimi
* **Scipy:** İstatistiksel dönüşüm (Box-Cox)
* **Matplotlib & Seaborn:** Veri görselleştirme (Histogram & Q-Q Plot)

## 📊 Analiz Süreci
1. **Veri Kontrolü:** Verilerin pozitifliği kontrol edildi.
2. **Transformasyon:** `stats.boxcox` fonksiyonu ile optimum lambda değeri bulundu.
3. **Doğrulama:** Dönüşüm öncesi ve sonrası **Shapiro-Wilk** normallik testi ile karşılaştırıldı.
4. **Görselleştirme:** Dağılımdaki değişim histogram ve Q-Q plot grafikleriyle analiz edildi.

## 🚀 Nasıl Çalıştırılır?
Proje bir Jupyter Notebook (`.ipynb`) dosyası olarak hazırlanmıştır. Google Colab veya yerel bir Jupyter ortamında doğrudan çalıştırılabilir.

---
