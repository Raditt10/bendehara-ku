<div align="center">

<img src="./.github/banner.svg" alt="BendeharaKu banner" width="100%" />

**Aplikasi web untuk mencatat kas kelas secara transparan, akuntabel, dan rapi.**

[![PHP](https://img.shields.io/badge/PHP-Native-777BB4?style=flat&logo=php&logoColor=white)](https://www.php.net)
[![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white)](https://www.mysql.com)
[![Architecture](https://img.shields.io/badge/Architecture-MVC-4f46e5?style=flat)](#struktur-project)
[![Google Sign-In](https://img.shields.io/badge/Google-Sign--In-4285F4?style=flat&logo=google&logoColor=white)](https://developers.google.com/identity/gsi/web)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

[Laporkan Bug](https://github.com/Raditt10/bendehara-ku/issues) · [Ajukan Fitur](https://github.com/Raditt10/bendehara-ku/issues)

</div>

---

## Daftar Isi

- [Tentang Project](#tentang-project)
- [Preview](#preview)
- [Fitur](#fitur)
- [Tech Stack](#tech-stack)
- [Struktur Project](#struktur-project)
- [Memulai](#memulai)
- [Lisensi](#lisensi)

## Tentang Project

**BendeharaKu** adalah aplikasi manajemen keuangan kelas berbasis web. Bendahara dapat mencatat iuran mingguan, pemasukan, dan pengeluaran, sementara seluruh anggota kelas dapat melihat rekapitulasinya secara real-time.

Aplikasi dibangun dengan PHP native menggunakan pola **Model-View-Controller (MVC)**, sehingga logika bisnis, tampilan, dan akses database terpisah dengan jelas.

## Preview

<div align="center">

<img src="./.github/preview.svg" alt="Preview: Landing Page dan Halaman Login" width="100%" />

</div>

## Fitur

| Fitur | Deskripsi |
|-------|-----------|
| **Dashboard** | Ringkasan saldo, total pemasukan, total pengeluaran, grafik transaksi bulanan, dan pembayaran iuran terbaru. |
| **Manajemen Siswa** | CRUD data siswa (nama, NIS, nomor HP) dengan pencarian berdasarkan nama atau NIS. Khusus admin. |
| **Pemasukan & Pengeluaran** | Catat transaksi beserta bukti foto/dokumen, dengan filter per tahun. |
| **Laporan Kas** | Rekap iuran mingguan per siswa per bulan, filter bulan dan status pembayaran, edit/hapus langsung dari tabel. |
| **Ekspor Spreadsheet** | Ekspor laporan ke format yang bisa dibuka di Excel atau Google Spreadsheet. |
| **Autentikasi** | Login berbasis sesi dengan NIS, atau lewat Google Sign-In (OAuth 2.0). |
| **Responsif** | Tampilan mobile-first dengan card layout dan floating action button di HP. |

## Tech Stack

| Layer | Teknologi |
|-------|-----------|
| Bahasa | PHP Native |
| Arsitektur | MVC (Model-View-Controller) |
| Database | MySQL |
| Frontend | HTML5, CSS3, JavaScript (ES6) |
| Autentikasi | Session + Google Identity Services (OAuth 2.0) |
| Server | Apache (XAMPP / Laragon) |

## Struktur Project

```text
bendehara-ku/
├── app/
│   ├── Controllers/        # AuthController, BaseController
│   ├── Models/             # Database.php (koneksi database)
│   └── Views/
│       ├── admin/          # Form tambah/edit siswa, pemasukan, pengeluaran, laporan
│       ├── partials/       # Header, footer, modal peringatan
│       ├── dashboard.php
│       ├── students.php
│       ├── income.php
│       ├── expenses.php
│       ├── report.php
│       ├── profile.php
│       ├── edit_profile.php
│       ├── login.php
│       └── register.php
├── config/
│   └── config.php          # Konfigurasi database
├── public/
│   ├── index.php           # Router utama + landing page
│   ├── export_report.php   # Handler ekspor laporan
│   ├── assets/css/         # Stylesheet global
│   └── images/             # Logo dan aset gambar
├── screenshot/             # Screenshot untuk README
└── index.php               # Redirect ke public/index.php
```

## Memulai

### Prasyarat

- PHP 7.4 atau lebih baru
- MySQL / MariaDB
- Apache, misalnya lewat [XAMPP](https://www.apachefriends.org) atau [Laragon](https://laragon.org)

### Instalasi

1. **Clone repository** ke folder `htdocs` (XAMPP) atau `www` (Laragon).

   ```bash
   git clone https://github.com/Raditt10/bendehara-ku.git
   ```

2. **Siapkan database.** Buat database `db_bendehara` lewat phpMyAdmin. Aplikasi memakai tabel `users`, `siswa`, `iuran`, `pemasukan`, dan `pengeluaran`.

   > File dump SQL tidak disertakan di repository ini, jadi tabel perlu dibuat sendiri.

3. **Atur koneksi database** di `config/config.php`:

   ```php
   define('DB_HOST', 'localhost');
   define('DB_USER', 'root');
   define('DB_PASS', '');
   define('DB_NAME', 'db_bendehara');
   ```

4. **Atur Google Sign-In (opsional).** Ganti nilai `data-client_id` di `app/Views/login.php` dengan Client ID dari [Google Cloud Console](https://console.cloud.google.com/).

5. **Jalankan aplikasi** dengan membuka:

   ```
   http://localhost/bendehara-ku/
   ```

## Lisensi

Didistribusikan di bawah lisensi MIT. Lihat [LICENSE](LICENSE) untuk detail.
