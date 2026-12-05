# Ruang Lingkup Proyek KantinKita

## Fitur Dalam Lingkup (In-Scope)
1. **Manajemen Transaksi Kasir**: Pencatatan pesanan langsung, perhitungan total otomatis, pemilihan metode pembayaran, dan pembuatan bukti transaksi.
2. **Sistem Preorder Mahasiswa**: Pemesanan menu dengan pilihan slot waktu pengambilan serta pelacakan status pesanan secara real-time.
3. **Pengelolaan Menu & Stok Stan**: Penambahan item menu baru, pembaruan stok harian, dan penguncian otomatis untuk menu yang habis.
4. **Laporan Penjualan Pengelola**: Tampilan ringkasan penjualan harian beserta filter berdasarkan tanggal transaksi.

## Fitur Di Luar Lingkup (Out-of-Scope)
1. **Integrasi Payment Gateway Otomatis**: Pembayaran menggunakan saldo dompet digital atau virtual account otomatis belum disertakan pada rilis pertama.
   - *Alasan Pengecualian*: Integrasi payment gateway pihak ketiga memerlukan proses verifikasi legalitas merchant dan biaya transaksi tambahan yang berada di luar durasi pengembangan rilis pertama, sehingga pencatatan metode pembayaran dilakukan oleh kasir terlebih dahulu.
2. **Layanan Pengantaran ke Gedung Kuliah (Delivery)**: Pemesanan hanya mendukung pengambilan langsung di stan kantin (self-pickup).
   - *Alasan Pengecualian*: Kantin belum memiliki petugas kurir khusus untuk mengantar makanan ke tiap ruang kelas, sehingga fokus rilis pertama diarahkan pada efisiensi pengambilan mandiri di stan.