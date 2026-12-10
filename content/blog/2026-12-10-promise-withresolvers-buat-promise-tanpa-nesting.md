---
title: Promise.withResolvers: Buat Promise Tanpa Nesting
date: 2026-12-10
excerpt: Promise.withResolvers memberi kamu promise beserta fungsi resolve dan reject di luar, cocok untuk event, callback lama, dan antrean yang selesai belakangan.
tags: javascript, tutorial, promise, async
image: https://www.internetacademy.jp/it/images/what-is-javascript.jpg
---

Ada pola JavaScript yang hampir semua orang pernah tulis dengan agak terpaksa. Kamu butuh sebuah promise, tapi yang bisa menyelesaikannya adalah kode lain yang jalan belakangan, misalnya event klik, pesan dari WebSocket, atau callback dari library lama. Akhirnya fungsi `resolve` disimpan ke variabel luar dari dalam constructor Promise. Jalan sih, tapi bentuknya janggal dan gampang salah tempat.

`Promise.withResolvers()` merapikan pola itu. Satu panggilan mengembalikan tiga hal sekaligus: `promise`, `resolve`, dan `reject`. Tidak ada nesting, tidak ada variabel kosong yang diisi belakangan.

## Bentuk dasarnya

```js
const { promise, resolve, reject } = Promise.withResolvers();

setTimeout(() => resolve("selesai"), 1000);

const hasil = await promise;
console.log(hasil); // selesai
```

Bandingkan dengan cara lama:

```js
let resolveLuar;
const promise = new Promise((resolve) => {
  resolveLuar = resolve;
});
```

Keduanya melakukan hal yang sama. Bedanya, versi baru menyatakan niatnya terang terangan: promise ini memang akan diselesaikan dari luar. Orang yang membaca kode tidak perlu menebak kenapa ada variabel yang diisi di dalam constructor.

## Contoh nyata: menunggu klik tombol

Misalkan aplikasi menampilkan dialog konfirmasi, dan kode yang memanggil dialog ingin menunggu jawaban pengguna dengan `await`.

```js
function tanyaKonfirmasi() {
  const { promise, resolve } = Promise.withResolvers();

  tombolYa.onclick = () => resolve(true);
  tombolTidak.onclick = () => resolve(false);

  tampilkanDialog();
  return promise;
}

const setuju = await tanyaKonfirmasi();
if (setuju) {
  hapusData();
}
```

Pola yang sama kepakai saat membungkus API berbasis event. Contoh lain, menunggu pesan pertama dari sebuah koneksi:

```js
function tungguPesanPertama(socket) {
  const { promise, resolve, reject } = Promise.withResolvers();

  socket.addEventListener("message", (e) => resolve(e.data), { once: true });
  socket.addEventListener("error", reject, { once: true });

  return promise;
}
```

![Kode JavaScript di layar laptop](https://i2.wp.com/static0.makeuseofimages.com/wordpress/wp-content/uploads/2023/03/laptop-with-javascript-code-on-the-screen.jpg)

## Hati hati dengan promise yang tidak pernah selesai

Kemudahan ini membawa risiko lama yang sama. Kalau tidak ada yang memanggil `resolve` atau `reject`, promise akan menggantung selamanya dan kode yang menunggu ikut berhenti tanpa pesan error. Untuk dialog, itu mungkin memang perilaku yang diinginkan. Untuk jaringan, tambahkan batas waktu sendiri:

```js
function denganTimeout(promise, ms) {
  const { promise: hasil, resolve, reject } = Promise.withResolvers();
  const timer = setTimeout(() => reject(new Error("timeout")), ms);

  promise.then(
    (nilai) => { clearTimeout(timer); resolve(nilai); },
    (err) => { clearTimeout(timer); reject(err); }
  );

  return hasil;
}
```

Perhatikan juga soal dukungan browser. `Promise.withResolvers` adalah fitur relatif baru, jadi untuk proyek yang harus jalan di browser lama, cek dulu target dukunganmu atau siapkan polyfill kecil. Polyfill-nya sendiri cuma beberapa baris karena pada dasarnya ia membungkus constructor Promise biasa.

Satu hal lagi: jangan pakai pola ini untuk menggantikan `async` dan `await` biasa. Kalau alur kerjamu lurus dari atas ke bawah, fungsi async tetap lebih mudah dibaca. `withResolvers` paling berguna justru saat yang menyelesaikan pekerjaan berada di tempat lain, terpisah dari yang menunggu hasilnya. Di situlah ia menghemat kerumitan, bukan menambahkannya.

Pola lain yang sering muncul adalah antrean pekerjaan. Misalnya kamu punya fungsi yang menerima tugas satu per satu, tapi tugas baru dikirim pemanggil secara acak. Setiap tugas bisa dibungkus dengan resolvers sendiri, lalu pekerja mengambil tugas dari antrean dan memanggil resolve saat selesai. Pemanggil cukup menunggu promise miliknya, tanpa perlu tahu kapan gilirannya datang. Bentuk seperti ini dulu biasanya ditulis dengan menyimpan resolve ke dalam objek tugas secara manual. Sekarang niatnya terbaca langsung dari satu baris pembuatan. Tetap ingat, kalau pekerja berhenti di tengah jalan karena error, semua promise yang menunggu harus ikut ditolak, kalau tidak pemanggil akan menggantung tanpa tahu apa yang terjadi. Menangani jalur gagal itu bagian dari pekerjaan, bukan tambahan opsional.

Terakhir, soal penamaan. Karena resolve dan reject kini variabel biasa, beri nama yang menjelaskan maksudnya bila ada lebih dari satu promise dalam satu fungsi, misalnya resolveDialog atau rejectKoneksi. Nama yang jelas mencegah kesalahan klasik tertukarnya fungsi penyelesaian antara dua promise yang mirip. Hal kecil, tapi di kode async kesalahan seperti itu sulit dilacak karena tidak ada error yang muncul, yang ada hanya proses yang diam saja.
