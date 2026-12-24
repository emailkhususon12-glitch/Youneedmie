
CARA MEMPERBARUI APLIKASI (SETELAH ADA VERSI BARU)
1. Ekstrak ZIP versi baru. Upload SEMUA file ke repositori GitHub dan timpa yang lama
   (pastikan index.html dan sw.js ada di halaman utama repositori, bukan di dalam folder lain).
2. Pastikan angka versi di sw.js sudah naik dibanding yang lama (misal youneedmie-v12 jadi v13).
   Kalau angkanya sama dengan yang lama, HP menganggap tidak ada pembaruan.
3. Tunggu 1-2 menit sampai GitHub Pages selesai (lihat tab Actions, tanda centang hijau).
4. Di HP: buka aplikasinya (harus ada internet). Beberapa detik kemudian muncul tombol
   "Versi baru tersedia" di bagian atas. Tap tombol itu. Atau: tutup aplikasi sepenuhnya
   dari daftar aplikasi terbaru, lalu buka lagi.
5. Cek versi: Menu > Versi aplikasi. Tap "Cek pembaruan" untuk memeriksa manual.

Cek cepat apakah GitHub sudah berisi versi baru: buka https://ALAMATANDA/sw.js di browser
dan lihat angka versinya.

BERHASIL DIUPDATE TAPI MASIH TAMPILAN LAMA?
- Buat cadangan dulu (Menu > Cadangan data).
- Buka alamat aplikasinya di Chrome biasa (bukan dari ikon), tarik layar ke bawah untuk refresh,
  lalu tutup semua tab dan buka ulang aplikasi dari ikon.
- Jangan menghapus data situs kalau belum membuat cadangan, karena catatan ikut terhapus.

JIKA CHROME BILANG "APLIKASI INI TIDAK DAPAT DIINSTAL"
Buka alamat berikut di Chrome (ganti ALAMATANDA dengan alamat aplikasi Anda). Semuanya harus tampil, bukan "404":
   ALAMATANDA/manifest.webmanifest
   ALAMATANDA/icon-192.png
   ALAMATANDA/icon-512.png
   ALAMATANDA/sw.js
Yang menampilkan 404 berarti file itu belum terupload ke halaman utama (root) repositori.
Pastikan juga index.html berisi baris: <link rel="manifest" href="manifest.webmanifest">

EKSPOR KE EXCEL
Buka tab Riwayat (masukkan PIN pemilik), pilih periode atau tanggal, lalu tap "Ekspor ke Excel".
File .xlsx tersimpan di folder Download HP dan berisi 6 lembar: Ringkasan, Harian, Transaksi,
Rincian Item, Terlaris, dan Stok. Bisa dibuka di Excel atau Google Sheets. Simpan salinannya
di Google Drive atau kirim ke email Anda sendiri sebagai cadangan.

MODAL AWAL (UANG KEMBALIAN)
Di tab Catat pilih "💼 Modal", isi jumlah uang tunai yang dibawa saat buka, lalu Simpan Modal.
Modal tidak dihitung sebagai pemasukan atau laba, tapi ikut dalam perkiraan uang tunai di laci
(Laporan) dan file Excel.

SETORAN / AMBIL UANG
Di tab Catat pilih "💸 Setor" (butuh PIN pemilik), isi jumlah uang tunai yang diambil dari laci.
Setoran bukan pengeluaran dan tidak mengurangi laba, tapi mengurangi perkiraan uang tunai di laci.
