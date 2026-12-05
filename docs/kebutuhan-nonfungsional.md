# Kebutuhan Nonfungsional KantinKita

Dokumen ini menetapkan batasan kualitas dan standar kinerja **terukur** yang wajib dipenuhi oleh sistem informasi **KantinKita**.

## 1. Performa dan Waktu Respons (KNF-01)
- **Waktu Muat Menu & Pencarian:** Halaman daftar menu dan hasil pencarian berdasarkan nama harus tampil dalam waktu maksimal **2 detik** pada koneksi jaringan kampus normal (minimal 5 Mbps).
- **Waktu Proses Transaksi:** Perhitungan total transaksi dan penyimpanan data transaksi kasir harus selesai dalam waktu maksimal **1,5 detik** meskipun diakses secara bersamaan oleh hingga **50 pengguna aktif** pada jam istirahat.

## 2. Keamanan dan Kontrol Akses (KNF-02)
- **Otorisasi Berbasis Peran (RBAC):** 100% fitur operasional (pencatatan transaksi kasir, pembaruan stok pemilik stan, dan laporan penjualan pengelola) hanya dapat diakses oleh pengguna yang terautentikasi sesuai hak akses perannya.
- **Perlindungan Kredensial & Sesi:** Kata sandi pengguna wajib disimpan menggunakan algoritma *hashing* satu arah yang aman (misalnya `bcrypt` atau `Argon2`) tanpa teks polos, dan sesi kasir otomatis keluar (*session timeout*) setelah **30 menit** tidak ada aktivitas.

## 3. Ketersediaan Sistem (KNF-03)
- **Uptime Operasional:** Sistem harus memiliki tingkat ketersediaan minimal **99%** selama jam operasional kantin kampus (Senin–Sabtu, pukul **07.00–17.00 WIB**).

## 4. Keandalan dan Integritas Data (KNF-04)
- **Konsistensi Stok:** Pembaruan stok dilakukan secara atomik pada setiap transaksi sehingga **0%** pesanan berhasil dibuat untuk menu dengan stok 0.
- **Penanganan Koneksi Terputus:** Ketika jaringan terputus, sistem menampilkan pemberitahuan yang jelas dalam waktu maksimal **3 detik** dan mencegah pengiriman transaksi ganda (*duplicate submission*).

## 5. Usabilitas dan Kompatibilitas Perangkat (KNF-05)
- **Antarmuka Responsif:** Tampilan aplikasi berfungsi tanpa elemen terpotong pada layar desktop kasir (lebar minimal **1280 px**) maupun layar perangkat seluler mahasiswa (lebar minimal **360 px**).
- **Kemudahan Penggunaan:** Mahasiswa yang baru pertama kali menggunakan sistem harus dapat menyelesaikan satu pesanan *preorder* dalam waktu maksimal **60 detik** tanpa memerlukan pelatihan khusus.
