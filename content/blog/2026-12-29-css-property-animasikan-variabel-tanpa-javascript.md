---
title: CSS @property, Animasikan Variabel Tanpa JavaScript
date: 2026-12-29
excerpt: Variabel CSS biasanya tidak bisa dianimasikan dengan mulus. Dengan @property kamu bisa mendaftarkan tipenya, lalu gradien dan sudut ikut bergerak halus.
tags: css, tutorial, animasi, frontend
image: https://www.editordeimagenes.com/imagenes/en/css-gradient-generator-og.jpg
---

Pernah bikin tombol dengan gradien, lalu ingin gradiensinya bergeser halus saat hover? Kamu pasang transition, berharap warnanya mengalir, tapi yang terjadi justru warnanya lompat seketika. Bukan salahmu. Secara bawaan, browser tidak tahu variabel CSS itu isinya warna, angka, atau teks acak, jadi dia tidak berani menginterpolasi di antaranya.

Di sinilah @property masuk. Aturan ini memungkinkan kamu mendaftarkan variabel CSS lengkap dengan tipenya. Begitu browser tahu variabel itu warna atau sudut atau panjang, dia bisa menganimasikannya langkah demi langkah seperti properti biasa.

## Daftarkan dulu variabelnya

Sintaksnya mirip mendaftarkan sesuatu ke browser. Kamu sebutkan nama variabel, tipe datanya lewat syntax, apakah dia diwariskan ke elemen anak, dan nilai awalnya.

```css
@property --sudut {
  syntax: "<angle>";
  inherits: false;
  initial-value: 0deg;
}
```

Tiga baris di dalam itu wajib ada semua. Kalau salah satu hilang, seluruh aturan dianggap tidak valid dan variabelmu kembali jadi variabel biasa yang tidak bisa dianimasikan. Nilai initial-value juga harus cocok dengan tipe yang kamu deklarasikan, jadi untuk <angle> tulis 0deg, bukan sekadar 0.

## Contoh gradien yang berputar

Setelah terdaftar, variabelnya dipakai seperti biasa, bedanya sekarang transition bekerja.

```css
.kartu {
  --sudut: 0deg;
  background: linear-gradient(var(--sudut), #7c3aed, #ec4899);
  transition: --sudut 0.6s ease;
}

.kartu:hover {
  --sudut: 180deg;
}
```

Tanpa @property, hover akan mengganti gradien secara mendadak. Dengan @property, sudutnya berputar dari 0 ke 180 derajat selama 0,6 detik dan gradiensinya ikut menyapu. Efek yang sama bisa dipakai untuk animasi tanpa henti memakai keyframes.

```css
@keyframes putar {
  to { --sudut: 360deg; }
}

.kartu {
  animation: putar 4s linear infinite;
}
```

![Contoh gradien CSS dengan kode di sampingnya](https://assets.awwwards.com/awards/external/2021/05/60ae08260d2ab793396095.jpg)

## Tipe yang sering kepakai

Selain <angle>, ada beberapa tipe yang praktis. <color> untuk transisi warna yang dipakai di banyak tempat sekaligus, misalnya satu variabel tema yang berubah saat mode gelap aktif. <length> dan <percentage> cocok untuk ukuran dan posisi. <number> berguna untuk nilai seperti opacity versi kustom atau pengali skala.

Ada juga pola yang sering dipakai untuk border gradien beranimasi. Kamu buat variabel sudut, lalu pakai conic-gradient dengan sudut itu sebagai latar, dan elemen di dalamnya diberi latar solid sehingga yang terlihat hanya tepinya. Hasilnya border yang warnanya berputar mengelilingi kartu, tanpa JavaScript sama sekali dan tanpa elemen tambahan.

Perlu diingat, inherits menentukan apakah nilai variabel turun ke elemen anak. Untuk variabel animasi lokal seperti sudut gradien, false biasanya pilihan yang benar, karena kamu tidak ingin animasi di kartu induk ikut mengubah semua anaknya. Untuk variabel tema global, true lebih masuk akal.

## Dukungan browser dan fallback

Kabar baiknya, @property sudah didukung browser berbasis Chromium sejak lama, Safari menyusul, dan Firefox menambahkan dukungannya belakangan. Untuk browser yang belum mendukung, perilakunya tidak rusak, hanya animasinya tidak mulus dan perubahan terjadi seketika. Itu fallback yang cukup sopan untuk kebanyakan kasus, jadi kamu bisa memakainya sekarang tanpa takut tampilan berantakan.

Satu catatan kecil, pendaftaran @property bersifat global. Kalau dua file CSS mendaftarkan nama variabel yang sama dengan tipe berbeda, yang terakhir yang menang. Jadi beri nama yang cukup spesifik, misalnya --sudut-border-kartu, bukan sekadar --x.

Mulai dari satu gradien hover dulu. Rasanya kecil, tapi ini salah satu fitur CSS yang membuatmu berhenti menulis JavaScript untuk hal yang seharusnya urusan tampilan.

Kalau mau latihan yang terasa hasilnya, coba buat indikator progres berbentuk lingkaran. Selama ini orang memakai SVG atau JavaScript untuk menganimasikan persennya. Dengan variabel bertipe <percentage> yang terdaftar, kamu cukup mengubah satu variabel dan conic-gradient akan mengikuti dengan transisi yang mulus. Pola yang sama berlaku untuk skeleton loading yang warnanya bergeser, atau tombol yang warna aksennya berubah mengikuti status. Sekali paham polanya, banyak efek yang dulu terasa butuh library ternyata bisa selesai dengan beberapa baris CSS.
