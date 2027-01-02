# Sakuku — Catatan Keuangan Pribadi

Web pencatat keuangan yang cukup diisi dengan kalimat biasa, misalnya:

> beli cilok 5rb

Kategori, jumlah, kantong, tanggal, dan jam langsung tercatat otomatis.

## Fitur

- **Catat dengan kalimat**: satu kalimat bisa berisi beberapa transaksi, paham bahasa santai ("goceng", "1,5jt", "tadi pagi", "kemarin").
- **Tiga jenis transaksi**: pengeluaran, pemasukan, dan pindah antar kantong. Setelah kantong diaktifkan, sumber dana (Cash, GoPay, bank) tidak dipakai lagi.
- **Total saldo** dan saldo kantong (atau saldo per sumber selama kantong belum diaktifkan).
- **Kantong**: uang masuk terkumpul di Simpan/Bayar, kecuali kamu memilih kantong lain. Tombol "Pindahkan sekarang" mengisi modal wajib hari itu secara berurutan, dan jatah persentase bisa dipindah semua, sebagian, atau dibiarkan di Simpan/Bayar. Bensin langsung memotong Simpan/Bayar. Tidak ada yang pindah sebelum tombolnya ditekan.
- **Kantong Cash**: uang masuk bisa dipecah, misalnya Rp200.000 dengan Rp50.000 cash. Pemasukan tetap Rp200.000 dan jatah persentase dihitung dari totalnya, tapi yang dipindah selalu uang di Simpan/Bayar.
- **Tarik uang dan Setor cash** di Beranda memindahkan uang antara kantong dan Cash. Total saldo baru berkurang saat cash dibelanjakan.
- **Kantong minus**: kalau isi kantong kurang, Simpan/Bayar menalangi dan kantongnya jadi minus. Jatah berikutnya mencicil minus itu dan uangnya tetap di Simpan/Bayar sampai lunas.
- **Hari yang belum terisi, ceklis pindah Bank Jago, riwayat pindah, dan target Simpan/Bayar** ada di tab Kantong. Web hanya mencatat, uangnya dipindah sendiri.
- **Pengaturan (⚙️)**: tanggal mulai, modal wajib, persentase, saldo awal, target, serta cadangkan dan pulihkan data. Perubahan aturan hanya berlaku ke depan.
- **Laporan harian, mingguan, dan bulanan**:
  - grafik pemasukan vs pengeluaran per hari (mingguan) dan per pekan (bulanan),
  - tren 6 bulan terakhir,
  - ringkasan otomatis, rincian per kategori, dan tabel angka.
- Ubah atau hapus transaksi, catat manual, dan salin data sebagai CSV.
- Tampilan untuk HP, dengan mode gelap otomatis.

## Cara menjalankan

Semua kode ada di satu file, `index.html`.

- **Sebagai artifact Claude (fitur lengkap)**: Claude membaca kalimat, data tersimpan di akun Claude, dan input suara aktif.
- **Dibuka langsung / GitHub Pages (mode offline)**: data tersimpan di browser (localStorage) dan kalimat dibaca dengan aturan sederhana (nama hari seperti "senin kemarin" belum dipahami). Cocok untuk mencoba, tapi data hanya ada di perangkat itu.

Untuk GitHub Pages: buka **Settings → Pages**, pilih branch `main` dan folder `/ (root)`.
