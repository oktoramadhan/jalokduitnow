# Dokumentasi Data dan Sistem JalokDuitNow

## 1. Pendahuluan

Bagian Data dan Sistem pada aplikasi JalokDuitNow bertanggung jawab dalam pengelolaan data aplikasi, penyimpanan otomatis, pencadangan data, pemulihan data, serta pembuatan laporan dan ekspor transaksi.

Dokumentasi ini menjelaskan beberapa komponen yang mendukung proses tersebut, yaitu AutoSaveService, AutoBackupService, RestoreService, FileSwapper, CsvExporter, dan DonorReportGenerator.

## 2. AutoSaveService

`AutoSaveService` merupakan komponen yang menangani penyimpanan data secara otomatis di latar belakang.

Fungsi utamanya:
- Menampung snapshot data terbaru yang akan disimpan.
- Menggabungkan permintaan penyimpanan yang datang dalam waktu berdekatan agar tidak melakukan penulisan berulang kali.
- Menjalankan proses penyimpanan menggunakan background thread.
- Menyediakan fungsi `flush()` untuk menyelesaikan penyimpanan data yang masih tertunda.
- Menyediakan fungsi `shutdown()` untuk menyelesaikan penyimpanan sebelum layanan dihentikan.

Komponen ini juga menggunakan mekanisme penguncian agar proses penyimpanan tidak berjalan bersamaan dengan proses pemulihan data.

## 3. AutoBackupService

`AutoBackupService` digunakan untuk membuat dan mengelola cadangan data aplikasi.

Fungsi utamanya:
- Membuat backup otomatis secara berkala, dengan pemeriksaan agar backup otomatis tidak dibuat lebih dari sekali dalam satu hari.
- Menyimpan maksimal lima backup otomatis terbaru.
- Menampilkan daftar backup berdasarkan urutan waktu terbaru.
- Memisahkan backup otomatis dan safety backup.
- Mempertahankan safety backup agar tidak ikut terhapus ketika backup otomatis lama dibersihkan.

Dengan adanya komponen ini, data aplikasi memiliki cadangan yang dapat digunakan ketika diperlukan.

## 4. RestoreService

`RestoreService` bertanggung jawab dalam proses pemulihan data dari file backup.

Prosesnya dibagi menjadi dua tahap:

1. **Prepare**: membaca file backup, memeriksa validitasnya, dan menyiapkan informasi data yang akan dipulihkan.
2. **Apply**: menerapkan data dari backup ke dalam aplikasi.

Sebelum data lama diganti, sistem membuat safety backup terlebih dahulu. Jika proses pemulihan mengalami kegagalan, sistem menyediakan mekanisme rollback untuk mengembalikan file sebelumnya.

Komponen ini juga melakukan pemuatan ulang data aplikasi setelah proses pemulihan selesai.

## 5. FileSwapper

`FileSwapper` merupakan komponen yang membantu proses penggantian file secara aman.

Cara kerjanya:
- Menyiapkan file sementara yang berisi data baru.
- Memindahkan file lama ke file cadangan sementara untuk rollback.
- Memindahkan file baru ke lokasi tujuan.
- Mengembalikan file lama apabila proses penggantian mengalami kegagalan.
- Menghapus file rollback ketika proses penggantian telah berhasil dikonfirmasi.

Komponen ini membantu menjaga agar proses penggantian data tidak meninggalkan kondisi file yang tidak konsisten ketika terjadi kesalahan.

## 6. CsvExporter

`CsvExporter` digunakan untuk mengekspor data transaksi ke dalam format CSV.

Fitur yang tersedia:
- Menyertakan kolom tanggal, tipe transaksi, kategori, dan jumlah.
- Menyertakan kolom tambahan yang dibuat pengguna.
- Mengurutkan transaksi berdasarkan tanggal dan waktu pembuatan.
- Mendukung pemisah koma maupun titik koma.
- Menangani karakter khusus seperti koma, tanda kutip, dan baris baru.
- Menggunakan format baris baru CRLF.
- Menetralisasi teks tertentu yang berpotensi dianggap sebagai rumus oleh aplikasi spreadsheet.

Hasil ekspor dapat digunakan untuk melihat dan mengolah data transaksi melalui aplikasi spreadsheet.

## 7. DonorReportGenerator

`DonorReportGenerator` merupakan komponen yang bertugas menghasilkan laporan keuangan berdasarkan kategori transaksi donor.

Informasi yang dihitung meliputi:
- **Total penerimaan**: jumlah transaksi positif yang masuk dalam kategori donor.
- **Total pengeluaran**: jumlah pengeluaran yang tidak termasuk kategori tabungan.
- **Total tabungan**: jumlah pengeluaran yang masuk dalam kategori tabungan.
- **Sisa dana**: hasil pengurangan penerimaan dengan pengeluaran dan tabungan.

Komponen ini kemudian menyusun informasi tersebut menjadi laporan yang berisi ringkasan, periode laporan, tanggal, dan catatan tambahan apabila belum terdapat penerimaan.

## 8. Hubungan Antar Komponen

Keenam komponen tersebut memiliki tugas yang saling mendukung dalam pengelolaan data aplikasi.

- `AutoSaveService` menangani penyimpanan data terbaru.
- `AutoBackupService` menyediakan cadangan data otomatis.
- `RestoreService` mengatur proses pemulihan data.
- `FileSwapper` membantu mengganti file selama pemulihan.
- `CsvExporter` menyediakan fitur ekspor transaksi.
- `DonorReportGenerator` menghasilkan laporan berdasarkan data transaksi.

Dengan pembagian tanggung jawab tersebut, pengelolaan data aplikasi menjadi lebih terstruktur dan proses penyimpanan maupun pemulihan data memiliki mekanisme pengamanan.

## 9. Kesimpulan

Bagian Data dan Sistem JalokDuitNow mendukung pengelolaan data melalui mekanisme penyimpanan otomatis, pencadangan, pemulihan, ekspor transaksi, dan pembuatan laporan. Setiap komponen memiliki tanggung jawab masing-masing sehingga proses pengelolaan data dapat dilakukan secara lebih teratur dan aman.