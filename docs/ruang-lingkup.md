# Ruang Lingkup Proyek KantinKita

Dokumen ini menetapkan batasan fitur yang termasuk dan tidak termasuk pada pengembangan rilis pertama sistem **KantinKita**.

## Fitur di Dalam Lingkup (In-Scope)
Rilis pertama KantinKita mencakup lima kelompok fitur utama berikut:

1. **Autentikasi dan Pencatatan Transaksi Kasir**
   - Kasir dapat masuk ke sistem menggunakan akun terdaftar.
   - Kasir dapat melihat daftar menu, mencatat item transaksi, menerima hasil perhitungan total otomatis, mencatat metode pembayaran (tunai atau nontunai), dan menghasilkan bukti transaksi.
   - Kasir dapat memperbarui status pesanan serta membatalkan pesanan yang memenuhi aturan pembatalan.

2. **Pencarian Menu dan Informasi Harga**
   - Pengguna (mahasiswa dan kasir) dapat melihat daftar menu yang tersedia beserta harganya secara jelas.
   - Pengguna dapat mencari menu tertentu berdasarkan nama menu.

3. **Preorder dan Pemantauan Status Pesanan Mahasiswa**
   - Mahasiswa dapat membuat pesanan *preorder* sebelum jam istirahat dan memilih waktu pengambilan.
   - Mahasiswa dapat memantau status pesanan (*diproses*, *siap diambil*, atau *selesai*) serta melihat riwayat pesanannya.

4. **Pengelolaan Menu dan Validasi Stok oleh Pemilik Stan**
   - Pemilik stan dapat menambah menu baru dan memperbarui jumlah stok menu yang tersedia.
   - Sistem mencegah pemesanan terhadap menu yang stoknya sudah habis.

5. **Laporan Penjualan dan Penanganan Gangguan Koneksi**
   - Pengelola kantin dapat melihat ringkasan laporan penjualan harian dan menyaring laporan berdasarkan tanggal.
   - Sistem menampilkan pesan kesalahan yang jelas apabila koneksi internet terputus.

## Fitur di Luar Lingkup (Out-of-Scope)
Berikut adalah fitur-fitur yang dikecualikan dari rilis pertama KantinKita:

1. **Layanan Pesan-Antar Makanan (Delivery Service)** — Pengantaran pesanan dari kantin ke ruang kelas, gedung fakultas, atau asrama mahasiswa.
2. **Integrasi Payment Gateway Otomatis** — Pemrosesan pemotongan saldo e-wallet atau rekening bank secara otomatis melalui API pihak ketiga.
3. **Program Loyalitas, Poin Reward, dan Voucher Diskon** — Pengumpulan poin transaksi serta kode promo dinamis untuk pelanggan.
4. **Aplikasi Mobile Native Terpisah (Android & iOS)** — Pengembangan aplikasi native khusus di luar antarmuka web responsif.

### Alasan Pengecualian Fitur
- **Layanan Pesan-Antar Makanan (Delivery Service):** Fitur ini dikecualikan pada rilis pertama karena membutuhkan kesiapan operasional tambahan di luar aplikasi, seperti penugasan kurir internal kampus, pelacakan lokasi gedung/ruang kelas secara *real-time*, serta perhitungan biaya antar. Pada rilis awal, tim memprioritaskan penyelesaian masalah antrean melalui alur *preorder* dengan pengambilan langsung (*pickup*) di stan kantin agar sistem dapat segera digunakan secara efektif.
- **Integrasi Payment Gateway Otomatis:** Integrasi langsung ke API penyedia pembayaran pihak ketiga memerlukan proses legalitas merchant, sertifikasi keamanan transaksi, serta biaya administrasi per transaksi. Oleh karena itu, pada rilis pertama kasir cukup mencatat metode pembayaran (tunai atau QRIS statis stan) agar pengembangan tetap ringkas dan tepat waktu.
