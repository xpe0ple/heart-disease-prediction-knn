# ❤️ Analisis dan Prediksi Penyakit Jantung Menggunakan KNN

Proyek ini bertujuan untuk menganalisis data pasien dan membangun model prediksi penyakit jantung menggunakan algoritma **K-Nearest Neighbors (KNN)**. Selain itu, proyek ini juga dilengkapi dengan dashboard interaktif menggunakan **Power BI** untuk memvisualisasikan hasil analisis secara lebih mudah dipahami.

---

## 📌 Deskripsi Proyek

Penyakit jantung merupakan salah satu penyebab kematian tertinggi di dunia. Melalui proyek ini dilakukan analisis terhadap data pasien untuk menemukan pola yang berkaitan dengan penyakit jantung serta membangun model klasifikasi untuk memprediksi kemungkinan seseorang mengalami penyakit jantung.

Proyek ini mencakup:

* Data Cleaning
* Exploratory Data Analysis (EDA)
* Visualisasi Data
* Pemodelan Machine Learning dengan KNN
* Evaluasi Model
* Pembuatan Dashboard Power BI

---

## 🛠️ Tools yang Digunakan

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-Learn
* Jupyter Notebook
* Power BI

---

## 📂 Informasi Dataset

Dataset berisi informasi kesehatan dari **303 pasien** dengan beberapa atribut seperti:

* Usia (Age)
* Jenis Kelamin (Gender)
* Tipe Nyeri Dada (Chest Pain Type)
* Tekanan Darah (Blood Pressure)
* Kadar Kolesterol (Cholesterol)
* Detak Jantung Maksimum (Maximum Heart Rate)
* Exercise-Induced Angina
* Diagnosis Penyakit Jantung

Variabel target:

* **0 = Sehat**
* **1 = Memiliki Penyakit Jantung**

---

## 🔍 Tahapan Analisis

1. Memahami Dataset
2. Membersihkan Data
3. Exploratory Data Analysis (EDA)
4. Persiapan Data
5. Train-Test Split
6. Pemodelan Menggunakan KNN
7. Evaluasi Model
8. Pembuatan Dashboard Power BI

---

## 🤖 Model Machine Learning

**Algoritma:** K-Nearest Neighbors (KNN)

**Nilai K:** 3

**Akurasi Model:** 59.02%

### Metode Evaluasi

* Accuracy Score
* Confusion Matrix
* Classification Report

![Confusion Matrix](images/Matrix.png)

## 📊 Dashboard Power BI

Dashboard interaktif dibuat untuk menampilkan informasi berikut:

* Total Pasien
* Jumlah Pasien Penyakit Jantung
* Jumlah Pasien Sehat
* Persentase Penyakit Jantung
* Distribusi Penyakit Jantung
* Kasus Penyakit Jantung Berdasarkan Gender
* Analisis Tipe Nyeri Dada
* Analisis Detak Jantung Maksimum

### Tampilan Dashboard

![Dashboard Power BI](images/dashboard.png)

## 📈 Insight Utama

* Sebanyak 54,46% pasien dalam dataset terdiagnosis penyakit jantung.
* Pasien laki-laki memiliki jumlah kasus penyakit jantung lebih tinggi dibandingkan perempuan.
* Sebagian besar kategori nyeri dada memiliki dominasi pasien dengan penyakit jantung.
* Pasien yang terdiagnosis penyakit jantung cenderung memiliki rata-rata detak jantung maksimum yang lebih tinggi.

