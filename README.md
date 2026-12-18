# PROJECT PENGANTAR SAINS DATA KELOMPOK D
# Klasifikasi ME/CFS vs Depresi Menggunakan Logistic Regression dan Random Forest

Proyek Ujian Akhir Semester Ganjil T.A. 2026/2027
Mata Kuliah **Pengantar Sains Data (PAS242301)**, Program Studi Statistika
Fakultas Matematika dan Ilmu Pengetahuan Alam, Universitas Jenderal Soedirman

**Kelompok D** | Kelas [A]
Dosen pengampu: Dr. Jajang, M.Si. dan Lutfiah Maharani Siniwi, M.Stat.

---

## Ringkasan Proyek

ME/CFS (*Myalgic Encephalomyelitis/Chronic Fatigue Syndrome*) dan depresi sama-sama menimbulkan kelelahan, gangguan tidur, nyeri, dan kesulitan berkonsentrasi, sehingga keduanya sering tertukar saat didiagnosis. Padahal penanganannya berbeda: pada ME/CFS gejala dapat memburuk setelah aktivitas fisik (*post-exertional malaise*/PEM), sedangkan pada depresi aktivitas fisik umumnya membantu.

Proyek ini membangun model klasifikasi biner yang membedakan pasien **ME/CFS** dari pasien **Depresi** berdasarkan data gejala dan gaya hidup. Dua algoritma yang dibandingkan adalah **Logistic Regression** dan **Random Forest**, mengikuti alur kerja sains data dari perumusan masalah sampai interpretasi hasil.

> Model ini hanya untuk keperluan pembelajaran dan bukan pengganti diagnosis dokter.

## Anggota Kelompok

| No | Nama | NIM | Bagian yang Dikerjakan |
|----|------|-----|------------------------|
| 1 | Avona Febrary |K1D025031 | Membuat README |
| 2 | Akhdan Zaky Aqila | K1D025034 | Upload PPT ke GitHub |
| 3 | Azzuma Azhar A |K1D025036| Upload Colab ke GitHub |
| 4 | Aisha Nadin Dynara | K1D025039| Upload Laporan ke GitHub | 

Kontribusi masing-masing anggota dapat ditelusuri melalui riwayat *commit* pada repositori ini.

## Dataset

| Keterangan | Isi |
|------------|-----|
| Nama dataset | ME/CFS vs Depression Classification |
| Sumber | Kaggle (penyedia: storytellerman), berkas asli `me_cfs_vs_depression_dataset.csv` |
| Data asli | 1.000 observasi, 16 variabel (Depression 401, ME/CFS 397, Both 202) |
| Data yang dipakai | **798 observasi**, 16 variabel (kelas *Both* dikeluarkan agar menjadi klasifikasi biner) |
| Variabel target | `diagnosis` |
| Kelas positif (1) | ME/CFS |
| Kelas negatif (0) | Depression |
| Berkas di repositori | `data/psd_project_me_cfs_vs_depression_dataset.csv` |

### Kamus Data

| No | Variabel | Deskripsi |
|----|----------|-----------|
| 1 | `age` | Usia pasien |
| 2 | `gender` | Jenis kelamin |
| 3 | `fatigue_severity_scale_score` | Skor Fatigue Severity Scale (FSS), 0 sampai 10 |
| 4 | `depression_phq9_score` | Skor depresi PHQ-9, 0 sampai 27 |
| 5 | `pem_present` | Ada tidaknya post-exertional malaise (1/0) |
| 6 | `pem_duration_hours` | Durasi PEM dalam jam |
| 7 | `sleep_quality_index` | Kualitas tidur (skala 1 sampai 10) |
| 8 | `brain_fog_level` | Tingkat brain fog (1 sampai 10) |
| 9 | `physical_pain_score` | Intensitas nyeri fisik (1 sampai 10) |
| 10 | `stress_level` | Tingkat stres (1 sampai 10) |
| 11 | `work_status` | Status bekerja (Working / Partially working / Not working) |
| 12 | `social_activity_level` | Aktivitas sosial (Very low sampai Very high) |
| 13 | `exercise_frequency` | Frekuensi olahraga (Never sampai Daily) |
| 14 | `meditation_or_mindfulness` | Praktik meditasi atau mindfulness (Yes/No) |
| 15 | `hours_of_sleep_per_night` | Rata-rata durasi tidur per malam |
| 16 | `diagnosis` | Variabel target: ME/CFS atau Depression |

## Struktur Repositori

```
PROJECT-PENGANTAR-SAINS-DATA-KELOMPOK-D/
├── README.md
├── data/
│   └── psd_project_me_cfs_vs_depression_dataset.csv
├── notebook/
│   └── Project_Pengantar_Sains_Data_perbaikan__3_.ipynb
├── laporan/
│   └── [Laporan_Kelompok_D].pdf
└── slides/
    └── [Presentasi_Kelompok_D].pdf
```

## Alur Pengerjaan

1. **Perumusan tujuan dan pengumpulan data**: rumusan masalah, tujuan, pembacaan dataset, dan penyaringan kelas *Both*.
2. **Penelaahan data**: dimensi, tipe data, statistik deskriptif, distribusi kelas target (hampir seimbang: 50,25% vs 49,75%), dan 6 visualisasi eksplorasi.
3. **Validasi data**: pemeriksaan *missing value* (12 variabel, 0,75% sampai 5,14%), duplikat (0), tipe data, konsistensi kategori, nilai tidak wajar, dan pencilan.
4. **Pembersihan data**: perapian format kategori dan tipe data. Imputasi dilakukan di dalam *pipeline* setelah data dibagi agar tidak terjadi *data leakage*.
5. **Seleksi fitur dan penentuan label**: 14 fitur dipakai, `pem_present` dikeluarkan karena identik dengan target. Pengkodean label: Depression = 0, ME/CFS = 1.
6. **Pembagian data dan transformasi**: 80:20 dengan `random_state=42` dan `stratify` (latih 638, uji 160). Imputasi median/modus, One-Hot Encoding, dan `StandardScaler` (hanya untuk Logistic Regression) dipelajari dari data latih saja.
7. **Pemodelan**: Logistic Regression dan Random Forest (100 pohon) tanpa *hyperparameter tuning*.
8. **Evaluasi**: accuracy, precision, recall, F1-score, ROC-AUC, *confusion matrix*, dan validasi silang 5 lipatan.
9. **Interpretasi hasil (*data storytelling*)**: pembahasan model terbaik, keterbatasan, dan saran.

## Temuan Penting: Kebocoran Data pada `pem_present`

Saat seleksi fitur ditemukan bahwa `pem_present` bernilai 0 pada seluruh pasien Depression (401) dan 1 pada seluruh pasien ME/CFS (397), sehingga identik dengan label. Jika variabel ini dimasukkan, kedua model langsung mencapai skor sempurna dan perbedaan antaralgoritma hilang. Karena itu variabel ini dikeluarkan dan hasil yang dilaporkan adalah kinerja tanpa `pem_present`.

| Skenario | Model | Accuracy | F1-score |
|----------|-------|----------|----------|
| Tanpa `pem_present` (model akhir) | Logistic Regression | 0,9188 | 0,9240 |
| Tanpa `pem_present` (model akhir) | Random Forest | 0,9875 | 0,9873 |
| Dengan `pem_present` | Logistic Regression | 1,0000 | 1,0000 |
| Dengan `pem_present` | Random Forest | 1,0000 | 1,0000 |

## Algoritma yang Digunakan

| Aspek | Logistic Regression | Random Forest |
|-------|---------------------|---------------|
| Prinsip kerja | Menghitung skor linear dari semua fitur lalu mengubahnya menjadi probabilitas dengan fungsi sigmoid. Diprediksi ME/CFS jika probabilitas ≥ 0,5 | Membangun 100 pohon keputusan dari sampel *bootstrap* dan subset fitur acak, lalu hasil akhir ditentukan suara mayoritas |
| Alasan dipilih | Model dasar (*baseline*) yang sederhana, cepat, dan koefisiennya mudah ditafsirkan | Menangkap batas keputusan non-linear dan interaksi antarvariabel tanpa *scaling* |
| Sifat | Linear | *Ensemble* non-linear |

Contoh perhitungan manual tersedia di notebook dan laporan: perhitungan skor z dan probabilitas satu pasien pada Logistic Regression (z = 1,3873, probabilitas ME/CFS sekitar 0,80), serta suara 100 pohon untuk satu pasien pada Random Forest (97 pohon memilih ME/CFS).

## Hasil Evaluasi

| Model | Data | Accuracy | Precision | Recall | F1-score | ROC-AUC |
|-------|------|----------|-----------|--------|----------|---------|
| Logistic Regression | Latih | 0,9420 | 0,8955 | 1,0000 | 0,9449 | 0,9948 |
| Logistic Regression | Uji | 0,9188 | 0,8681 | 0,9875 | 0,9240 | 0,9891 |
| Random Forest | Latih | 1,0000 | 1,0000 | 1,0000 | 1,0000 | 1,0000 |
| Random Forest | Uji | **0,9875** | **1,0000** | 0,9750 | **0,9873** | **0,9969** |

**Confusion matrix data uji** (baris: aktual, kolom: prediksi, urutan Depression lalu ME/CFS):

| | Logistic Regression | Random Forest |
|---|---|---|
| Aktual Depression | 68 benar, 12 salah | 80 benar, 0 salah |
| Aktual ME/CFS | 1 salah, 79 benar | 2 salah, 78 benar |

**Validasi silang 5 lipatan (data latih):** accuracy Random Forest 0,994 ± 0,009 dan Logistic Regression 0,931 ± 0,033.

**Overfitting/underfitting:** Random Forest tidak menunjukkan overfitting berarti (accuracy latih 1,000 vs uji 0,9875, sejalan dengan validasi silang). Logistic Regression menunjukkan kecenderungan *underfitting* ringan (0,942 vs 0,919) karena modelnya terlalu sederhana untuk batas keputusan yang tajam.

## Kesimpulan

- Gejala dan skor klinis dapat membedakan ME/CFS dari depresi dengan sangat baik, bahkan tanpa `pem_present`.
- **Random Forest adalah model yang lebih sesuai**: kinerja uji lebih baik, konsisten dengan validasi silang, dan hanya salah pada 2 dari 160 pasien (0 FP, 2 FN), dibanding 13 kesalahan Logistic Regression (12 FP, 1 FN).
- Variabel paling berperan adalah `depression_phq9_score` dan `fatigue_severity_scale_score`, yang bersama-sama menyumbang sekitar 87% kepentingan fitur Random Forest. Usia, jenis kelamin, tidur, nyeri, stres, dan gaya hidup hampir tidak berkontribusi.

## Keterbatasan

- Pola data sangat rapi (pemisahan tegas pada PHQ-9 = 10, `pem_present` identik dengan label, `pem_duration_hours` tidak konsisten dengan `pem_present`), sehingga data kemungkinan sintetis dan kinerja tinggi belum tentu berlaku pada pasien nyata.
- Data uji hanya 160 observasi dan pembagian latih-uji dilakukan satu kali tanpa *tuning*.
- Kelas *Both* (202 pasien dengan kedua kondisi) dikeluarkan, padahal komorbiditas umum di dunia nyata.
- *Missing value* diimputasi secara sederhana, dan kesalahan model terkonsentrasi pada pasien dengan PHQ-9 kosong atau bernilai sekitar 10.

## Saran Pengembangan

1. Memvalidasi model pada dataset klinis nyata.
2. Memasukkan kelas *Both* melalui klasifikasi tiga kelas atau multi-label.
3. Melakukan *hyperparameter tuning*, *repeated cross-validation*, dan membandingkan algoritma lain (misalnya SVM dan Gradient Boosting).
4. Menguji model tanpa PHQ-9 dan skor kelelahan untuk melihat sinyal dari fitur lain.
5. Mempertimbangkan biaya kesalahan (FN vs FP) untuk menentukan ambang probabilitas.

## Cara Menjalankan

Notebook dibuat di **Google Colab**.

1. Buka `notebook/Project_Pengantar_Sains_Data_perbaikan__3_.ipynb` di [Google Colab](https://colab.research.google.com/) (*File > Upload notebook*, atau buka langsung dari GitHub).
2. Jalankan seluruh sel secara berurutan (*Runtime > Run all*).
3. Saat sel pertama meminta berkas, unggah `data/psd_project_me_cfs_vs_depression_dataset.csv`.

*Library* yang digunakan: `pandas`, `numpy`, `matplotlib`, `seaborn`, `scipy`, dan `scikit-learn` (semuanya sudah tersedia di Colab).

## Daftar Luaran Proyek

- [ ] Laporan PDF (BAB I sampai V, Daftar Pustaka, dan Lampiran)
- [x] Notebook `.ipynb` yang dapat dijalankan ulang
- [x] Dataset (CSV) beserta sumber data
- [ ] Slide presentasi
- [x] Repositori GitHub terdokumentasi (README ini)

## Referensi

1. storytellerman. *ME/CFS vs Depression Classification* (dataset). Kaggle.
2. Dokumentasi scikit-learn: https://scikit-learn.org/stable/
