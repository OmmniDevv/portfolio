---
title: "toSorted dan with: Ubah Array Tanpa Mengubah Aslinya"
date: 2026-12-24
excerpt: Metode sort dan reverse mengubah array asli dan sering bikin bug halus. Kenali toSorted, toReversed, toSpliced, dan with yang mengembalikan array baru.
tags: javascript, array, tutorial, es2023
image: https://cdn.prod.website-files.com/6443bbce0f4fb232a5741a14/6443bbce0f4fb26cf6741b6e_unsplash-license-image-2-web3-x-webflow-template-p-500.png
---

Bug array yang paling menyebalkan biasanya bukan error merah di konsol, melainkan data yang berubah diam-diam. Kamu mengurutkan daftar untuk ditampilkan, lalu urutan aslinya ikut berubah di tempat lain. Biang keladinya sering metode lama seperti `sort()`, `reverse()`, dan `splice()`, karena ketiganya mengubah array asal di tempat.

JavaScript modern menyediakan pasangan yang lebih aman. Sejak ES2023, ada `toSorted()`, `toReversed()`, `toSpliced()`, dan `with()`. Semuanya mengembalikan array baru dan membiarkan array asal utuh.

## Masalah dengan sort lama

Perhatikan contoh berikut:

```js
const nilai = [70, 95, 80];
const terurut = nilai.sort((a, b) => b - a);

console.log(terurut); // [95, 80, 70]
console.log(nilai);   // [95, 80, 70] ikut berubah
```

`terurut` dan `nilai` sebenarnya menunjuk array yang sama. Kalau `nilai` dipakai lagi untuk keperluan lain, urutannya sudah tidak seperti semula. Di aplikasi React, pola seperti ini juga bisa membuat tampilan tidak diperbarui karena referensi array dianggap tidak berubah.

Dulu jalan keluarnya menyalin dulu sebelum mengurutkan:

```js
const terurut = [...nilai].sort((a, b) => b - a);
```

Cara itu masih valid, tapi gampang lupa. `toSorted()` membuat maksudnya terbaca langsung:

```js
const nilai = [70, 95, 80];
const terurut = nilai.toSorted((a, b) => b - a);

console.log(terurut); // [95, 80, 70]
console.log(nilai);   // [70, 95, 80] tetap
```

## Empat metode barunya

`toReversed()` membalik urutan tanpa menyentuh aslinya, berguna misalnya untuk menampilkan riwayat dari yang terbaru:

```js
const riwayat = ["login", "edit profil", "logout"];
const terbaruDulu = riwayat.toReversed();
// ["logout", "edit profil", "login"]
```

`with()` mengganti satu elemen berdasarkan indeks, termasuk indeks negatif untuk menghitung dari belakang:

```js
const hari = ["Senin", "Selasa", "Rabu"];
const diperbaiki = hari.with(1, "Selasa (libur)");
const terakhir = hari.with(-1, "Rabu malam");
```

`toSpliced()` adalah versi aman dari `splice()` untuk menghapus atau menyisipkan elemen:

```js
const menu = ["Nasi", "Ayam", "Teh", "Kopi"];
const tanpaTeh = menu.toSpliced(2, 1);
// ["Nasi", "Ayam", "Kopi"], menu tetap utuh
```

Argumennya sama seperti `splice()`: posisi mulai, jumlah yang dihapus, lalu elemen sisipan bila ada.

![Dialog pengurutan data pada spreadsheet](https://www.customguide.com/images/lessons/google-sheets/google-sheets--sort-data--02.png)

## Kapan tetap pakai yang lama

Metode baru membuat salinan array setiap kali dipanggil. Untuk array kecil sampai ribuan elemen, biayanya tidak terasa. Untuk data yang sangat besar dan diproses berulang kali dalam loop ketat, mengubah di tempat bisa lebih hemat memori. Tapi kasus seperti itu jarang, dan biasanya bottleneck aplikasi ada di tempat lain, misalnya jaringan atau rendering.

Soal dukungan browser, keempat metode ini sudah tersedia di browser modern sejak 2023. Kalau targetmu masih mencakup browser lama, cek dulu atau siapkan polyfill. Di Node.js, dukungan hadir mulai versi 20.

Ada satu catatan penting: salinannya dangkal (shallow copy). Kalau elemen array berupa objek, objeknya tetap berbagi referensi:

```js
const siswa = [{ nama: "Rani", nilai: 80 }];
const salinan = siswa.with(0, { ...siswa[0], nilai: 90 });
```

Di contoh itu objek baru dibuat manual dengan spread, jadi aslinya aman. Tanpa spread, mengubah properti objek di salinan akan terlihat juga di array asal.

## Contoh nyata: daftar produk di halaman toko

Bayangkan halaman toko yang menampilkan produk dengan pilihan urutan harga termurah, termahal, dan urutan bawaan dari server. Data produk disimpan sekali di state, lalu tampilan tinggal memilih cara mengurutkannya:

```js
function tampilkan(produk, mode) {
  if (mode === "termurah") return produk.toSorted((a, b) => a.harga - b.harga);
  if (mode === "termahal") return produk.toSorted((a, b) => b.harga - a.harga);
  return produk;
}
```

Dengan pola ini, urutan bawaan dari server tidak pernah rusak, jadi saat pengguna kembali ke mode bawaan, daftarnya persis seperti semula. Bandingkan kalau memakai `sort()` langsung pada state: sekali pengguna memilih termurah, urutan bawaan hilang selamanya kecuali data diambil ulang dari server. Bug seperti itu sering dilaporkan sebagai "urutan produk berubah sendiri", padahal penyebabnya satu baris kode yang mengubah data asal.

Pola yang sama berlaku untuk fitur lain yang terasa sepele, misalnya tombol membalik urutan komentar, atau menandai satu item dalam daftar tugas sebagai selesai memakai `with()`. Semuanya jadi lebih aman karena data asal tidak pernah disentuh, dan setiap perubahan menghasilkan array baru yang mudah dilacak asal usulnya saat debugging.

## Kebiasaan yang layak dibiasakan

Anggap array dari props, state, atau hasil fetch sebagai data yang tidak boleh diubah langsung. Setiap kali butuh versi terurut, terbalik, atau terganti sebagian, pakai metode `to...` dan `with()`. Kodenya lebih pendek dari pola salin manual, dan niatnya jelas bagi pembaca berikutnya, termasuk dirimu sendiri tiga bulan lagi.
