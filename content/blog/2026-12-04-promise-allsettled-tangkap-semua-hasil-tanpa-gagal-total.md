---
title: "Promise.allSettled: Tangkap Semua Hasil Tanpa Gagal Total"
date: 2026-12-04
excerpt: Promise.allSettled menjalankan beberapa promise sekaligus dan melaporkan semuanya, yang berhasil dan yang gagal. Cocok untuk dashboard, impor massal, dan cek banyak API.
tags: javascript, tutorial, promise, async, pemula
image: https://cdn.prod.website-files.com/6443bbce0f4fb232a5741a14/6443bbce0f4fb26cf6741b6e_unsplash-license-image-2-web3-x-webflow-template-p-500.png
---

Bayangkan kamu memuat dashboard yang mengambil data dari lima API berbeda. Empat berhasil, satu gagal karena servernya sedang bermasalah. Kalau kamu memakai `Promise.all`, satu kegagalan itu membatalkan semuanya. Dashboard kosong, padahal empat data lain sudah di tangan. Di sinilah `Promise.allSettled` masuk.

`Promise.allSettled` adalah method bawaan JavaScript yang menerima array berisi promise, menjalankannya semua, lalu menunggu sampai semuanya selesai, entah berhasil atau gagal. Hasilnya bukan error, melainkan array berisi laporan tiap promise. Sudah tersedia di semua browser modern dan Node.js 12.9 ke atas, jadi tidak perlu library tambahan.

## Beda dengan Promise.all

Perbedaannya ada pada satu keputusan: apa yang terjadi saat ada yang gagal. `Promise.all` berhenti di kegagalan pertama dan melempar error itu, sehingga hasil promise lain yang sudah selesai ikut hilang. `Promise.allSettled` tidak pernah menolak karena ada promise yang gagal. Dia selalu resolve dengan daftar hasil lengkap.

```js
const hasil = await Promise.allSettled([
  fetch("/api/profil"),
  fetch("/api/pesanan"),
  fetch("/api/notifikasi"),
]);

hasil.forEach((item) => {
  if (item.status === "fulfilled") {
    console.log("Berhasil:", item.value);
  } else {
    console.log("Gagal:", item.reason);
  }
});
```

Setiap elemen hasil punya properti `status` yang isinya `"fulfilled"` atau `"rejected"`. Kalau berhasil, nilainya ada di `value`. Kalau gagal, alasannya ada di `reason`. Pola ini membuat kode kamu jujur. Bagian yang gagal dicatat dan ditangani, bagian yang berhasil tetap dipakai.

## Kapan sebaiknya dipakai

Kasus paling jelas adalah memuat beberapa sumber data independen. Profil pengguna, daftar pesanan, dan notifikasi tidak saling bergantung. Kalau satu gagal, dua lainnya tetap layak ditampilkan. Daripada menampilkan halaman error penuh, kamu bisa menampilkan data yang ada plus pesan kecil di bagian yang gagal.

![Seseorang menulis kode JavaScript di laptop](https://i2.wp.com/static0.makeuseofimages.com/wordpress/wp-content/uploads/2023/03/laptop-with-javascript-code-on-the-screen.jpg)

Kasus lain adalah proses massal. Misalnya, kamu mengunggah sepuluh file sekaligus atau mengirim email ke dua puluh alamat. Sebagian mungkin gagal karena ukuran file atau alamat yang salah. Dengan `allSettled`, kamu bisa melaporkan dengan tepat: delapan belas berhasil, dua gagal, lengkap dengan alasan tiap kegagalan. Pengguna bisa memperbaiki dua yang gagal itu tanpa mengulang delapan belas yang sudah beres.

Cek kesehatan beberapa layanan juga cocok. Satu request ke tiap layanan, lalu rangkum mana yang hidup dan mana yang mati. Karena `allSettled` tidak melempar error, kamu tidak perlu membungkusnya dengan try-catch hanya untuk mendapat laporan.

## Pola praktis: pisahkan yang berhasil dan yang gagal

Hasil `allSettled` masih mentah. Biasanya kamu ingin memisahkannya jadi dua kelompok supaya mudah dipakai.

```js
async function muatSemua(urls) {
  const hasil = await Promise.allSettled(
    urls.map((url) => fetch(url).then((res) => res.json()))
  );

  const berhasil = hasil
    .filter((item) => item.status === "fulfilled")
    .map((item) => item.value);

  const gagal = hasil
    .filter((item) => item.status === "rejected")
    .map((item) => item.reason);

  return { berhasil, gagal };
}

const { berhasil, gagal } = await muatSemua([
  "/api/a",
  "/api/b",
  "/api/c",
]);

console.log(`${berhasil.length} berhasil, ${gagal.length} gagal`);
```

Perhatikan satu detail di contoh ini. `fetch` hanya menolak promise kalau ada masalah jaringan. Kalau server membalas status 404 atau 500, `fetch` tetap dianggap berhasil, karena responsnya sampai. Kalau kamu ingin status HTTP error ikut dihitung gagal, cek `res.ok` dan lempar error sendiri sebelum memanggil `res.json()`.

```js
const data = await fetch(url).then((res) => {
  if (!res.ok) throw new Error(`HTTP ${res.status}`);
  return res.json();
});
```

## Kapan jangan dipakai

Tidak semua pekerjaan paralel cocok dengan `allSettled`. Kalau langkah-langkahmu saling bergantung, misalnya buat akun dulu baru simpan profilnya, jangan jalankan semuanya sekaligus. Urutan penting di sana, dan kegagalan di langkah pertama memang harus menghentikan langkah berikutnya.

Begitu juga kalau kegagalan satu tugas berarti tugas lain tidak ada gunanya. Contohnya transaksi pembayaran: kalau pembayaran gagal, tidak ada gunanya menyimpan pesanan. Untuk situasi seperti ini, `Promise.all` lebih tepat, karena kegagalan memang harus menghentikan semuanya.

Ada juga pertimbangan soal waktu. `allSettled` menunggu promise paling lambat sebelum memberi hasil. Kalau satu API terkenal lambat dan kamu tidak butuh datanya secara mendesak, pertimbangkan timeout dengan `AbortController`, supaya satu sumber yang macet tidak menahan seluruh halaman.

## Ringkasnya

`Promise.all` cocok saat semua tugas harus berhasil atau tidak sama sekali. `Promise.allSettled` cocok saat tugas-tugasnya independen dan kamu butuh laporan lengkap soal mana yang berhasil dan mana yang gagal. Keduanya menjalankan promise secara bersamaan, jadi tidak ada yang lebih cepat dari yang lain. Bedanya murni soal bagaimana kegagalan diperlakukan.

Lain kali kamu menulis kode yang memanggil beberapa API sekaligus, tanyakan dulu ke diri sendiri: kalau satu gagal, apakah sisanya masih berguna? Kalau jawabannya ya, `allSettled` adalah pilihan yang lebih jujur dan lebih tahan banting.
