# WarungKu — Smart Point of Sale & Business Intelligence System

Prototype sistem informasi berbasis web untuk mendigitalisasi pengelolaan transaksi penjualan, pemantauan persediaan barang otomatis, serta analisis kinerja penjualan pada usaha warung kelontong.

## Konsep Integrasi Sistem
Website ini dibangun dengan arsitektur terintegrasi yang menghubungkan tiga komponen utama dalam satu alur kerja (*real-time*):
1. **Point of Sale (POS):** Pencatatan transaksi penjualan kasir secara cepat, perhitungan kembalian otomatis, validasi batas stok, dan pencetakan struk transaksi.
2. **Database Terpusat (`localStorage`):** Penyimpanan data produk, riwayat transaksi, mutasi stok, dan arus kas yang saling terhubung antarmenu.
3. **Business Intelligence (BI):** Pengolahan data transaksi menjadi metrik KPI, grafik tren omzet, perbandingan antarperiode, analisis kategori, ranking produk terlaris/terendah, serta *insight* pendukung keputusan pemilik warung.

## Fitur Utama
* **Akses Demo Multi-Peran:** Login cepat sebagai **Pemilik Warung** maupun **Kasir** untuk keperluan demonstrasi.
* **Dashboard Real-Time:** Menampilkan ringkasan omzet harian/mingguan/bulanan, grafik tren 7 hari terakhir, 5 produk terlaris, dan peringatan stok menipis.
* **Transaksi Kasir (POS):** Katalog produk dengan pencarian, filter kategori, keranjang belanja interaktif, kalkulator kembalian, dan struk siap cetak.
* **Manajemen Data Produk & Persediaan:** Pengelolaan master barang (CRUD) dan log mutasi stok yang berkurang otomatis setiap transaksi POS selesai.
* **Analisis Penjualan (BI):** Filter periode (*Hari Ini, 7 Hari Terakhir, Bulan Ini, Rentang Tanggal*), visualisasi grafik interaktif, dan rekomendasi berbasis data aktual.
* **Laporan & Keuangan:** Rekapitulasi laporan penjualan dengan fitur ekspor ke **Excel (CSV)** dan **Cetak/PDF**, serta pencatatan arus kas masuk dan keluar.

## Teknologi yang Digunakan
* HTML5 & JavaScript (Vanilla ES6+ dengan penyimpanan lokal terintegrasi)
* Tailwind CSS (Desain responsif untuk desktop, tablet, dan smartphone)
* Chart.js (Visualisasi grafik analitik)
* Lucide Icons
