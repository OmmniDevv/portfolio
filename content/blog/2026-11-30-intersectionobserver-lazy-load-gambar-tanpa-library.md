---
title: "IntersectionObserver: Lazy Load Gambar Tanpa Library"
date: 2026-11-30
excerpt: IntersectionObserver memberi tahu saat elemen masuk ke layar. Dengan API bawaan browser ini kamu bisa membuat lazy load gambar dan animasi scroll tanpa library tambahan.
tags: javascript, tutorial, frontend, web, performance
image: https://framerusercontent.com/images/OuM5GBhJxjXRaiTLjMggttAclQ.jpg
---

Halaman web yang lambat sering kali bukan karena kodenya rumit, tapi karena browser memuat semua gambar sekaligus, termasuk gambar di bagian bawah yang belum tentu dilihat pengguna. Solusinya adalah lazy load, yaitu menunda pemuatan gambar sampai gambar itu mendekati layar. Dulu cara ini butuh event scroll dan perhitungan posisi manual yang rawan salah. Sekarang ada API bawaan browser bernama IntersectionObserver, dan cara pakainya jauh lebih bersih.

API ini bekerja dengan satu ide sederhana. Kamu mendaftarkan elemen yang mau diamati, lalu browser memanggil fungsimu setiap kali elemen itu masuk atau keluar dari area yang terlihat. Tidak ada polling, tidak ada listener scroll yang jalan tiap piksel, dan kodenya tetap pendek.

![Contoh kode IntersectionObserver untuk lazy load iklan](https://ph-files.imgix.net/284e0889-5480-49fe-8bcf-17e1713b4822.png?auto=format&w=1600&fit=max)

## Lazy load gambar dalam belasan baris

Pola paling umum adalah menyimpan URL asli gambar di atribut `data-src`, lalu menukar ke `src` saat gambar mulai terlihat. Gambar memakai placeholder kecil dulu, atau dibiarkan kosong sampai waktunya tiba.

```html
<img data-src="/foto/produk-1.jpg" alt="Produk 1" width="800" height="600">
<img data-src="/foto/produk-2.jpg" alt="Produk 2" width="800" height="600">
```

```js
const observer = new IntersectionObserver((entries) => {
  for (const entry of entries) {
    if (!entry.isIntersecting) continue;

    const img = entry.target;
    img.src = img.dataset.src;
    img.removeAttribute("data-src");
    observer.unobserve(img);
  }
}, { rootMargin: "200px" });

document.querySelectorAll("img[data-src]").forEach((img) => {
  observer.observe(img);
});
```

Ada beberapa detail yang layak diperhatikan. `rootMargin: "200px"` membuat observer memicu 200 piksel sebelum gambar benar-benar masuk layar, jadi gambar sudah selesai dimuat saat pengguna menggulir sampai ke sana. Setelah gambar dimuat, `unobserve` dipanggil supaya observer berhenti mengawasi elemen itu. Tanpa ini, observer tetap aktif dan memanggil callback setiap kali elemen keluar masuk layar, padahal tidak ada lagi yang perlu dilakukan.

Atribut `width` dan `height` di tag `img` juga penting. Tanpa ukuran yang sudah ditentukan, halaman akan bergeser saat gambar tiba-tiba muncul, dan pengalaman membaca jadi terganggu. Tentukan rasionya di awal, biarkan browser menyediakan ruangnya, dan gambar tinggal mengisi ruang itu.

## Animasi saat elemen muncul di layar

Penggunaan lain yang sama populernya adalah animasi scroll. Elemen mulai dalam keadaan transparan, lalu sebuah class ditambahkan saat elemen terlihat, dan transisi CSS yang mengurus sisanya.

```js
const revealObserver = new IntersectionObserver((entries) => {
  for (const entry of entries) {
    if (entry.isIntersecting) {
      entry.target.classList.add("terlihat");
      revealObserver.unobserve(entry.target);
    }
  }
}, { threshold: 0.15 });

document.querySelectorAll(".reveal").forEach((el) => {
  revealObserver.observe(el);
});
```

```css
.reveal {
  opacity: 0;
  transform: translateY(24px);
  transition: opacity 0.6s ease, transform 0.6s ease;
}

.reveal.terlihat {
  opacity: 1;
  transform: translateY(0);
}
```

Opsi `threshold: 0.15` berarti callback jalan saat 15 persen elemen sudah terlihat. Nilai ini bisa diubah sesuai kebutuhan. Untuk kartu besar, threshold kecil lebih cocok supaya animasi tidak menunggu terlalu lama. Untuk elemen kecil seperti ikon, threshold 0.5 pun masih terasa cepat.

## Dua jebakan yang sering terjadi

Jebakan yang paling umum adalah lupa memanggil `unobserve`. Observer yang dibiarkan mengawasi elemen selamanya bukan cuma buang memori, tapi juga bisa memicu animasi berulang setiap kali pengguna menggulir naik turun. Kalau animasi memang mau jalan sekali saja, hentikan pengamatan begitu class ditambahkan.

Jebakan kedua adalah mengandalkan `entry.intersectionRatio` tanpa memahami threshold. Properti ini hanya memberi nilai yang akurat bila threshold yang didaftarkan mencakup nilai itu. Kalau threshold cuma 0 dan 1, rasio di antaranya tidak akan pernah dilaporkan. Untuk kebutuhan sederhana, `isIntersecting` saja sudah cukup. Properti ini bernilai true saat elemen masuk dan false saat keluar, dan itu yang dibutuhkan kebanyakan kasus.

## Kapan tetap pakai atribut loading native

Perlu dicatat bahwa browser modern sudah punya lazy load bawaan lewat atribut `loading="lazy"` pada tag `img`. Untuk kasus gambar biasa, atribut itu sering kali sudah cukup dan tidak butuh JavaScript sama sekali. IntersectionObserver baru benar-benar dibutuhkan saat kamu mau kontrol lebih, misalnya memuat gambar beberapa ratus piksel lebih awal, menjalankan animasi kustom, memuat video preview, atau mengukur berapa lama sebuah iklan terlihat di layar. Kenali batasnya, pakai yang paling sederhana yang menyelesaikan masalahmu, dan simpan IntersectionObserver untuk situasi yang memang butuh kendali penuh.
