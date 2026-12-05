# Kebutuhan Fungsional KantinKita

Dokumen ini merinci daftar kebutuhan fungsional utama sistem **KantinKita** untuk rilis pertama beserta keterkaitannya dengan GitHub Issue pada repositori proyek.

| ID | Kebutuhan Fungsional | Aktor | Referensi Issue |
|---|---|---|---|
| **KF-01** | **Autentikasi Kasir:** Sistem harus menyediakan halaman masuk (*login*) menggunakan akun kasir terdaftar agar hanya petugas berwenang yang dapat mengakses fitur kasir. | Kasir | #1 |
| **KF-02** | **Katalog dan Pencarian Menu:** Sistem harus menampilkan daftar menu makanan dan minuman beserta harga serta status ketersediaannya, dan memungkinkan pencarian menu berdasarkan nama. | Mahasiswa, Kasir | #2, #3, #4 |
| **KF-03** | **Pencatatan Transaksi dan Total Otomatis:** Sistem harus memungkinkan kasir mencatat item dan jumlah pesanan pembeli serta menghitung total biaya transaksi secara otomatis berdasarkan harga satuan dan kuantitas. | Kasir | #5, #6 |
| **KF-04** | **Metode Pembayaran dan Bukti Transaksi:** Sistem harus memungkinkan kasir mencatat metode pembayaran yang digunakan (misalnya tunai atau QRIS) dan menghasilkan bukti atau struk transaksi setelah pembayaran selesai. | Kasir | #7, #8 |
| **KF-05** | **Pembuatan Preorder dan Waktu Pengambilan:** Sistem harus memungkinkan mahasiswa membuat pesanan *preorder* sebelum jam istirahat serta memilih waktu pengambilan pesanan. | Mahasiswa | #9, #10 |
| **KF-06** | **Pemantauan dan Pembaruan Status Pesanan:** Sistem harus menampilkan status pesanan (*diproses*, *siap diambil*, *selesai*) kepada mahasiswa dan memungkinkan kasir memperbarui status pesanan secara berkala. | Mahasiswa, Kasir | #11, #12 |
| **KF-07** | **Pengelolaan Menu dan Validasi Stok:** Sistem harus memungkinkan pemilik stan menambah menu baru dan memperbarui jumlah stok, serta secara otomatis mencegah pemesanan pada menu yang stoknya bernilai nol (habis). | Pemilik Stan, Mahasiswa, Kasir | #13, #14, #15 |
| **KF-08** | **Laporan Penjualan Harian dan Filter Tanggal:** Sistem harus menyajikan ringkasan laporan penjualan harian (total pemasukan dan jumlah transaksi) serta menyediakan filter laporan berdasarkan tanggal atau rentang tanggal. | Pengelola Kantin | #16, #17 |
| **KF-09** | **Pembatalan Pesanan dan Riwayat Transaksi:** Sistem harus memungkinkan kasir membatalkan pesanan yang memenuhi aturan pembatalan, serta menyediakan daftar riwayat transaksi atau pesanan bagi pengguna. | Kasir, Mahasiswa | #18, #19 |
| **KF-10** | **Notifikasi Gangguan Koneksi:** Sistem harus menampilkan pesan kesalahan yang jelas dan mudah dipahami apabila koneksi internet pengguna terputus untuk mencegah pengiriman transaksi ganda. | Semua Pengguna | #20 |
