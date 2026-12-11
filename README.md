# Buku Tamu Kampus

## Identitas
- **Nama:** Khusnul Khotimah
- **NIM:** A12.2025.07395
- **Mata Kuliah:** Pemrograman Web Dasar
- **Tema:** Buku Tamu Kampus

## Tujuan dan Batas Aplikasi
Menerima tiga input pengguna (Nama, Email, dan Pesan) melalui metode `POST`, memvalidasi data di sisi server dengan PHP, dan menampilkan kembali isinya dengan *encoding* aman (`htmlspecialchars`). Data hanya ditampilkan pada halaman respons, belum disimpan permanen ke database maupun dikirim melalui email nyata.

## Cara Menjalankan
- **Kebutuhan:** XAMPP, Apache, PHP 8.x, dan ekstensi `mbstring` aktif.
- **Lokasi Folder:** `htdocs/pwd/buku_tamu`
- **URL Lokal:** `http://localhost/pwd/buku_tamu/index.php`

---

## Praktikum 11: Membaca dan Menampilkan Kiriman

### 11.1 Memetakan kunci sebelum mengubah penerima
- **Tujuan:** Mengetahui hubungan atribut `name` pada HTML dengan kunci `$_POST` di PHP (`name="nama"` -> `$_POST["nama"]`, `name="email"` -> `$_POST["email"]`, `name="pesan"` -> `$_POST["pesan"]`). Kunci kiriman berasal dari `name`, bukan dari `label` atau `id`.
- **Prediksi:** Jika `name="nama"` diganti menjadi `name="nama_lengkap"`, kunci `"nama"` tidak ada di `$_POST`. Karena ada `?? ""`, `$nama` menjadi string kosong sehingga nama tidak muncul di respons.

### 11.2 Menerima nama terlebih dahulu
- **Tujuan:** Membaca satu nilai (`$_POST["nama"]`), memeriksa metode (`REQUEST_METHOD`) dan bentuk input (`is_string`), merapikan spasi tepi (`trim`), lalu menampilkannya dengan `htmlspecialchars`.
- **Hasil:** Submit form normal menampilkan `"Nama: Rani"`. Membuka `proses.php` langsung lewat address bar menampilkan `"Gunakan form untuk mengirim data."` (status 405 karena memakai metode GET).

### 11.3 Menguji satu nilai sebelum memperluasnya
- **W11-01:** Kirim nama `"Rani"`, kolom lain valid -> Tampil `"Nama: Rani"` (**Lulus**)
- **W11-02:** Kirim nama `"  Rani  "` (spasi di tepi) -> Spasi tepi hilang oleh `trim()`, nilai `$nama` menjadi `"Rani"` (**Lulus**)
- **W11-03:** Buka `proses.php` langsung dari address bar -> Permintaan GET ditolak dengan status 405 (**Lulus**)
- **W11-04:** Ubah `name="nama"` menjadi `name="nama_lengkap"` lalu kirim -> Nama kosong karena kunci `"nama"` tidak ada, lalu `name="nama"` dipulihkan kembali (**Lulus**)

### 11.4 Memperluas pembacaan menjadi tiga kolom & 11.5 Menampilkan ketiga nilai sebagai teks
- Membaca `$nama`, `$email`, `$pesan` lewat `$_POST` dengan `?? ""`, memeriksa ketiganya bertipe teks (`is_string` dengan `||`, status 400 jika bukan), men-trim ketiganya, lalu menampilkannya pada HTML setelah `?>` menggunakan `htmlspecialchars($x, ENT_QUOTES | ENT_SUBSTITUTE, "UTF-8")`.

### 11.6 Membuktikan output dan melihat permintaan
- **W11-05:** Pesan `"Halo kampus"` -> Nama, email, pesan tampil sesuai isian (**Lulus**)
- **W11-06:** Pesan `<b>Halo</b>` -> Tampil sebagai teks literal `<b>Halo</b>`, tidak menjadi tebal (**Lulus**)
- **W11-07:** Pesan dua baris (`"halo"` lalu `"kampus"`) -> Kedua baris tetap terpisah karena `white-space: pre-wrap` pada `style.css` (**Lulus**)
- **W11-08:** Buka `proses.php` lewat address bar -> Ditolak dengan status 405 (**Lulus**)

### 11.7 Checkpoint alur POST dan output
1. **Mengapa `id` bukan kunci kiriman?** `id` hanya menghubungkan `label` (`for`) dan DOM; kunci kiriman mengikuti `name`.
2. **Apa fungsi `??` jika kolom tidak dikirim?** Memakai nilai cadangan `""` sehingga tidak terjadi error *undefined*.
3. **Mengapa `trim` tidak menggantikan encoding?** `trim` hanya membuang spasi tepi, sedangkan `htmlspecialchars` membuat teks aman ditampilkan di HTML.
4. **Bagian mana yang belum mencegah nama kosong atau email salah jika pemeriksaan browser dilewati?** Validasi isi di server belum ada (ditambahkan di Minggu 12).

---

## Praktikum 12: Validasi dan Pengujian

### 12.1 Menetapkan aturan dan memprediksi hasil
- **Nama:** Wajib diisi setelah `trim()`, maksimal 80 karakter (`UTF-8`).
- **Email:** Format email valid (`FILTER_VALIDATE_EMAIL`), maksimal 120 karakter.
- **Pesan:** Wajib diisi setelah `trim()`, maksimal 500 karakter (`UTF-8`).

### 12.2 Menyisipkan validasi di bagian PHP & 12.3 Mengganti bagian HTML dengan dua cabang
- Menambahkan array `$errors = []` setelah `trim()` pada `proses.php` untuk mengecek kekosongan, panjang karakter (`mb_strlen`), dan format email (`filter_var`), lalu menetapkan `http_response_code(422)` jika terdapat kesalahan.
- Memisahkan tampilan `<main>` menjadi dua cabang: `if ($errors)` menampilkan daftar `<ul>` kesalahan, dan `else` menampilkan data kiriman yang valid.

### 12.4 Membuktikan Pemeriksaan Server & 12.5 Matriks Uji Normal, Gagal, dan Batas
*(Pengujian penolakan server dilakukan dengan menambahkan `novalidate` dan melepas `maxlength` sementara pada `index.php`, kemudian seluruh atribut `required` dan `maxlength` dipulihkan kembali setelah pengujian selesai).*

| ID Uji | Input / Tindakan | Harapan | Hasil Aktual | Status |
| :--- | :--- | :--- | :--- | :--- |
| W12-01 | `Rani`; `rani@example.com`; `Halo kampus` | Sukses tampil data (HTTP 200) | Data berhasil diterima dan ditampilkan (HTTP 200) | Lulus |
| W12-02 | Nama 3 spasi (`   `); email & pesan valid | Nama ditolak (HTTP 422) | Tampil error `"Nama wajib diisi, maksimal 80 karakter."` (HTTP 422) | Lulus |
| W12-03 | Email `rani@`; nama & pesan valid | Email ditolak (HTTP 422) | Tampil error `"Email belum valid atau terlalu panjang."` (HTTP 422) | Lulus |
| W12-04 | Pesan kosong/spasi; nama & email valid | Pesan ditolak (HTTP 422) | Tampil error `"Pesan wajib diisi, maksimal 500 karakter."` (HTTP 422) | Lulus |
| W12-05a | Nama 80 karakter (`A` x 80); lainnya valid | Lolos batas panjang (HTTP 200) | Data diterima dan tampil normal (HTTP 200) | Lulus |
| W12-05b | Nama 81 karakter (`A` x 81); lainnya valid | Ditolak melebihi batas (HTTP 422) | Ditolak dengan pesan error panjang nama (HTTP 422) | Lulus |
| W12-06a | Pesan 500 karakter (`A` x 500); lainnya valid | Lolos batas panjang (HTTP 200) | Data diterima dan tampil normal (HTTP 200) | Lulus |
| W12-06b | Pesan 501 karakter (`A` x 501); lainnya valid | Ditolak melebihi batas (HTTP 422) | Ditolak dengan pesan error panjang pesan (HTTP 422) | Lulus |
| W12-07a | Email valid 120 karakter; lainnya valid | Lolos batas panjang (HTTP 200) | Data diterima dan tampil normal (HTTP 200) | Lulus |
| W12-07b | Email valid 121 karakter; lainnya valid | Ditolak melebihi batas (HTTP 422) | Ditolak dengan pesan error email (HTTP 422) | Lulus |
| W12-08 | Pesan `<b>Halo</b>`; nama & email valid | Tag tampil literal (HTTP 200) | Tampil teks literal `<b>Halo</b>` tanpa dieksekusi sebagai HTML | Lulus |
| W12-09 | Akses langsung `proses.php` via GET | Metode ditolak (HTTP 405) | Tampil `"Gunakan form untuk mengirim data."` (HTTP 405) | Lulus |

### 12.6 Menguji Banyak Kesalahan dan Bentuk Data
- **Uji Gabungan:** Mengirim nama spasi (`   `) dan email `rani@` sekaligus menghasilkan daftar 2 poin kesalahan dalam satu respons HTTP 422.
- **Uji Bentuk Data (Opsional):** Mengubah sementara `name="nama"` menjadi `name="nama[]"` ditolak server dengan HTTP 400 (`Semua isian harus berupa teks.`), lalu dipulihkan kembali ke `name="nama"`.

### 12.7 Dokumentasi & 12.8 Checkpoint Akhir dan Refleksi
- **Kendala & Perbaikan:** Saat menguji batas karakter (`W12-02` s.d. `W12-07b`), browser menahan kiriman sebelum menyentuh server karena atribut `required` dan `maxlength`. Solusinya adalah menggunakan `novalidate` sementara selama uji server, lalu memulihkan kembali semua atribut HTML sebelum commit akhir.
- **Luaran Akhir:**
  - **Tautan Repository:** https://github.com/112202507395-ux/buku_tamu
  - **Tautan Video Demonstrasi:** [Isi tautan YouTube Unlisted maksimal 3 menit]
```[cite: 20, 22, 25, 26, 28, 29, 30, 31, 32, 33, 34, 41, 47, 50]