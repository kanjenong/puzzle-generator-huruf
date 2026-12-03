<p align="center">
  <img src="./assets/readme/hero.svg" width="100%" alt="Puzzle Generator Huruf: ketik daftar kata, dapat lembar cari kata siap cetak, lengkap dengan kunci jawaban">
</p>

<p align="center">
  <img src="./assets/readme/aplikasi.png" width="100%" alt="Tampilan aplikasi: panel pengaturan di kiri, kisi huruf 12 × 12 di kanan dengan kunci jawaban disorot kuning">
</p>

<p align="center"><sub>Tangkapan layar aplikasi dengan kunci jawaban ditampilkan. Kata-katanya (nama hewan) adalah data contoh.</sub></p>

## Apa ini

Puzzle Generator Huruf adalah satu halaman web untuk membuat puzzle cari kata (*word search*). Anda mengetik daftar kata, aplikasi menyembunyikannya di dalam kisi huruf acak, lalu hasilnya bisa disimpan sebagai gambar atau dicetak. Kunci jawabannya bisa ditampilkan dan disimpan terpisah.

Semuanya ada di satu berkas, `index.html`. Tidak ada yang perlu dipasang dan tidak ada server.

## Hasilnya

<p align="center">
  <img src="./assets/readme/hasil-puzzle.png" width="49%" alt="Lembar puzzle: kisi huruf 12 × 12 tanpa sorotan">
  <img src="./assets/readme/hasil-kunci-jawaban.png" width="49%" alt="Kunci jawaban: kisi yang sama dengan enam kata disorot kuning">
</p>

<p align="center"><sub>Kiri: lembar puzzle. Kanan: kunci jawaban dari susunan yang sama. Kata contoh: KUCING, GAJAH, HARIMAU, KELINCI, BURUNG, JERAPAH.</sub></p>

## Cara pakai

<p align="center">
  <img src="./assets/readme/alur.svg" width="100%" alt="Tiga langkah: tulis daftar kata, atur grid dan huruf, lalu simpan atau cetak">
</p>

1. Unduh `index.html` dari repo ini (atau clone repo-nya), lalu buka di browser dengan klik dua kali.

   ```bash
   git clone https://github.com/kanjenong/puzzle-generator-huruf.git
   ```

2. Isi **Daftar Kata**, dipisah koma atau enter.
3. Atur jumlah kolom dan baris, jenis font, ukuran huruf, dan kerenggangan bila perlu.
4. Klik **Generate Acak Kata**. Klik lagi kalau ingin susunan yang lain.
5. Klik **Simpan sebagai PNG** untuk mengunduh gambar, atau **Print / Simpan PDF** untuk mencetak.
6. Untuk kunci jawaban, klik **Tampilkan Jawaban** dulu, lalu simpan atau cetak sekali lagi.

Halaman ini memuat Tailwind CSS, html2canvas, dan Google Fonts dari internet, jadi perlu koneksi saat dibuka.

## Bagaimana kata ditempatkan

<p align="center">
  <img src="./assets/readme/arah-kata.svg" width="100%" alt="Tiga arah penempatan kata: mendatar ke kanan, menurun ke bawah, dan diagonal ke kanan bawah">
</p>

- Kata hanya ditulis maju ke tiga arah di atas. Tidak ada kata yang terbalik.
- Kata tidak saling berpotongan dan tidak saling menempel. Selalu ada jarak minimal satu kotak di antara dua kata.
- Kata terpanjang ditempatkan lebih dulu. Kotak yang tersisa diisi huruf acak A–Z.
- Huruf kecil diubah menjadi kapital, spasi di dalam kata dihapus (`RUMAH SAKIT` menjadi `RUMAHSAKIT`), dan kata yang sama hanya dipakai sekali.

## Pengaturan

| Pengaturan | Bawaan | Rentang isian |
| --- | --- | --- |
| Jumlah kolom dan baris | 12 × 12 | 5 sampai 30 |
| Ukuran huruf | 28 | 10 sampai 72 |
| Kerenggangan antarhuruf | 16 | 0 sampai 50 |
| Jenis font | Open Sans | Open Sans, Poppins, Monospace (Roboto Mono), Arial, Times New Roman |

Berkas PNG disimpan pada resolusi dua kali ukuran layar, dengan nama `Tebak_Kata.png` untuk puzzle dan `Kunci_Jawaban_Tebak_Kata.png` saat jawaban sedang ditampilkan. Saat dicetak, panel pengaturan disembunyikan sehingga hanya kisi huruf yang keluar.

## Batasan

- **Daftar kata tidak ikut tercetak.** PNG dan hasil cetak hanya berisi kisi huruf. Kalau lembar kerja Anda butuh daftar kata yang dicari, tambahkan sendiri.
- **Susunan tidak bisa diulang.** Setiap klik Generate menghasilkan susunan baru dan yang lama hilang. Simpan puzzle dan kunci jawabannya sebelum generate ulang.
- **Kisi bisa kehabisan tempat.** Karena kata tidak boleh menempel, banyak kata di kisi kecil bisa gagal ditempatkan. Aplikasi akan menampilkan pesan dan meminta kolom atau baris diperbesar. Kata yang lebih panjang dari sisi terpanjang kisi juga ditolak.
- **Huruf pengisi benar-benar acak.** Bisa saja huruf-huruf itu kebetulan membentuk kata lain di luar daftar.
- **Kunci jawaban menyorot kotak, bukan kata.** Semua huruf jawaban diberi sorotan yang sama, tanpa garis pemisah per kata.
- **Antarmuka hanya berbahasa Indonesia**, dan repo ini belum punya berkas lisensi.
