# Dialens

Aplikasi web berbasis machine learning untuk memprediksi risiko diabetes dengan kategorisasi risiko dan saran pencegahan, dibangun menggunakan XGBoost dan Random Forest serta dideploy dengan Streamlit.

**Live Demo:** [link] | **Case Study:** [link portfolio]

## Hasil Utama
- **ROC AUC:** 0.9554
- **F1 Score:** 0.9214
- **Skala Data:** 1,879 rekam data kesehatan

## Dataset
- Sumber: [nama dan link dataset]
- Ukuran: 1,879 baris data kesehatan
- Catatan: [class imbalance, missing value, dan cara menanganinya]

## Metode
1. Preprocessing data pada notebook training (`ModelAIGabungan.ipynb` dan `ModelAINonlab.ipynb`).
2. Pelatihan model menggunakan **XGBoost** dan **Random Forest** (tersedia dalam dua varian: model gabungan dan model non-lab).
3. Evaluasi model menggunakan metrik **ROC AUC** (0.9554) dan **F1 Score** (0.9214).

## Tech Stack
Python, `scikit-learn`, `xgboost`, `pandas`, `numpy`, `joblib`, `plotly`, `Pillow`, `country-converter`, `streamlit` (Streamlit Community Cloud)

## Cara Menjalankan
```bash
git clone https://github.com/WilliamJovaski/Dialens.git
cd Dialens
pip install -r requirements.txt
streamlit run app.py
```

## Struktur Folder
```
├── app.py
├── map.py
├── model_prediksi_diabetes_gabunganv1.joblib
├── model_prediksi_diabetes_nonlabv1.joblib
├── diabetes_world_data.csv
├── diabetes.jpg
├── requirements.txt
├── .gitignore
└── README.md
```

## Keterbatasan
- [Satu atau dua kelemahan jujur dan rencana perbaikan]

## Author
William Jovaski Trikesumah | [LinkedIn](https://www.linkedin.com/in/william-jovaski)
