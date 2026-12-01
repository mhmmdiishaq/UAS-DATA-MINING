# Prediksi Harga Rumah Lintas Kota: Bandung vs Jabodetabek

Proyek UAS yang menguji seberapa baik model prediksi harga rumah yang dilatih di satu kota ketika dipakai di kota lain, serta apakah menambahkan sedikit data dari kota target dapat memulihkan kinerjanya.

Dua algoritme dibandingkan di seluruh skenario: **Regresi Linear Berganda (MLR)** dan **Random Forest (RF)**.

## Pertanyaan Penelitian

| Kode | Pertanyaan |
|------|------------|
| **RQ1** | Seberapa besar kinerja model turun ketika dilatih di satu kota lalu diuji di kota lain (dua arah)? |
| **RQ2** | Seberapa besar kinerja pulih jika data latih ditambah 5%, 10%, atau 20% data dari kota target? |

## Struktur Folder

```
UAS/
├── Atrikel/        # Tabel hasil (CSV) untuk artikel, kode T0–T8
├── Dataset/        # Data mentah dan data bersih
├── Figures/        # Grafik hasil EDA dan evaluasi (PNG)
├── Notebook/       # Kode program (Jupyter Notebook)
└── Presentation/   # Materi presentasi (belum terisi)
```

> Nama folder `Atrikel` memang demikian di proyek ini. Notebook mendeteksi `Artikel` maupun `Atrikel` secara otomatis, jadi keduanya akan berjalan.

### Dataset

| File | Keterangan |
|------|------------|
| `bandung.csv` | Data mentah listing rumah Bandung (7.611 baris, 11 kolom, **tanpa header**) |
| `jabodetabek.csv` | Data mentah listing rumah Jabodetabek (3.553 baris, 27 kolom) |
| `dataset_bandung_clean.csv` | Hasil pembersihan Bandung (6.991 baris, 9 kolom) |
| `dataset_jabodetabek_clean.csv` | Hasil pembersihan Jabodetabek (3.434 baris, 9 kolom) |

Skema bersama setelah penyeragaman: `judul`, `harga`, `lokasi`, `kamar_tidur`, `kamar_mandi`, `parkir`, `luas_tanah`, `luas_bangunan`, `kota`.

### Notebook

`Notebook/Kode Program.ipynb` menjalankan seluruh alur dari data mentah sampai tabel dan grafik. Path di dalam notebook bersifat relatif (`../Dataset`, `../Atrikel`, `../Figures`), sehingga notebook harus dijalankan dari dalam folder `Notebook/`.

## Alur Penelitian

| Tahap | Isi |
|-------|-----|
| **T0** | Inspeksi struktur awal kedua dataset |
| **T1** | Penyeragaman skema (schema alignment) |
| **T2** | Audit data (missing, duplikat) dan EDA (distribusi, outlier IQR, uji KS, korelasi Spearman) |
| **T3** | Parsing harga dan luas, penghapusan duplikat, penghapusan nilai tidak valid |
| **T4** | Pembagian data latih/uji 80/20 per kota (`random_state=42`) |
| **T5** | Baseline dalam kota: B1 dan B2 |
| **T6** | Eksperimen lintas kota dan adaptasi: E1, E2, E3 |
| **T7** | Evaluasi komprehensif seluruh skenario |
| **T8** | Analisis RQ1 (penurunan kinerja) dan RQ2 (pemulihan kinerja) |

### Preprocessing

Semua statistik dihitung dari **data latih saja** untuk menghindari data leakage:

1. Baris duplikat dihapus. Baris dengan `harga`, `luas_tanah`, atau `luas_bangunan` kosong atau tidak positif dibuang.
2. Missing pada fitur diisi dengan median data latih.
3. Winsorizing fitur pada kuantil 1%–99% data latih.
4. Target ditransformasi `ln(1 + harga)`, dengan target latih di-clip pada kuantil 1%–99%.
5. Fitur diskalakan dengan `StandardScaler` (fit pada data latih).

**Fitur model:** `kamar_tidur`, `kamar_mandi`, `parkir`, `luas_tanah`, `luas_bangunan`.

### Skenario Eksperimen

| Kode | Latih | Uji | Baris latih | Baris uji |
|------|-------|-----|------------:|----------:|
| B1 | Bandung | Bandung | 5.592 | 1.399 |
| B2 | Jabodetabek | Jabodetabek | 2.747 | 687 |
| E1 | Bandung | Jabodetabek | 5.592 | 687 |
| E2 | Jabodetabek | Bandung | 2.747 | 1.399 |
| E3 | Bandung + 5% Jabodetabek | Jabodetabek | 5.729 | 687 |
| E3 | Bandung + 10% Jabodetabek | Jabodetabek | 5.867 | 687 |
| E3 | Bandung + 20% Jabodetabek | Jabodetabek | 6.141 | 687 |

Model memakai konfigurasi bawaan scikit-learn (`LinearRegression()` dan `RandomForestRegressor(random_state=42)`), tanpa tuning hyperparameter.

### Metrik Evaluasi

MAE, RMSE, dan R² pada skala log; MAE, RMSE, dan R² pada skala Rupiah (MAE dan RMSE dalam miliar Rp); serta MAPE dan MdAPE (%).

## Hasil Utama

### Baseline dalam kota (R² skala log)

| Skenario | MLR | RF |
|----------|----:|---:|
| B1: Bandung → Bandung | 0,6438 | 0,8166 |
| B2: Jabodetabek → Jabodetabek | 0,7458 | 0,8593 |

### RQ1: Penurunan kinerja lintas kota (R² skala log)

| Arah | Algoritme | Baseline | Lintas kota | Selisih |
|------|-----------|---------:|------------:|--------:|
| Bandung → Jabodetabek | MLR | 0,7458 | 0,6464 | −0,0994 |
| Bandung → Jabodetabek | RF | 0,8593 | 0,7805 | −0,0788 |
| Jabodetabek → Bandung | MLR | 0,6438 | 0,5559 | −0,0879 |
| Jabodetabek → Bandung | RF | 0,8166 | 0,6881 | −0,1285 |

Kinerja turun di keempat kombinasi arah dan algoritme. Penurunan terbesar terjadi pada RF untuk arah Jabodetabek → Bandung (R² turun 0,1285; MdAPE naik dari 18,98% menjadi 34,29%).

### RQ2: Pemulihan kinerja dengan data kota target (target Jabodetabek)

| Algoritme | Tambahan data JKT | R² E1 (tanpa adaptasi) | R² E3 | Pemulihan R² | Gap pulih |
|-----------|------------------:|-----------------------:|------:|-------------:|----------:|
| MLR | 5% | 0,6464 | 0,6477 | +0,0013 | 1,31% |
| MLR | 10% | 0,6464 | 0,6491 | +0,0027 | 2,72% |
| MLR | 20% | 0,6464 | 0,6527 | +0,0063 | 6,34% |
| RF | 5% | 0,7805 | 0,7888 | +0,0083 | 10,53% |
| RF | 10% | 0,7805 | 0,7975 | +0,0170 | 21,57% |
| RF | 20% | 0,7805 | 0,8089 | +0,0284 | 36,04% |

Menambah data kota target membantu, dan makin banyak makin baik. Efeknya jauh lebih terasa pada RF (memulihkan sekitar 36% dari selisih kinerja pada 20% tambahan) dibanding MLR (sekitar 6%). Pada skenario mana pun pemulihannya masih parsial: R² E3 belum menyamai baseline B2.

Beberapa catatan saat membaca hasil:

- R² pada skala Rupiah jauh lebih rendah dan tidak stabil (bahkan negatif pada MLR di B1 dan E2) karena distribusi harga sangat menjulur ke kanan dan dipengaruhi outlier. Karena itu analisis RQ1 dan RQ2 memakai R² skala log.
- Uji KS menunjukkan distribusi seluruh fitur dan harga berbeda signifikan antara kedua kota (p < 0,001), yang menjelaskan adanya *domain shift*.
- Fitur lokasi tidak dipakai, sehingga model hanya melihat jumlah kamar, parkir, dan luas.

## Daftar Output

**Tabel (`Atrikel/`)**

| File | Isi |
|------|-----|
| `T0_01`, `T0_02` | Struktur awal Bandung dan Jabodetabek |
| `T1_01` | Struktur setelah penyeragaman skema |
| `T2_01` | Audit missing dan duplikat |
| `T2_02` | Audit distribusi, uji KS, korelasi Spearman |
| `T3_01` | Ringkasan dimensi data bersih |
| `T4_01` | Pembagian data per skenario |
| `T5_01` | Hasil baseline B1 dan B2 |
| `T6_01` | Hasil eksperimen E1, E2, E3 |
| `T7_01` | Evaluasi komprehensif semua skenario |
| `T8_01` | Analisis penurunan kinerja (RQ1) |
| `T8_02` | Analisis pemulihan kinerja (RQ2) |

**Grafik (`Figures/`)**

| File | Isi |
|------|-----|
| `T2_01_eda_distribusi_dan_outlier.png` | Distribusi dan outlier |
| `T2_02_eda_ecdf_uji_ks.png` | ECDF dan uji KS |
| `T2_03_eda_heatmap_korelasi.png` | Heatmap korelasi |
| `T7_01_evaluasi_komprehensif_b1_b2_e1_e2_e3.png` | Perbandingan metrik semua skenario |
| `T7_02_aktual_vs_prediksi_rf.png` | Aktual vs prediksi Random Forest |
| `T8_01_kurva_penurunan_pemulihan_rq1_rq2.png` | Kurva penurunan dan pemulihan |

## Cara Menjalankan

### 1. Prasyarat

- Python 3.9 atau lebih baru
- Library: `numpy`, `pandas`, `matplotlib`, `seaborn`, `scipy`, `scikit-learn`, `jupyter`

```bash
pip install numpy pandas matplotlib seaborn scipy scikit-learn jupyter
```

### 2. Jalankan notebook

```bash
cd UAS/Notebook
jupyter notebook "Kode Program.ipynb"
```

Pilih **Run All**. Notebook akan membaca `bandung.csv` dan `jabodetabek.csv` dari `Dataset/`, lalu menulis ulang dataset bersih, tabel CSV, dan grafik ke folder masing-masing.

## Keterbatasan

- Hanya lima fitur numerik yang dipakai; fitur lokasi, kondisi, sertifikat, dan sejenisnya belum dimanfaatkan.
- Model tidak di-tuning, dan pemisahan data hanya satu kali (tanpa cross-validation), sehingga hasil bisa sedikit berubah dengan seed lain.
- Data berasal dari listing (harga penawaran), bukan harga transaksi.
- Cakupan Jabodetabek digabung menjadi satu kota, padahal harga antar-wilayah di dalamnya bisa sangat berbeda.
