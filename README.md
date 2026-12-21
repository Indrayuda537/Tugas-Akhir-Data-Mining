# Klasifikasi Tingkat Kemiskinan Kabupaten/Kota di Indonesia: Random Forest vs XGBoost dengan SMOTE

Tugas Besar Data Mining, Program Studi Informatika, Departemen Teknik Elektronika, Fakultas Teknik, Universitas Negeri Padang (Kelompok 4, Desember 2026).

## Deskripsi proyek
Proyek ini membandingkan Random Forest dan XGBoost dalam mengklasifikasikan kabupaten/kota miskin (label 1) dan tidak miskin (label 0), dengan tiga strategi penanganan ketidakseimbangan kelas: tanpa penanganan, bobot kelas, dan SMOTE. Hasilnya dipakai untuk menyusun daftar prioritas verifikasi wilayah sebelum hasil survei kemiskinan terbit.

Temuan utama:
- Persentase penduduk miskin (P0) bocor dari label (aturan P0 > 20% cocok pada 507 dari 514 wilayah), sehingga dikeluarkan dari atribut.
- Tanpa P0, model terpilih Random Forest + bobot kelas (ambang 0,42) menemukan 16 dari 16 wilayah miskin di data uji (recall 1,000; precision 0,533).
- SMOTE menaikkan recall tetapi menurunkan precision dan F1, sehingga bobot kelas lebih layak pada data ini.
- Hasil harus dibaca hati-hati: data uji hanya memuat 16 wilayah miskin, dan kinerja turun pada validasi lintas provinsi.

## Dataset
Klasifikasi Tingkat Kemiskinan di Indonesia (penyedia: ermila, Kaggle):
https://www.kaggle.com/datasets/ermila/klasifikasi-tingkat-kemiskinan-di-indonesia
Diakses 12 Desember 2026. Lisensi:  Apache 2.0. Periode data tidak dinyatakan oleh penyedia (dataset diunggah ke Kaggle sekitar tahun 2023) .
514 kabupaten/kota, 13 kolom. Unduh dari tautan di atas, lalu letakkan berkasnya di folder `data/`.

## Cara menjalankan
1. Unduh dataset dari tautan Kaggle di atas, lalu letakkan di folder `data/`.
2. Buka `notebook/Klasifikasi_Kemiskinan_RF_vs_XGBoost_SMOTE.ipynb` di Google Colab atau Jupyter.
3. Jalankan semua sel dari atas ke bawah (Run all).
Notebook ini dikerjakan bersama; pembagian bagian dan penanggung jawab tertulis di sel Markdown di awal notebook.

Seluruh angka, tabel, dan gambar disimpan ke folder `output/`.

## Versi perangkat lunak
Python 3.12.3, pandas 3.0.6, numpy 2.5.4, scikit-learn 1.9.1, xgboost 3.4.1, imbalanced-learn 0.14.2, matplotlib, seaborn, joblib. 

## Struktur folder
```
├── README.md
├── data/        dataset
├── notebook/    notebook per bagian
├── output/
│   ├── tabel/   hasil validasi silang, log perbaikan, metrik uji, daftar kesalahan
│   └── gambar/  gambar laporan
├── laporan/     laporan akhir (PDF) dan bagian laporan per anggota
└── dokumen/     notulen dan slide
```

## Pembagian kerja
| Anggota | NIM | Peran | Tanggung jawab utama |
|---|---|---|---|
| Indra Yuda | 24343011 | P1 + P5 | Rumusan masalah, ringkasan eksekutif, grafik keputusan, slide, repositori |
| Nadia Rahma Putri | 24343067 | P2 + P4 | Eksplorasi data, anomali, Pipeline, evaluasi data uji, analisis kesalahan, etika |
| Yuni Adila | 24343074 | P3 | Pemodelan, validasi silang, perbandingan strategi, log perbaikan |

## Pernyataan penggunaan AI
Penggunaan alat AI dinyatakan di Lampiran D laporan akhir.

## Rujukan utama
Chawla dkk. (2002), SMOTE; Breiman (2001), Random Forests; Chen & Guestrin (2016), XGBoost; Han dkk. (2012); Tan dkk. (2019). Daftar lengkap ada di laporan akhir.
