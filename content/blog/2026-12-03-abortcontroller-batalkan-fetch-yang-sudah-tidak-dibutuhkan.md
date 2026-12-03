---
title: "AbortController: Batalkan Fetch yang Sudah Tidak Dibutuhkan"
date: 2026-12-03
excerpt: AbortController adalah API bawaan browser untuk membatalkan fetch yang sudah tidak relevan. Cocok untuk kolom pencarian, pindah halaman, dan timeout, tanpa library tambahan.
tags: javascript, tutorial, fetch, web, pemula
image: https://www.internetacademy.jp/it/images/what-is-javascript.jpg
---

Pernah mengetik di kolom pencarian lalu hasilnya yang muncul justru dari kata yang sudah kamu hapus? Itu karena fetch lama masih berjalan dan selesai belakangan, menimpa hasil fetch terbaru. Masalah klasik ini punya solusi bawaan browser yang sering terlewat: AbortController.

AbortController adalah API standar JavaScript untuk membatalkan satu atau beberapa operasi asinkron, paling sering dipakai bersama fetch. Tidak perlu install apa pun, sudah ada di semua browser modern dan Node.js versi 15 ke atas.

## Cara kerja yang sederhana

Idenya cuma dua langkah. Buat controller, lalu pasang sinyalnya ke fetch. Saat sinyal itu dibatalkan, fetch yang sedang berjalan langsung berhenti dan melempar error bernama AbortError.

```js
const controller = new AbortController();

fetch("https://api.example.com/data", {
  signal: controller.signal,
})
  .then((res) => res.json())
  .then((data) => console.log(data))
  .catch((err) => {
    if (err.name === "AbortError") {
      console.log("Fetch dibatalkan");
    } else {
      console.error("Error lain:", err);
    }
  });

// Di tempat lain, saat fetch sudah tidak dibutuhkan lagi:
controller.abort();
```

Satu controller bisa dipakai untuk beberapa fetch sekaligus. Panggil `abort()` sekali, semua fetch yang memakai sinyal itu berhenti bersamaan. Ini berguna saat pengguna pindah halaman dan ada tiga request yang masih menggantung.

## Kasus paling umum: pencarian saat mengetik

Ini contoh nyata yang hampir semua aplikasi punya. Pengguna mengetik "ka", lalu "kamu", lalu "kamus". Tanpa pembatalan, tiga request jalan semua dan yang tampil bisa jadi hasil "ka" karena selesai paling akhir. Dengan AbortController, setiap ketikan baru membatalkan request sebelumnya.

```js
let controller;

async function cari(kataKunci) {
  // Batalkan pencarian sebelumnya kalau masih jalan
  controller?.abort();
  controller = new AbortController();

  try {
    const res = await fetch(
      `https://api.example.com/cari?q=${kataKunci}`,
      { signal: controller.signal }
    );
    const hasil = await res.json();
    tampilkanHasil(hasil);
  } catch (err) {
    // AbortError diabaikan, itu memang disengaja
    if (err.name !== "AbortError") {
      console.error("Pencarian gagal:", err);
    }
  }
}
```

Perhatikan operator `?.` di `controller?.abort()`. Pada ketikan pertama controller masih undefined, jadi pemanggilan aman tanpa if tambahan.

![Seseorang mengetik kode JavaScript di laptop](https://cdn.prod.website-files.com/6443bbce0f4fb232a5741a14/6443bbce0f4fb26cf6741b6e_unsplash-license-image-2-web3-x-webflow-template-p-500.png)

## Memberi batas waktu pada fetch

Fetch bawaan tidak punya timeout. Kalau server diam, request bisa menggantung lama sekali. AbortController bisa dipasangkan dengan setTimeout untuk membuat batas waktu sendiri.

```js
async function fetchDenganTimeout(url, milidetik = 5000) {
  const controller = new AbortController();
  const timer = setTimeout(() => controller.abort(), milidetik);

  try {
    const res = await fetch(url, { signal: controller.signal });
    return await res.json();
  } finally {
    // Penting: bersihkan timer supaya tidak bocor
    clearTimeout(timer);
  }
}
```

Blok `finally` di sini wajib. Tanpa `clearTimeout`, timer tetap hidup walau fetch sudah selesai, dan itu menumpuk kalau fungsi dipanggil berkali-kali. Sejak Node.js 18 dan browser modern, ada jalan pintas `AbortSignal.timeout(5000)` yang melakukan hal yang sama tanpa setTimeout manual, tapi cara di atas tetap berguna kalau kamu butuh kontrol sendiri.

## Bersihkan request saat komponen dilepas

Di React, pola ini muncul di `useEffect`. Komponen dilepas sebelum fetch selesai, lalu fetch mencoba mengubah state komponen yang sudah tidak ada. Hasilnya peringatan di console dan kadang bug yang sulit dilacak.

```js
useEffect(() => {
  const controller = new AbortController();

  fetch("/api/profil", { signal: controller.signal })
    .then((res) => res.json())
    .then((data) => setProfil(data))
    .catch((err) => {
      if (err.name !== "AbortError") console.error(err);
    });

  // Fungsi cleanup: batalkan fetch saat komponen dilepas
  return () => controller.abort();
}, []);
```

Fungsi cleanup ini jalan setiap kali efek dibersihkan, termasuk saat dependency berubah dan efek dijalankan ulang. Satu baris `controller.abort()` menyelesaikan masalah request yang tertinggal.

## Hal yang perlu diingat

Ada beberapa detail kecil yang sering bikin bingung. Yang pertama, `abort()` tidak bisa dibatalkan. Sekali controller dibatalkan, sinyalnya tetap dalam keadaan aborted selamanya. Kalau butuh request baru, buat controller baru. Yang kedua, AbortError bukan error sungguhan. Jangan tampilkan pesan error ke pengguna saat namanya AbortError, karena itu artinya kamu sendiri yang membatalkan. Yang ketiga, `controller.signal.aborted` bisa dicek kapan saja, berguna untuk melewati pekerjaan lanjutan kalau sinyal sudah dibatalkan.

AbortController memang bukan API yang glamor, tapi dia menyelesaikan masalah nyata yang muncul di hampir semua aplikasi web. Request yang tidak dibatalkan bukan cuma membuang bandwidth, dia juga bisa menampilkan data yang salah dan membuat state aplikasi berantakan. Lain kali kamu menulis fetch di kolom pencarian atau di efek yang bisa dilepas, pasang controller dan batalkan saat sudah tidak dibutuhkan. Kode jadi sedikit lebih panjang, tapi perilaku aplikasinya jauh lebih bisa ditebak.
