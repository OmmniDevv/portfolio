---
title: MutationObserver: Pantau DOM Tanpa Polling
date: 2026-12-16
excerpt: MutationObserver memberi tahu saat DOM berubah, tanpa setInterval yang boros. Pelajari cara memantau elemen, atribut, dan teks dengan contoh kode nyata.
tags: javascript, dom, tutorial, web-api
image: https://gracethemes.com/wp-content/uploads/2025/12/Web-Development.jpg
---

Ada kalanya kamu perlu bereaksi saat halaman berubah, tapi perubahannya bukan dari kodemu. Misalnya konten dimuat oleh script lain, iklan menyisipkan elemen, atau framework memperbarui tampilan di luar kendalimu. Cara lama yang sering dipakai adalah polling pakai `setInterval`, mengecek DOM tiap sekian milidetik. Itu boros dan telat. Browser sebenarnya sudah menyediakan alat yang tepat: MutationObserver.

MutationObserver bekerja seperti satpam yang mengawasi satu elemen. Begitu ada perubahan yang kamu pedulikan, browser memanggil callback-mu dengan daftar perubahan yang terjadi. Tidak ada pengecekan berulang, tidak ada tebakan soal timing.

## Contoh paling dasar

Misalkan ada daftar notifikasi yang isinya ditambah script lain, dan kamu mau memperbarui badge jumlahnya setiap ada item baru.

```js
const list = document.querySelector('#notifikasi');
const badge = document.querySelector('#badge');

const observer = new MutationObserver((mutations) => {
  badge.textContent = list.children.length;
});

observer.observe(list, { childList: true });
```

Baris `observe` adalah kuncinya. Argumen pertama elemen yang diawasi, argumen kedua opsi jenis perubahan apa saja yang mau dilaporkan. `childList: true` berarti penambahan dan penghapusan anak elemen. Callback menerima array `mutations`, isinya catatan tiap perubahan, lengkap dengan node yang ditambah atau dihapus lewat `addedNodes` dan `removedNodes`.

![Layar komputer menampilkan baris kode JavaScript dengan pewarnaan sintaks](https://img.zerounoweb.it/wp-content/uploads/sites/6/2017/09/27125508/Coding-768x432.jpg)

## Opsi yang paling sering dipakai

Selain `childList`, ada `attributes: true` untuk memantau perubahan atribut seperti `class` atau `data-status`, dan `characterData: true` untuk perubahan teks di dalam node. Kalau perubahan bisa terjadi di elemen turunan, tambahkan `subtree: true`. Tanpa itu, observer hanya melihat anak langsung dari elemen yang diawasi.

Untuk atribut, kamu bisa membatasi hanya atribut tertentu dan meminta nilai lamanya sekalian:

```js
const panel = document.querySelector('#panel');

const observer = new MutationObserver((mutations) => {
  for (const m of mutations) {
    console.log(m.attributeName, 'berubah dari', m.oldValue);
  }
});

observer.observe(panel, {
  attributes: true,
  attributeFilter: ['class', 'data-status'],
  attributeOldValue: true,
});
```

`attributeFilter` penting untuk performa. Tanpa filter, perubahan atribut apa pun akan memicu callback, termasuk yang tidak kamu pedulikan, misalnya `style` yang diubah animasi tiap frame.

## Hal yang perlu diwaspadai

Callback MutationObserver tidak dipanggil seketika saat DOM berubah. Browser mengumpulkan perubahan dulu, lalu memanggil callback sebagai microtask, mirip cara Promise bekerja. Artinya, kalau ada sepuluh perubahan beruntun dalam satu giliran kode, callback-mu jalan sekali dengan sepuluh catatan. Ini bagus untuk performa, tapi jangan berharap bisa mencegat perubahan sebelum terlihat di layar.

Jebakan lain: mengubah DOM di dalam callback bisa memicu observer lagi dan berputar tanpa henti. Kalau callback-mu menulis ke elemen yang sama dengan yang diawasi, pastikan ada kondisi berhenti, atau putuskan observer sementara dengan `observer.disconnect()` lalu pasang lagi setelah selesai. Metode `disconnect` juga wajib dipanggil saat elemen sudah tidak dipakai, supaya observer tidak menahan referensi dan membocorkan memori.

Satu lagi, jangan mengawasi seluruh `document.body` dengan `subtree: true` kalau tidak perlu. Di halaman yang ramai, callback-mu akan kebanjiran catatan perubahan dari mana-mana. Persempit targetnya ke elemen sekecil mungkin.

Kasus nyata lain yang cocok: menunggu elemen yang muncul belakangan. Daripada menebak dengan `setTimeout`, kamu bisa mengawasi wadahnya dan menjalankan kode begitu elemen target muncul, lalu langsung `disconnect`. Pola ini sering dipakai di userscript dan ekstensi browser yang harus menempel ke halaman yang isinya dimuat bertahap. Contohnya menunggu tombol unduh yang baru dirender setelah data selesai diambil dari server. Dengan observer, kodemu jalan tepat saat tombol itu ada, bukan sedetik lebih awal saat elemennya masih kosong, dan bukan pula terlambat beberapa detik karena interval polling yang kasar.

MutationObserver memang tidak sepopuler API lain, tapi untuk kasus memantau perubahan DOM dari pihak ketiga, tidak ada yang lebih bersih. Sekali paham polanya, kamu tidak akan kembali ke polling pakai interval. API ini didukung semua browser modern sejak lama, jadi tidak perlu polyfill atau library tambahan. Coba saja di konsol browser pada halaman mana pun: pasang observer, ubah sesuatu lewat DevTools, dan lihat catatannya muncul. Itu cara tercepat merasakan bedanya dibanding mengecek DOM berulang-ulang.
