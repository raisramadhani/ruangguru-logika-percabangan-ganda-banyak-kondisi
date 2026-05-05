# Pembahasan Quiz Logika Percabangan

**1. Jawaban: B. Mengecek satu syarat tetapi memiliki dua kemungkinan hasil yang berbeda.**

- Percabangan ganda (_IF-THEN-ELSE_) memecah satu kondisi menjadi dua jalan.
- Jalan pertama jika syaratnya terpenuhi (_True_), dan jalan kedua jika gagal (_False_).

**2. Jawaban: Belah Ketupat (Diamond)**

- Dalam Flowchart, belah ketupat adalah simbol _Decision_ (Keputusan).
- Simbol ini khusus untuk menanyakan syarat, yang menghasilkan panah "Ya" dan "Tidak".

**3. Jawaban: A dan C**

- Opsi A dan C adalah kondisi percabangan ganda karena ada 1 syarat yang memicu 2 tindakan berbeda.
- Opsi B adalah logika linear (lurus, tidak ada pilihan).
- Opsi D adalah _looping_ (perulangan statis tanpa syarat).

**4. Jawaban: C. Aplikasi hanya akan menjalankan aksi pada kondisi BENAR yang letaknya paling atas, lalu mengabaikan sisanya.**

- Dalam logika percabangan, program selalu mengecek syarat secara berurutan dari atas ke bawah.
- Begitu program menemukan satu syarat pertama yang bernilai _TRUE_, ia akan langsung mengeksekusi aksinya dan otomatis keluar dari blok percabangan tersebut tanpa mengecek kondisi `else if` di bawahnya lagi.

**5. Jawaban: ELSE**

- Jalur `THEN` hanya dijalankan jika syarat bernilai _TRUE_ (Benar).
- Jalur `ELSE` dijalankan otomatis apabila syarat yang diminta bernilai _FALSE_ (Salah).

**6. Jawaban: B. Diperiksa secara berurutan dari atas ke bawah.**

- Komputer mengecek dari tumpukan blok paling atas.
- Begitu komputer menemukan syarat yang cocok (_True_), ia mengeksekusi aksinya dan berhenti mengecek syarat-syarat di bawahnya.

**7. Jawaban: B, C, dan D**

- Opsi B, C, dan D benar.
- Opsi A salah karena simbol `=` dibaca "Sama Dengan", bukan "Lebih Besar".

**8. Jawaban: <= atau ≤**

- Kata "Maksimal 100" artinya batas tertingginya adalah 100 (100 masih diperbolehkan).
- Oleh karena itu, kita menggunakan operator "Lebih Kecil atau Sama Dengan".

**9. Jawaban: C. Ikon gear (mutator)**

- Ikon roda gigi biru pada blok di App Inventor disebut _Mutator_.
- Fungsinya untuk membuka menu tambahan guna menyisipkan ranting blok `Else If` atau `Else`.

**10. Jawaban: Tolak Transaksi**

- Syarat yang diuji: Saldo (100.000) >= Tarikan (150.000).
- Pernyataan ini bernilai _FALSE_ (Uang tidak cukup).
- Karena _False_, sistem mengabaikan `THEN` dan langsung menjalankan `ELSE` (Tolak Transaksi).

**11. Jawaban: C. Bagian di paling akhir yang menampung dan mengeksekusi sisa kemungkinan...**

- `ELSE` tidak punya syarat pengujian khusus.
- Ia bertindak sebagai "keranjang sampah" yang menangkap semua kondisi yang terbuang/gagal dari bagian `IF` maupun `Else If` di atasnya.

**12. Jawaban: B. LULUS**

- Urutan pengecekan:
  1. Apakah 80 >= 85? _FALSE_. (Lanjut ke bawah).
  2. Apakah 80 >= 75? _TRUE_. -> Langsung cetak **LULUS**.
  3. Pengecekan di bawahnya otomatis diabaikan.

**13. Jawaban: Math**

- Blok berwarna biru di App Inventor yang bersimbol `=` dan panah _dropdown_ untuk mengubah ke `>`, `<` berasal dari kategori _Math_ (Matematika).

**14. Jawaban: B. Pengecekan bernilai FALSE, mencetak "BELI"**

- Syarat: Uang (5000) < Harga (2000).
- Pernyataan 5000 lebih kecil dari 2000 adalah _FALSE_.
- Oleh karena _False_, maka program lari ke jalur `ELSE` dan mencetak tulisan "BELI".

**15. Jawaban: A, B, dan D**

- Opsi C salah, karena jika _IF_ teratas sudah _TRUE_, blok _Else If_ di bawahnya pasti akan diabaikan (tidak akan pernah dijalankan).

**16. Jawaban: Maka / Lakukan aksi berikut...**

- Kata _THEN_ (maka) berfungsi sebagai pembatas antara pertanyaan (syarat) dengan jawaban (aksi/tindakan yang harus dilakukan oleh aplikasi).

**17. Jawaban: D. Alarm Berbunyi**

- Sistem membandingkan teks. Teks "buka pintu" (huruf kecil) tidak sama dengan "Buka Pintu" (huruf kapital).
- Karena tidak identik (_FALSE_), sistem langsung menjalankan kondisi _ELSE_, yaitu Alarm Berbunyi.

**18. Jawaban: C. Tidak melakukan apa-apa atau melewatkan instruksi**

- Baterai tepat 20%. Syarat 20 < 20 bernilai _FALSE_.
- Karena tidak ada penampung khusus (`ELSE`) jika kondisinya gagal, komputer akan membiarkannya dan melompat membaca blok kode selanjutnya.

**19. Jawaban: A (Else) dan B (Else If)**

- Mutator pada blok IF hanya berisi potongan _Else_ dan _Else If_ untuk disusun menjadi satu kesatuan logika yang panjang.

**20. Jawaban: Boolean / Logika**

- Operator perbandingan selalu menghasilkan _Boolean_.
- _Boolean_ adalah tipe nilai yang sangat sederhana, isinya hanya dua kemungkinan: _TRUE_ (Benar) atau _FALSE_ (Salah).
