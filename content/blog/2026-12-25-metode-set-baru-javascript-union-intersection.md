---
title: "Metode Set Baru JavaScript: union dan intersection"
date: 2026-12-25
excerpt: JavaScript akhirnya punya operasi himpunan bawaan untuk Set. Kenali union, intersection, difference, dan kawan-kawannya lewat contoh yang langsung kepakai.
tags: javascript, set, tutorial, es2025
image: https://www.squaredtech.co/wp-content/uploads/2026/05/squaredtech-d9e4f49e-blind-developer-builds-the-best-accessible-video-e.webp
---

Dulu, kalau kamu mau mencari irisan dua daftar di JavaScript, resepnya selalu sama. Ubah salah satunya jadi `Set`, lalu saring array satunya dengan `filter` dan `has`. Berfungsi, tapi setiap proyek menulis ulang potongan yang sama, dan maksud kodenya harus dibaca pelan-pelan dulu.

Sejak ES2025, `Set` punya metode operasi himpunan bawaan. Namanya mengikuti istilah matematika yang sudah dikenal: `union`, `intersection`, `difference`, `symmetricDifference`, plus tiga pemeriksa `isSubsetOf`, `isSupersetOf`, dan `isDisjointFrom`. Browser modern dan Node versi baru sudah mendukungnya.

## Gabungan dan irisan

Bayangkan dua daftar tag artikel:

```js
const tagA = new Set(["javascript", "tutorial", "web"]);
const tagB = new Set(["web", "css", "tutorial"]);

console.log([...tagA.union(tagB)]);
// ["javascript", "tutorial", "web", "css"]

console.log([...tagA.intersection(tagB)]);
// ["tutorial", "web"]
```

`union` menggabungkan semua anggota tanpa duplikat. `intersection` mengambil yang ada di keduanya. Keduanya mengembalikan `Set` baru, jadi `tagA` dan `tagB` tidak berubah. Kalau butuh array, sebarkan saja dengan `...` seperti contoh di atas.

Kasus nyata yang sering muncul: membandingkan izin pengguna. Izin yang dimiliki user dan izin yang dibutuhkan halaman, irisannya menunjukkan apa yang boleh dibuka.

```js
const izinUser = new Set(["baca", "tulis", "komentar"]);
const izinHalaman = new Set(["tulis", "hapus"]);

const boleh = izinUser.intersection(izinHalaman);
console.log([...boleh]); // ["tulis"]
```

![Menulis kode JavaScript di editor gelap](https://observatoriodedatos.uai.cl/wp-content/uploads/2019/07/PC-2.jpg)

## Selisih dan selisih simetris

`difference` mengambil anggota yang ada di himpunan pertama tapi tidak di kedua. Urutan penting di sini, `a.difference(b)` tidak sama dengan `b.difference(a)`.

```js
const kemarin = new Set(["apel", "jeruk", "mangga"]);
const hariIni = new Set(["jeruk", "pisang"]);

console.log([...kemarin.difference(hariIni)]);
// ["apel", "mangga"] yang hilang hari ini

console.log([...hariIni.difference(kemarin)]);
// ["pisang"] yang baru muncul
```

Kalau kamu hanya peduli apa saja yang berubah tanpa peduli arahnya, pakai `symmetricDifference`. Hasilnya anggota yang ada di salah satu himpunan, tapi tidak di keduanya.

```js
console.log([...kemarin.symmetricDifference(hariIni)]);
// ["apel", "mangga", "pisang"]
```

Ini berguna misalnya saat menyinkronkan daftar pilihan di formulir. Kamu bisa tahu ada perubahan apa saja dibanding data tersimpan, tanpa menulis dua kali `difference` lalu menggabungkannya manual.

## Memeriksa hubungan dua himpunan

Tiga metode terakhir mengembalikan boolean, bukan himpunan baru:

```js
const semua = new Set(["baca", "tulis", "hapus"]);
const sebagian = new Set(["baca", "tulis"]);

console.log(sebagian.isSubsetOf(semua));   // true
console.log(semua.isSupersetOf(sebagian)); // true
console.log(sebagian.isDisjointFrom(new Set(["admin"]))); // true
```

`isDisjointFrom` bernilai true kalau tidak ada satu pun anggota yang sama. Cocok untuk cek cepat seperti "apakah user ini punya salah satu peran terlarang", tanpa perlu membangun himpunan irisan dulu.

## Catatan pemakaian

Argumen metodenya tidak harus berupa `Set`. Objek apa pun yang mirip Set, punya properti `size`, metode `has`, dan `keys`, bisa diterima. Dalam praktiknya, hampir selalu kamu akan mengoper `Set` beneran, jadi ini jarang jadi urusan.

Soal dukungan, metode ini tergolong baru. Kalau targetmu browser lama atau Node versi tua, cek dulu dengan cara sederhana:

```js
if (typeof Set.prototype.union === "function") {
  // pakai metode baru
} else {
  // fallback manual
}
```

Fallback manualnya tetap resep lama tadi, jadi tidak ada yang hilang. Tapi untuk kode baru yang jalan di lingkungan modern, metode bawaan ini membuat maksud kode terbaca dalam sekali lihat. `a.intersection(b)` langsung jelas, tidak perlu menguraikan `filter` dan `has` di kepala.

Perlu dicatat juga soal urutan hasil. Himpunan hasil mengikuti urutan kemunculan anggota dari himpunan pertama, lalu anggota baru dari himpunan kedua untuk `union`. Jadi hasil `union` di contoh tag tadi tidak acak, urutannya bisa diprediksi. Ini memudahkan saat hasilnya langsung ditampilkan ke pengguna, karena tampilannya stabil dari satu pemanggilan ke pemanggilan berikutnya.

Satu jebakan kecil: anggota `Set` dibandingkan berdasarkan nilai untuk tipe primitif seperti string dan angka, tapi berdasarkan referensi untuk objek. Dua objek dengan isi sama persis tetap dianggap berbeda. Jadi metode ini cocok untuk daftar string, angka, atau id, bukan untuk membandingkan daftar objek utuh. Untuk kasus objek, petakan dulu ke id-nya, lakukan operasi himpunannya, lalu ambil objeknya kembali.

Kecil memang, tapi ini jenis tambahan yang membuat bahasa terasa lengkap. Operasi himpunan adalah kebutuhan dasar, dan sekarang JavaScript menyediakannya tanpa library tambahan.
