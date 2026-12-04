// 11.1 letakkan kunci sebelum mengubah pene
judul    : Prediksi input modul 11.1 Memetakan kunci sebelum mengubah penerima
tujuan   : Mengetahui hubungan atribut name pada HTML dengan kunci $_POST di PHP.
           name="nama"  -> $_POST["nama"]
           name="email" -> $_POST["email"]
           name="pesan" -> $_POST["pesan"]
           Kunci kiriman berasal dari name, bukan dari label atau id.
prediksi : Jika name="nama" diganti menjadi name="nama_lengkap", kunci "nama"
           tidak ada di $_POST. Karena ada ?? "", $nama menjadi string
           kosong, sehingga nama tidak muncul di respons.

// 11.2 Menerima nama terlebih dahulu
judul   : proses.php versi belajar satu kolom
tujuan  : Membaca satu nilai ($_POST["nama"]), memeriksa metode (REQUEST_METHOD)
          dan bentuk input (is_string), merapikan spasi tepi (trim), lalu
          menampilkannya dengan htmlspecialchars.
hasil   : Submit form normal menampilkan "Nama: Rani". Membuka proses.php
          langsung lewat address bar menampilkan "Gunakan form untuk
          mengirim data."
alasan  : Address bar mengirim permintaan GET, sedangkan kode hanya menerima
          POST, sehingga ditolak dengan status 405.

// 11.3 Menguji satu nilai sebelum memperluasnya
W11-01 | Kirim nama "Rani", kolom lain valid
       | Hasil  : tampil "Nama: Rani"                         | Lulus
W11-02 | Kirim nama "  Rani  " (spasi di tepi)
       | Hasil  : spasi tepi hilang, tampil "Nama: Rani"      | Lulus
       | Alasan : trim() membuang spasi di awal dan akhir.
       | Nilai $nama sesudah trim: "Rani"
W11-03 | Buka proses.php langsung dari address bar
       | Hasil  : tampil "Gunakan form untuk mengirim data."  | Lulus
       | Alasan : permintaan GET ditolak, status 405.
W11-04 | Ubah name="nama" menjadi name="nama_lengkap", lalu kirim
       | Hasil  : nama yang diinputkan tidak muncul (kosong)  | Lulus
       | Alasan : kunci "nama" tidak ada di $_POST, sehingga dipakai "".
       | name sudah dipulihkan ke name="nama", lalu dikirim ulang dan
       | nama tampil kembali.

// 11.4 Memperluas pembacaan menjadi tiga kolom (bagian PHP)
dikerjakan : Mengganti isi proses.php dengan bagian PHP yang membaca $nama,
             $email, $pesan lewat $_POST dengan ?? "", memeriksa ketiganya
             berupa teks (is_string dengan operator ||, status 400 jika
             bukan), lalu men-trim ketiganya. Ditambah header("Allow: POST")
             pada penolakan metode.
hasil      : Bagian PHP menyiapkan tiga variabel. Belum ada validasi isi
             atau daftar errors (baru di minggu 12).

// 11.5 Menampilkan ketiga nilai sebagai teks (bagian HTML)
dikerjakan : Menyambung bagian HTML tepat setelah ?> pada proses.php yang
             sama. Nama, email, dan pesan ditampilkan dengan
             htmlspecialchars($x, ENT_QUOTES | ENT_SUBSTITUTE, "UTF-8").
hasil      : Halaman bergaya menampilkan "Data berhasil diterima" beserta
             nama, email, dan pesan sesuai isian.

// 11.6 Membuktikan output dan melihat permintaan
W11-05 | Pesan "Halo kampus"
       | Hasil  : nama, email, pesan tampil sesuai isian      | Lulus
W11-06 | Pesan <b>Halo</b>
       | Hasil  : tampil sebagai teks <b>Halo</b>, tidak menjadi tebal | Lulus
       | Alasan : htmlspecialchars mengubah < dan > menjadi entitas HTML.
W11-07 | Pesan dua baris ("halo" lalu "kampus")
       | Hasil  : kedua baris tetap terpisah di respons       | Lulus
       | Alasan : class "pesan" memakai white-space: pre-wrap di style.css.
W11-08 | Buka proses.php lewat address bar
       | Hasil  : tampil "Gunakan form untuk mengirim data." (405) | Lulus

// 11.7 Checkpoint alur POST dan output
1. Mengapa id bukan kunci kiriman?
   id hanya menghubungkan label (for) dan DOM. Kunci kiriman mengikuti name.
2. Apa fungsi ?? jika kolom tidak dikirim?
   Memakai nilai cadangan "" sehingga tidak terjadi error undefined.
3. Mengapa trim tidak menggantikan encoding?
   trim hanya membuang spasi tepi, sedangkan htmlspecialchars membuat teks
   aman ditampilkan di HTML. Tugas dan bukti ujinya berbeda.
4. Bagian mana yang belum mencegah nama kosong atau email salah jika
   pemeriksaan browser dilewati?
   Validasi isi di server belum ada. Baru ditambahkan di minggu 12.

Batas aplikasi: data hanya ditampilkan, belum disimpan permanen dan belum
ada pengiriman email.

Catatan kerja:
- Yang diubah : proses.php (satu kolom, lalu tiga kolom dengan trim dan
                encoding). name sempat diubah ke nama_lengkap untuk uji
                W11-04, lalu dipulihkan.
- Hasil aktual: tiga nilai tampil sesuai isian, tag HTML tampil literal,
                baris baru tetap terlihat, GET langsung ditolak (405).
- Alasan teknis: PHP membaca kiriman berdasarkan name, bukan id. Output
                diencode agar input pengguna tidak dijalankan sebagai HTML.