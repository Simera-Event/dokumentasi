<title>Catatan rilis sistem dan situs web | Cara Simera</title>

[Beranda](..) &raquo; [Catatan rilis](.) &raquo; 
# Sistem dan situs web (Terbaru)

<blockquote>

**Daftar isi**

<!-- @import "[TOC]" {cmd="toc" depthFrom=2 depthTo=2} -->
<!-- code_chunk_output -->

- [24 Desember 2026](#24-desember-2026)
- [16 Desember 2026](#16-desember-2026)
- [1 Desember 2026](#1-desember-2026)
- [17 November 2026](#17-november-2026)
- [2 November 2026](#2-november-2026)
- [13 Oktober 2026](#13-oktober-2026)
- [29 September 2026](#29-september-2026)
- [15 September 2026](#15-september-2026)
- [1 September 2026](#1-september-2026)
- [18 Agustus 2026](#18-agustus-2026)
- [4 Agustus 2026](#4-agustus-2026)
- [28 Juli 2026](#28-juli-2026)
- [21 Juli 2026](#21-juli-2026)
- [7 Juli 2026](#7-juli-2026)
- [Yang lebih lama](#yang-lebih-lama)
- [Informasi lebih lanjut](#informasi-lebih-lanjut)

<!-- /code_chunk_output -->

</blockquote>

---

## 24 Desember 2026

|           | Sistem  | Situs web |
| --------- |:-------:|:---------:|
| **Versi** |`0f886dc`|`6cb10d6`  |

### Perubahan

**Peningkatan fitur:**
1. Di laporan ringkas, harga akan disembunyikan jika tidak ada satu pun kategori yang diatur harganya
2. Di laporan penukaran dan pintu grafik, aktivitas terkini dapat dipilih antara 3, 5, 8, dan 12 jam
3. Di pengurusan kode penukaran, putus-hubungkan juga akan membatalkan penjualan kode pintu
4. Di sinkronisasi data, alokasi memori serta waktu tunggu ditingkatkan agar pencadangan dapat menanganai acara dengan kode penukaran dan kode pintu yang lebih banyak
5. Penambahan validasi ukuran gambar dari berkas dan kamera saat menambah lampiran

**Perbaikan bug:**
1. Di laporan ringkas, kriteria yang dibuka dari 'Selengkapnya...' hanya dipertahankan ketika memuat ulang halaman untuk pertama kalinya saja
2. Di sinkronisasi data, pencadangan data selalu gagal (efek peningkatan fitur #6 rilis [1 Desember 2026](#1-desember-2026))
3. Halaman pangkalan data sistem belum terhubung dengan peran mana pun

_Tidak ada halaman baru di rilis ini._

### Tangkapan layar

- _Peningkatan fitur #2_
  <br>![gambar](aset/image-86.png)![alt text](image.png)

---

## 16 Desember 2026

|           | Sistem  | Situs web |
| --------- |:-------:|:---------:|
| **Versi** |`a26440d`|`6cb10d6`  |

### Perubahan

**Peningkatan fitur:**
1. Rewrite laporan ringkas, dari model pre-rendered menjadi berbasis API agar bisa dimodifikasi di frontend, termasuk peningkatan sbb:
   1. Di sesuaikan tampilan kategori, fungsi "Temukan" ditambahkan jika ada lebih dari 16 kategori
   2. Di tabel "Gambaran umum setiap kategori", baris subtotal sekarang tersedia jika kategori sedang difilter
   3. Penambahan konfirmasi untuk tetap menggambar tabel "Gambaran umum setiap kategori" jika ada lebih dari 64 kategori
   4. Penambahan tombol "Perbarui" sehingga sekarang laporan dapat diperbarui tanpa harus memuat ulang halaman
   5. Penambahan kotak centang "Perbarui otomatis" sehingga data yang ditampilkan selalu yang terbaru tanpa perlu mengeklik tombol "Perbarui" manual
2. Di laporan, pita untuk sesuaikan ditampilkan dengan scrollbar di tampilan seluler
3. Di tukar kode penukaran dan pakai masuk/keluar kode pintu, kategori yang dipilih akan dipertahankan meskipun sudah berpindah halaman, misal untuk tambah lampiran atau hubungkan dengan kode pintu

**Perbaikan bug:**
1. Di laporan ringkas, jumlah pesanan selalu kosong pada "Gambaran umum" dan pada total dari "Gambaran umum setiap kategori"
2. Saat mengakses halaman versi lama, di laporan, berpindah jenis laporan akan mengarahkan kembali ke halaman versi baru

_Tidak ada halaman baru di rilis ini._

### Tangkapan layar

- _Peningkatan fitur #1.1 dan #1.2_
  <br>![gambar](aset/image-84.png)
- _Peningkatan fitur #1.4 dan #1.5_
  <br>![gambar](aset/image-85.png)

---

## 1 Desember 2026

|           | Sistem  | Situs web |
| --------- |:-------:|:---------:|
| **Versi** |`92fbf95`|`6cb10d6`  |

### Perubahan

**Halaman baru:**
1. Halaman pangkalan data sistem: menampilkan versi, waktu menyala, jumlah sambungan, kueri aktif, dan ukuran penyimpanan.

**Peningkatan fitur:**
1. Di laporan ringkas, kriteria yang dibuka dari 'Selengkapnya...' akan dipertahankan ketika memuat ulang halaman
2. Di laporan ringkas, masing-masing kategori sekarang dapat ditampilkan atau disembunyikan
3. Di tukar kode penukaran, saluran kabar untuk pantauan tukar yang dipilih akan dipertahankan meskipun sudah berpindah halaman, misal untuk tambah lampiran atau hubungkan dengan kode pintu
4. Di pantauan tukar kode penukaran, kode penukaran yang telah ditambah lampiran atau dihubungkan dengan kode pintu akan dihapus dari daftar. Sebaliknya, jika dalam 2 menit masih belum terhapus, kode penukaran tersebut akan ditampilkan dengan warna yang berbeda.
5. Kelola penyimpanan dipindahkan ke bagian 'Sistem', bersama dengan halaman pangkalan data sistem yang baru
6. Perbaikan penanganan koneksi ke database, dan penambahan coba ulang otomatis
7. [Situs web] Di hubungi kami, kontak telepon diganti

**Perbaikan bug:**
1. Di laporan penukaran dan pintu, grafik tidak bisa ditampilkan jika nama kategori mengandung simbol tertentu (seperti ' dan /)
2. Di temukan kode penukaran, dan pengurusan penukaran dan pintu, pencarian kode mungkin menampilkan hasil yang kurang dari yang seharusnya jika kode mengandung simbol tertentu (seperti +)
3. Di temukan kode penukaran, dan pengurusan penukaran dan pintu, pencarian nama mungkin menampilkan hasil yang lebih dari yang seharusnya jika kata kunci mengandung simbol tertentu (seperti %) dan panjangnya kurang dari 5 karakter
4. Terjemahan mungkin terputus jika teks tujuan mengandung simbol tertentu (seperti =)

### Tangkapan layar

- _Halaman baru #1 dan Peningkatan fitur #5_
  <br>![gambar](aset/image-82.png)
- _Halaman baru #1 dan Peningkatan fitur #3_
  <br>![gambar](aset/image-83.png)

---

## 17 November 2026

|           | Sistem  | Situs web |
| --------- |:-------:|:---------:|
| **Versi** |`5c05077`|`fc610db`  |

### Perubahan

**Peningkatan fitur:**
1. Di laporan, alat penyesuaian sekarang bisa dibuka-tutup
2. Di laporan ringkas, penyesuaian untuk sumbu kategori ditampilkan hanya saat dibutuhkan
3. Di laporan ringkas, terdapat tautan untuk melihat gambaran umum per kategori dari satu kriteria, serta untuk kembali ke tampilan awal
4. Memungkinkan pengguna melakukan klik tengah atau memilih dari menu klik kanan untuk membuka tautan di tab baru pada halaman-halaman berikut:
   1. Entri dan pengurusan kode penukaran, pada pilihan penyalur
   2. Hapus data dan kelola penyimpanan, pada pilihan jenis data
   3. Kelola tempat, pada pilihan negara

5. Di pengurusan kode penukaran dan pengurusan kode pintu, waktu diperbarui terakhir dipindah ke bagian atas halaman seperti di laporan
6. [Situs web] Di footer, tautan untuk "Masuk sebagai mitra" telah diarahkan ke server baru

**Perbaikan bug:**
1. Di header, menu tautan dan akun tidak tampil saat diklik
2. [Situs web] Di halaman penjualan, database tidak bisa diakses jika dibuka melalui domain utama tanpa subdomain

_Tidak ada halaman baru di rilis ini._

### Tangkapan layar

- _Peningkatan fitur #1, #2, dan #3_
  <br>![gambar](aset/image-80.png)
- _Peningkatan fitur #5_
  <br>![gambar](aset/image-81.png)

---

## 2 November 2026

|           | Sistem  | Situs web |
| --------- |:-------:|:---------:|
| **Versi** |`80444c0`|`d2f6075`  |

### Perubahan

**Peningkatan fitur:**
1. Revamp laporan
   
   Berpindah antara laporan ringkas dengan rincian tabel dan grafik untuk penukaran dan pintu sekarang bisa dilakukan melalui bilah navigasi sehingga menjadi lebih cepat. Waktu pengambilan laporan sekarang ditampilkan pada halaman. Jenis tindakan (seperti dicetak, dijual, dsb) sekarang bisa disembunyikan sepenuhnya dari tabel, termasuk judulnya, melalui pita pengaturan. Mengeklik pada judul tersebut tidak lagi menyembunyikan baris di bawahnya.
2. Di laporan utama, sekarang terdapat mode gambaran umum yang menampilkan persentase penukaran, pintu, dan pesanan tanpa menyertakan perhitungan per kategori
3. Di laporan utama, sekarang tabel bisa ditranspos di mana kategori berada pada sumbu vertikal, sehingga tabel tidak lagi melebar pada acara yang memiliki banyak kategori
4. Di laporan penukaran, data sekarang bisa dihitung menurut nomor pesanan, baik yang belum ditukar sama sekali, sudah ditukar sebagian, atau ditukar seluruhnya. Jumlah pesanan pada tabel per kategori bisa menjadi tidak akurat dan lebih banyak yang seharusnya (seperti ditampilkan pada tabel per penyalur) jika ada pesanan yang terdiri dari banyak kategori dalam kode penukarannya.
5. Memindai kode menggunakan kamera sekarang mendukung warna QR terbalik, misalnya putih di atas hitam

**Perbaikan bug:**
1. Di tukar kode penukaran dan daftar lengkap pesanan, halaman tidak bisa dibuka jika pengguna terhubung dengan salah satu penyalur
2. Di hapus data, halaman tidak bisa dibuka jika nama acara mengandung simbol tertentu
3. Tampilan kamera memunculkan gambar dari kamera telefoto, bukan kamera belakang biasa, saat memindai kode menggunakan kamera (khusus iOS)

_Tidak ada halaman baru di rilis ini._

### Tangkapan layar

- _Peningkatan fitur #1 - Sebelum_
  <br>![gambar](aset/image-76.png)
- _Peningkatan fitur #1 - Sesudah_
  <br>![gambar](aset/image-77.png)
- _Peningkatan fitur #2 dan #3_
  <br>![gambar](aset/image-78.png)
- _Peningkatan fitur #4_
  <br>![gambar](aset/image-79.png)

---

## 13 Oktober 2026

|           | Sistem  | Situs web |
| --------- |:-------:|:---------:|
| **Versi** |`1097703`|`d2f6075`  |

### Perubahan

**Peningkatan fitur:**
1. Di laporan acara bagian rincian grafik, aktivitas terkini sekarang dipecah menjadi dua:
   1. Periodik
      
      Ini adalah aktivitas terkini yang sudah ada. Jumlah yang ditampilkan adalah yang hanya terjadi pada menit tersebut, sehinga grafiknya bisa naik, mendatar, maupun turun. Bisa digunakan untuk mengetahui kapan aktivitas mulai meningkat atau melandai.
   2. Kumulatif
      
      Ini adalah aktivitas terkini yang baru. Jumlah yang ditampilkan adalah gabungan dari awal hingga menit tersebut, sehingga grafiknya hanya bisa naik atau mendatar. Bisa digunakan untuk mengetahui kapan kode terproses sudah mencapai 25, 50%, atau 75%.
2. Di entri kode penukaran dan siapkan kode pintu, pengguna akan diberikan informasi saat panjang kode yang dimasukkan melebihi batas 
3. Di entri kode penukaran dan jual kode pintu, pilihan jumlah kolom info tambahan ditingkatkan menjadi 5 mengikuti jumlah lampiran
4. Di pengurusan kode penukaran, kode penukaran dapat dihubungkan kembali maupun diputus hubungannya dengan kode pintu. Ini menyelesaikan masalah sebelumnya di mana kode penukaran lupa dihubungkan saat penukaran dan sudah hilang dari riwayat, maupun kode penukaran masih terhubung meskipun penukarannya telah dibatalkan.
5. Di sinkronisasi data, data rehat kode pintu (waktu pakai keluar dan masuk kembali), serta pantauan kode penukaran sekarang (kabar per saluran) dapat dipulihkan ke sistem lokal
6. Perubahan gaya bawaan jika sistem berjalan pada URL dengan akhiran ".lan" dan ".offline"
7. Pelacakan jumlah hit dan ukuran data per sesi pengguna untuk analisis serangan
8. Optimasi pengurutan kolom tabel untuk tipe data teks, waktu, dan angka dengan memindah JavaScript dari inline ke eksternal

**Perbaikan bug:**
1. Di judul tab, judul dari halaman yang sedang dibuka gagal ditampilkan di samping nama acara jika nama acara mengandung tanda petik
2. Di pengurusan kode penukaran, nomor pesanan tidak bisa diurutkan
3. Di pengurusan kode penukaran, nomor kursi dan nama pembeli tidak bisa ditelusuri

_Tidak ada halaman baru di rilis ini._

### Tangkapan layar

- _Peningkatan fitur #1_
  <br>![gambar](aset/image-72.png)
- _Peningkatan fitur #4 - Hubungkan_
  <br>![gambar](aset/image-73.png)
- _Peningkatan fitur #4 - Putus-hubungkan_
  <br>![gambar](aset/image-74.png)
- _Peningkatan fitur #7_
  <br>![gambar](aset/image-75.png)

---

## 29 September 2026

|           | Sistem  | Situs web |
| --------- |:-------:|:---------:|
| **Versi** |`e2a55e3`|`d2f6075`  |

### Perubahan

**Halaman baru:**
1. Halaman pengurusan kode penukaran. Fungsi daftar lengkap kode penukaran sekarang berada di halaman ini. Dengan perubahan dan penambahan fitur sbb:
   1. Beranda
      
      Ini adalah fitur baru di mana tindakan terhadap kode penukaran dapat dipilih. Di antaranya adalah: telusuri, unduh, jelajahi, dan buat undian. Ini menyelesaikan masalah sebelumnya di mana filter tidak dapat dilakukan saat jumlah kode penukaran yang dientri terlalu banyak, karena sistem harus menunggu seluruh kode selesai diambil terlebih dahulu.
   2. Telusuri
      
      Ini adalah pengganti fitur filter dari halaman daftar lengkap kode penukaran terdahulu. Fitur ini sekarang dilengkapi dengan pilihan untuk memindai lewat kamera maupun NFC agar lebih nyaman digunakan pada laptop tanpa alat scanner. Selain itu, fitur ini akan selalu mengambil data terbaru ketika penelusuran dilakukan. Ini menyelesaikan masalah sebelumnya di mana data yang ditampilkan setelah filter mungkin usang, karena data hanya diambil sekali saat memuat halaman di awal dan tidak diambil ulang saat filter dilakukan ataupun diubah.
   3. Unduh semua ke CSV
      
      Ini adalah fitur dengan nama yang sama dari halaman daftar lengkap kode penukaran terdahulu. Fitur ini sekarang dilengkapi dengan pilihan untuk mengunduh dengan kolom hanya berisi kode dan nomor kursinya saja (misal untuk keperluan percetakan), ataupun dengan baris hanya berisi kode yang terhubung ke kode pintu (misal untuk keperluan pelacakan).
   4. Jelajahi (bagian dari Lain-lain)
      
      Ini adalah pengganti fitur utama dari halaman daftar lengkap kode penukaran terdahulu. Fitur ini sekarang dilengkapi dengan pilihan untuk mengurutkan tabel berdasarkan kolom tertentu, dan tindakan tambahan di ujung kolom untuk: lihat (kode QR), salin kode, salin rincian (kode beserta kategori, kursi, penyalur, dan nomor pesanan), blokir/lepas blokir, tukar/hubungkan, dan batal tukar/hapus. Pilihan tindakan yang tersedia akan mengikuti kondisi dari masing-masing kode penukaran.
   5. Lain-lain
      
      Fitur buat undian dari halaman daftar lengkap kode penukaran terdahulu sekarang berada di bagian ini. Tidak ada perubahan di sini.

**Peningkatan fitur:**
1. Di menu samping, link halaman yang ditampilkan hanya yang berkaitan dengan pengarsipan jika pengarsipan kode lama sebelum revamp sedang dibuka
2. Di temukan kode penukaran, tukar kode penukaran, dan hapus data, pilihan penyalur sekarang diurutkan berdasarkan abjad
3. Di daftar lengkap kode penukaran, sekarang bisa menampilkan kode yang dihubungkan ke kode pintu saja ataupun sebaliknya
4. Di sinkronisasi data, pengguna yang menyiapkan, mencetak, menjual, dan memakai masuk/keluar kode pintu, serta mengentri dan menukar kode penukaran akan diatur ke pengguna yang melakukan pemulihan data ke sistem lokal karena ada perbedaan urutan pengguna pada data

**Perbaikan bug:**
1. Di pengurusan kode pintu, nama pembeli dengan 5 huruf atau kurang tidak bisa ditelusuri
2. Di daftar lengkap kode penukaran, pilihan kategori tidak menampilkan jumlah kode sesuai penyalur yang sedang dipilih (efek peningkatan fitur #3 rilis [1 September 2026](#1-september-2026))

### Tangkapan layar

- _Halaman baru #1 - Beranda_
  <br>![gambar](aset/image-69.png)
- _Halaman baru #1 - Jelajahi_
  <br>![gambar](aset/image-70.png)
- _Peningkatan fitur #3_
  <br>![gambar](aset/image-71.png)

---

## 15 September 2026

|           | Sistem  | Situs web |
| --------- |:-------:|:---------:|
| **Versi** |`b605c76`|`d2f6075`  |

### Perubahan

**Halaman baru:**
1. Halaman pengurusan kode pintu. Fungsi daftar lengkap kode pintu sekarang berada di halaman ini. Dengan perubahan dan penambahan fitur sbb:
   1. Beranda
      
      Ini adalah fitur baru di mana tindakan terhadap kode pintu dapat dipilih. Di antaranya adalah: telusuri, unduh, jelajahi, dan tindakan lain seperti buat undian atau paksa pakai keluar. Ini menyelesaikan masalah sebelumnya di mana filter tidak dapat dilakukan saat jumlah kode pintu yang disiapkan terlalu banyak, karena sistem harus menunggu seluruh kode selesai diambil terlebih dahulu.
   2. Telusuri
      
      Ini adalah pengganti fitur filter dari halaman daftar lengkap kode pintu terdahulu. Fitur ini sekarang dilengkapi dengan pilihan untuk memindai lewat kamera maupun NFC agar lebih nyaman digunakan pada laptop tanpa alat scanner. Selain itu, fitur ini akan selalu mengambil data terbaru ketika penelusuran dilakukan. Ini menyelesaikan masalah sebelumnya di mana data yang ditampilkan setelah filter mungkin usang, karena data hanya diambil sekali saat memuat halaman di awal dan tidak diambil ulang saat filter dilakukan ataupun diubah.
   3. Unduh semua ke CSV
      
      Ini adalah fitur dengan nama yang sama dari halaman daftar lengkap kode pintu terdahulu. Fitur ini sekarang dilengkapi dengan pilihan untuk mengunduh dengan kolom hanya berisi kode dan nomor kursinya saja (misal untuk keperluan percetakan), ataupun dengan baris hanya berisi kode yang diblokir (misal untuk keperluan pelacakan).
   4. Jelajahi (bagian dari Lain-lain)
      
      Ini adalah pengganti fitur utama dari halaman daftar lengkap kode pintu terdahulu. Fitur ini sekarang dilengkapi dengan pilihan untuk mengurutkan tabel berdasarkan kolom tertentu, dan tindakan tambahan di ujung kolom untuk: lihat (kode QR), salin kode, salin rincian (kode beserta kategori dan kursi), blokir/lepas blokir, pakai masuk/pakai keluar, dan batal pakai/hapus. Pilihan tindakan yang tersedia akan mengikuti kondisi dari masing-masing kode pintu.
   5. Lain-lain
      
      Fitur buat undian dan paksa pakai keluar dari halaman daftar lengkap kode pintu terdahulu sekarang berada di bagian ini. Tidak ada perubahan di sini.

**Peningkatan fitur:**
1. Di judul tab, judul dari halaman yang sedang dibuka akan ditampilkan di samping nama acara untuk mempermudah navigasi pada browser
2. Di menu samping, tampilan otomatis bergeser ke link halaman yang sedang dibuka sehingga akan tetap terlihat meski ada di urutan bawah
3. Di daftar lengkap kode penukaran dan kode pintu, sekarang bisa menampilkan kode yang diblokir saja ataupun sebaliknya

**Perbaikan bug:**
1. Di kelola tempat (pilihan negara), kelola penyimpanan (pilihan jenis lampiran dan log), dan hapus data (jenis data), tidak bisa dinavigasi menggunakan keyboard
2. Di entri kode penukaran dan siapkan kode pintu, pilihan kategori tidak bisa dinavigasi menggunakan keyboard

### Tangkapan layar

- _Halaman baru #1 - Beranda_
  <br>![gambar](aset/image-65.png)
- _Halaman baru #1 - Jelajahi_
  <br>![gambar](aset/image-66.png)
- _Peningkatan fitur #1_
  <br>![gambar](aset/image-67.png)
- _Peningkatan fitur #3_
  <br>![gambar](aset/image-68.png)

---

## 1 September 2026

|           | Sistem  | Situs web |
| --------- |:-------:|:---------:|
| **Versi** |`7027bf8`|`d2f6075`  |

### Perubahan

**Peningkatan fitur:**
1. Di kelola pengguna, daftar pengguna dapat diurutkan menurut terakhir masuk
2. Di pakai masuk/keluar kode pintu, halaman siap menerima kode yang dikirim dari halaman lain (mengikuti tukar kode penukaran yang menerima kode dari halaman temukan)
3. Di daftar lengkap kode penukaran, buat undian sekarang sudah bisa dilakukan (mengikuti daftar lengkap kode pintu)
4. Di sinkronisasi data, data kode pintu dari sistem lokal bisa dicadangkan dengan format seluler untuk dipulihkan ke sistem online

**Perbaikan bug:**
1. Di entri kode penukaran, saat dijalankan di lokal, hanya baris pertama yang dapat dientri lalu muncul kotak peringatan (efek peningkatan fitur #1 rilis [18 Agustus 2026](#18-agustus-2026))
2. Di cetak pesanan, kirim tautan dan log akses berhenti befungsi (efek peningkatan fitur #4 rilis [8 Juni 2026](./utama_2026H1#8-juni-2026))
3. Di menu-menu kelola, kolom dengan angka yang sama muncul lebih dari satu kali pada tabel tidak dapat diurutkan

_Tidak ada halaman baru di rilis ini._

---

## 18 Agustus 2026

|           | Sistem  | Situs web |
| --------- |:-------:|:---------:|
| **Versi** |`1fbfae0`|`d2f6075`  |

### Perubahan

**Peningkatan fitur:**
1. Di entri kode penukaran dan siapkan kode pintu, log kueri dinonaktifkan agar tidak memenuhi penyimpanan
2. Di kelola acara, proyek acara dapat dibuka/ditutup/dialihkan (tergantung acara yang sedang dibuka) dan halaman penjualan di situs web dapat dibuka secara langsung saat sedang melihat rincian acara
3. Di beranda, sekarang acara yang sedang dibuka proyeknya dapat diubah dengan mengeklik tombol "Ubah"
4. Di judul tab dan header, tersedia indikator tambahan jika mengakses lingkungan uji coba
5. Tersedia indikator tambahan pada log kueri sistem jika berasal dari lingkungan uji coba
6. [Situs web] Pemisahan ketergantungan dengan sistem utama agar mendukung konfigurasi server baru (keperluan migrasi)

**Perbaikan bug:**
1. Nama acara di header tidak otomatis berubah setelah mengubah nama acara yang sedang dibuka proyeknya

_Tidak ada halaman baru di rilis ini._

### Tangkapan layar

- _Peningkatan fitur #2_
  <br>![gambar](aset/image-63.png)
- _Peningkatan fitur #4_
  <br>![gambar](aset/image-64.png)

---

## 4 Agustus 2026

|           | Sistem  | Situs web |
| --------- |:-------:|:---------:|
| **Versi** |`e3e3d29`|`eed1ac0`  |

### Perubahan

**Peningkatan fitur:**
1. Di daftar lengkap kode pintu, informasi jumlah pakai dipindah dari kolom "status" ke "durasi".

   Informasi jumlah pakai (dan durasi) akan muncul tanpa memedulikan status kode pintu, asalkan sudah pernah dipakai keluar. Dulu, jumlah pakai tidak muncul jika statusnya adalah diblokir. Sekarang, informasi status menjadi jelas karena tidak akan berubah menjadi jumlah pakai lagi jika statusnya adalah aktif.
2. Optimasi kueri saat hapus kategori di pengaturan acara
3. Optimasi rendering menu di header dengan memindah JavaScript dari inline ke eksternal

**Perbaikan bug:**
1. Di daftar kode pintu, durasi gagal ditampilkan saat diklik (efek peningkatan fitur #4 rilis [8 Juni 2026](./utama_2026H1#8-juni-2026))
2. Di entri kode penukaran dan jual kode pintu, kotak teks tidak dapat diisi dan ketikan muncul di panel pemindai kode (efek rilis 30 Desember 2024)
3. Tampilan kamera tidak muncul setelah dibuka untuk kedua kalinya dan seterusnya saat menambah lampiran menggunakan kamera (khusus Chrome)

_Tidak ada halaman baru di rilis ini._

### Tangkapan layar

- _Peningkatan fitur #1_
  <br>![gambar](aset/image-62.png)

---

## 28 Juli 2026

|           | Sistem  | Situs web |
| --------- |:-------:|:---------:|
| **Versi** |`eaef779`|`eed1ac0`  |

### Perubahan

**Peningkatan fitur:**
1. Pengarsipan kode lama sebelum revamp (lanjutan). API lama dipisahkan dari API yang digunakan saat ini.
2. Penyesuaian fungsi remot ke peladen lokal karena ada perubahan di sisi pihak ketiga
3. Penyesuaian kamera yang digunakan untuk memindai dan menambah lampiran jika perangkat memiliki banyak kamera
4. Optimasi kueri di perhitungan jumlah kode penukaran dan kode pintu per kategori

**Perbaikan bug:**
1. Muncul kotak peringatan saat menambah lampiran menggunakan kamera (efek peningkatan fitur #3 rilis [7 Juli 2026](#7-juli-2026))

_Tidak ada halaman baru di rilis ini._

---

## 21 Juli 2026

|           | Sistem  | Situs web |
| --------- |:-------:|:---------:|
| **Versi** |`eb8facc`|`eed1ac0`  |

### Perubahan

**Peningkatan fitur:**
1. Pengarsipan kode lama sebelum revamp. Versi lama dari beranda, menu kelola acara, kelola pengguna, entri kode penukaran, dan siapkan kode pintu bisa diakses dengan URL khusus.

**Perbaikan bug:**
1. Muncul kotak peringatan terus menerus saat pemindai kamera tidak menemukan kode QR atau barcode (efek peningkatan fitur #3 rilis [7 Juli 2026](#7-juli-2026))

_Tidak ada halaman baru di rilis ini._

---

## 7 Juli 2026

|           | Sistem  | Situs web |
| --------- |:-------:|:---------:|
| **Versi** |`ecdafd2`|`eed1ac0`  |

### Perubahan

**Peningkatan fitur:**
1. Revamp entri kode penukaran
   
   Informasi nama penyalur yang aktif kini ditampilkan. Berpindah penyalur dan kategori sekarang tidak memerlukan muat ulang halaman sehingga menjadi lebih cepat.
2. Implementasi model voucer untuk buat/perbarui/hapus data di entri kode penukaran, bayar pesanan, dan hapus data
3. Optimasi pemindaian kamera dan NFC serta opsi layar penuh di semua halaman dengan memindah JavaScript dari inline ke eksternal
4. Optimasi foto via kamera dan unggah berkas di semua halaman dengan memindah JavaScript dari inline ke eksternal

_Tidak ada halaman baru dan perbaikan bug di rilis ini._

---

## Yang lebih lama

- [2026 H1](./utama_2026H1)

---

## Informasi lebih lanjut

Silakan buka diskusi di grup "System Update", atau hubungi William Surya Permana.

---

_Akhir dari dokumen_ &#x7C; [Kembali ke atas](#)
