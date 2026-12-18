---
title: Web Worker: Hitungan Berat Tanpa Bikin Halaman Macet
date: 2026-12-18
excerpt: Web Worker memindahkan hitungan berat JavaScript ke thread terpisah, jadi tombol dan animasi tetap responsif. Ini contoh kecil yang bisa langsung dicoba.
tags: javascript, tutorial, web-worker, performa
image: https://cdn.prod.website-files.com/6443bbce0f4fb232a5741a14/6443bbce0f4fb26cf6741b6e_unsplash-license-image-2-web3-x-webflow-template-p-500.png
---

Pernah menekan tombol di sebuah halaman web, lalu semuanya membeku beberapa detik? Tombol tidak merespons, animasi berhenti, bahkan scroll terasa berat. Biasanya penyebabnya bukan jaringan. Ada kode JavaScript yang sedang sibuk menghitung sesuatu di thread utama, yaitu thread yang sama yang menggambar halaman dan menangani klik kamu.

JavaScript di browser pada dasarnya berjalan di satu thread utama untuk urusan halaman. Selama thread itu sibuk, browser tidak sempat menggambar ulang tampilan. Web Worker adalah cara resmi untuk meminjam thread lain. Kamu menyerahkan pekerjaan berat ke worker, halaman tetap hidup, lalu worker mengirim hasilnya kembali saat selesai.

## Kapan worker memang dibutuhkan

Tidak semua kode perlu dipindah. Mengolah array kecil atau memformat tanggal itu ringan, memindahkannya ke worker malah menambah kerumitan. Worker terasa gunanya untuk pekerjaan yang memakan waktu, misalnya memproses gambar di sisi klien, mengurai file CSV besar, menghitung data untuk grafik, atau menjalankan pencarian di dataset lokal yang ukurannya besar.

Tanda sederhananya: kalau sebuah fungsi membuat halaman terasa macet saat dijalankan, fungsi itu kandidat yang bagus. Kalau tidak terasa apa apa, biarkan saja di tempatnya.

## Contoh paling kecil

Worker hidup di file terpisah. Anggap kita punya `worker.js` yang menghitung jumlah bilangan prima sampai batas tertentu, pekerjaan klasik yang cukup berat untuk terasa.

```js
// worker.js
self.onmessage = (event) => {
  const batas = event.data;
  let jumlah = 0;

  for (let n = 2; n <= batas; n++) {
    let prima = true;
    for (let i = 2; i * i <= n; i++) {
      if (n % i === 0) {
        prima = false;
        break;
      }
    }
    if (prima) jumlah++;
  }

  self.postMessage(jumlah);
};
```

Di halaman utama, kita membuat worker, mengirim batasnya, dan menunggu balasan. Perhatikan tidak ada kata kunci khusus untuk menunggu. Komunikasinya berbasis pesan, mirip saling kirim chat.

```js
const worker = new Worker("worker.js");

worker.onmessage = (event) => {
  console.log("Jumlah bilangan prima:", event.data);
};

worker.postMessage(200000);
console.log("Baris ini jalan duluan, halaman tidak macet");
```

Baris terakhir akan tercetak lebih dulu karena hitungan berjalan di thread lain. Sementara worker sibuk, pengguna masih bisa scroll, menekan tombol, dan melihat animasi berjalan. Saat selesai, pesan balasan memicu `onmessage` dan hasilnya bisa ditampilkan.

![Laptop dengan kode JavaScript di layar](https://version2.e-formatio.com/gestion/desarrollo/clientes/100/documentos/ACCION_5580.jpg)

## Batasan yang perlu diingat

Worker tidak bisa menyentuh DOM. Dia tidak tahu apa itu `document`, tidak bisa mengubah teks tombol, dan tidak bisa membaca isi input. Itu memang disengaja. Worker murni tempat menghitung, urusan tampilan tetap milik thread utama. Jadi pola kerjanya selalu sama: kirim data, hitung di worker, terima hasil, lalu perbarui tampilan.

Data yang dikirim juga disalin, bukan dibagikan begitu saja. Untuk data kecil ini tidak masalah. Untuk data besar seperti array berisi jutaan angka, penyalinan bisa ikut memakan waktu. Di situ ada fitur transferable objects, misalnya `ArrayBuffer`, yang kepemilikannya dipindahkan ke worker tanpa disalin. Setelah dipindah, thread utama tidak bisa lagi memakai buffer itu. Kedengarannya ribet, tapi untuk pemrosesan gambar atau audio, bedanya terasa.

Satu hal lagi, worker adalah file terpisah yang dimuat browser, jadi dia mengikuti aturan asal yang sama. Di proyek dengan bundler seperti Vite, kamu biasanya menulis `new Worker(new URL("./worker.js", import.meta.url), { type: "module" })` agar file worker ikut terproses dengan benar.

## Jangan lupa menutupnya

Worker yang sudah selesai dipakai sebaiknya dihentikan dengan `worker.terminate()`. Kalau tidak, dia tetap hidup di latar belakang dan memakan memori. Untuk aplikasi yang sering membuat worker baru, misalnya setiap kali pengguna mengunggah file, kebiasaan menutup ini penting supaya tab tidak makin berat.

Web Worker bukan obat untuk semua masalah performa. Dia tidak mempercepat hitungannya sendiri, dia hanya memindahkannya supaya pengguna tidak ikut menunggu dengan halaman beku. Sering kali itu saja sudah cukup mengubah pengalaman dari terasa rusak menjadi terasa wajar.
