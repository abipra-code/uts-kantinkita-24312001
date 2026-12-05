# Acceptance Criteria KantinKita

Dokumen ini mendefinisikan *acceptance criteria* (kriteria penerimaan) terverifikasi untuk beberapa GitHub Issue utama pada pengembangan sistem **KantinKita**.

## 1. Issue #3 — Pengguna dapat mencari menu berdasarkan nama
- **Skenario 1 (Pencarian ditemukan):**
  - **Given** pengguna berada pada halaman daftar menu yang memiliki item *Nasi Goreng*, *Nasi Uduk*, dan *Es Teh*.
  - **When** pengguna mengetik kata kunci `"nasi"` pada kolom pencarian.
  - **Then** sistem menampilkan *Nasi Goreng* dan *Nasi Uduk* beserta harga serta status ketersediaannya tanpa membedakan huruf besar atau kecil (*case-insensitive*).
- **Skenario 2 (Pencarian tidak ditemukan):**
  - **Given** pengguna berada pada halaman daftar menu.
  - **When** pengguna mengetik kata kunci menu yang tidak terdaftar di katalog.
  - **Then** sistem menampilkan pesan informatif `"Menu tidak ditemukan"` dan menyediakan opsi untuk mereset pencarian.

## 2. Issue #5 — Kasir dapat mencatat transaksi
- **Skenario 1 (Pencatatan transaksi valid):**
  - **Given** kasir sudah masuk ke sistem (*login*) dan berada pada halaman transaksi.
  - **When** kasir memilih satu atau lebih menu yang stoknya tersedia, menentukan jumlah pesanan, memilih metode pembayaran, lalu menekan tombol simpan transaksi.
  - **Then** sistem menyimpan transaksi baru dengan nomor transaksi unik, menghitung total biaya otomatis (terkait Issue `#6`), mengurangi stok menu sesuai jumlah yang dipesan, dan menampilkan bukti transaksi.
- **Skenario 2 (Input tidak valid):**
  - **Given** kasir berada pada halaman transaksi.
  - **When** kasir mencoba menyimpan transaksi tanpa memilih item menu atau dengan jumlah item `<= 0`.
  - **Then** sistem menolak penyimpanan dan menampilkan pesan validasi yang jelas.

## 3. Issue #9 — Mahasiswa dapat membuat preorder
- **Skenario 1 (Preorder berhasil dibuat):**
  - **Given** mahasiswa sudah masuk ke sistem dan memilih minimal satu menu dengan stok tersedia.
  - **When** mahasiswa menentukan jumlah pesanan, memilih waktu pengambilan yang valid (terkait Issue `#10`), lalu mengonfirmasi *preorder*.
  - **Then** sistem membuat pesanan *preorder* baru dengan kode pesanan unik, menetapkan status awal `"Menunggu Diproses"`, dan menampilkannya pada daftar pesanan mahasiswa.
- **Skenario 2 (Jumlah melebihi stok):**
  - **Given** mahasiswa memilih menu dengan sisa stok `2`.
  - **When** mahasiswa memasukkan jumlah pesanan `3` dan mencoba mengirim *preorder*.
  - **Then** sistem mencegah pembuatan pesanan dan menampilkan peringatan bahwa jumlah pesanan melebihi stok tersedia.

## 4. Issue #11 — Mahasiswa dapat melihat status pesanan
- **Skenario 1 (Menampilkan status terkini):**
  - **Given** mahasiswa telah memiliki pesanan *preorder* aktif.
  - **When** mahasiswa membuka halaman detail atau daftar pesanannya.
  - **Then** sistem menampilkan kode pesanan, daftar item, waktu pengambilan, dan status terkini (`Menunggu Diproses`, `Sedang Diproses`, `Siap Diambil`, atau `Selesai`).
- **Skenario 2 (Sinkronisasi pembaruan dari kasir):**
  - **Given** kasir mengubah status pesanan mahasiswa dari `"Sedang Diproses"` menjadi `"Siap Diambil"` (terkait Issue `#12`).
  - **When** mahasiswa memuat ulang atau membuka halaman status pesanan.
  - **Then** status yang ditampilkan telah berubah menjadi `"Siap Diambil"` beserta waktu pembaruan terakhir.

## 5. Issue #15 — Menu habis tidak dapat dipesan
- **Skenario 1 (Penandaan menu habis pada katalog):**
  - **Given** pemilik stan memperbarui stok suatu menu menjadi `0` atau stok habis akibat transaksi sebelumnya.
  - **When** mahasiswa atau kasir melihat daftar menu.
  - **Then** menu tersebut ditandai dengan label `"Habis"` dan tombol tambah ke keranjang/pesanan dalam kondisi nonaktif (*disabled*).
- **Skenario 2 (Validasi pada sisi server saat pengiriman pesanan):**
  - **Given** pengguna masih membuka halaman menu saat stok terakhir baru saja dibeli pengguna lain hingga menjadi `0`.
  - **When** pengguna mengirimkan pesanan untuk menu tersebut.
  - **Then** sistem menolak pesanan dan menampilkan pesan bahwa stok menu sudah habis tanpa mencatat transaksi.

## 6. Issue #16 — Pengelola dapat melihat laporan penjualan harian
- **Skenario 1 (Menampilkan ringkasan hari ini):**
  - **Given** pengelola kantin telah masuk ke sistem dan terdapat beberapa transaksi selesai pada hari berjalan.
  - **When** pengelola membuka menu *Laporan Penjualan Harian*.
  - **Then** sistem menampilkan total pemasukan harian, jumlah transaksi selesai, rincian per metode pembayaran, dan daftar transaksi hari tersebut secara akurat (tidak termasuk transaksi yang dibatalkan).
- **Skenario 2 (Belum ada transaksi pada hari berjalan):**
  - **Given** belum ada transaksi tercatat pada hari tersebut.
  - **When** pengelola membuka *Laporan Penjualan Harian*.
  - **Then** sistem menampilkan total pemasukan `Rp0`, jumlah transaksi `0`, serta keterangan bahwa belum ada penjualan hari ini.
