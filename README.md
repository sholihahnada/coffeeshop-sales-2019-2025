# Analisis Penjualan Coffeeshop (2019-2025)

## Problem Statement

Sebuah coffeeshop menerapkan kenaikan harga flat 2% setiap tahun 
di seluruh lini produknya sejak 2019. Proyek ini menginvestigasi 
apakah strategi pricing tersebut berdampak negatif terhadap volume 
penjualan dan pendapatan, dan menggunakan temuannya untuk menjawab 
dua pertanyaan turunan: strategi promo musiman seperti apa yang 
bisa diterapkan, serta produk mana yang menjadi kandidat ekspansi 
menu versus yang perlu dievaluasi.

## Business Questions

1. **Dampak Pricing** — Apakah kenaikan harga flat 2% per tahun 
   berdampak negatif terhadap volume penjualan dan pendapatan, dan 
   apakah dampaknya bervariasi antar produk?
2. **Strategi Promo (Simulasi)** — Berdasarkan temuan sensitivitas 
   harga, strategi promo musiman seperti apa yang plausible 
   diterapkan? *Catatan: dataset tidak memiliki data historis promo, 
   sehingga bagian ini adalah simulasi hipotetis yang berbasis pada 
   analisis pricing, bukan temuan historis dari data.*
3. **Portofolio Produk** — Produk mana yang konsisten outperform dan 
   menjadi kandidat ekspansi varian? Produk mana yang konsisten 
   underperform dan perlu dievaluasi?

## Dataset

15.000+ records transaksi harian (2019-2025) dengan kolom: Tahun, 
Bulan, Tanggal, Produk, Unit_Terjual, Harga_Per_Unit. Dataset ini 
memerlukan proses cleaning yang cukup ekstensif — missing values, 
data corrupt, dan tanggal invalid — didokumentasikan di 
`notebooks/01_data_cleaning.ipynb`.

## Tools

Python (Pandas, Matplotlib, Seaborn)

## Project Structure

```
coffeeshop-sales-2019-2025/
├── data/
│   ├── raw/                  # dataset asli, tidak diubah
│   └── processed/            # hasil setelah cleaning
├── notebooks/
│   ├── 01_data_cleaning.ipynb        # handling missing values, 
│   │                                  data corrupt, invalid dates
│   ├── 02_feature_engineering.ipynb  # kolom turunan untuk 
│   │                                  menjawab business questions
│   └── 03_exploratory_analysis.ipynb # analisis utama dan 
│                                       jawaban business questions
├── outputs/
│   ├── figures/               # visualisasi hasil analisis
│   └── reports/                # ringkasan/laporan (jika ada)
├── README.md
├── LICENSE
└── .gitignore
```

## Key Findings

*Akan diupdate setelah analisis selesai*

## Limitations

- Dataset ini adalah simulasi dari bootcamp, bukan data bisnis nyata.
- Strategi pricing (kenaikan flat 2%) bersifat artifisial seragam di 
  seluruh produk, sehingga membatasi seberapa generalizable temuan 
  elastisitas harga terhadap keputusan pricing di dunia nyata.
- Tidak ada histori promo di dalam data; bagian 2 secara eksplisit 
  adalah simulasi hipotetis.