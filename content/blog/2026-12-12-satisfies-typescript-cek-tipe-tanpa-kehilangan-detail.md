---
title: satisfies TypeScript: Cek Tipe Tanpa Kehilangan Detail
date: 2026-12-12
excerpt: Operator satisfies memeriksa objek sesuai tipe yang kamu mau, tapi tetap menjaga tipe sempitnya. Ini bedanya dengan anotasi biasa dan kapan memakainya.
tags: typescript, tutorial, javascript, coding
image: https://code.visualstudio.com/assets/docs/languages/typescript/ts-snippets.png
---

Ada situasi menyebalkan di TypeScript yang mungkin pernah kamu alami. Kamu menulis objek konfigurasi, memberi anotasi tipe supaya aman, lalu tiba-tiba autocomplete dan pengecekan jadi tumpul. Nilai yang tadinya jelas-jelas string literal berubah jadi string biasa. Penyebabnya bukan bug. Anotasi tipe memang melebarkan tipe objekmu ke tipe yang kamu tulis.

Operator `satisfies`, yang hadir sejak TypeScript 4.9, dibuat untuk masalah persis seperti ini. Ia memeriksa apakah sebuah nilai cocok dengan tipe tertentu, tanpa mengubah tipe nilai itu sendiri. Kamu dapat pemeriksaan keamanannya, tapi detail tipenya tetap utuh.

## Masalahnya dulu, baru solusinya

Misalkan kamu punya konfigurasi warna tema seperti ini:

```ts
type Warna = "merah" | "hijau" | "biru";
type Palet = Record<string, Warna | [number, number, number]>;

const palet: Palet = {
  utama: "merah",
  aksen: [255, 128, 0],
};

// Error: palet.utama bisa saja array, jadi toUpperCase tidak aman
palet.utama.toUpperCase();
```

Karena `palet` dianotasi sebagai `Palet`, TypeScript hanya tahu bahwa setiap nilai di dalamnya adalah `Warna` atau array angka. Ia tidak lagi ingat bahwa `utama` secara spesifik adalah `"merah"`. Akibatnya kamu harus menulis pengecekan tambahan, padahal kamu sendiri yang menulis isinya.

Sekarang bandingkan dengan `satisfies`:

```ts
const palet = {
  utama: "merah",
  aksen: [255, 128, 0],
} satisfies Palet;

palet.utama.toUpperCase(); // aman, tipenya "merah"
palet.aksen[0]; // aman, tipenya tuple angka
```

Pemeriksaannya tetap jalan. Kalau kamu salah ketik `"meraah"`, TypeScript langsung protes karena nilai itu tidak termasuk `Warna`. Tapi setelah lolos pemeriksaan, tipe `palet` tetap tipe sempit hasil inferensi dari isinya, bukan `Palet` yang lebar.

![Editor kode menampilkan pesan error tipe di TypeScript](https://code.visualstudio.com/assets/docs/languages/typescript/ts-error.png)

## Beda satisfies, anotasi, dan as

Tiga cara ini sering tertukar, padahal perilakunya beda jauh. Anotasi seperti `const x: Palet = ...` memeriksa nilai lalu melebarkan tipenya ke `Palet`. Operator `as` seperti `const x = ... as Palet` tidak memeriksa apa-apa, ia memaksa TypeScript percaya begitu saja, jadi salah ketik bisa lolos. Sedangkan `satisfies` memeriksa tanpa melebarkan dan tanpa memaksa.

Aturan gampangnya begini. Pakai anotasi kalau kamu memang ingin tipe yang lebar dan stabil, misalnya untuk parameter fungsi atau variabel yang isinya akan diganti-ganti. Pakai `satisfies` untuk objek konfigurasi, tabel rute, atau kamus konstanta yang isinya tetap dan detailnya ingin kamu pertahankan. Hindari `as` kecuali kamu benar-benar tahu sesuatu yang tidak diketahui compiler.

## Contoh yang sering kepakai: konfigurasi rute

Di aplikasi web, pola ini muncul terus. Kamu mendefinisikan daftar halaman, dan setiap halaman wajib punya `path` dan `judul`, tapi kamu juga ingin nama kuncinya tetap dikenal persis:

```ts
type Halaman = { path: string; judul: string };

const rute = {
  beranda: { path: "/", judul: "Beranda" },
  blog: { path: "/blog", judul: "Blog" },
  tentang: { path: "/tentang", judul: "Tentang" },
} satisfies Record<string, Halaman>;

// Kunci yang salah ketik langsung ketahuan
console.log(rute.beranda.path);
console.log(rute.kontak.path); // Error: kontak tidak ada
```

Kalau objek di atas dianotasi `Record<string, Halaman>`, baris terakhir tidak akan error, karena tipe itu menganggap kunci apa pun boleh ada. Bug-nya baru ketahuan saat aplikasi jalan. Dengan `satisfies`, kesalahan itu tertangkap saat kamu masih menulis kode.

Pola yang sama enak dipakai untuk memetakan nama ke nilai dengan tipe yang seragam, misalnya daftar status pesanan, pilihan bahasa, atau konfigurasi fitur. Intinya, setiap kali kamu menulis objek literal yang bentuknya ingin divalidasi tapi isinya ingin tetap spesifik, `satisfies` adalah alat yang tepat.

## Catatan kecil sebelum memakai

`satisfies` hanya bekerja di level tipe, jadi tidak ada kode tambahan yang dihasilkan saat kompilasi. Ia juga tidak mengubah nilai apa pun, murni pemeriksaan. Satu hal yang perlu diingat: karena tipenya tetap sempit, objek hasil `satisfies` kadang terasa kaku kalau nanti mau ditambah properti baru. Itu wajar, dan memang itu harga dari ketepatan yang kamu dapat.

Kalau selama ini kamu sering menulis `as const` atau anotasi lebar lalu kesal karena autocomplete-nya tumpul, coba ganti satu objek konfigurasi di proyekmu dengan `satisfies`. Biasanya bedanya langsung terasa di baris berikutnya.
