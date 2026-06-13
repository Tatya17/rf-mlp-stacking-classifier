# Analytic People Mencari Faktor Penentu Karir Mahasiswa Dengan Teknik Stacking Random Forest dan Multi Layer Perceptron (MLP)

## Deskripsi Proyek

Proyek ini merupakan implementasi machine learning untuk menganalisis faktor-faktor yang memengaruhi peluang karir mahasiswa menggunakan teknik Stacking Ensemble yang menggabungkan algoritma Random Forest dan Multi Layer Perceptron (MLP).

Penelitian dilakukan melalui beberapa tahapan, yaitu Data Understanding, Exploratory Data Analysis (EDA), Data Preprocessing, Data Splitting, Feature Scaling, Modeling, serta Evaluasi Model dengan dan tanpa penanganan data imbalance.

---

## Penyusun

Proyek ini disusun oleh Kelompok 8 sebagai bagian dari tugas mata kuliah Pembelajaran Mesin.

1. Ruthtatia Grace Astridia (24031554072)
2. Bilqis Fadiyah Nisrina (24031554216)
3. Frelin Theresia Pania (24031554220)

---

## Dataset

Dataset yang digunakan adalah Campus Placement Dataset yang berisi data akademik dan profil mahasiswa untuk memprediksi status penempatan kerja.

Dataset mencakup informasi seperti:

- Gender
- Nilai SSC
- Nilai HSC
- Jurusan HSC
- Nilai Degree
- Jenis Program Studi
- Pengalaman Kerja
- Nilai Employability Test
- Spesialisasi MBA
- Nilai MBA
- Status Penempatan Kerja
- Salary

Ringkasan dataset:

- Jumlah data : 215
- Jumlah fitur : 15
- Duplicate data : 0

Link dataset:

https://www.kaggle.com/datasets/benroshan/factors-affecting-campus-placement

---

## Struktur Folder Repository

```
Machine-Learning-Career-Prediction/
│
├── Code/
│   └── Code_PM_Kelompok_8.ipynb
│
├── Raw Data/
│   └── Placement_Data_Full_Class.csv
│
└── README.md
```

---

## Alur Penelitian

```text
Dataset
    │
    ▼
Data Understanding
    │
    ▼
Exploratory Data Analysis
    │
    ▼
Data Preprocessing
    │
    ├───────────────┐
    ▼               ▼
Label Encoding  One Hot Encoding
    │
    ▼
Train Test Split
    │
    ▼
Feature Scaling
    │
    ▼
Machine Learning
    │
 ┌──┼──────────┐
 ▼  ▼          ▼
RF MLP   Stacking
    │
    ▼
Handling Imbalance
(Class Weight & SMOTE)
    │
    ▼
Model Evaluation
```

---

## Tahapan Penelitian

### 1. Data Understanding

Tahap ini dilakukan untuk memahami karakteristik dataset.

Analisis yang dilakukan meliputi:

- Dataset Overview
- Pemeriksaan Missing Value
- Pemeriksaan Duplicate Data
- Pemeriksaan Struktur Data
- Statistik Deskriptif
- Identifikasi Variabel Kategorikal

Hasil pemeriksaan:

- Total data : 215
- Total fitur : 15
- Duplicate data : 0
- Missing value pada atribut salary sebanyak 67 data

---

### 2. Exploratory Data Analysis (EDA)

Visualisasi dan analisis dilakukan untuk melihat pola data dan hubungan antar variabel.

Analisis meliputi:

- Distribusi status penempatan kerja
- Distribusi nilai akademik
- Pengaruh pengalaman kerja terhadap status penempatan
- Hubungan nilai Degree dan MBA
- Heatmap korelasi antar fitur

---

### 3. Data Preprocessing

Tahapan preprocessing yang dilakukan:

- Menghapus atribut sl_no
- Menghapus atribut salary
- Label Encoding
- One Hot Encoding

Fitur biner yang diencoding:

- gender
- ssc_b
- hsc_b
- workex
- specialisation
- status

Fitur multikategori yang menggunakan One Hot Encoding:

- hsc_s
- degree_t

---

### 4. Data Splitting dan Feature Scaling

Dataset dibagi menjadi:

- 80% data latih
- 20% data uji

Feature Scaling dilakukan menggunakan StandardScaler pada:

- ssc_p
- hsc_p
- degree_p
- etest_p
- mba_p

---

### 5. Modeling dan Evaluasi (Tanpa Penanganan Imbalance)

Model yang digunakan:

- Random Forest
- Multi Layer Perceptron (MLP)
- Stacking Ensemble

Hasil akurasi:

| Model | Akurasi |
|--------|----------|
| Random Forest | 83.72% |
| MLP | 79.07% |
| Stacking | 83.72% |

---

### 6. Modeling dan Evaluasi (Dengan Penanganan Imbalance)

Strategi yang digunakan:

Random Forest:
- Class Weight

MLP:
- SMOTE

Stacking Ensemble:
- SMOTE

Hasil akurasi:

| Model | Akurasi |
|--------|----------|
| Random Forest (Class Weight) | 83.72% |
| MLP (SMOTE) | 76.74% |
| Stacking (SMOTE) | 79.07% |

---

## Konsep yang Diimplementasikan

- Data Understanding
- Exploratory Data Analysis
- Data Preprocessing
- Label Encoding
- One Hot Encoding
- Train Test Split
- Feature Scaling
- Random Forest
- Multi Layer Perceptron
- Stacking Ensemble
- Logistic Regression
- SMOTE
- Class Weight
- Confusion Matrix
- Classification Report
