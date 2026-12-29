Türkçe | [English](README.en.md)

# Mantar Veri Seti: Makine Öğrenmesi Algoritmalarının Karşılaştırılması

UCI deposundaki mantar veri setinde (agaricus-lepiota) bir mantarın yenilebilir mi zehirli mi olduğunu tahmin eden altı algoritmanın karşılaştırması. Çalışma Google Colab'da hazırlandı: `Mashroom.ipynb`.

## Yapılanlar

- Kategorik sütunlar `LabelEncoder` ile sayıya çevrildi, eksik değer kontrolü yapıldı.
- Veri yüzde 80 eğitim, yüzde 20 test olarak ayrıldı (`random_state=42`).
- Karşılaştırılan modeller: karar ağacı, rastgele orman, KNN, lojistik regresyon, Naive Bayes, SVM.
- Her model için 5 katlı çapraz doğrulama, test doğruluğu, precision, recall ve F1 skoru hesaplandı.
- Karar ağacı için karışıklık matrisi, en önemli 10 öznitelik, sınıflandırma raporu ve ağacın ilk iki seviyesi çıkarıldı.
- Hata analizi zehirli mantara yenilebilir denmesi durumunu ayrıca ele alıyor, çünkü bu hata en tehlikelisi.
- Öznitelikler arası korelasyon matrisi çizildi.

## Çalıştırma

Not defterini Colab'da aç, veri seti UCI adresinden otomatik indirilir.

## Results

| Model | 5-fold CV | Test accuracy | F1 (macro) |
|---|---|---|---|
| Decision Tree | 1.0000 | 1.0000 | 1.0000 |
| Random Forest | 1.0000 | 1.0000 | 1.0000 |
| KNN (k=5) | 0.9980 | 0.9963 | 0.9963 |
| SVM | 0.9877 | 0.9926 | 0.9926 |
| Logistic Regression | 0.9498 | 0.9477 | 0.9476 |
| Naive Bayes | 0.9252 | 0.9218 | 0.9218 |

## Why the top models did well

- **Decision Tree:** depth was not limited, so the tree kept splitting until its leaves were pure. Gill color was the most important feature.
- **Random Forest:** combines 100 trees built on bootstrap samples, which lowers the risk of memorizing the training data and gives stabler results.
- **KNN:** the features take discrete values, which suits distance-based classification (also noted in the literature reviewed in the report).

SVM predicted 11 poisonous mushrooms as edible, the most dangerous kind of error, despite 99.26% accuracy.
