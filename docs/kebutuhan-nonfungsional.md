# Kebutuhan Nonfungsional KantinKita

1. **KNF-01 (Kinerja & Waktu Respons)**: Pencarian menu dan perhitungan total transaksi pada layar kasir harus memberikan respons dalam waktu maksimal **2 detik** pada kondisi koneksi normal.
2. **KNF-02 (Ketersediaan Layanan)**: Sistem harus memiliki tingkat ketersediaan (uptime) minimal **99%** selama jam operasional kantin kampus (pukul 07.00 – 17.00 WIB).
3. **KNF-03 (Keamanan Akses)**: Akses ke fitur pencatatan transaksi, pembatalan pesanan, dan laporan penjualan wajib dilindungi mekanisme autentikasi berbasis peran (Role-Based Access Control) serta bebas dari eksposur kredensial di sisi klien.
4. **KNF-04 (Ketahanan Jaringan / Reliability)**: Jika koneksi internet terputus, sistem wajib menampilkan pesan peringatan dalam waktu kurang dari **3 detik** dan mencegah pengiriman transaksi ganda.