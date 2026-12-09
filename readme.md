# Wine Quality Prediction

## Gambaran Umum

Proyek ini bertujuan untuk menganalisis hubungan antara karakteristik fisikokimia wine merah dengan skor kualitas (_quality score_), serta membangun model **Multiple Linear Regression menggunakan Ordinary Least Squares (OLS)** untuk memperkirakan kualitas wine berdasarkan parameter laboratorium.

Analisis menggunakan 11 variabel independen yang mencakup karakteristik keasaman, kandungan gula, senyawa sulfur, dan sifat fisik lainnya. Tahapan proyek meliputi data preparation, exploratory data analysis (EDA), analisis multikolinearitas, pemodelan regresi, evaluasi model, serta simulasi prediksi.

Dari 1.599 observasi awal, sebanyak 240 data duplikat dihapus sehingga diperoleh 1.359 observasi untuk analisis. Model akhir menghasilkan nilai **R² sebesar 0,3657 dan MAE sebesar 0,5066** pada data pengujian.

Model ini ditujukan sebagai pendekatan estimasi awal untuk membantu memahami hubungan karakteristik fisikokimia dengan kualitas wine, bukan sebagai pengganti penilaian kualitas melalui pengujian sensorik.

## Tujuan Proyek

1. Melakukan pembersihan dan persiapan dataset Wine Quality.
2. Memahami distribusi data dan karakteristik setiap variabel melalui Exploratory Data Analysis (EDA).
3. Mengidentifikasi hubungan antara karakteristik fisikokimia dengan quality score.
4. Menganalisis hubungan antarvariabel independen dan potensi multikolinearitas.
5. Membangun model Multiple Linear Regression menggunakan 11 variabel fisikokimia.
6. Mengevaluasi performa model menggunakan metrik regresi.
7. Melakukan simulasi prediksi quality score berdasarkan profil fisikokimia wine.

## Dataset

Dataset yang digunakan adalah **Wine Quality – Red Wine**, yang bersumber dari UCI Machine Learning Repository.

Dataset awal terdiri dari 1.599 observasi dan 12 kolom, yaitu 11 variabel independen dan 1 variabel target.

### Variabel Independen (X)

Seluruh variabel independen merupakan karakteristik fisikokimia wine.

| Kelompok            | Variabel                                                   |
| ------------------- | ---------------------------------------------------------- |
| Acidity             | `fixed acidity`, `volatile acidity`, `citric acid`, `pH`   |
| Sugar & Salt        | `residual sugar`, `chlorides`                              |
| Sulfur Compounds    | `free sulfur dioxide`, `total sulfur dioxide`, `sulphates` |
| Physical Properties | `density`, `alcohol`                                       |

### Variabel Target (Y)

| Variabel  | Deskripsi                                          |
| --------- | -------------------------------------------------- |
| `quality` | Skor kualitas wine berdasarkan penilaian sensorik. |

Variabel `quality` digunakan sebagai target prediksi dalam model regresi.

## Metodologi

Proyek ini menggunakan alur kerja data science yang terdiri dari beberapa tahapan berikut.

### 1. Data Understanding

- Memuat dataset menggunakan Pandas.
- Memeriksa dimensi dan struktur dataset.
- Memeriksa tipe data setiap variabel.
- Mengidentifikasi variabel independen dan target.
- Memahami karakteristik dataset melalui ringkasan statistik.

### 2. Data Preparation & Cleaning

Pembersihan data dilakukan untuk memastikan dataset siap digunakan dalam analisis.

Tahapan yang dilakukan:

- Memeriksa missing values.
- Memeriksa data duplikat.
- Menghapus baris yang memiliki nilai identik menggunakan `drop_duplicates()`.
- Memeriksa kandidat outlier menggunakan metode Interquartile Range (IQR).

**Hasil data cleaning:**

| Keterangan            | Jumlah |
| --------------------- | -----: |
| Data awal             |  1.599 |
| Data duplikat dihapus |    240 |
| Data setelah cleaning |  1.359 |
| Missing values        |      0 |

Seluruh 1.359 observasi dipertahankan untuk analisis selanjutnya.

### 3. Outlier Detection Using IQR

Deteksi outlier dilakukan menggunakan metode Interquartile Range (IQR) dengan rumus:

- IQR = Q3 − Q1
- Batas bawah = Q1 − 1,5 × IQR
- Batas atas = Q3 + 1,5 × IQR

Hasil pemeriksaan menunjukkan beberapa variabel memiliki kandidat outlier, terutama residual sugar dan chlorides.

| Variabel         | Jumlah Kandidat Outlier | Persentase |
| ---------------- | ----------------------: | ---------: |
| Fixed Acidity    |                      41 |      3,02% |
| Volatile Acidity |                      19 |      1,40% |
| Citric Acid      |                       1 |      0,07% |
| Residual Sugar   |                     126 |      9,27% |
| Chlorides        |                      87 |      6,40% |
| Free SO₂         |                      26 |      1,91% |
| Total SO₂        |                      45 |      3,31% |
| Density          |                      35 |      2,58% |
| pH               |                      28 |      2,06% |
| Sulphates        |                      55 |      4,05% |
| Alcohol          |                      12 |      0,88% |

Kandidat outlier tidak langsung dihapus karena nilai ekstrem belum tentu merupakan kesalahan pencatatan. Seluruh observasi tetap dipertahankan agar variasi karakteristik fisikokimia yang valid tidak hilang.

### 4. Exploratory Data Analysis (EDA)

EDA dilakukan untuk memahami distribusi variabel, karakteristik quality score, serta hubungan antara variabel independen dan target.

Analisis mencakup:

- Analisis distribusi setiap variabel.
- Analisis distribusi quality score.
- Analisis hubungan variabel fisikokimia dengan quality score.
- Analisis korelasi antarvariabel independen.
- Pemeriksaan potensi multikolinearitas menggunakan Variance Inflation Factor (VIF).

**Distribusi Quality Score**

Hasil analisis menunjukkan bahwa sebagian besar observasi memiliki quality score 5 dan 6.

| Quality Score | Persentase |
| ------------- | ---------: |
| 3             |      0,74% |
| 4             |      3,90% |
| 5             |     42,46% |
| 6             |     39,37% |
| 7             |     12,29% |
| 8             |      1,25% |

Sebanyak 81,8% observasi memiliki skor kualitas 5–6. Sementara itu, skor 3 dan 8 memiliki jumlah observasi yang relatif sedikit.

**Korelasi dengan Quality Score**

Beberapa variabel menunjukkan hubungan yang cukup menonjol dengan quality score:

| Variabel         | Koefisien Korelasi | Hubungan     |
| ---------------- | -----------------: | ------------ |
| Alcohol          |             +0,480 | Positif      |
| Volatile Acidity |             −0,395 | Negatif      |
| Sulphates        |             +0,249 | Positif      |
| Citric Acid      |             +0,228 | Positif      |
| Fixed Acidity    |             +0,119 | Positif      |
| Residual Sugar   |             +0,014 | Sangat lemah |
| pH               |             −0,055 | Sangat lemah |

Hasil tersebut menunjukkan bahwa alcohol memiliki korelasi positif paling menonjol dengan quality score, sedangkan volatile acidity memiliki korelasi negatif yang cukup menonjol.

Korelasi menggambarkan hubungan statistik dan tidak secara langsung membuktikan hubungan sebab-akibat.

### 5. Multivariate Analysis & Multicollinearity

Analisis multivariat dilakukan untuk memahami hubungan antarvariabel independen dan mengidentifikasi potensi multikolinearitas.

Beberapa korelasi antarfitur yang menonjol:

- Fixed Acidity dengan Density: +0,67.
- Fixed Acidity dengan pH: −0,69.

Pemeriksaan multikolinearitas dilakukan menggunakan Variance Inflation Factor (VIF) pada data training.

| Variabel      |   VIF |
| ------------- | ----: |
| Fixed Acidity | 8,056 |
| Density       | 6,372 |
| Alcohol       | 3,125 |
| pH            | 3,401 |
| Citric Acid   | 3,307 |

Fixed acidity memiliki nilai VIF tertinggi, diikuti density. Hal ini menunjukkan adanya potensi multikolinearitas yang perlu diperhatikan dalam interpretasi koefisien regresi.

**Feature Selection Experiment**

Fixed acidity diuji dalam eksperimen penghapusan fitur untuk melihat pengaruhnya terhadap performa model.

Hasilnya, penghapusan fixed acidity hanya memperbaiki Cross-Validation RMSE sebesar 0,245% (kurang dari 1%). Oleh karena itu, fitur tersebut tetap dipertahankan dan model akhir menggunakan seluruh 11 variabel independen.

### 6. Data Splitting & Modeling

Model dibangun menggunakan Multiple Linear Regression dengan pendekatan Ordinary Least Squares (OLS).

Pembagian dataset dilakukan menggunakan rasio 80:20 dengan `random_state=42`.

| Keterangan      | Jumlah |
| --------------- | -----: |
| Total observasi |  1.359 |
| Data training   |  1.087 |
| Data testing    |    272 |
| Rasio pembagian |  80:20 |

Konfigurasi pemodelan:

- Algoritma: Multiple Linear Regression.
- Metode estimasi: Ordinary Least Squares (OLS).
- Independent variables: 11 fitur fisikokimia.
- Target variable: `quality`.
- Feature scaling: Tidak diterapkan.
- Feature selection akhir: Seluruh 11 fitur dipertahankan.

Model menggunakan persamaan regresi linear berganda:

`Y = β0 + β1X1 + β2X2 + ... + βnXn + ε`

**Beberapa Koefisien Regresi**

Berikut beberapa koefisien model dalam satuan asli variabel:

| Variabel         | Koefisien |
| ---------------- | --------: |
| Alcohol          |   +0,2829 |
| Sulphates        |   +0,8720 |
| Volatile Acidity |   −1,0099 |
| pH               |   −0,3557 |
| Citric Acid      |   +0,0731 |
| Total SO₂        |   −0,0026 |

Interpretasi koefisien dilakukan dengan asumsi variabel independen lainnya tetap.

Sebagai contoh, koefisien alcohol sebesar +0,2829 menunjukkan bahwa kenaikan satu satuan alcohol berkaitan dengan kenaikan prediksi quality score sebesar 0,2829 poin, dengan variabel lainnya dianggap konstan.

Koefisien mentah tidak dapat dibandingkan secara langsung berdasarkan besarannya karena setiap variabel memiliki satuan pengukuran yang berbeda.

### 7. Model Evaluation

Evaluasi dilakukan menggunakan beberapa metrik regresi untuk mengukur kemampuan model dalam memperkirakan quality score.

Metrik yang digunakan:

- R-squared (R²)
- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)

**Hasil Evaluasi Model**

| Metrik | Training Set | Testing Set |
| ------ | -----------: | ----------: |
| R²     |       0,3599 |      0,3657 |
| MAE    |            - |      0,5066 |
| MSE    |            - |      0,4255 |
| RMSE   |            - |      0,6523 |

**Interpretasi Hasil:**

- R² sebesar 0,3657 menunjukkan bahwa model mampu menjelaskan sekitar 36,57% variasi quality score pada data pengujian.
- MAE sebesar 0,5066 menunjukkan rata-rata kesalahan absolut prediksi sekitar 0,51 poin kualitas.
- RMSE sebesar 0,6523 menggambarkan besarnya kesalahan prediksi dengan penalti lebih besar terhadap kesalahan yang tinggi.
- R² training sebesar 0,3599 dan R² testing sebesar 0,3657 menunjukkan tidak terlihat kesenjangan performa yang besar antara kedua dataset.

Secara keseluruhan, model memiliki kemampuan penjelasan yang masih terbatas. Prediksi cenderung berkumpul di sekitar skor tengah dan belum optimal dalam menangkap nilai quality score yang ekstrem.

### 8. Prediction & Interpretation

Model digunakan untuk melakukan simulasi prediksi berdasarkan satu profil fisikokimia wine yang terdiri dari 11 variabel.

**Profil Sampel Prediksi**

| Variabel             |  Nilai |
| -------------------- | -----: |
| Fixed Acidity        |    7,4 |
| Volatile Acidity     |   0,70 |
| Citric Acid          |   0,00 |
| Residual Sugar       |    1,9 |
| Chlorides            |  0,076 |
| Free Sulfur Dioxide  |   11,0 |
| Total Sulfur Dioxide |   34,0 |
| Density              | 0,9978 |
| pH                   |   3,51 |
| Sulphates            |   0,56 |
| Alcohol              |    9,4 |

**Hasil Prediksi**

Model menghasilkan estimasi quality score kontinu sebesar **5,007**, yang dibulatkan menjadi **5** untuk tampilan.

Dengan menggunakan MAE sebagai gambaran sederhana besarnya kesalahan rata-rata, hasil estimasi tersebut dapat dipahami dengan kisaran sekitar 5 hingga 6 poin kualitas. Kisaran ini bukan interval prediksi atau jaminan hasil aktual.

Prediksi digunakan sebagai pendukung penyaringan awal dan bukan sebagai penetapan mutu akhir atau pengganti penilaian sensorik.

## Temuan Utama

1. **Data berhasil dibersihkan.** Dari 1.599 observasi awal, 240 data duplikat dihapus sehingga diperoleh 1.359 observasi tanpa missing values.
2. **Quality score didominasi skor 5 dan 6.** Kedua kategori tersebut mencakup sekitar 81,8% dari keseluruhan observasi.
3. **Alcohol memiliki korelasi positif paling menonjol dengan quality score.** Koefisien korelasinya sebesar +0,480.
4. **Volatile acidity memiliki korelasi negatif yang cukup menonjol.** Koefisien korelasinya sebesar −0,395.
5. **Terdapat potensi multikolinearitas.** Fixed acidity memiliki VIF sebesar 8,056, sedangkan density memiliki VIF sebesar 6,372.
6. **Model memiliki kemampuan prediksi yang masih terbatas.** R² pada data pengujian sebesar 0,3657 dengan MAE sebesar 0,5066.

## Tools & Teknologi

| Kategori             | Teknologi                        |
| -------------------- | -------------------------------- |
| Bahasa Pemrograman   | Python                           |
| Manipulasi Data      | Pandas, NumPy                    |
| Visualisasi Data     | Matplotlib, Seaborn              |
| Machine Learning     | Scikit-learn                     |
| Statistical Modeling | Statsmodels                      |
| Algoritma            | Multiple Linear Regression (OLS) |
| Evaluasi Model       | R², MAE, MSE, RMSE               |
| Pengembangan         | Jupyter Notebook                 |

## Struktur Repository

```text
wine-quality-prediction/
│
├── Dataset/
│   └── winequality-red.csv
│
├── Wine Quality Prediction.ipynb
│
└── README.md
```

_Catatan: Sesuaikan nama folder dan file dengan struktur repository yang sebenarnya._

## Cara Menjalankan Proyek

1. Clone repository:

   ```bash
   git clone https://github.com/username/wine-quality-prediction.git
   ```

2. Masuk ke direktori proyek:

   ```bash
   cd wine-quality-prediction
   ```

3. Instal library yang dibutuhkan:

   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn statsmodels jupyter
   ```

4. Jalankan Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

5. Buka file `Wine Quality Prediction.ipynb` dan jalankan setiap sel secara berurutan.

## Keterbatasan Analisis

- Distribusi quality score tidak merata karena sebagian besar observasi terkonsentrasi pada skor 5 dan 6.
- Model regresi memiliki nilai R² yang relatif terbatas sehingga belum mampu menjelaskan seluruh variasi quality score.
- Terdapat potensi multikolinearitas, terutama pada fixed acidity dan density.
- Nilai ekstrem pada target memiliki jumlah observasi yang relatif sedikit sehingga model belum optimal dalam memperkirakan skor kualitas pada kedua ujung skala.
- Hasil prediksi hanya merupakan estimasi berdasarkan karakteristik fisikokimia dan tidak menggantikan penilaian sensorik.

## Rekomendasi Pengembangan

Beberapa pengembangan yang dapat dilakukan pada penelitian selanjutnya:

1. Melakukan validasi model menggunakan dataset tambahan atau data baru.
2. Mengeksplorasi model regresi lain untuk membandingkan performa prediksi.
3. Mempertimbangkan pendekatan klasifikasi ordinal apabila quality score dikelompokkan ke dalam kategori kualitas.
4. Menambahkan indikator sensorik atau karakteristik proses produksi apabila tersedia.
5. Mengevaluasi pengaruh penanganan multikolinearitas terhadap interpretasi dan performa model.

Rekomendasi tersebut merupakan peluang pengembangan lanjutan dan belum menjadi bagian dari eksperimen final proyek ini.

## Kesimpulan

Proyek ini menerapkan analisis data dan Multiple Linear Regression untuk mempelajari hubungan antara 11 karakteristik fisikokimia wine merah dengan quality score.

Setelah menghapus 240 data duplikat, sebanyak 1.359 observasi digunakan dalam proses analisis. Hasil EDA menunjukkan bahwa alcohol memiliki korelasi positif paling menonjol dengan quality score, sedangkan volatile acidity menunjukkan korelasi negatif yang cukup menonjol.

Model Multiple Linear Regression menggunakan seluruh 11 fitur menghasilkan R² sebesar 0,3657 dan MAE sebesar 0,5066 pada data pengujian. Hasil tersebut menunjukkan bahwa model dapat digunakan sebagai model dasar untuk estimasi awal, tetapi kemampuan penjelasannya masih terbatas.

Dengan demikian, model ini lebih tepat digunakan sebagai pendukung analisis dan penyaringan awal, bukan sebagai penentu kualitas wine secara operasional.

---

**Penulis:** Muhammad Makhdum Wahid  
**Proyek:** Wine Quality Prediction  
**Kategori:** Supervised Machine Learning – Regression
