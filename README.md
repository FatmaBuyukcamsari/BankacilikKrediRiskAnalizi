# Bankacılık Kredi Risk Analizi

Python ile Veri Bilimi dersi dönem sonu projesi. Kredi müşterilerinin ödeme güçlüğüne düşme riskini tahmin eden bir sınıflandırma çalışması.

**Not:** Müşteri verisi gerçek değildir. 5.000 satırlık veri, proje için Python ile rastgele üretilmiştir. Bu yüzden sonuçlar gerçek bir bankanın portföyünü temsil etmez.

## Yapılanlar

- Müşteri verisinin aylık enflasyon verisiyle birleştirilmesi
- Borç/gelir oranı gibi yeni değişkenlerin türetilmesi
- Keşifsel veri analizi ve görselleştirme
- Random Forest ile risk tahmini, GridSearchCV ile parametre seçimi
- RFM analizi ile müşteri gruplama
- "Taksitler %30 düşürülürse ne olur?" gibi senaryo denemeleri

## Sonuçlar (test verisi, 1.000 müşteri)

| Ölçüt | Değer |
|---|---|
| Doğruluk | %73,3 |
| Precision (riskli sınıf) | 0,77 |
| Recall (riskli sınıf) | 0,66 |
| F1 (riskli sınıf) | 0,71 |
| ROC-AUC | 0,819 |

## Sınırlılıklar

- Veri sentetik olduğu için model gerçek müşterilerle denenmemiştir.
- Dolar kuru canlı çekilememiş, sabit yedek değer (32,5 TL) kullanılmıştır.
- Değişken önem grafiği SHAP değerlerini değil, Random Forest'ın kendi önem skorlarını gösterir.
- Veri PySpark'a aktarılıp SQL ile sorgulanmıştır, ancak model Spark üzerinde eğitilmemiştir. Sonuçlar scikit-learn modeline aittir.
- `kredi_risk_verisi.csv` yalnızca 5 satırlık bir örnektir. 5.000 satırlık veri notebook içinde üretilir.

## Kullanılanlar

Python, pandas, NumPy, scikit-learn, Matplotlib, Seaborn, PySpark

Hazırlayan: Fatma Büyükçamsarı
