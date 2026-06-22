# Laporan Praktikum Pemrograman Web 2

## Implementasi AJAX, REST API, dan VueJS pada Aplikasi Web Berbasis CodeIgniter 4

### Deskripsi

Proyek ini merupakan hasil praktikum Pemrograman Web 2 yang mencakup implementasi AJAX, REST API, VueJS, autentikasi, dan keamanan API menggunakan CodeIgniter 4 sebagai backend dan VueJS sebagai frontend.

---

## Praktikum yang Dikerjakan

### Praktikum 8 - AJAX CRUD

Fitur yang dibuat:

* Menampilkan data artikel
* Menambah artikel
* Mengubah artikel
* Menghapus artikel
* Semua proses menggunakan AJAX tanpa reload halaman

### Praktikum 9 - AJAX Pagination dan Search

Fitur yang dibuat:

* Pagination data artikel
* Pencarian artikel
* Filter kategori
* Sorting data
* Loading indicator

### Praktikum 10 - REST API

Membuat REST API menggunakan CodeIgniter 4 dengan endpoint:

* GET `/post`
* GET `/post/{id}`
* POST `/post`
* PUT `/post/{id}`
* DELETE `/post/{id}`

### Praktikum 11 - VueJS Dasar

Fitur yang dibuat:

* Menampilkan data artikel dari API
* Menambah data
* Mengubah data
* Menghapus data
* Integrasi Axios dengan REST API

### Praktikum 12 - VueJS SPA dan Routing

Fitur yang dibuat:

* Komponen VueJS
* Vue Router
* Navigasi tanpa reload halaman
* Halaman Home, Artikel, dan About

### Praktikum 13 - Autentikasi dan Navigation Guards

Fitur yang dibuat:

* Login
* Logout
* Penyimpanan token pada LocalStorage
* Proteksi halaman menggunakan Navigation Guards

### Praktikum 14 - Keamanan API dan Axios Interceptors

Fitur yang dibuat:

* Token Authentication
* API Filter pada CodeIgniter 4
* Axios Request Interceptor
* Axios Response Interceptor
* Penanganan error 401 secara otomatis

---

## Teknologi yang Digunakan

### Backend

* PHP 8.2
* CodeIgniter 4
* MySQL

### Frontend

* VueJS 3
* Vue Router
* Axios
* jQuery
* Bootstrap 5

### Tools

* XAMPP
* Visual Studio Code
* Postman
* Git

---

## Struktur Proyek

```text
ci4/
├── app/
├── public/
├── writable/
└── .env

lab8_vuejs/
├── index.html
├── assets/
│   ├── css/
│   └── js/
└── README.md
```

---

## Cara Menjalankan Aplikasi

### Backend

```bash
cd ci4
composer install
php spark serve
```

Akses:

```text
http://localhost:8080
```

### Frontend

Buka folder:

```text
lab8_vuejs
```

Kemudian jalankan menggunakan Live Server atau browser.

---

## Dokumentasi API

| Method | Endpoint   | Keterangan                 |
| ------ | ---------- | -------------------------- |
| GET    | /post      | Menampilkan semua artikel  |
| GET    | /post/{id} | Menampilkan detail artikel |
| POST   | /post      | Menambah artikel           |
| PUT    | /post/{id} | Mengubah artikel           |
| DELETE | /post/{id} | Menghapus artikel          |
| POST   | /api/login | Login pengguna             |

---

## Screenshot

Tambahkan screenshot hasil praktikum pada folder `screenshots`.

Contoh:

<img width="2240" height="1265" alt="Cuplikan layar 2026-06-22 173725" src="https://github.com/user-attachments/assets/0e5eaebb-63eb-4a79-a425-6336fba94b71" />

<img width="2240" height="1328" alt="Cuplikan layar 2026-06-22 174500" src="https://github.com/user-attachments/assets/2a601be4-9857-4a81-8a56-ad78cc33dc1a" />

---

## Kesimpulan

Melalui praktikum ini berhasil dibuat aplikasi web modern menggunakan CodeIgniter 4 dan VueJS yang menerapkan:

* AJAX untuk komunikasi data tanpa reload halaman
* REST API sebagai layanan backend
* VueJS untuk frontend interaktif
* SPA menggunakan Vue Router
* Autentikasi berbasis token
* Keamanan API menggunakan Filter dan Axios Interceptors

---

## Kontributor

| Nama           | NIM           |
| -------------- | ------------- |
| Muhammad said abimanyu | 312410145 |

---

**Pemrograman Web 2**
**Universitas Pelita Bangsa**
**Tahun Akademik 2025/2026**
