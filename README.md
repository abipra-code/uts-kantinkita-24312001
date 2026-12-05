# KantinKita

Repositori dokumentasi dan manajemen kebutuhan proyek sistem informasi **KantinKita**.

## Tujuan Singkat
KantinKita adalah aplikasi manajemen kantin kampus yang dirancang untuk membantu kasir mencatat transaksi secara cepat, memudahkan mahasiswa memesan makanan melalui fitur preorder, membantu pemilik stan mengelola stok menu, serta memudahkan pengelola memantau laporan penjualan harian.

## Masalah Pengguna yang Ingin Diselesaikan
- **Antrean panjang saat jam istirahat:** Mahasiswa sering kehabisan waktu karena harus mengantre lama untuk memesan dan membayar makanan.
- **Pencatatan transaksi manual:** Kasir rentan mengalami kesalahan hitung total belanja dan kesulitan merekap metode pembayaran.
- **Ketidakpastian stok menu:** Mahasiswa kerap memesan menu yang ternyata sudah habis karena pemilik stan belum memiliki pencatatan stok real-time.
- **Rekap penjualan lambat:** Pengelola kantin kesulitan memantau performa penjualan harian dan menyaring laporan berdasarkan periode tertentu.

## Ruang Lingkup Proyek (Rilis Pertama)
- Pencatatan transaksi dan perhitungan total otomatis oleh kasir.
- Pemesanan makanan (preorder), pemilihan waktu pengambilan, dan pemantauan status pesanan oleh mahasiswa.
- Pengelolaan daftar menu dan pembaruan stok oleh pemilik stan.
- Pembuatan dan penyaringan laporan penjualan harian oleh pengelola.
- Penyusunan dokumentasi proyek yang terstruktur di repositori GitHub.

## Daftar Berkas di Repositori
- `README.md` — Ringkasan proyek, ruang lingkup, dan panduan repositori.
- `docs/visi-produk.md` — Visi produk dan target pengguna KantinKita.
- `docs/ruang-lingkup.md` — Batasan fitur di dalam dan di luar ruang lingkup proyek.
- `docs/pengguna.md` — Profil dan peran pengguna sistem.
- `docs/kebutuhan-fungsional.md` — Daftar kebutuhan fungsional utama sistem.
- `docs/kebutuhan-nonfungsional.md` — Daftar kebutuhan nonfungsional terukur (performa, keamanan, dll.).
- `docs/user-stories.md` — Daftar user story yang terhubung ke GitHub Issue beserta prioritasnya.
- `docs/acceptance-criteria.md` — Kriteria penerimaan untuk fitur-fitur utama.

## Cara Menggunakan Repositori

### 1. Mengkloning Repositori ke Komputer Lokal
Jalankan perintah berikut pada terminal atau Git Bash:
```bash
git clone https://github.com/abipra-code/uts-kantinkita-24312001.git
cd uts-kantinkita-24312001
```

### 2. Membaca dan Menelusuri Dokumentasi
- Seluruh dokumen perencanaan dan spesifikasi kebutuhan tersimpan di dalam folder `docs/` dalam format Markdown (`.md`).
- Dokumen dapat dibaca langsung melalui halaman GitHub maupun editor lokal (seperti Visual Studio Code) menggunakan fitur *Markdown Preview*.
- Referensi nomor Issue (misalnya `#1`, `#3`, `#9`) di dalam `docs/kebutuhan-fungsional.md`, `docs/user-stories.md`, dan `docs/acceptance-criteria.md` terhubung langsung ke tab **Issues** di repositori GitHub.

### 3. Alur Pembaruan Dokumentasi dengan Git
Jika ingin melakukan perubahan atau penambahan dokumen:
1. Pastikan cabang lokal sudah sinkron dengan repositori utama:
   ```bash
   git pull origin main
   ```
2. Lakukan perubahan pada berkas terkait, lalu periksa status perubahan:
   ```bash
   git status
   ```
3. Tambahkan berkas yang diubah dan buat *commit* dengan pesan deskriptif:
   ```bash
   git add <nama-berkas>
   git commit -m "docs: deskripsi singkat perubahan"
   ```
4. Kirim perubahan ke repositori GitHub:
   ```bash
   git push origin main
   ```

### 4. Catatan Keamanan
Jangan pernah menyimpan kredensial, token akses, kata sandi, API key, atau data pribadi sensitif di dalam repositori publik ini.
