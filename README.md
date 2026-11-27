# 🚆 Prediksi Penumpang & Kebutuhan Gerbong Kereta Api Harian

Proyek *Machine Learning* untuk menganalisis pola perjalanan penumpang kereta api harian (periode 2021–2025) serta memprediksi jumlah penumpang dan kebutuhan penambahan gerbong menggunakan algoritma **Random Forest Regressor** dengan pendekatan *Time-Series Feature Engineering*.

---

## 📂 Sumber & Karakteristik Dataset

Dataset yang digunakan dalam penelitian ini bersifat *hybrid* (gabungan data riil dan simulasi) yang mencakup rentang waktu **2021–2025**:

* **Data Referensi Badan Pusat Statistik (BPS):** Digunakan sebagai acuan makro untuk mencerminkan tren historis, pola musiman tahunan, serta fluktuasi volume penumpang kereta api di Indonesia.
* **Data Dummy (Simulasi Operasional):** Dibangkitkan secara sintetis untuk melengkapi granularitas harian pada tingkat rute/kereta tertentu (*Argo Bromo Anggrek, Jayabaya, Lodaya, Matarmaja, Taksaka*), kapasitas kursi, jumlah gerbong tersedia, serta skenario lonjakan permintaan (akhir pekan, musim mudik Lebaran, libur akhir tahun, dan *event* besar) guna menghitung kebutuhan gerbong tambahan (asumsi kapasitas 80 penumpang/gerbong).

---

## 📌 Fitur Utama

* **Simulasi & Penanganan Lonjakan Penumpang:** Mengakomodasi skenario lonjakan permintaan pada periode krusial seperti akhir pekan (*weekend*), libur sekolah, libur akhir tahun, musim mudik Lebaran, hingga *event* besar acak untuk menghitung estimasi kebutuhan gerbong tambahan.
* **Exploratory Data Analysis (EDA):** Ringkasan statistik deskriptif (rata-rata, median, nilai minimum/maksimum) serta visualisasi tren penumpang harian dan perbandingan rata-rata penumpang antar rangkaian kereta.
* **Time-Series Feature Engineering:**
  * Ekstraksi komponen kalender (`tahun`, `bulan`, `hari`, `hari_ke`, `minggu_ke`).
  * Transformasi siklikal (*cyclical encoding*) menggunakan fungsi Sinus dan Cosinus (`bulan_sin`, `bulan_cos`, `hari_sin`, `hari_cos`).
  * Fitur historis deret waktu (*Lag Features*: `lag_1`, `lag_7`, `lag_30`) dan rata-rata bergerak (*Rolling Mean*: `roll_7`, `roll_30`) per rangkaian kereta.
* **Evaluasi Model Berbasis Waktu:** Validasi silang menggunakan `TimeSeriesSplit` dengan metrik evaluasi **MAE**, **RMSE**, dan **MAPE**, serta analisis *Feature Importance*.

---

## 🛠️ Teknologi & Pustaka yang Digunakan

* **Bahasa Pemrograman:** Python 3
* **Manipulasi & Analisis Data:** `pandas`, `numpy`, `openpyxl`
* **Visualisasi Data:** `matplotlib`, `seaborn`
* **Machine Learning:** `scikit-learn` (`RandomForestRegressor`, `TimeSeriesSplit`)
* **Antarmuka / Environment:** Google Colab, `gradio`

---

## 📊 Performa Model

Berdasarkan hasil validasi silang deret waktu (`TimeSeriesSplit` dengan 3 *splits*), model **Random Forest Regressor** (`n_estimators=300`, `max_depth=12`) menghasilkan performa rata-rata:

| Metrik Evaluasi | Nilai |
| :--- | :--- |
| **MAE** *(Mean Absolute Error)* | ~132 penumpang/hari |
| **RMSE** *(Root Mean Squared Error)* | ~208 penumpang/hari |
| **MAPE** *(Mean Absolute Percentage Error)* | ~17.92% |

Faktor yang paling memengaruhi prediksi jumlah penumpang berdasarkan *Feature Importance* antara lain status musim Lebaran (`is_lebaran`), jumlah gerbong tersedia (`gerbong_tersedia`), kapasitas kursi (`kapasitas_kursi`), dan momentum *event* besar (`is_event_besar`).

---

## 🚀 Cara Menjalankan Proyek

1. **Buka di Google Colab:** Unggah file `.ipynb` ke Google Colab.
2. **Instalasi Dependensi:** Jalankan sel pertama (hapus tanda `#` jika pustaka belum terpasang):
   ```bash
   pip install gradio scikit-learn openpyxl pandas numpy
