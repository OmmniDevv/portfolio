---
title: Iterator Helpers: Olah Data JavaScript Tanpa Array
date: 2026-12-11
excerpt: Iterator helpers membawa map, filter, dan take ke iterator JavaScript, jadi data besar bisa diolah bertahap tanpa membuat array perantara yang boros.
tags: javascript, tutorial, iterator, es2025
image: https://cdn.prod.website-files.com/6443bbce0f4fb232a5741a14/6443bbce0f4fb26cf6741b6e_unsplash-license-image-2-web3-x-webflow-template-p-500.png
---

Selama ini `map` dan `filter` itu milik array. Kalau datamu datang dari generator, dari `Map`, dari `Set`, atau dari hasil membaca file baris demi baris, kamu terpaksa mengubahnya jadi array dulu sebelum bisa mengolahnya. Untuk data kecil tidak masalah. Untuk data yang besar atau bahkan tidak ada habisnya, cara itu boros dan kadang mustahil.

Iterator helpers menyelesaikan ini dengan menempelkan metode-metode array langsung ke iterator. Fitur ini sudah jadi bagian dari standar JavaScript dan tersedia di browser modern serta Node versi baru. Kamu bisa merangkai `map`, `filter`, `take`, dan kawan-kawannya di atas sumber data apa pun yang bisa diiterasi.

## Contoh paling sederhana

```js
function* angka() {
  let n = 1;
  while (true) yield n++;
}

const hasil = angka()
  .filter((n) => n % 2 === 0)
  .map((n) => n * n)
  .take(5)
  .toArray();

console.log(hasil); // [4, 16, 36, 64, 100]
```

Generator `angka` di atas tidak pernah selesai, dia menghasilkan bilangan tanpa henti. Tapi kode ini tetap jalan dan berhenti dengan rapi, karena `take(5)` hanya menarik lima nilai dari rantai itu. Tidak ada array raksasa yang dibuat di tengah jalan. Setiap nilai mengalir satu per satu melewati `filter` lalu `map`, dan begitu lima nilai terkumpul, semuanya berhenti.

Bandingkan dengan cara array: kamu harus menentukan batas di awal, membuat array berisi sekian banyak angka, memfilternya jadi array baru, lalu memetakannya jadi array baru lagi. Tiga array perantara untuk hasil akhir yang cuma lima elemen.

## Metode yang tersedia

Selain `map`, `filter`, dan `take`, ada `drop` untuk melewati sejumlah nilai pertama, `flatMap` untuk memetakan sekaligus meratakan, serta metode penutup seperti `reduce`, `toArray`, `forEach`, `some`, `every`, dan `find`. Polanya sama seperti array, jadi kalau kamu sudah hafal metode array, hampir tidak ada yang perlu dipelajari ulang.

![Programmer menulis kode JavaScript di laptop](https://gurae.com/wp-content/uploads/2026/03/image-191.jpg)

Satu hal yang perlu diingat: iterator itu sekali pakai. Setelah kamu menarik nilai sampai habis, iterator yang sama tidak bisa diulang dari awal. Kalau butuh mengolah data yang sama dua kali, buat iteratornya lagi dari sumbernya.

## Kapan ini terasa manfaatnya

Kasus yang paling terasa adalah memproses data yang datang bertahap. Membaca log file yang ukurannya ratusan megabyte, misalnya. Dengan generator yang menghasilkan baris demi baris, kamu bisa menyaring hanya baris yang mengandung kata "ERROR", mengambil sepuluh yang pertama, dan berhenti. File sisanya tidak perlu dibaca sama sekali.

Kasus lain yang lebih sehari-hari: mengolah `Map` atau `Set` tanpa mengubahnya jadi array dulu.

```js
const skor = new Map([
  ["andi", 80],
  ["budi", 55],
  ["citra", 92],
]);

const lulus = skor.values()
  .filter((nilai) => nilai >= 70)
  .toArray();

console.log(lulus); // [80, 92]
```

`skor.values()` mengembalikan iterator, dan sekarang iterator itu langsung punya `filter`. Dulu kamu harus menulis `[...skor.values()].filter(...)` untuk hal sekecil ini.

## Catatan soal dukungan

Karena ini fitur yang relatif baru, cek dulu target lingkunganmu. Browser modern dan Node versi terbaru sudah mendukungnya, tapi kalau aplikasimu harus jalan di browser lama, kamu mungkin perlu polyfill atau tetap memakai cara array. Untuk kode server dan proyek baru, iterator helpers sudah aman dipakai.

Ada satu perbedaan perilaku yang layak dicatat. Pada array, `map` dan `filter` langsung mengerjakan seluruh elemen saat itu juga. Pada iterator, rantai yang kamu tulis belum mengerjakan apa pun sampai ada metode penutup yang menarik nilainya, seperti `toArray` atau `forEach`. Sifat malas ini memang sumber kehematannya, tapi juga berarti efek samping di dalam callback baru terjadi belakangan. Kalau callback-mu menulis log atau mengubah variabel luar, urutan kejadiannya bisa berbeda dari yang kamu bayangkan.

Intinya sederhana: kalau datamu memang berbentuk array dan ukurannya wajar, metode array tetap pilihan yang enak. Tapi begitu datanya besar, datang bertahap, atau berasal dari generator, iterator helpers membuat kodemu lebih hemat memori tanpa mengorbankan keterbacaan. Rangkaiannya tetap terbaca seperti `map` dan `filter` yang sudah kamu kenal, hanya saja sekarang dia malas bekerja, dan kemalasan itu justru keunggulannya.
