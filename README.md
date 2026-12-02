# PPDB SMK Nusantara Digital (Pendaftaran Siswa Baru dengan PHP)

Aplikasi pendaftaran siswa baru dengan **PHP + PDO + database**. Ada formulir pendaftaran, daftar pendaftar (cari, filter jurusan, paginasi), halaman detail, edit, dan konfirmasi hapus. Nama sekolah dan semua data contoh bersifat fiktif.

## Struktur folder

```
pendaftaran-siswa-baru/
├── public/                  # file yang dibuka browser (document root)
│   ├── index.html           # HALAMAN UTAMA (beranda)
│   └── assets/              # css, js, favicon
├── api/index.php            # router: semua halaman PHP lewat sini
├── app/
│   ├── bootstrap.php        # konfigurasi, CSRF, validasi
│   ├── database.php         # koneksi PDO dan query CRUD
│   ├── layout.php           # navbar dan footer bersama
│   └── form.php             # form tambah dan edit
├── pages/                   # satu file per halaman
│   ├── pendaftar.php  daftar.php  proses-daftar.php
│   ├── detail.php  edit.php  proses-edit.php  hapus.php
│   ├── proses-contoh.php  panduan.php  statistik.php
├── database/mysql.sql       # skema MySQL (opsional)
├── storage/                 # database SQLite lokal (otomatis dibuat)
├── router.php               # untuk menjalankan di komputer sendiri
├── vercel.json              # pengaturan deploy Vercel
└── .env.example             # contoh pengaturan
```

## Menjalankan di komputer

Butuh PHP 8.1 atau lebih baru (bisa lewat XAMPP). Tidak ada Composer dan tidak ada proses build.

```
cd pendaftaran-siswa-baru
php -S localhost:8000 -t public router.php
```

Buka http://localhost:8000

Kalau pakai XAMPP dan perintah `php` tidak dikenal, pakai `C:\xampp\php\php.exe -S localhost:8000 -t public router.php`.

Bawaannya memakai **SQLite** (file `storage/pendaftaran.sqlite` dibuat otomatis). Kalau muncul pesan `pdo_sqlite belum aktif`, buka `php.ini` lalu hapus tanda `;` di depan `extension=pdo_sqlite` dan `extension=sqlite3`, kemudian jalankan ulang.

### Memakai MySQL (opsional)

1. Jalankan MySQL (XAMPP), lalu impor `database/mysql.sql` lewat phpMyAdmin (atau biarkan aplikasi membuat tabel sendiri).
2. Salin `.env.example` menjadi `.env`.
3. Ubah `DB_DRIVER=mysql` lalu isi `DB_HOST`, `DB_NAME`, `DB_USERNAME`, `DB_PASSWORD`.

## Deploy ke Vercel

1. Upload seluruh isi folder ini ke repository GitHub (file `.env` jangan ikut).
2. Di Vercel: **Add New > Project**, pilih repository tersebut. Framework Preset biarkan **Other**, tidak perlu build command. `vercel.json` sudah mengatur semuanya, dan halaman utama adalah `public/index.html`.
3. Klik **Deploy**.

### Penting: soal penyimpanan data di Vercel

Server Vercel sifatnya sementara (serverless). Tanpa pengaturan tambahan aplikasi memakai SQLite di folder sementara, jadi **data bisa hilang** saat server restart dan bisa berbeda antar request. Itu cukup untuk melihat tampilan, tapi untuk demo yang stabil pakai MySQL online:

1. Buat database MySQL gratis (misalnya TiDB Cloud Serverless, Aiven, atau Railway).
2. Di Vercel buka **Project > Settings > Environment Variables**, tambahkan:
   `DB_DRIVER=mysql`, `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USERNAME`, `DB_PASSWORD`, dan `DB_SSL=1` jika penyedia mewajibkan SSL.
3. **Redeploy** proyeknya. Tabel dibuat otomatis saat halaman pertama dibuka.

## Daftar halaman

| Alamat | Fungsi |
|---|---|
| `/` | Beranda (`index.html`), statistik diambil dari `/statistik` |
| `/pendaftar` | Daftar pendaftar, pencarian, filter jurusan, paginasi 8 baris |
| `/daftar` | Form pendaftaran baru |
| `/detail?id=1` | Detail satu pendaftar |
| `/edit?id=1` | Form edit |
| `/hapus?id=1` | Konfirmasi hapus (hapus dijalankan lewat POST) |
| `/panduan` | Penjelasan alur aplikasi |
| `/statistik` | Endpoint JSON untuk beranda |

## Aturan validasi

- Nama dan sekolah asal: 2-64 karakter. Alamat: 5-255 karakter.
- Jenis kelamin, agama, dan jurusan harus sesuai pilihan.
- Input berbentuk array ditolak.
- Semua request yang mengubah data wajib membawa token CSRF yang cocok.

## Catatan keamanan

- Semua query memakai prepared statement (PDO).
- Output memakai `htmlspecialchars()`, pencarian meng-escape karakter `%` dan `_`.
- Data tiap pengunjung dipisah dengan `workspace_id` (cookie acak), jadi mengganti ID di URL tidak membuka data orang lain.
- Token CSRF disimpan di cookie (double submit cookie) karena session file tidak dibagi antar server di Vercel.

## Cek manual setelah jalan

- Tambah pendaftar dengan isian valid, lalu muncul di daftar dan pesan sukses tampil.
- Kirim form kosong atau nama 1 huruf, muncul pesan error dan isian lama tetap ada.
- Reload halaman daftar setelah simpan, form tidak terkirim ulang.
- Cari nama atau sekolah, coba filter jurusan, coba paginasi (klik **Isi 10 data contoh**).
- Edit dan hapus (ada halaman konfirmasi).
- Isi nama dengan `<script>alert(1)</script>`, tampil sebagai tulisan, bukan dijalankan.
- Buka `/detail?id=999`, muncul halaman tidak ditemukan.
