# Banyu: Panduan Penggunaan

Banyu adalah kios isi ulang air minum (layar tablet) beserta dashboard untuk admin. Pelanggan masuk dengan **nomor HP**,
memilih volume dan suhu air, membayar lewat **Xendit** (mode uji, tanpa uang sungguhan), lalu air dituang.
Setiap pembelian disimpan di **MongoDB**. Mesin pengisi air **disimulasikan**, jadi tidak perlu alat.

Panduan ini hanya tentang cara memakai. Catatan teknis ada di `docs/CATATAN-TEKNIS.md`.

## 1. Yang dibutuhkan
- **Node.js 18 atau lebih baru** (pilih versi LTS): https://nodejs.org. Cek dengan `node -v`.
- Akun **MongoDB Atlas** gratis: https://www.mongodb.com/cloud/atlas
- *(Opsional)* akun **Xendit** untuk mencoba payment gateway yang asli. Tanpa akun ini, aplikasi memakai halaman pembayaran demo.

## 2. Siapkan database (MongoDB Atlas)
1. Buat cluster **gratis (M0)**, region bebas.
2. Menu **Database Access** > Add New Database User. Isi username dan password yang hanya terdiri dari
   **huruf dan angka** (simbol seperti `@` atau `#` membuat koneksi gagal). Pilih peran "Read and write to any database".
3. Menu **Network Access** > Add IP Address > **Allow Access From Anywhere** (0.0.0.0/0).
4. Menu **Database** > **Connect** > **Drivers**, lalu salin connection string. Bentuknya:

       mongodb+srv://namauser:<db_password>@cluster0.xxxxx.mongodb.net/?retryWrites=true&w=majority

   Ganti `<db_password>` dengan password Anda, **termasuk tanda `<` dan `>`**.

## 3. Pengaturan
Salin `settings.env.example` menjadi `settings.env`, lalu buka dengan Notepad dan isi:

    MONGODB_URI=mongodb+srv://namauser:PasswordAnda@cluster0.xxxxx.mongodb.net/?retryWrites=true&w=majority
    ADMIN_KEYWORDS=kata-sandi-dashboard-pilihan-anda

Tanpa tanda kutip dan tanpa spasi di sekitar `=`. `ADMIN_KEYWORDS` adalah kata sandi untuk masuk ke dashboard.
Jangan bagikan `settings.env` kepada siapa pun.

**Xendit (opsional).** Daftar di https://dashboard.xendit.co, ubah ke mode **TEST**, buka Settings > API Keys, buat
**secret key** dengan izin **Money-In = WRITE**, lalu tempel (diawali `xnd_development_`) setelah `XENDIT_SECRET_KEY=`.
Mode TEST tidak memakai uang sungguhan.

## 4. Menjalankan
Buka Command Prompt di folder proyek ini, lalu jalankan:

    npm install
    node server.js

Baris pertama harus berbunyi `MONGODB: connected to database "banyu"`. Biarkan jendela ini tetap terbuka selama aplikasi dipakai
(tekan Ctrl+C untuk berhenti).

- Kios (layar pelanggan): http://localhost:3000
- Dashboard admin: http://localhost:3000/dashboard.html

## 5. Cara memakai kios (pelanggan)
1. **Masuk**: ketik nomor HP (contoh `081234567890`), lalu tekan **Masuk**. Tidak perlu kata sandi.
2. **Pilih volume**: 300 ml, 600 ml, atau 900 ml.
3. **Pilih suhu**: suhu ruang atau dingin. Pilihan dingin dinonaktifkan sementara jika tangki dingin sedang habis.
4. **Bayar**:
   - Dengan Xendit: layar pindah ke halaman pembayaran Xendit. Di mode TEST, simulasikan pembayaran di halaman itu,
     lalu Anda otomatis kembali ke kios.
   - Tanpa Xendit (mode demo): tekan tombol **(DEMO) Tandai pembayaran berhasil**.
5. **Isi air**: tekan tombol mulai dan tunggu sampai selesai. Tombol stop menjeda; pilih **Ya, lanjutkan** untuk meneruskan
   atau **Tidak** untuk menghentikan.
6. **Selesai**: layar kembali ke halaman masuk supaya pelanggan berikutnya masuk dengan nomornya sendiri.
   Sesi juga berakhir otomatis jika layar tidak disentuh selama 2 menit. Tombol **Keluar** juga tersedia.

Tombol **Air habis? Laporkan** di sisi kiri mengirim peringatan ke dashboard.

> Catatan: untuk demo ini, masuk hanya memakai nomor HP tanpa kode OTP. Nomor dipakai untuk mencatat siapa yang membeli,
> belum untuk membuktikan siapa pemiliknya.

## 6. Dashboard admin
Buka http://localhost:3000/dashboard.html dan masuk dengan nilai `ADMIN_KEYWORDS`. kalau dashboard langsung tidak bisa, coba http://localhost:3000/login.html
- Ringkasan hari ini: jumlah pesanan, pendapatan, volume air.
- Tabel **Orders** dengan kolom **Member** (nomor HP disamarkan, misalnya `0812****890`) dan status tiap pesanan.
  Status **Paid, no water** berarti sudah dibayar tetapi air belum keluar (calon pengembalian dana).
- **Add sample data** mengisi dashboard dengan pesanan contoh, **Clear sample data** menghapus hanya data contoh tersebut.
- **Download CSV** mengekspor semua pesanan untuk Excel (di file ini nomor HP ditulis lengkap).

## 7. Melihat data di MongoDB
Di Atlas buka **Database** > **Browse Collections** > database `banyu`:
- `orders`: satu dokumen per pembelian (volume, suhu, harga, status, ml terisi, nomor member, ID pembayaran Xendit).
- `members`: satu dokumen per nomor HP (waktu daftar, login terakhir, jumlah login).
- `alerts`: peringatan air habis.
- `meta`: penghitung nomor pesanan dan pengaturan air dingin.

## 8. Menjalankan online (Railway)
1. Unggah proyek ke GitHub (`settings.env` tidak ikut terunggah karena ada di `.gitignore`).
2. Di Railway: **New Project** > **Deploy from GitHub repo** > pilih repo ini.
3. Tab **Variables**, tambahkan: `MONGODB_URI`, `ADMIN_KEYWORDS`, `SESSION_SECRET` (teks acak panjang), dan jika perlu
   `XENDIT_SECRET_KEY`. Jangan isi `ESP32_BASE_URL`, karena mesin tidak terjangkau dari internet dan pengisian disimulasikan.
4. **Settings** > **Networking** > **Generate Domain**, lalu buka alamat yang diberikan.
5. Pastikan Atlas > Network Access mengizinkan 0.0.0.0/0.

## 9. Masalah umum
| Pesan | Arti dan solusi |
|---|---|
| `MONGODB_URI is empty` | `settings.env` belum diisi atau belum disimpan. Jalankan ulang setelah mengubahnya. |
| `bad auth` / `Authentication failed` | Username atau password database salah. Pakai user dari Database Access (bukan login Atlas) dan pastikan tanda `<` `>` sudah dihapus. |
| `querySrv EREFUSED` / `ENOTFOUND` | Jaringan memblokir pencarian DNS database. Hapus tanda `#` di depan `MONGODB_DNS=...` pada `settings.env`, atau coba jaringan lain. |
| `timed out` / `ReplicaSetNoPrimary` | IP belum diizinkan di Atlas > Network Access, atau cluster sedang dijeda (Resume di Atlas). |
| `the "mongodb" package is not installed` | Jalankan `npm install` di folder proyek. |
| `EADDRINUSE` | Port 3000 sudah dipakai. Jalankan `set PORT=3001` lalu `node server.js` (Mac/Linux: `PORT=3001 node server.js`). |
| Layar kios menampilkan "mesin sedang tidak tersedia" | Database sedang tidak terhubung. Kios pulih sendiri setelah koneksi kembali. |
| Tidak bisa masuk dashboard | Pakai nilai `ADMIN_KEYWORDS` dari `settings.env` (jalankan ulang setelah mengubahnya). |
| "Nomor HP tidak valid" | Pakai nomor seluler Indonesia, misalnya `081234567890` atau `+6281234567890`. |
