# Forecast Jumlah Pelanggan OLO — Juni 2026

Project Praktik Kerja Lapangan (PKL) sebagai Data Analyst. Project ini memprediksi jumlah pelanggan (`RECORD`) tiap mitra OLO (Other Licensed Operator) untuk bulan **Juni 2026**, berdasarkan data histori bulanan **Januari–Mei 2026**.

## 📊 Deskripsi Data

Data mentah berupa laporan pivot table bulanan (`Hasil_TIF4_<bulan>_2026.xlsx`) berisi jumlah pelanggan per OLO, dipecah berdasarkan status:
- `Layanan Existing` — pelanggan yang sudah aktif
- `AO` (Add On) — pelanggan baru di bulan tersebut

Data mentah tidak dipakai langsung karena masih dalam format pivot (ada baris subtotal & grand total di tiap OLO), sehingga perlu dibersihkan terlebih dahulu.

**Keterbatasan data:**
- Hanya kolom jumlah pelanggan (`RECORD`) yang lengkap untuk seluruh 5 bulan (Jan–Mei). Kolom nominal tagihan (`TAGIHAN_OTC`, `SUB_TOTAL`) hanya lengkap untuk Januari & Februari, sehingga tidak dipakai dalam model ini.
- Beberapa OLO baru muncul di 1–3 bulan terakhir (misal FIBERKU, Kopinetgo, CROSSNET), sehingga prediksi untuk OLO tersebut kurang andal.

## 🗂️ Struktur Project

```
├── data_pelanggan_olo_bersih.csv        # Data hasil cleaning (format long: OLO, Bulan, RECORD)
├── Prediksi_Pelanggan_OLO_Juni2026.ipynb # Notebook Google Colab (EDA + modeling)
└── README.md
```

## 🧹 Proses Cleaning

1. Membaca 5 file Excel bulanan (Jan–Mei 2026).
2. Forward-fill nama OLO (karena format pivot menyisakan sel kosong di baris status `AO`).
3. Membuang baris subtotal (`... Total`) dan `Grand Total`.
4. Menjumlahkan `RECORD` per OLO per bulan (gabungan status `Layanan Existing` + `AO`).
5. Menyusun ulang menjadi format long/tidy: `OLO | RECORD | Bulan | Bulan_num`.

## 🤖 Metodologi

Model: **Simple Linear Regression** (scikit-learn), satu model per OLO.
- Fitur (X): urutan bulan (Januari = 1, ..., Mei = 5)
- Target (y): jumlah pelanggan (`RECORD`)
- Prediksi: nilai pada `Bulan_num = 6` (Juni 2026)

Pendekatan ini dipilih karena data historis yang tersedia baru 5 titik waktu per OLO, sehingga model time series yang lebih kompleks (ARIMA, Holt-Winters, dll.) belum representatif untuk dipakai.

## ▶️ Cara Menjalankan

1. Buka [Google Colab](https://colab.research.google.com), upload `Prediksi_Pelanggan_OLO_Juni2026.ipynb`.
2. Jalankan cell pertama untuk upload `data_pelanggan_olo_bersih.csv`.
3. Jalankan seluruh cell (Runtime > Run all).
4. Hasil prediksi otomatis terunduh sebagai `prediksi_pelanggan_juni_2026.csv`.

## 📈 Output

- Tabel prediksi jumlah pelanggan per OLO untuk Juni 2026, lengkap dengan trend bulanan (slope) dan R² per OLO.
- Grafik tren 5 OLO terbesar (Jan–Mei).
- Grafik perbandingan aktual Mei vs prediksi Juni untuk 10 OLO terbesar.
- Estimasi total pertumbuhan pelanggan seluruh OLO.

## ⚠️ Limitasi

- Data historis hanya 5 bulan → model rawan bias untuk OLO dengan histori pendek atau data fluktuatif.
- Belum memasukkan variabel lain (nominal tagihan, status AO vs Existing) sebagai fitur tambahan.
- Cocok untuk demonstrasi teknik forecasting & insight tren, bukan untuk keputusan bisnis presisi tinggi.

## 🔭 Pengembangan Lanjutan

- Kumpulkan data 12+ bulan agar bisa memakai model time series yang lebih robust (ARIMA/Holt-Winters/Prophet).
- Tambahkan fitur nominal tagihan untuk model forecasting revenue.
- Evaluasi model dengan data aktual Juni 2026 begitu tersedia (cross-check prediksi vs realisasi).

---
*Project ini dibuat sebagai bagian dari Praktik Kerja Lapangan (PKL) — Data Analyst.*
