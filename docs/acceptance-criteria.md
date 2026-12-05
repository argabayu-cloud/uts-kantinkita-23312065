# Acceptance Criteria KantinKita

## 1. Issue #5 — Kasir dapat mencatat transaksi
- **Given** kasir sudah masuk ke halaman kasir dan daftar menu tersedia,
- **When** kasir memilih satu atau beberapa item menu beserta jumlah porsinya lalu menekan tombol simpan transaksi,
- **Then** sistem menyimpan detail transaksi ke database dan mengurangi stok menu terkait sesuai jumlah pembelian.

## 2. Issue #9 — Mahasiswa dapat membuat preorder
- **Given** mahasiswa berada di halaman katalog menu dengan status stok tersedia,
- **When** mahasiswa memilih menu, menentukan jumlah porsi, dan mengonfirmasi pengiriman preorder,
- **Then** pesanan tercatat dengan status awal "Menunggu" dan muncul pada daftar antrean pesanan kasir.

## 3. Issue #15 — Menu habis tidak dapat dipesan
- **Given** pemilik stan memperbarui stok suatu menu menjadi `0`,
- **When** mahasiswa atau kasir membuka daftar menu atau mencoba membuat pesanan baru,
- **Then** item menu tersebut menampilkan status "Habis" dan tombol pemesanan tidak dapat diklik.

## 4. Issue #17 — Pengelola dapat menyaring laporan berdasarkan tanggal
- **Given** pengelola membuka halaman laporan penjualan yang memuat data transaksi lintas tanggal,
- **When** pengelola memilih tanggal tertentu pada filter tanggal,
- **Then** sistem hanya menampilkan daftar transaksi dan total omzet yang terjadi pada tanggal yang dipilih tersebut.