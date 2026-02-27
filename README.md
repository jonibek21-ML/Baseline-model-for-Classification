# Raisin Classification (Kecimen vs Besni) — Gradient Boosting + Pipeline

Bu projectda Kaggle’dagi **Raisin Dataset** yordamida uzum (raisin) turini klassifikatsiya qilamiz:
- `Kecimen`  → 1  
- `Besni`    → 0  

Model: **GradientBoostingClassifier**  
Preprocessing: **StandardScaler** (Pipeline orqali)  
Tuning: **GridSearchCV**  
Metriclar: **Accuracy**, **ROC-AUC**  
Qo‘shimcha: **Feature Importance** plot

---

## Dataset

- Fayl nomi: `Raisin_Dataset.csv`
- Kuzatuvlar: **900**
- Feature’lar: **7 ta** (numerik)
- Target: `Class` (object)

Ustunlar:
- `Area` (int)
- `MajorAxisLength` (float)
- `MinorAxisLength` (float)
- `Eccentricity` (float)
- `ConvexArea` (int)
- `Extent` (float)
- `Perimeter` (float)
- `Class` (object: Kecimen/Besni)

> Dataset Kaggle’dan yuklab olinadi va project papkasiga `Raisin_Dataset.csv` nomi bilan qo‘yiladi.

---

