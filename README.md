# LAPORAN PRAKTIKUM 12
## INTEGRASI API DAN WEB DINAMIS
### REST API – JSON – HTTP METHOD – FETCH/AJAX

## IDENTITAS MAHASISWA

- **Nama:** Alfi Iftihal Nurul Afiat
- **NIM:** 312510041
- **Kelas:** I251D
- **Mata Kuliah:** Pemrograman Web
- **Praktikum:** 12

---

# 1. TUJUAN PRAKTIKUM

Praktikum ini bertujuan memahami penerapan REST API, JSON, HTTP Method, dan Fetch API dalam pengembangan aplikasi web dinamis.

Tujuan khusus praktikum:

1. Memahami konsep API, REST API, endpoint, request, response, dan JSON.
2. Memahami penggunaan HTTP method GET, POST, PUT, PATCH, dan DELETE.
3. Membuat endpoint API menggunakan PHP.
4. Menghasilkan respons JSON dengan status HTTP yang sesuai.
5. Mengakses API menggunakan Fetch API.
6. Mengirim data dari browser ke server tanpa memuat ulang seluruh halaman.
7. Menerapkan validasi input dan autentikasi pengguna.

# 2. DESKRIPSI APLIKASI

Aplikasi yang dibuat adalah **Manajemen Artikel**, yaitu aplikasi web sederhana untuk menampilkan dan menambahkan artikel.

Aplikasi menggunakan:
- PHP sebagai backend.
- MySQL sebagai database.
- JavaScript Fetch API untuk komunikasi client-server.
- JSON sebagai format pertukaran data.
- Session PHP untuk autentikasi pengguna.
- HTML dan CSS untuk tampilan aplikasi.

## Fitur Aplikasi

1. Menampilkan daftar artikel.
2. Menambahkan artikel melalui Fetch API.
3. Registrasi pengguna.
4. Login dan logout.
5. Autentikasi pada API POST.
6. Menyimpan ID pengguna pembuat artikel.
7. Validasi input artikel.
8. Penanganan kesalahan HTTP.
9. Menampilkan isi artikel sebagai teks biasa untuk mencegah eksekusi script pada halaman daftar artikel.

# 3. STRUKTUR PROJECT

```text
lab12artikel/
├── api/
│   └── artikel.php
├── assets/
│   ├── css/
│   │   └── style.css
│   └── js/
│       └── artikel-api.js
├── class/
│   ├── Auth.php
│   └── Database.php
├── image/
│   ├── 01.png
│   ├── 02.png
│   ├── 03.png
│   ├── 04.png
│   ├── 05.png
│   ├── 06.png
│   ├── 07.png
│   ├── 09.png
│   ├── 10.png
│   ├── 11.png
│   ├── 12.png
│   ├── 13.png
│   ├── 14.png
│   ├── 15.png
│   ├── 16.png
│   ├── 17.png
│   ├── 18.png
│   ├── 19.png
│   └── 20.png
├── module/
│   ├── artikel/
│   │   ├── index.php
│   │   └── tambah.php
│   └── auth/
│       ├── login.php
│       ├── logout.php
│       └── register.php
├── template/
│   ├── header.php
│   └── footer.php
├── config.php
├── index.php
└── README.md
```

# 4. DATABASE

Nama database: `db_lab12_artikel`

Database memiliki dua tabel utama.

## 4.1 Tabel users

Digunakan untuk menyimpan informasi pengguna.

Kolom:
- `id_user`: Primary key.
- `nama`: Nama lengkap pengguna.
- `username`: Username untuk login.
- `password`: Password dalam bentuk hash.
- `created_at`: Waktu pembuatan akun.

## 4.2 Tabel artikel

Digunakan untuk menyimpan data artikel.

Kolom:
- `id_artikel`: Primary key.
- `judul`: Judul artikel.
- `isi`: Isi artikel.
- `id_user`: Foreign key yang mengacu pada tabel users.
- `created_at`: Waktu pembuatan artikel.

Relasi antara tabel artikel dan users digunakan untuk mengetahui pengguna yang membuat setiap artikel.

# 5. ENDPOINT REST API

Endpoint yang digunakan:

```text
http://localhost/lab12artikel/api/artikel.php
```

## 5.1 HTTP Method

| Method | Fungsi | Status |
|---|---|---|
| GET | Mengambil data artikel | 200 OK |
| POST | Menambahkan artikel | 201 Created |
| PUT | Belum didukung | 405 Method Not Allowed |
| PATCH | Belum didukung | 405 Method Not Allowed |
| DELETE | Belum didukung | 405 Method Not Allowed |

## 5.2 Format Request POST

Header:

```http
Content-Type: application/json
```

Body JSON:

```json
{
  "judul": "Judul Artikel",
  "isi": "Isi artikel"
}
```

POST hanya dapat dilakukan oleh pengguna yang sudah login.

ID pengguna diambil dari session melalui `Auth::userId()`, bukan dikirim bebas dari browser.

# 6. FORMAT RESPONS API

## 6.1 GET Berhasil – HTTP 200

```json
{
  "success": true,
  "message": "Data artikel berhasil diambil",
  "data": []
}
```

## 6.2 POST Berhasil – HTTP 201

```json
{
  "success": true,
  "message": "Artikel berhasil ditambahkan"
}
```

## 6.3 Belum Login – HTTP 401

```json
{
  "success": false,
  "message": "Silakan login terlebih dahulu"
}
```

## 6.4 Input Kosong – HTTP 400

```json
{
  "success": false,
  "message": "Judul dan isi artikel wajib diisi"
}
```

## 6.5 Method Tidak Didukung – HTTP 405

```json
{
  "success": false,
  "message": "Method tidak diizinkan"
}
```

## 6.6 Kesalahan Server – HTTP 500

```json
{
  "success": false,
  "message": "Terjadi kesalahan pada server atau koneksi database"
}
```

# 7. IMPLEMENTASI FETCH API

File JavaScript yang digunakan:

```text
assets/js/artikel-api.js
```

File tersebut menjalankan dua proses utama.

**GET:**
- Mengirim request GET ke endpoint API.
- Membaca respons menggunakan `response.json()`.
- Menampilkan data artikel pada halaman utama.
- Menangani kesalahan komunikasi dengan server.

**POST:**
- Menangani event submit form.
- Menggunakan `event.preventDefault()`.
- Mengirim data dengan `JSON.stringify()`.
- Menggunakan header `Content-Type: application/json`.
- Menampilkan pesan keberhasilan atau kegagalan.
- Mengosongkan form setelah berhasil disimpan.

Untuk menampilkan judul dan isi artikel, aplikasi menggunakan `textContent` agar teks HTML atau script tidak dieksekusi pada halaman daftar artikel.

# 8. AUTENTIKASI PENGGUNA

Aplikasi memiliki tiga halaman autentikasi:

1. `register.php` untuk registrasi pengguna.
2. `login.php` untuk login pengguna.
3. `logout.php` untuk mengakhiri session.

Autentikasi dikelola melalui file:

```text
class/Auth.php
```

Fungsi yang digunakan:
- `startSession()` untuk memulai session.
- `login()` untuk menyimpan identitas pengguna pada session.
- `check()` untuk memeriksa status login.
- `userId()` untuk mengambil ID pengguna.
- `logout()` untuk mengakhiri session.

Password disimpan menggunakan `password_hash()` dan diverifikasi menggunakan `password_verify()`.

Pada endpoint POST, pengguna yang belum login akan menerima respons HTTP 401 Unauthorized.

# 9. HASIL PENGUJIAN

Pengujian dilakukan melalui browser, Developer Tools Console, Network, dan phpMyAdmin.

| No. | Skenario Pengujian | Hasil |
|---:|---|---|
| 1 | API GET mengambil data artikel | Berhasil – HTTP 200 |
| 2 | Fetch menampilkan daftar artikel | Berhasil |
| 3 | Registrasi pengguna | Berhasil |
| 4 | Login pengguna | Berhasil |
| 5 | POST artikel setelah login | Berhasil – HTTP 201 |
| 6 | Pemeriksaan relasi ID pengguna | Berhasil |
| 7 | POST tanpa login | Berhasil diuji – HTTP 401 |
| 8 | Validasi data kosong | Berhasil diuji – HTTP 400 |
| 9 | Request method PUT | Berhasil diuji – HTTP 405 |
| 10 | Koneksi database gagal | Berhasil diuji – HTTP 500 |
| 11 | Pemulihan koneksi database | Berhasil |
| 12 | Pengujian keamanan XSS | Berhasil |

## 9.1 Pengujian GET

Endpoint berhasil mengambil data artikel dari database dan mengirimkan respons JSON dengan status HTTP 200.

## 9.2 Pengujian POST

Artikel berhasil ditambahkan melalui Fetch API setelah pengguna login. Server memberikan status HTTP 201 Created.

## 9.3 Pengujian Autentikasi

Ketika pengguna belum login, API menolak permintaan POST dengan status HTTP 401 Unauthorized.

## 9.4 Pengujian Validasi Input

Ketika judul atau isi artikel kosong, server memberikan respons HTTP 400 Bad Request.

## 9.5 Pengujian HTTP Method

Request menggunakan method PUT ditolak oleh server dengan status HTTP 405 Method Not Allowed.

## 9.6 Pengujian Kesalahan Database

Nama database diubah sementara untuk mensimulasikan kegagalan koneksi. Server memberikan respons HTTP 500. Setelah pengujian, nama database dikembalikan ke `db_lab12_artikel` dan aplikasi kembali berjalan normal.

## 9.7 Pengujian Keamanan XSS

Teks berikut dimasukkan sebagai isi artikel:

```html
<script>alert('XSS')</script>
```

Hasil pengujian menunjukkan bahwa kode tersebut tampil sebagai teks biasa dan tidak menjalankan JavaScript pada halaman daftar artikel.

# 10. KEAMANAN DASAR

Keamanan dasar yang diterapkan:

1. Validasi input pada sisi server.
2. Prepared statement untuk query penyimpanan data.
3. Autentikasi session pada endpoint POST.
4. Pengambilan ID pengguna dari session.
5. Penyimpanan password dalam bentuk hash.
6. Penanganan error server menggunakan try-catch.
7. Penggunaan `textContent` untuk menampilkan isi artikel.

**Catatan pengembangan:** Perlindungan CSRF belum diterapkan. Untuk penggunaan lebih lanjut, endpoint POST berbasis session cookie perlu dilengkapi token CSRF dan pemeriksaan token di server. Method PUT, PATCH, dan DELETE juga belum diimplementasikan sebagai operasi CRUD.

# 11. DOKUMENTASI SCREENSHOT

Seluruh dokumentasi screenshot praktikum disimpan pada folder:

```text
image/
```

Daftar dokumentasi:

| File | Keterangan |
|---|---|
| 01.PNG | Database dan tabel aplikasi |
| 02.png | Tampilan awal aplikasi |
| 03.png | Daftar artikel |
| 04.png | Respons JSON endpoint GET |
| 05.png | Hasil Fetch artikel |
| 06.png | Pengujian Network GET |
| 07.png | Hasil penambahan dan tampilan artikel |
| 09.png | Pengujian validasi input |
| 10.png | Pengujian respons validasi API |
| 11.png | Pengujian HTTP method |
| 12.png | Dokumentasi proses autentikasi |
| 13.png | Hasil login dan penambahan artikel |
| 14.png | Data artikel dan relasi pengguna di database |
| 15.png | Tampilan login setelah logout |
| 16.png | Pengujian POST tanpa login – HTTP 401 |
| 17.png | Pengujian validasi data kosong – HTTP 400 |
| 18.png | Pengujian PUT – HTTP 405 |
| 19.png | Pengujian kegagalan database – HTTP 500 |
| 20.png | Pengujian keamanan XSS |

# 12. KENDALA DAN PENYELESAIAN

1. Halaman registrasi sempat menampilkan Not Found karena lokasi folder autentikasi belum sesuai. Folder auth kemudian ditempatkan pada `module/auth`.
2. Autentikasi API dihubungkan dengan class Auth agar hanya pengguna yang sudah login dapat menambahkan artikel.
3. ID pengguna diambil dari session agar artikel tersimpan dengan identitas pembuat yang benar.
4. Pengujian HTTP 500 dilakukan dengan mengubah nama database sementara, kemudian dikembalikan ke konfigurasi semula.
5. Pengujian validasi input dan method berhasil menghasilkan status HTTP yang sesuai.

# 13. KESIMPULAN

Aplikasi Manajemen Artikel berhasil dibuat menggunakan PHP, MySQL, REST API, JSON, dan Fetch API.

Endpoint GET berhasil mengambil data artikel, sedangkan endpoint POST berhasil menambahkan artikel tanpa memuat ulang seluruh halaman. Autentikasi session membatasi penambahan artikel kepada pengguna yang sudah login.

Pengujian menunjukkan bahwa API memberikan respons HTTP sesuai kondisi, yaitu 200, 201, 400, 401, 405, dan 500. Data artikel juga berhasil dihubungkan dengan akun pembuat melalui kolom `id_user`.

Pengujian keamanan menunjukkan bahwa teks script ditampilkan sebagai teks biasa dan tidak dieksekusi oleh browser.

# 14. REFERENSI

1. Modul Praktikum Pemrograman Web. Praktikum 12: Integrasi API dan Web Dinamis – REST API, JSON, HTTP Method, Fetch/AJAX.
2. MDN Web Docs. Using the Fetch API. https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch
3. MDN Web Docs. HTTP request methods. https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Methods
4. PHP Manual. json_encode(). https://www.php.net/manual/en/function.json-encode.php
5. PHP Manual. json_decode(). https://www.php.net/manual/en/function.json-decode.php
6. PHP Manual. MySQLi prepared statements. https://www.php.net/manual/en/mysqli.quickstart.prepared-statements.php
7. Fielding, R. T. (2000). Architectural Styles and the Design of Network-based Software Architectures.
