# Responsi 2 — Tugas Akhir Praktikum Konsep Pemrograman

> **Deadline: Rabu, 23 Desember 2026 pukul 23.59 WIB**
> Pengumpulan melalui **Google Classroom** (source code + laporan PDF).

---

## Daftar Isi

1. [Deskripsi Tugas](#-deskripsi-tugas)
2. [Pilihan Tema](#-pilihan-tema)
3. [Ketentuan Umum](#-ketentuan-umum)
4. [Ketentuan Penerapan Materi](#-ketentuan-penerapan-materi)
5. [Bobot Penilaian](#-bobot-penilaian)
6. [Ketentuan Laporan](#-ketentuan-laporan)
7. [Teknis Pengumpulan](#-teknis-pengumpulan)
8. [Deadline & Sanksi](#-deadline--sanksi)
9. [FAQ](#-faq)
10. [Kontak Asisten](#-kontak-asisten)

---

## Deskripsi Tugas

Sebagai tugas akhir praktikum, setiap mahasiswa membuat **program berbasis CLI (Command Line Interface) menggunakan bahasa C** dengan memilih **satu tema** dari daftar yang disediakan.

Program yang dibuat harus **menerapkan materi-materi praktikum** yang telah dipelajari selama satu semester. **Semakin banyak dan semakin tepat materi yang diterapkan, semakin tinggi nilai yang diperoleh.**

Materi praktikum yang menjadi acuan:

| No | Materi |
|----|--------|
| 1 | Data Type & Variable |
| 2 | Operators & Expression |
| 3 | Conditional (if, else, switch case, nested if) |
| 4 | Loop (for, while, do while, nested loop) |
| 5 | Array & Multidimensional Array |
| 6 | Function & Procedure |
| 7 | Pointers |
| 8 | String |
| 9 | Struct |
| 10 | Single Linked List |
| 11 | Doubly Linked List & Circular Linked List |
| 12 | Recursion |

---

## Pilihan Tema

Pilih **satu** tema berikut. Setiap tema memiliki **fitur minimal** yang wajib ada. Kolom *saran penerapan materi* hanya sebagai inspirasi, kalian boleh menerapkan materi dengan cara lain selama tepat guna.

### Tema 1 — Sistem Manajemen Perpustakaan
Mengelola data buku dan peminjaman.
- **Fitur minimal:** tambah/hapus/edit buku, cari buku (judul/penulis), pinjam & kembalikan buku, tampilkan riwayat peminjaman, hitung denda keterlambatan.
- **Saran materi:** struct `Buku`, linked list data buku, doubly linked list riwayat peminjaman (maju/mundur), rekursi untuk pencarian/pengurutan, string untuk pencarian judul.

### Tema 2 — Aplikasi Kasir Minimarket
Simulasi transaksi penjualan.
- **Fitur minimal:** kelola daftar produk & stok, input transaksi, hitung total, diskon, dan kembalian, cetak struk, laporan penjualan harian.
- **Saran materi:** linked list untuk keranjang belanja, array 2D untuk rekap penjualan per hari × produk, switch-case menu, rekursi untuk menghitung total keranjang.

### Tema 3 — Sistem Nilai Mahasiswa (KHS)
Mengelola data mahasiswa dan nilai mata kuliah.
- **Fitur minimal:** tambah/hapus mahasiswa, input nilai beberapa mata kuliah, konversi nilai angka → huruf, hitung IPK, ranking mahasiswa, cari mahasiswa berdasarkan NIM/nama.
- **Saran materi:** array 2D nilai (mahasiswa × mata kuliah), nested if untuk konversi nilai huruf, sorting rekursif (quick/merge sort) untuk ranking.

### Tema 4 — Antrean Klinik / Puskesmas
Mengelola antrean dan data pasien.
- **Fitur minimal:** daftar pasien baru, ambil nomor antrean, panggil antrean berikutnya, pasien prioritas (lansia/darurat) dapat menyela, riwayat pasien yang sudah dilayani.
- **Saran materi:** single linked list sebagai antrean, doubly linked list untuk riwayat, circular linked list untuk rotasi jadwal dokter/poli.

### Tema 5 — Reservasi Tiket Bioskop
Pemesanan kursi studio bioskop.
- **Fitur minimal:** tampilkan denah kursi (dalam bentuk grid), pilih film & jadwal, pesan dan batalkan kursi, hitung harga (reguler/weekend/VIP), daftar pemesanan.
- **Saran materi:** array 2D untuk denah kursi, nested loop untuk menampilkan denah, linked list untuk data pemesanan, rekursi untuk mencari kursi kosong berdampingan.

### Tema 6 — Playlist Musik
Pemutar musik sederhana (simulasi, tanpa audio).
- **Fitur minimal:** tambah/hapus lagu, *next* & *previous*, mode *repeat all*, *shuffle*, cari lagu, urutkan berdasarkan judul/durasi, hitung total durasi playlist.
- **Saran materi:** doubly linked list untuk *next/prev*, circular linked list untuk *repeat*, string untuk judul & artis, rekursi untuk menghitung total durasi.

### Tema 7 — Inventaris Gudang
Pencatatan barang masuk dan keluar.
- **Fitur minimal:** tambah/edit/hapus barang, catat barang masuk & keluar, peringatan stok menipis, laporan stok per kategori, riwayat transaksi.
- **Saran materi:** struct bersarang (barang + supplier), array of struct per kategori, linked list riwayat transaksi, pointer untuk *update* stok.

### Tema 8 — Game Berbasis Papan (Minesweeper / Tic-Tac-Toe / Sudoku)
Game sederhana yang dimainkan di terminal.
- **Fitur minimal:** papan permainan berbentuk grid, input langkah pemain, validasi langkah, deteksi menang/kalah, papan skor (*leaderboard*), *undo* langkah.
- **Saran materi:** array 2D untuk papan, rekursi (misal *flood fill* pada Minesweeper atau *backtracking* pada Sudoku), doubly linked list untuk *undo/redo*, linked list untuk leaderboard.

### Tema 9 — Tema Bebas
Praktikan boleh mengajukan tema sendiri **dengan syarat**:
- Program tersebut memenuhi semua materi yang ada.
- Kompleksitas setara dengan tema 1–8.

---

## Ketentuan Umum

1. Tugas dikerjakan secara **individu**.
2. Program ditulis dalam **bahasa C** dan hanya menggunakan **standard library** (`stdio.h`, `stdlib.h`, `string.h`, `math.h`, `time.h`, `ctype.h`, dll.). Library eksternal atau bahasa C++ **tidak diperbolehkan**.
3. Program harus dapat **dikompilasi tanpa error** menggunakan `gcc`. Program yang gagal dikompilasi hanya dinilai dari laporan.
4. Program berbasis **CLI** dengan **menu utama** yang berulang hingga pengguna memilih keluar.
5. Program harus melakukan **validasi input** (misal: pilihan menu tidak valid, angka negatif, data tidak ditemukan) dan tidak *crash* ketika diberi input yang salah.
6. Memori yang dialokasikan dengan `malloc`/`calloc` **wajib dibebaskan** dengan `free` sebelum program selesai.
7. Kode harus **rapi**: indentasi konsisten, nama variabel/fungsi yang jelas, dan diberi **komentar singkat** pada bagian-bagian penting.
8. **Hindari** penggunaan variabel global yang berlebihan.
9. Program harus merupakan **hasil karya sendiri**. Indikasi plagiarisme (antar praktikan maupun dari internet/AI tanpa pemahaman) akan dikenai sanksi sesuai bagian [Deadline & Sanksi](#-deadline--sanksi).

---

## Ketentuan Penerapan Materi

Agar mendapat nilai penuh pada suatu materi, materi tersebut harus diterapkan **sesuai standar minimal** berikut dan **memiliki fungsi nyata di dalam program** (bukan sekadar ditempel tanpa kegunaan).

| No | Materi | Standar Minimal Penerapan |
|----|--------|---------------------------|
| 1 | Data Type & Variable | Menggunakan minimal `int`, `float`/`double`, dan `char`; serta konstanta (`const` atau `#define`). |
| 2 | Operators & Expression | Menggunakan operator aritmatika, relasional, logika, dan penugasan dalam perhitungan yang bermakna (total harga, rata-rata, denda, dll.). |
| 3 | Conditional | Menggunakan `if-else`, **nested if**, dan `switch-case`. |
| 4 | Loop | Menggunakan `for`, `while`, `do-while`, dan **nested loop**. |
| 5 | Array & Multidimensional Array | Menggunakan array 1 dimensi **atau** array 2 dimensi. |
| 6 | Function & Procedure | Minimal **2 fungsi buatan sendiri**, terdiri atas fungsi yang mengembalikan nilai (*function*) dan fungsi `void` (*procedure*), serta menggunakan parameter. |
| 7 | Pointers | Menggunakan *pass by reference*, pointer ke struct, dan alokasi memori dinamis (`malloc`/`free`). |
| 8 | String | Menggunakan fungsi dari `string.h` (misal `strcpy`, `strcmp`, `strlen`, `strcat`) dan input string yang aman (misal `fgets`). |
| 9 | Struct | Minimal **1 struct** yang digunakan sebagai tipe data utama program (array of struct atau node linked list). |
| 10 | Single Linked List | Implementasi operasi **insert, delete, search, dan display**. |
| 11 | Doubly / Circular Linked List | Implementasi **minimal salah satu**, dengan penelusuran maju–mundur (doubly) atau berputar (circular). |
| 12 | Recursion | Minimal **1 fungsi rekursif** yang relevan dengan program (misal pencarian, pengurutan, penelusuran linked list, *flood fill*). Contoh terpisah seperti faktorial yang tidak dipakai program **tidak dihitung**. |

> 💡 **Wajib:** Pada laporan, sertakan **tabel pemetaan materi** yang menunjukkan di fungsi/baris mana setiap materi diterapkan. Materi yang tidak dicantumkan di tabel dapat terlewat saat penilaian.

---

## 📊 Bobot Penilaian

### A. Komponen Nilai

| Komponen | Bobot |
|----------|------:|
| Penerapan Materi | **60%** |
| Fungsionalitas Program | **15%** |
| Kualitas Kode | **10%** |
| Laporan | **15%** |
| **Total** | **100%** |

### B. Rincian Penerapan Materi (60%)

| No | Materi | Poin |
|----|--------|-----:|
| 1 | Data Type & Variable + Operators & Expression | 4 |
| 2 | Conditional | 5 |
| 3 | Loop | 5 |
| 4 | Array & Multidimensional Array | 6 |
| 5 | Function & Procedure | 6 |
| 6 | Pointers | 6 |
| 7 | String | 5 |
| 8 | Struct | 5 |
| 9 | Single Linked List | 6 |
| 10 | Doubly / Circular Linked List | 6 |
| 11 | Recursion | 6 |
| | **Total** | **60** |

Setiap materi dinilai dengan skala berikut:

| Kondisi | Poin yang Didapat |
|---------|-------------------|
| Diterapkan sesuai standar minimal dan berfungsi nyata dalam program | 100% |
| Diterapkan tetapi belum memenuhi standar minimal atau kurang tepat guna | 50% |
| Tidak diterapkan | 0% |

### C. Fungsionalitas Program (15%)
- Seluruh **fitur minimal** tema berjalan dengan benar.
- Program tidak *crash* dan menangani input yang tidak valid.
- Alur menu jelas dan mudah digunakan.

### D. Kualitas Kode (10%)
- Indentasi dan format rapi serta konsisten.
- Penamaan variabel/fungsi deskriptif.
- Komentar pada bagian penting.
- Program modular (tidak menumpuk semua logika di `main`).
- Memori dinamis dibebaskan dengan benar.

### E. Laporan (15%)
- Mengikuti template yang diberikan.
- Kelengkapan isi sesuai [Ketentuan Laporan](#-ketentuan-laporan).
- Penjelasan jelas dan sesuai dengan kode yang dikumpulkan.

---

## Ketentuan Laporan

Laporan dibuat menggunakan **template `.docx` yang dilampirkan di Google Classroom**, kemudian dikumpulkan dalam format **PDF**. Isi laporan minimal:

1. **Cover** — judul program, nama, NIM.
2. **Pendahuluan** — latar belakang dan tujuan program.
3. **Deskripsi Program** — gambaran umum dan daftar fitur.
4. **Alur Program** — flowchart atau diagram alur menu utama.
5. **Struktur Data** — penjelasan struct dan linked list yang digunakan.
6. **Tabel Pemetaan Materi** — materi, nama fungsi, tangkapan layar kode, dan penjelasan singkat penggunaannya.
7. **Penjelasan Kode** — penjelasan fungsi-fungsi penting (bukan menyalin seluruh kode).
8. **Hasil Running Program** — *screenshot* setiap fitur beserta keterangannya.
9. **Kesimpulan** — ringkasan dan kendala yang dihadapi.

Contoh tabel pemetaan materi:

| Materi | Fungsi | Tangkapan Layar | Keterangan |
|--------|--------|-------|------------|
| Recursion | `hitungTotalDurasi()` | (hasil tangkapan layar) | Menjumlahkan durasi lagu dengan menelusuri linked list secara rekursif |
| Doubly Linked List | `nextLagu()`, `prevLagu()` | (hasil tangkapan layar) | Navigasi lagu maju dan mundur |
| ... | ... | ... | ... |

---

## Teknis Pengumpulan

Pengumpulan dilakukan melalui **Google Classroom** pada tugas *Responsi 2*.

### File yang dikumpulkan

| File | Format | Penamaan |
|------|--------|----------|
| Source code | `.c` (jika lebih dari satu file, gabungkan dalam `.zip`) | `NIM_NamaLengkap_Responsi2.c` / `.zip` |
| Laporan | `.pdf` | `NIM_NamaLengkap_Responsi2.pdf` |

Contoh:
```
24123456_BudiSantoso_Responsi2.c
24123456_BudiSantoso_Responsi2.pdf
```

> ⚠️ Pastikan source code yang dikumpulkan adalah **versi yang sama** dengan yang dijelaskan di laporan.

---

## ⏰ Deadline & Sanksi

**📅 Rabu, 23 Desember 2026, pukul 23.59 WIB**

| Pelanggaran | Sanksi |
|-------------|--------|
| Terlambat mengumpulkan | Nilai **0** |
| Program gagal dikompilasi | Komponen Penerapan Materi, Fungsionalitas, dan Kualitas Kode bernilai 0; hanya laporan yang dinilai |
| Tidak mengumpulkan laporan | Komponen Laporan bernilai 0 |
| Plagiarisme / tidak mampu menjelaskan kode sendiri | Nilai **0** untuk seluruh pihak yang terlibat |

---

## FAQ

**Q: Boleh menggunakan AI (ChatGPT, Claude, dll.)?**
A: Boleh sebagai alat bantu belajar, tetapi kode harus dipahami sepenuhnya.

**Q: Apakah wajib menerapkan semua materi?**
A: Tidak wajib, tetapi nilai Penerapan Materi dihitung per materi. Materi yang tidak diterapkan berarti poinnya 0.

**Q: Boleh menambahkan fitur di luar fitur minimal?**
A: Sangat boleh, dan dapat poin bonus.

**Q: Compiler apa yang digunakan saat penilaian?**
A: `gcc`. Pastikan program dapat dikompilasi dengan perintah:
```bash
gcc NIM_NamaLengkap_Responsi2.c -o program
```

**Q: Bolehkah memakai `system("cls")` atau `conio.h`?**
A: `system("cls")`/`system("clear")` boleh. `conio.h` **tidak disarankan** karena bukan standard library dan tidak tersedia di semua sistem operasi.

---

## Kontak Asisten

Jika ada pertanyaan, silakan hubungi asisten praktikum:

Pertanyaan juga dapat diajukan melalui kolom komentar tugas di Google Classroom.

---

<p align="center"><b>Selamat mengerjakan! 🚀</b></p>
