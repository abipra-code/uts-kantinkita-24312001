# User Stories KantinKita

Dokumen ini berisi daftar *user story* utama untuk pengembangan rilis pertama sistem **KantinKita** yang terhubung langsung dengan GitHub Issue beserta tingkat prioritas pengerjaannya.

## Keterangan Prioritas
- **Tinggi (`kk-prioritas-tinggi`):** Kebutuhan inti operasional yang wajib tersedia pada tahap awal rilis pertama.
- **Sedang (`kk-prioritas-sedang`):** Kebutuhan pendukung yang melengkapi pengalaman pengguna setelah alur inti berjalan.

## US-01: Autentikasi Kasir
- **Cerita Pengguna:** Sebagai **kasir**, saya ingin masuk ke sistem menggunakan akun terdaftar, agar hanya petugas berwenang yang dapat mengakses fitur pencatatan transaksi.
- **Referensi Issue:** `#1` (Kasir dapat masuk ke sistem)
- **Prioritas:** Tinggi (`kk-prioritas-tinggi`)

## US-02: Pencarian Menu Berdasarkan Nama
- **Cerita Pengguna:** Sebagai **pengguna (mahasiswa atau kasir)**, saya ingin mencari menu berdasarkan nama, agar dapat menemukan makanan atau minuman tertentu dengan cepat tanpa menggulir seluruh daftar menu.
- **Referensi Issue:** `#3` (Pengguna dapat mencari menu berdasarkan nama)
- **Prioritas:** Sedang (`kk-prioritas-sedang`)

## US-03: Pencatatan Transaksi dan Perhitungan Total Otomatis
- **Cerita Pengguna:** Sebagai **kasir**, saya ingin mencatat item dan jumlah pesanan pembeli dengan perhitungan total transaksi otomatis, agar proses pembayaran lebih cepat dan bebas dari kesalahan hitung manual.
- **Referensi Issue:** `#5` (Kasir dapat mencatat transaksi), `#6` (Sistem menghitung total transaksi)
- **Prioritas:** Tinggi (`kk-prioritas-tinggi`)

## US-04: Pembuatan Preorder oleh Mahasiswa
- **Cerita Pengguna:** Sebagai **mahasiswa**, saya ingin membuat pesanan *preorder* sebelum jam istirahat, agar makanan sudah disiapkan lebih awal dan mengurangi waktu antre di kantin.
- **Referensi Issue:** `#9` (Mahasiswa dapat membuat preorder)
- **Prioritas:** Tinggi (`kk-prioritas-tinggi`)

## US-05: Pemilihan Waktu Pengambilan Pesanan
- **Cerita Pengguna:** Sebagai **mahasiswa**, saya ingin memilih waktu pengambilan saat membuat *preorder*, agar stan kantin dapat menyiapkan makanan tepat waktu sesuai jadwal istirahat saya.
- **Referensi Issue:** `#10` (Mahasiswa dapat memilih waktu pengambilan)
- **Prioritas:** Sedang (`kk-prioritas-sedang`)

## US-06: Pemantauan dan Pembaruan Status Pesanan
- **Cerita Pengguna:** Sebagai **mahasiswa**, saya ingin melihat status pesanan saya secara berkala dan sebagai **kasir**, saya ingin memperbarui status pesanan tersebut, agar pembeli mengetahui apakah pesanannya masih diproses atau sudah siap diambil.
- **Referensi Issue:** `#11` (Mahasiswa dapat melihat status pesanan), `#12` (Kasir dapat memperbarui status pesanan)
- **Prioritas:** Tinggi (`kk-prioritas-tinggi`)

## US-07: Pembaruan Stok dan Validasi Menu Habis
- **Cerita Pengguna:** Sebagai **pemilik stan**, saya ingin memperbarui jumlah stok menu dan memastikan menu yang habis tidak dapat dipesan, agar ketersediaan menu di sistem selalu sesuai dengan kondisi dapur dan tidak ada pesanan gagal.
- **Referensi Issue:** `#14` (Pemilik stan dapat memperbarui stok), `#15` (Menu habis tidak dapat dipesan)
- **Prioritas:** Tinggi (`kk-prioritas-tinggi`)

## US-08: Laporan Penjualan Harian dan Penyaringan Tanggal
- **Cerita Pengguna:** Sebagai **pengelola kantin**, saya ingin melihat laporan penjualan harian dan menyaring laporan berdasarkan tanggal tertentu, agar dapat memantau pemasukan serta melakukan evaluasi operasional dengan cepat.
- **Referensi Issue:** `#16` (Pengelola dapat melihat laporan penjualan harian), `#17` (Pengelola dapat menyaring laporan berdasarkan tanggal)
- **Prioritas:** Sedang (`kk-prioritas-sedang`)
