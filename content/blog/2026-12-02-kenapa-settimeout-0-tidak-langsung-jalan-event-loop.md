---
title: "Kenapa setTimeout 0 Tidak Langsung Jalan? Ini Event Loop"
date: 2026-12-02
excerpt: setTimeout dengan delay 0 milidetik tetap menunggu. Artikel ini menjelaskan event loop JavaScript, call stack, dan antrean microtask lewat contoh kode yang bisa langsung dicoba.
tags: javascript, tutorial, event-loop, pemula
image: https://i2.wp.com/static0.makeuseofimages.com/wordpress/wp-content/uploads/2023/03/laptop-with-javascript-code-on-the-screen.jpg
---

Coba jalankan kode ini di console browser dan tebak outputnya sebelum menekan Enter.

```js
console.log("A");

setTimeout(() => console.log("B"), 0);

console.log("C");
```

Hasilnya A, C, lalu B. Padahal delay-nya 0 milidetik. Kenapa B yang dijadwalkan duluan justru tercetak paling akhir? Jawabannya ada di cara JavaScript mengeksekusi kode, yang dikenal dengan nama event loop.

![Seseorang mengetik kode JavaScript di laptop](https://www.internetacademy.jp/it/images/what-is-javascript.jpg)

## JavaScript itu satu jalur

JavaScript di browser dan Node.js pada dasarnya single threaded. Artinya hanya ada satu jalur eksekusi, dan kode berjalan baris demi baris. Tidak ada dua baris yang benar-benar berjalan bersamaan dalam satu thread yang sama.

Tempat kode dieksekusi disebut call stack. Anggap saja seperti tumpukan piring. Fungsi yang dipanggil ditaruh di atas tumpukan, dan ketika selesai, piring itu diambil lagi. Selama call stack masih sibuk, tidak ada kode lain yang bisa masuk.

Fungsi seperti `setTimeout` bukan bagian dari JavaScript murni. Fungsi itu disediakan oleh lingkungan, browser atau Node.js, lewat yang namanya Web API. Ketika `setTimeout` dipanggil, browser mencatat timernya lalu segera mengembalikan kendali ke kode utama. Callback-nya tidak langsung dijalankan, melainkan ditaruh ke antrean tugas yang menunggu giliran.

## Antrean tugas dan giliran eksekusi

Setelah timer 0 milidetik habis, callback B dipindahkan ke antrean yang disebut task queue. Aturannya ketat: callback di antrean hanya boleh masuk ke call stack kalau call stack sudah kosong. Selama `console.log("C")` masih dieksekusi, call stack belum kosong, jadi B tetap menunggu di luar.

Event loop adalah mekanisme yang terus memeriksa dua hal ini. Kalau call stack kosong, ia mengambil tugas pertama dari antrean dan menaruhnya ke call stack. Kalau call stack masih sibuk, ia menunggu. Sesederhana itu, dan dari sinilah nama event loop berasal. Ia berputar terus, memindahkan tugas dari antrean ke call stack begitu ada ruang.

Jadi `setTimeout(..., 0)` bukan berarti jalankan sekarang juga. Artinya jalankan secepat mungkin, tapi tetap setelah kode yang sedang berjalan selesai dan antrean lain yang lebih dulu kosong.

## Microtask selalu didahulukan

Ada satu antrean lagi yang lebih penting: microtask queue. Di sinilah callback dari Promise dan `queueMicrotask` menunggu. Aturannya, event loop selalu mengosongkan microtask queue sebelum mengambil tugas dari task queue biasa. Contoh ini menunjukkan bedanya dengan jelas.

```js
console.log("A");

setTimeout(() => console.log("B"), 0);

Promise.resolve().then(() => console.log("C"));

console.log("D");
```

Outputnya A, D, C, lalu B. Urutannya masuk akal kalau kita ikuti aturannya. A dan D tercetak langsung karena ada di call stack. Setelah call stack kosong, event loop memeriksa microtask queue dulu dan menemukan C dari Promise. Baru setelah microtask habis, ia mengambil B dari task queue.

Pola ini sering bikin bingung di kode nyata. Sebuah Promise yang resolve langsung tetap tidak berjalan sebelum kode sinkron di sekitarnya selesai. Banyak bug yang terlihat seperti race condition sebenarnya cuma salah paham soal urutan ini.

## Contoh yang lebih dekat dengan kode nyata

Bayangkan sebuah tombol yang saat diklik harus menampilkan loading, lalu memanggil API, lalu menampilkan hasil. Kode seperti ini sering ditulis dengan asumsi tiap baris berjalan sesuai urutan tulisnya.

```js
tombol.addEventListener("click", () => {
  status.textContent = "Memuat...";

  fetch("/api/data")
    .then((res) => res.json())
    .then((data) => {
      status.textContent = "Selesai";
      tampilkan(data);
    });
});
```

Di sini `status.textContent = "Memuat..."` berjalan langsung karena ada di call stack. `fetch` dilempar ke Web API, dan callback `.then` masuk microtask queue begitu respons datang. Browser baru sempat merender tulisan "Memuat..." setelah call stack kosong, karena rendering juga menunggu giliran yang sama. Kalau ada kode sinkron berat di antara keduanya, tulisan loading bisa tidak sempat muncul sama sekali, padahal kodenya sudah ditulis sebelum fetch.

Inilah alasan kenapa memblokir thread utama dengan loop panjang terasa sangat merusak. Satu `while` yang berjalan 3 detik bukan cuma menunda satu fungsi, melainkan menahan seluruh antrean, termasuk klik tombol, animasi, dan respons fetch.

## Cara memakai pemahaman ini

SetTimeout dengan delay 0 punya kegunaan nyata. Kadang dipakai untuk menunda sebuah tugas sampai browser sempat merender perubahan UI dulu, atau untuk memecah pekerjaan berat menjadi potongan kecil supaya halaman tetap responsif. Polanya seperti ini.

```js
function prosesPotongan(data, index = 0) {
  const potongan = data.slice(index, index + 100);
  olah(potongan);

  if (index + 100 < data.length) {
    setTimeout(() => prosesPotongan(data, index + 100), 0);
  }
}
```

Tiap potongan 100 item diolah, lalu sisanya dijadwalkan lewat setTimeout. Di antara potongan, event loop sempat menangani klik atau render, jadi halaman tidak terasa beku. Ini bukan pengganti Web Worker untuk pekerjaan yang benar-benar berat, tapi cukup untuk menjaga antarmuka tetap hidup.

Satu hal yang perlu diingat: delay 0 bukan jaminan 0 milidetik. Browser modern menerapkan batas minimum sekitar 4 milidetik untuk setTimeout yang dipanggil berulang, dan timer bisa mundur lebih jauh kalau tab sedang tidak aktif. Jadi jangan pernah mengandalkan setTimeout untuk pewaktuan yang presisi.

Kalau kamu ingat satu hal dari artikel ini, ingat ini. JavaScript tidak menjalankan kode berdasarkan urutan waktu semata, melainkan berdasarkan antrean. Kode sinkron dulu, microtask sesudahnya, lalu tugas biasa. Begitu pola ini tertanam, perilaku aneh seperti setTimeout 0 yang terasa lambat tidak akan membingungkan lagi.
