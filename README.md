# 🪑 Sadam Art - Rebuild Furniture E-Commerce

## 📖 Deskripsi Project

Sadam Art merupakan aplikasi web berbasis Laravel yang dirancang untuk membantu proses pemasaran dan penjualan produk mebel rebuild secara online. Furniture rebuild adalah produk mebel yang telah direstorasi, diperbaiki, atau dibangun kembali dari bahan maupun furnitur lama sehingga memiliki kualitas yang baik dan nilai estetika yang tinggi.

Website ini memungkinkan pelanggan untuk melihat katalog produk, memperoleh informasi detail mengenai produk, serta melakukan pemesanan secara lebih mudah dan efisien. Dengan adanya platform ini, Sadam Art dapat memperluas jangkauan pemasaran dan meningkatkan pengalaman pelanggan dalam berbelanja furniture secara online.

Selain sebagai media penjualan, sistem ini juga mendukung konsep keberlanjutan (sustainability) melalui pemanfaatan kembali furnitur yang masih memiliki nilai guna sehingga dapat mengurangi limbah dan mendukung penggunaan sumber daya yang lebih bijak.

---

## ✨ Fitur Utama

### Untuk Pengguna
- Melihat katalog produk furniture
- Melihat detail produk
- Mencari produk berdasarkan kategori
- Menambahkan produk ke keranjang
- Melakukan pemesanan produk
- Melihat informasi kontak dan profil perusahaan

### Untuk Admin
- Mengelola data produk
- Menambah produk baru
- Mengubah informasi produk
- Menghapus produk
- Mengelola data pelanggan
- Mengelola transaksi penjualan
- Memantau aktivitas penjualan

---

## 🛠️ Teknologi yang Digunakan

- Laravel
- PHP
- MySQL
- HTML5
- CSS3
- JavaScript
- Bootstrap
- Composer

---

## 📂 Struktur Project

```text
sadam-art/
│
├── app/
├── bootstrap/
├── config/
├── database/
├── public/
├── resources/
├── routes/
├── storage/
├── tests/
│
├── artisan
├── composer.json
├── package.json
└── README.md
```

---

## ⚙️ Persyaratan Sistem

Sebelum menjalankan aplikasi, pastikan telah terinstal:

- PHP 8.1 atau lebih baru
- Composer
- MySQL / MariaDB
- Node.js dan NPM
- Laravel

---

## 🚀 Cara Instalasi

### 1. Clone Repository

```bash
git clone https://github.com/USERNAME/sadam-art.git
```

Masuk ke folder project:

```bash
cd sadam-art
```

### 2. Install Dependency PHP

```bash
composer install
```

### 3. Salin File Environment

```bash
cp .env.example .env
```

atau pada Windows:

```bash
copy .env.example .env
```

### 4. Generate Application Key

```bash
php artisan key:generate
```

### 5. Konfigurasi Database

Buka file `.env` lalu sesuaikan:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=sadam_art
DB_USERNAME=root
DB_PASSWORD=
```

### 6. Jalankan Migrasi Database

```bash
php artisan migrate
```

Jika menggunakan seeder:

```bash
php artisan db:seed
```

### 7. Install Dependency Frontend

```bash
npm install
```

### 8. Build Asset Frontend

```bash
npm run build
```

atau saat development:

```bash
npm run dev
```

### 9. Jalankan Server Laravel

```bash
php artisan serve
```

Aplikasi dapat diakses melalui:

```text
http://127.0.0.1:8000
```

---

## 📋 Cara Penggunaan

### Sebagai Pengunjung

1. Buka website melalui browser.
2. Lihat katalog produk yang tersedia.
3. Pilih produk yang diinginkan.
4. Baca detail produk.
5. Lakukan pemesanan sesuai prosedur yang tersedia.

### Sebagai Admin

1. Login ke halaman administrator.
2. Kelola data produk.
3. Tambahkan produk baru.
4. Perbarui informasi produk.
5. Kelola data transaksi dan pelanggan.

---

## 🎯 Tujuan Pengembangan

- Mempermudah pemasaran produk mebel rebuild.
- Menjangkau pelanggan secara lebih luas melalui platform digital.
- Meningkatkan efisiensi pengelolaan data produk dan transaksi.
- Mendukung konsep keberlanjutan melalui pemanfaatan kembali furnitur yang direstorasi.

---

## 👨‍💻 Author

**Adimus Ricky**

Information Technology Student

GitHub: https://github.com/dimss19

---

## 📄 License

Project ini dibuat untuk kebutuhan pembelajaran, penelitian, dan pengembangan sistem informasi penjualan mebel berbasis web.
