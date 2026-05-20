<div align="center">
  <h3 align="center">Sistem Informasi Akademik (Data Mahasiswa)</h3>
  <p align="center">
    Aplikasi berbasis Laravel yang sederhana dan rapi untuk mengelola data mahasiswa secara efisien.
    <br />
    <a href="#fitur"><strong>Jelajahi dokumentasi »</strong></a>
    <br />
    <br />
    <a href="#instalasi">Instalasi</a>
    ·
    <a href="#penggunaan">Penggunaan</a>
  </p>
</div>

<!-- TENTANG PROYEK -->
## Tentang Proyek

Ini adalah **Sistem Manajemen Mahasiswa** berbasis web yang dikembangkan menggunakan framework **Laravel**. Aplikasi ini dirancang untuk menangani tugas-tugas administrasi akademik inti, dengan fokus khusus pada pengelolaan data mahasiswa. Aplikasi ini memiliki antarmuka yang disederhanakan untuk mempermudah dalam menambahkan, melihat, dan mengelola detail mahasiswa seperti nama, NIM, dan informasi kontak (`no_hp`).

Proyek ini berfungsi sebagai titik awal yang sangat baik untuk mempelajari dasar-dasar Laravel, termasuk routing, controller, model, Blade templating, dan migrasi database.

### Dibuat Dengan

Framework dan teknologi utama yang digunakan dalam proyek ini:

* [![Laravel][Laravel.com]][Laravel-url]
* [![PHP][PHP.com]][PHP-url]
* [![MySQL][MySQL.com]][MySQL-url]

<!-- FITUR -->
## Fitur

- **Dashboard:** Ringkasan data mahasiswa.
- **Tambah Mahasiswa:** Formulir untuk mendaftarkan mahasiswa baru ke dalam sistem.
- **Lihat Mahasiswa:** Daftar semua mahasiswa yang terdaftar beserta detail masing-masing.
- **Validasi Data:** Validasi formulir untuk memastikan integritas data sebelum disimpan ke database.

<!-- MULAI MENGGUNAKAN -->
## Mulai Menggunakan

Untuk mendapatkan salinan lokal dan menjalankannya, ikuti langkah-langkah sederhana ini.

### Persyaratan Sistem

Pastikan Anda telah menginstal perangkat lunak berikut di mesin lokal Anda:
* PHP (>= 8.1)
* Composer
* MySQL atau sistem database lain yang kompatibel

### Instalasi

1. Clone repositori ini
   ```sh
   git clone https://github.com/pariiddddd/belajar-laravel2.git
   ```
2. Masuk ke direktori proyek
   ```sh
   cd belajar-laravel2
   ```
3. Instal dependensi Composer
   ```sh
   composer install
   ```
4. Salin `.env.example` menjadi `.env`
   ```sh
   cp .env.example .env
   ```
5. Hasilkan application key
   ```sh
   php artisan key:generate
   ```
6. Konfigurasikan kredensial database Anda di file `.env`:
   ```env
   DB_CONNECTION=mysql
   DB_HOST=127.0.0.1
   DB_PORT=3306
   DB_DATABASE=nama_database_anda
   DB_USERNAME=username_database_anda
   DB_PASSWORD=password_database_anda
   ```
7. Jalankan migrasi database
   ```sh
   php artisan migrate
   ```
8. Jalankan server pengembangan lokal
   ```sh
   php artisan serve
   ```
   Aplikasi akan dapat diakses pada `http://localhost:8000`.

<!-- CONTOH PENGGUNAAN -->
## Penggunaan

Setelah menjalankan server, buka aplikasi web di browser Anda. Anda dapat:
1. Melihat daftar mahasiswa saat ini.
2. Mengklik tombol "Tambah Mahasiswa" untuk memasukkan data mahasiswa baru.
3. Mengisi detail mahasiswa dan mengirimkan formulir untuk menyimpan data dengan aman ke database.

<!-- LISENSI -->
## Lisensi

Didistribusikan di bawah Lisensi MIT. Lihat `LICENSE` untuk informasi lebih lanjut.

<!-- PENGHARGAAN -->
## Penghargaan

* [Dokumentasi Laravel](https://laravel.com/docs)
* [Laracasts](https://laracasts.com/)

[Laravel.com]: https://img.shields.io/badge/Laravel-FF2D20?style=for-the-badge&logo=laravel&logoColor=white
[Laravel-url]: https://laravel.com
[PHP.com]: https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white
[PHP-url]: https://php.net/
[MySQL.com]: https://img.shields.io/badge/MySQL-00000F?style=for-the-badge&logo=mysql&logoColor=white
[MySQL-url]: https://www.mysql.com/
