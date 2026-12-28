---
title: "Temporal API: Urus Tanggal JavaScript Tanpa Drama"
date: 2026-12-28
excerpt: "Objek Date di JavaScript terkenal membingungkan soal zona waktu dan mutasi. Temporal API memisahkan tanggal, jam, dan zona waktu jadi tipe yang jelas."
tags: javascript, temporal, tanggal, tutorial
image: https://visadaily.co/wp-content/uploads/2026/11/monika-grabkowska-vYsB2GUWRVw-unsplash-scaled.jpg
---

Hampir semua programmer JavaScript pernah kena jebakan objek `Date`. Bulan dimulai dari nol, jadi Januari itu 0 dan Desember itu 11. Menambah satu hari berarti mengubah objek aslinya, karena `Date` bisa dimutasi. Dan yang paling sering bikin pusing, `Date` selalu terikat zona waktu, padahal kadang kamu cuma butuh tanggal lahir seseorang yang tidak punya zona waktu sama sekali.

Temporal adalah API tanggal dan waktu baru untuk JavaScript yang dirancang untuk menyelesaikan masalah-masalah itu. Idenya sederhana: pisahkan konsep yang memang berbeda jadi tipe yang berbeda.

## Tipe yang sesuai kebutuhan

Kalau kamu cuma butuh tanggal tanpa jam dan tanpa zona waktu, pakai `Temporal.PlainDate`:

```js
const lahir = Temporal.PlainDate.from("2008-05-17");
console.log(lahir.year);  // 2008
console.log(lahir.month); // 5, bukan 4
console.log(lahir.day);   // 17
```

Bulan dihitung mulai dari 1, seperti manusia pada umumnya. Tanggal ini tidak akan bergeser jadi tanggal sebelumnya hanya karena pengguna membuka aplikasi dari zona waktu lain, masalah klasik pada `Date` saat tanggal disimpan sebagai tengah malam UTC.

Untuk jam saja ada `Temporal.PlainTime`. Untuk tanggal dan jam tanpa zona waktu ada `Temporal.PlainDateTime`. Dan kalau zona waktu memang penting, misalnya jadwal penerbangan atau pengingat yang harus tepat di kota pengguna, ada `Temporal.ZonedDateTime` yang membawa nama zona waktunya secara eksplisit:

```js
const rapat = Temporal.ZonedDateTime.from(
  "2026-12-28T09:00:00+07:00[Asia/Jakarta]"
);
console.log(rapat.toString());
```

![Kalender dan perencanaan jadwal di meja kerja](https://franciscanmissionaries.com/wp-content/uploads/2024/02/adam-kring-9XBkzf7Bf2s-unsplash-scaled.jpg)

## Hitungan yang tidak mengubah aslinya

Semua objek Temporal bersifat immutable, tidak bisa diubah setelah dibuat. Operasi seperti menambah hari menghasilkan objek baru:

```js
const mulai = Temporal.PlainDate.from("2026-12-28");
const tenggat = mulai.add({ days: 7 });

console.log(mulai.toString());   // 2026-12-28, tetap
console.log(tenggat.toString()); // 2027-01-04
```

Bandingkan dengan `Date` lama, di mana `setDate` mengubah objek yang sama sehingga variabel lain yang menunjuk objek itu ikut berubah tanpa terasa. Bug semacam itu sulit dilacak karena sumber perubahannya tidak kelihatan.

Selisih dua tanggal juga lebih enak dibaca:

```js
const a = Temporal.PlainDate.from("2026-12-28");
const b = Temporal.PlainDate.from("2027-01-04");
console.log(a.until(b, { largestUnit: "days" }).days); // 7
```

Satuan terbesarnya bisa diganti jadi bulan atau tahun, dan hasilnya berupa objek durasi yang jelas, bukan angka milidetik yang harus dibagi-bagi sendiri.

## Contoh nyata: menghitung umur dan sisa hari

Dua kebutuhan yang sering muncul di aplikasi adalah menghitung umur dari tanggal lahir dan menghitung sisa hari menuju sebuah acara. Dengan Temporal, keduanya tidak perlu lagi trik membagi milidetik dengan angka ajaib:

```js
const lahir = Temporal.PlainDate.from("2008-05-17");
const hariIni = Temporal.Now.plainDateISO();

const umur = lahir.until(hariIni, { largestUnit: "years" });
console.log(umur.years);

const acara = Temporal.PlainDate.from("2027-01-01");
console.log(hariIni.until(acara, { largestUnit: "days" }).days);
```

Perhatikan `Temporal.Now.plainDateISO()`. Itu mengambil tanggal hari ini menurut zona waktu sistem pengguna, tanpa jam. Untuk kebutuhan seperti "tampilkan tanggal hari ini" atau "cek apakah tenggat sudah lewat", tipe tanggal polos seperti ini memang yang dibutuhkan. Kamu tidak perlu memikirkan jam berapa pengguna membuka aplikasi, karena jamnya memang tidak ikut dibawa.

Hal yang sama berlaku untuk jadwal berulang, misalnya pengingat setiap tanggal 1. Menambah satu bulan dengan `add({ months: 1 })` ditangani Temporal dengan aturan yang jelas untuk bulan yang lebih pendek, bukan meluber ke bulan berikutnya seperti perilaku `Date` lama yang sering mengejutkan.

## Hal yang tetap perlu hati-hati

Temporal bukan sulap. Zona waktu tetap rumit karena memang dunia nyata yang rumit: ada peralihan waktu musim panas di beberapa negara, ada tanggal yang tidak pernah ada di kalender setempat saat zona waktu berubah. Bedanya, Temporal memaksamu memilih cara menangani kasus itu secara eksplisit, bukan menebak diam-diam.

Soal dukungan browser, cek dulu target pengguna kamu. Temporal adalah standar yang relatif baru, jadi untuk aplikasi yang harus jalan di banyak browser lama, jalur amannya memakai polyfill seperti `@js-temporal/polyfill` atau tetap memakai library tanggal yang sudah kamu pakai sampai dukungannya merata. Di sisi server, periksa versi runtime yang kamu gunakan, karena ketersediaannya bergantung pada versi itu.

Cara migrasi yang masuk akal biasanya bertahap. Mulai dari bagian yang paling sering bermasalah, misalnya perhitungan tanggal lahir, tenggat, dan jadwal berulang. Bagian yang cuma menampilkan waktu saat ini bisa belakangan.

Kalau selama ini kamu menulis komentar di kode seperti "hati-hati, bulan mulai dari nol", Temporal adalah jawaban resmi JavaScript untuk keluhan yang sudah puluhan tahun itu.
