---
title: View Transitions: Animasi Pindah Halaman Tanpa Library
date: 2026-12-13
excerpt: View Transitions API membuat perpindahan halaman terasa halus seperti aplikasi native, cukup dengan CSS dan sedikit JavaScript. Ini cara pakainya.
tags: css, javascript, tutorial, web, animasi
image: https://animation.builders/wp-content/uploads/2022/07/Website-Animation.png
---

Perpindahan halaman di web biasanya terasa kasar. Klik tautan, layar berkedip putih, lalu halaman baru muncul begitu saja. Aplikasi native tidak begitu, elemen yang sama bergerak mulus dari satu layar ke layar berikutnya. Kabar baiknya, browser modern sekarang punya fitur bawaan untuk meniru rasa itu, namanya View Transitions API.

Cara kerjanya menarik. Saat transisi dimulai, browser memotret tampilan halaman lama, lalu kamu mengubah DOM ke tampilan baru, dan browser menganimasikan peralihan antara potret lama dan tampilan baru. Kamu tidak perlu menghitung posisi elemen atau menulis animasi manual untuk efek dasarnya.

## Bentuk paling sederhana

Untuk aplikasi satu halaman, cukup bungkus perubahan DOM dengan satu fungsi:

```js
function pindahHalaman(renderBaru) {
  if (!document.startViewTransition) {
    renderBaru();
    return;
  }
  document.startViewTransition(() => renderBaru());
}
```

Pemeriksaan `if` di awal itu penting. Browser yang belum mendukung API ini akan menjalankan perubahan DOM seperti biasa, tanpa animasi tapi tetap berfungsi. Ini pola progressive enhancement yang sehat: yang mendukung dapat bonus halus, yang tidak tetap bisa memakai situsnya.

Secara bawaan, browser memberi efek crossfade, halaman lama memudar sementara halaman baru muncul. Itu saja sudah terasa jauh lebih enak dibanding kedipan putih. Tapi kekuatan sebenarnya muncul saat kamu memberi nama pada elemen tertentu.

![Ilustrasi antarmuka web](https://cns72.com/360designs.com/wp-content/uploads/2020/06/rsz_website_200_degrees_pix-1000.jpg)

## Elemen yang bergerak mengikuti

Misalkan ada daftar artikel, dan saat satu artikel diklik, gambar sampulnya membesar menjadi header di halaman detail. Beri properti `view-transition-name` yang sama pada gambar di kedua tampilan:

```css
.sampul-artikel {
  view-transition-name: sampul;
}
```

Browser akan mengenali bahwa elemen bernama sampul di tampilan lama dan tampilan baru adalah elemen yang sama, lalu menganimasikan perubahan posisi dan ukurannya. Hasilnya mirip efek shared element transition di Android. Syaratnya, nama itu harus unik di dalam satu tampilan. Kalau ada sepuluh gambar di daftar, masing-masing perlu nama berbeda, misalnya memakai id artikelnya.

Untuk daftar yang panjang, memberi nama ke semua item bisa membuat animasi terasa ramai. Trik yang sering dipakai adalah hanya memberi nama pada item yang diklik, sesaat sebelum transisi dimulai, lalu melepasnya setelah selesai.

## Mengatur gaya animasinya

Browser menyediakan pseudo-element khusus untuk mengatur animasi transisi:

```css
::view-transition-old(root) {
  animation: keluar 0.25s ease both;
}

::view-transition-new(root) {
  animation: masuk 0.25s ease both;
}

@keyframes keluar {
  to { opacity: 0; transform: translateY(-8px); }
}

@keyframes masuk {
  from { opacity: 0; transform: translateY(8px); }
}
```

Dengan pola ini kamu bisa membuat halaman lama bergeser naik sambil memudar, dan halaman baru masuk dari bawah. Durasi 200 sampai 300 milidetik biasanya pas. Lebih lama dari itu mulai terasa lambat, apalagi kalau pengguna sering berpindah halaman.

Jangan lupa menghormati preferensi pengguna yang sensitif terhadap gerakan:

```css
@media (prefers-reduced-motion: reduce) {
  ::view-transition-old(root),
  ::view-transition-new(root) {
    animation: none;
  }
}
```

## Untuk situs multi halaman

View Transitions juga bisa bekerja antar halaman HTML yang benar-benar terpisah, bukan cuma aplikasi satu halaman. Cukup tambahkan aturan ini di CSS kedua halaman:

```css
@view-transition {
  navigation: auto;
}
```

Dengan aturan itu, navigasi biasa lewat tautan akan dianimasikan browser secara otomatis, dan elemen dengan `view-transition-name` yang sama di kedua halaman akan bergerak mengikuti. Untuk blog atau situs portofolio statis, ini cara murah membuat situs terasa seperti aplikasi, tanpa JavaScript sama sekali.

Dukungannya perlu dicek sebelum dipakai di proyek produksi. Keluarga Chromium sudah mendukungnya cukup lama, sementara browser lain menyusul bertahap. Karena pola fallback-nya aman, fitur ini termasuk yang enak dipasang duluan: pengguna browser pendukung dapat pengalaman lebih halus, sisanya tidak kehilangan apa pun.

Kalau selama ini kamu memasang library animasi hanya untuk transisi halaman, coba periksa apakah kebutuhanmu sudah bisa ditutup fitur bawaan ini. Lebih sedikit kode yang harus dirawat, dan animasinya ditangani langsung oleh browser.

Satu catatan praktis sebelum kamu memasangnya di mana-mana: animasi yang bagus adalah animasi yang tidak disadari pengguna. Kalau transisi halamanmu sampai membuat orang menunggu atau mengomentari gerakannya, kemungkinan besar durasinya kepanjangan atau gerakannya berlebihan. Mulai dari crossfade bawaan, tambahkan satu elemen bersama yang memang masuk akal, lalu berhenti di situ. Situs yang terasa cepat dan rapi selalu menang melawan situs yang pamer animasi di setiap klik.
