---
title: CSS :has() Selector Parent yang Dulu Mustahil
date: 2026-12-06
excerpt: Selector :has() di CSS membuat elemen induk bisa di-style berdasarkan isinya, tanpa JavaScript. Ini contoh praktisnya untuk form, kartu, dan layout.
tags: css, tutorial, frontend, web
image: https://millennialmoneyman.com/wp-content/uploads/behnam-norouzi-Mx-u0nHMxjs-unsplash-scaled-1.jpg
---

Selama bertahun-tahun, satu permintaan paling sering muncul dari developer frontend: tolong buat selector untuk elemen induk. CSS selalu berjalan dari induk ke anak, tidak pernah sebaliknya. Kalau mau mengubah tampilan kartu berdasarkan isi di dalamnya, jalan keluarnya selalu JavaScript yang menambah dan melepas class.

Selector `:has()` mengakhiri era itu. Sekarang elemen bisa di-style berdasarkan apa yang ada di dalamnya, murni CSS, dan dukungannya sudah merata di browser modern.

## Cara membaca :has()

Bentuk dasarnya sederhana. `div:has(img)` berarti: pilih elemen div yang di dalamnya ada img. Isi tanda kurung adalah selector biasa, bisa class, elemen, bahkan pseudo-class seperti `:checked` atau `:focus`.

```css
/* Kartu yang punya gambar dapat padding berbeda */
.card:has(img) {
  padding: 0;
}

.card:has(img) .card-body {
  padding: 1rem;
}
```

Dulu pola seperti ini butuh class tambahan dari CMS atau JavaScript. Sekarang kartu menyesuaikan dirinya sendiri.

## Form yang bereaksi tanpa JavaScript

Contoh paling terasa manfaatnya adalah form. Label bisa berubah warna saat input di dalamnya sedang fokus, dan grup field bisa diberi tanda saat isinya tidak valid:

```css
.field:has(input:focus) label {
  color: #2563eb;
  font-weight: 600;
}

.field:has(input:invalid:not(:placeholder-shown)) {
  border-color: #dc2626;
}

.field:has(input:invalid:not(:placeholder-shown)) .pesan-error {
  display: block;
}
```

Perhatikan `:not(:placeholder-shown)`. Tanpa itu, field kosong yang wajib diisi langsung tampil merah sejak halaman dibuka, sebelum pengguna sempat mengetik apa pun. Detail kecil seperti ini yang membedakan form yang terasa sopan dan yang terasa menghakimi.

![Developer menulis kode CSS di laptop](https://imawebdeveloper.com/wp-content/uploads/2022/10/clement-helardot-95YRwf6CNw8-unsplash-1024x683.jpg)

## Checkbox yang mengubah seluruh kartu

Pola lain yang sering dipakai adalah kartu pilihan, misalnya memilih paket harga atau metode pembayaran. Dengan `:has()`, seluruh kartu bisa menyala saat radio button di dalamnya terpilih:

```css
.paket {
  border: 2px solid #e5e7eb;
  border-radius: 12px;
  padding: 1rem;
  cursor: pointer;
}

.paket:has(input:checked) {
  border-color: #2563eb;
  background: #eff6ff;
}
```

Tidak ada event listener, tidak ada state yang perlu disinkronkan. Status checked milik browser menjadi satu-satunya sumber kebenaran, dan tampilan mengikuti dengan sendirinya.

## Layout yang menyesuaikan isi

`:has()` juga berguna di level layout. Misalnya halaman artikel yang grid-nya berubah hanya kalau ada sidebar, atau daftar yang jaraknya rapat kalau isinya sedikit:

```css
/* Layout dua kolom hanya kalau sidebar benar-benar ada */
.layout:has(.sidebar) {
  display: grid;
  grid-template-columns: 1fr 320px;
  gap: 2rem;
}

/* Sembunyikan judul daftar kalau daftarnya kosong */
.daftar-wrap:has(.daftar:empty) h2 {
  display: none;
}
```

Kemampuan memilih berdasarkan saudara juga ada. `h2:has(+ p)` memilih h2 yang langsung diikuti paragraf, berguna kalau kamu mau mengatur jarak judul hanya dalam kondisi itu.

## Hal yang perlu diingat

Spesifisitas `:has()` mengikuti selector paling spesifik di dalamnya, jadi `.card:has(#promo)` bobotnya tinggi dan bisa mengalahkan aturan lain yang kamu kira menang. Kalau style terasa tidak mau berubah, cek dulu bagian ini sebelum menambah `!important`.

Performa juga layak diperhatikan. Selector `:has()` yang sangat umum di halaman dengan DOM raksasa memaksa browser memeriksa banyak elemen setiap ada perubahan. Pakai secukupnya pada komponen, bukan untuk mewarnai ulang seluruh halaman dari `body:has(...)` di setiap interaksi kecil. Untuk kasus wajar seperti contoh di atas, biayanya tidak terasa.

Terakhir, sediakan fallback yang masuk akal untuk browser sangat lama. Kabar baiknya, tanpa `:has()` pun halamanmu tetap berfungsi, hanya kehilangan sentuhan visualnya. Itu degradasi yang aman.

Satu pola lagi yang layak dicoba adalah tabel dan daftar yang menandai baris terpilih. Baris tabel yang checkbox-nya dicentang bisa diberi latar berbeda dengan `tr:has(input:checked)`, dan toolbar aksi massal bisa muncul hanya saat ada baris terpilih, misalnya lewat `.tabel-wrap:has(input:checked) .toolbar { display: flex; }`. Dulu ini butuh JavaScript yang menghitung jumlah centang setiap kali ada perubahan. Sekarang browser yang mengurusnya, dan statusnya tidak mungkin tidak sinkron karena sumbernya memang status checkbox itu sendiri.

Singkatnya, `:has()` menghapus sekelompok kecil JavaScript yang dulu wajib ada di hampir semua proyek frontend. Lain kali kamu mau menulis event listener hanya untuk mengganti class induk, berhenti sebentar dan tanya: ini bisa `:has()` tidak?
