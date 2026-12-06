# Pengaruh PCA terhadap Kinerja dan Waktu Komputasi KNN pada Klasifikasi Aritmia Jantung

Final Project Machine Learning (S1 Informatika) — Topik h: Pengaruh Dimensionality Reduction terhadap Kinerja Model.

## Ringkasan
Membandingkan **S1: KNN pada seluruh 279 atribut** (baseline) dengan **S2: PCA + KNN**, pada protokol yang sama (split 80:20 stratified, Stratified 5-Fold CV, `random_state=42`). Dibandingkan: accuracy, precision, recall, F1 (weighted & macro), confusion matrix, waktu refit/prediksi, dan selisih skor latih–validasi (overfitting). Dijalankan pada mode `multiclass` dan `binary` (normal vs aritmia).

## Dataset
UCI Arrhythmia (452 pasien, 279 atribut), lisensi CC BY 4.0, DOI 10.24432/C5BS32.
1. Unduh dari https://archive.ics.uci.edu/dataset/5/arrhythmia (file `arrhythmia.data`).
2. Simpan sebagai `arrhythmia.csv` di folder kerja (nilai hilang berupa `?`). **Dataset tidak di-commit ke repo.**

## Cara menjalankan
**Google Colab (disarankan):** buka notebook di folder `notebooks/`, jalankan sel dari atas ke bawah, unggah `arrhythmia.csv` saat diminta.

**Lokal:**
```bash
pip install -r requirements.txt
jupyter notebook
```
Untuk mode binary, ubah `MODE = "binary"` pada sel konfigurasi lalu jalankan ulang.

## Struktur notebook
| Notebook | Isi | Penanggung jawab |
|---|---|---|
| `01_eda_praproses.ipynb` | Tahap A–B: EDA, split, imputasi, normalisasi | Firandita Yunia Rahmawati |
| `02_knn_baseline.ipynb` | Tahap C: S1 (KNN), KNN manual | Siti Khoiriyah Sa'adah |
| `03_pca_knn.ipynb` | Tahap D–E: PCA dan S2 (PCA + KNN) | Deva Arya Pradana |
| `04_perbandingan_ablasi.ipynb` | Tahap F: tabel dan grafik perbandingan S1 vs S2 (Firandita); ablasi jumlah komponen PCA (Deva) | Firandita Yunia Rahmawati, Deva Arya Pradana |

## Reprodusibilitas
Seluruh proses acak memakai `random_state=42`. Versi pustaka: lihat `requirements.txt`.

## Anggota dan pembagian tugas
| Nama | Peran | Kontribusi |
|---|---|---|
| Firandita Yunia Rahmawati | Perancang Eksperimen & Pengelola Data | repo dan README, EDA, praproses, eksperimen mode binary, tabel dan grafik perbandingan S1 vs S2, bab Pendahuluan |
| Siti Khoiriyah Sa'adah | Programmer Model & Pipeline | S1 KNN, KNN manual (NumPy), uji ulang reprodusibilitas, bab Metodologi dan Tinjauan Pustaka |
| Deva Arya Pradana | Penguji & Evaluator | PCA, S2, ablasi jumlah komponen, analisis kesalahan dan overfitting, bab Hasil dan Pembahasan serta Kesimpulan |
