---
title: CSS color-mix(): Campur Warna Tanpa Preprocessor
date: 2026-12-23
excerpt: Fungsi color-mix() di CSS bisa membuat warna hover, border, dan latar lembut dari satu warna dasar, tanpa Sass dan tanpa hitung kode hex manual lagi.
tags: css, tutorial, frontend, web-design
image: https://i.pinimg.com/originals/74/de/f9/74def9253af3f424d1bc5687ae4e7fcc.jpg
---

Dulu kalau butuh versi lebih gelap dari warna tombol buat keadaan hover, pilihannya dua. Hitung sendiri kode hex barunya, atau pakai preprocessor seperti Sass yang punya fungsi darken dan lighten. Sekarang browser bisa melakukannya langsung lewat color-mix().

Fungsi ini mencampur dua warna dengan persentase tertentu, di ruang warna yang kamu pilih. Hasilnya warna baru yang dihitung browser saat halaman dirender. Kalau warna dasarnya berasal dari variabel CSS, turunannya ikut berubah otomatis.

## Sintaks dasarnya pendek

Bentuk paling sederhana seperti ini:

```css
.tombol {
  background: #2563eb;
}

.tombol:hover {
  background: color-mix(in srgb, #2563eb 80%, black);
}
```

Artinya ambil 80 persen warna biru, sisanya 20 persen hitam. Kalau persentase warna kedua tidak ditulis, browser menganggapnya sisa dari 100 persen. Kamu juga boleh menulis dua-duanya, misalnya 70 persen dan 30 persen.

Kata srgb adalah ruang warnanya. Ini ruang warna yang sama dengan hex dan rgb biasa, jadi hasilnya gampang ditebak. Ada pilihan lain seperti hsl, lab, dan oklch. Untuk campuran yang terasa lebih natural di mata, oklch sering memberi hasil lebih enak, terutama saat mencampur warna yang jauh berbeda. Tapi buat mulai, srgb sudah cukup dan perilakunya familiar.

## Kasus paling berguna: satu warna, banyak turunan

Kekuatan aslinya terasa saat digabung variabel CSS. Definisikan satu warna merek, lalu turunkan sisanya:

```css
:root {
  --brand: #7c3aed;
  --brand-gelap: color-mix(in srgb, var(--brand) 78%, black);
  --brand-lembut: color-mix(in srgb, var(--brand) 12%, white);
  --brand-border: color-mix(in srgb, var(--brand) 35%, white);
}

.kartu {
  background: var(--brand-lembut);
  border: 1px solid var(--brand-border);
}

.kartu button {
  background: var(--brand);
  color: white;
}

.kartu button:hover {
  background: var(--brand-gelap);
}
```

Kalau suatu hari warna merek diganti, cukup ubah satu baris --brand. Latar lembut, border, dan hover mengikuti. Ini yang dulu jadi alasan orang memakai Sass, sekarang bisa tanpa alat build tambahan.

![Cat warna yang dicampur, mirip cara color-mix menggabungkan dua warna](https://jimnettes.com/wp-content/uploads/2019/07/mike-petrucci-f6Xv0xs9JWg-unsplash.jpg)

## Membuat warna transparan dari warna yang ada

color-mix juga bisa mencampur dengan transparent. Ini berguna saat kamu punya warna dalam format hex atau variabel, tapi butuh versi tembus pandangnya buat bayangan atau overlay:

```css
.bayangan {
  box-shadow: 0 8px 24px color-mix(in srgb, var(--brand) 35%, transparent);
}
```

Tanpa trik ini, kamu harus menulis ulang warnanya dalam format rgb dengan alpha, dan itu berarti dua tempat yang harus dijaga tetap sama. Dengan color-mix, sumber kebenarannya tetap satu variabel.

## Hal yang perlu diwaspadai

Pertama, hasil campuran di srgb kadang terasa kusam di tengah, terutama campuran warna terang dengan hitam pekat. Kalau hover terasa kotor, coba ruang oklch:

```css
.tombol:hover {
  background: color-mix(in oklch, var(--brand) 82%, black);
}
```

Kedua, jangan campur terlalu banyak turunan sampai paletmu tidak terkendali. Lima turunan dari satu warna itu rapi. Lima belas turunan dengan persentase acak akan susah dirawat, sama saja seperti hex acak.

Ketiga, soal dukungan browser. color-mix sudah didukung browser modern sejak 2023, jadi untuk proyek hari ini umumnya aman. Kalau kamu masih harus melayani browser lama, tulis warna cadangan sebelum baris color-mix, browser lama akan memakai baris pertama dan mengabaikan yang tidak ia kenal:

```css
.tombol:hover {
  background: #1d4ed8;
  background: color-mix(in srgb, #2563eb 80%, black);
}
```

Pola cadangan seperti ini murah dan membuatmu tidak perlu menunggu semua pengguna update browser.

## Mode gelap jadi lebih gampang

Satu pemakaian yang sering terlupakan adalah tema gelap. Daripada menulis palet kedua dari nol, kamu bisa menurunkan warna latar dan teks dari warna dasar yang sama, lalu menukar persentasenya di dalam media query prefers-color-scheme. Warna merek tetap sama, yang berubah hanya campuran gelap terangnya. Hasilnya dua tema terasa satu keluarga, bukan dua desain yang kebetulan berbagi logo. Tetap cek kontras teksnya setelah itu, karena campuran yang terlihat enak belum tentu terbaca jelas untuk semua orang.

Singkatnya, color-mix memindahkan pekerjaan kecil yang dulu butuh preprocessor atau kalkulator warna ke dalam CSS itu sendiri. Satu warna dasar, turunannya dihitung browser. Palet lebih konsisten, dan mengubah tema jadi pekerjaan satu baris.
