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
   berdampak negatif terhadap volume penjualan dan pendapatan?
2. **Strategi Promo (Simulasi)** — Di bulan mana volume penjualan 
   konsisten rendah, dan seberapa besar dampak potensial diskon 5% 
   terhadap revenue di bulan-bulan tersebut? *Catatan: dataset tidak 
   memiliki data historis promo, sehingga bagian ini adalah simulasi 
   hipotetis berbasis asumsi, bukan temuan historis dari data.*
3. **Portofolio Produk** — Produk mana yang konsisten outperform dan 
   menjadi kandidat ekspansi varian? Produk mana yang konsisten 
   underperform dan perlu dievaluasi?

## Dataset

15.212 records transaksi harian (2019-2025, setelah cleaning dari 
15.370 baris awal) dengan kolom: Tanggal, Produk, Kategori (Core/
Complementary), Unit_Terjual, Harga_Per_Unit, Pendapatan. Proses 
cleaning meliputi penanganan missing values, data corrupt (inferensi 
dari kombinasi unik produk-tahun-harga), dan tanggal invalid --> 
didokumentasikan lengkap di `notebooks/01_data_cleaning.ipynb`.

## Tools

Python (Pandas, Matplotlib, Seaborn)

## Key Findings

**Dampak Pricing (BQ #1):** Kenaikan harga flat 2%/tahun tidak 
terbukti berdampak negatif terhadap volume dan revenue selama 
2019–2023 — keduanya justru naik bersamaan. Penurunan volume baru 
terlihat di 2024–2025, namun penyebabnya tidak bisa dipastikan dari 
data yang tersedia karena tidak ada variabel eksternal (kompetitor, 
kondisi pasar, dll) untuk isolasi efek.

**Simulasi Promo Musiman (BQ #2):** Februari dan September adalah 
bulan dengan volume konsisten terendah lintas tahun. Simulasi diskon 
5% hanya reliably menguntungkan pada skenario optimistis (asumsi 
uplift volume 15%); skenario moderat (10%) berada di ambang 
break-even dan berisiko merugi. Analisis ini dilakukan di level 
agregat semua produk, belum dipecah per kategori Core/Complementary.

**Portofolio Produk (BQ #3):** Ranking revenue antar produk sempurna 
stabil, namun ini murni mengikuti struktur harga (produk termahal 
selalu revenue tertinggi), bukan cerminan demand. Ranking volume 
menunjukkan gambaran berbeda: kategori Core (minuman) tidak memiliki 
pemenang jelas — semua produk fluktuatif tanpa pola konsisten. Pada 
kategori Complementary (makanan), Croissant cenderung unggul atas 
Donat (rank 1 di 4 dari 7 tahun).

**Benang merah:** Ketiga temuan mengarah ke kesimpulan yang sama — 
harga bukan determinan utama demand di dataset ini. Strategi bisnis 
yang murni mengandalkan penyesuaian harga kemungkinan tidak akan 
efektif mengubah volume secara signifikan tanpa diiringi faktor 
non-harga (marketing aktif, perubahan produk, dll).

Detail lengkap analisis, visualisasi, dan rekomendasi ada di 
`notebooks/03_exploratory_analysis.ipynb`, bagian "Kesimpulan & 
Rekomendasi".

## Limitations

- Dataset ini adalah simulasi dari bootcamp, bukan data bisnis nyata 
  — seluruh temuan bersifat indikatif, bukan definitif.
- Strategi pricing (kenaikan flat 2%) bersifat artifisial seragam di 
  seluruh produk, sehingga membatasi generalisasi temuan ke 
  keputusan pricing di dunia nyata.
- Tidak ada histori promo di dalam data; simulasi promo (BQ #2) 
  eksplisit bersifat hipotetis berbasis asumsi, bukan hasil validasi 
  data historis.
- Tidak ada data eksternal (kompetitor, kondisi ekonomi, jumlah 
  customer unik) untuk mengisolasi efek dari faktor-faktor yang 
  diidentifikasi.
- Perhitungan elastisitas harga formal sempat dicoba namun 
  di-drop dari analisis karena hasilnya noise/tidak stabil secara 
  statistik — didokumentasikan sebagai proses, bukan hasil final.