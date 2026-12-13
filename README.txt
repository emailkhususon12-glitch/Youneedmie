PANDUAN PASANG APLIKASI "YOU NEED MIE" SEBAGAI APLIKASI SENDIRI (PWA)

ISI FOLDER
- index.html            : aplikasinya
- manifest.webmanifest  : data nama dan ikon aplikasi
- sw.js                 : agar aplikasi bisa dibuka tanpa internet
- icon-*.png, apple-touch-icon.png : ikon aplikasi

LANGKAH 1 - UPLOAD KE INTERNET (pilih salah satu, semua perlu HTTPS)
Layanan ini umumnya punya paket gratis; cek syarat terbarunya di situs masing-masing.

A. Netlify Drop (paling mudah, paling enak dari laptop/PC)
   1. Ekstrak file ZIP ini sehingga jadi satu folder.
   2. Buka https://app.netlify.com/drop dan masuk/daftar.
   3. Tarik (drag) folder tersebut ke halaman itu.
   4. Anda mendapat alamat seperti https://nama-acak.netlify.app

B. GitHub Pages
   1. Buat repositori baru di github.com, lalu upload semua file di folder ini.
   2. Buka Settings > Pages > pilih branch "main" dan folder "/ (root)" > Save.
   3. Alamatnya: https://NAMAANDA.github.io/NAMA-REPO/

C. Cloudflare Pages atau Vercel
   Pilih "upload/deploy folder statis", upload folder ini. Tidak perlu build command.

LANGKAH 2 - PASANG DI HP
Android (Chrome): buka alamat aplikasinya, tap titik tiga, pilih "Instal aplikasi"
   (atau "Tambahkan ke layar utama"). Aplikasi tampil layar penuh tanpa bar alamat.
iPhone (Safari): buka alamatnya, tap tombol Bagikan, pilih "Tambah ke Layar Utama".

SETELAH TERPASANG
- Aplikasi bisa dibuka tanpa internet. Data tersimpan di HP itu.
- Data TIDAK ikut berpindah dari versi lain. Pindahkan lewat Menu > Cadangan data.
- Jika Anda mengganti index.html, ubah angka versi di sw.js (youneedmie-v3 jadi v4, dst).
- Jangan hapus data situs/browser, karena catatan ikut terhapus. Buat cadangan rutin.
