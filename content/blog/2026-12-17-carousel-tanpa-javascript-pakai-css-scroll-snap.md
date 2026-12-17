---
title: Carousel Tanpa JavaScript Pakai CSS Scroll Snap
date: 2026-12-17
excerpt: Bikin carousel geser yang berhenti rapi di tiap slide cukup pakai CSS scroll snap. Tanpa library, tanpa JavaScript, dan tetap enak di layar sentuh.
tags: css, tutorial, frontend, carousel
image: https://www.btvmarketing.com/wp-content/uploads/2024/04/stock_coding-1.jpg
---

Carousel adalah salah satu komponen yang paling sering bikin orang memasang library. Padahal untuk kebutuhan yang paling umum, yaitu deretan kartu atau gambar yang bisa digeser dan berhenti rapi di tiap item, CSS sudah punya fitur bawaan namanya scroll snap. Tidak ada JavaScript sama sekali, dan geserannya mengikuti gerakan asli browser, jadi terasa natural di HP.

## Dua properti intinya

Scroll snap bekerja lewat pasangan properti. Di container yang bisa di-scroll, kamu pasang `scroll-snap-type`. Di tiap item anaknya, kamu pasang `scroll-snap-align`. Itu saja fondasinya.

```html
<div class="carousel">
  <article class="slide">Slide 1</article>
  <article class="slide">Slide 2</article>
  <article class="slide">Slide 3</article>
  <article class="slide">Slide 4</article>
</div>
```

```css
.carousel {
  display: flex;
  gap: 16px;
  overflow-x: auto;
  scroll-snap-type: x mandatory;
  padding: 16px;
}

.slide {
  flex: 0 0 80%;
  scroll-snap-align: center;
  border-radius: 16px;
  padding: 24px;
  background: #1e293b;
  color: #f8fafc;
}
```

`flex: 0 0 80%` membuat tiap slide selebar 80 persen container, jadi slide berikutnya mengintip di tepi. Itu petunjuk visual yang bagus bahwa area ini bisa digeser. Kalau mau satu slide penuh, ganti jadi `100%`.

## Mandatory atau proximity?

Nilai `mandatory` memaksa scroll berhenti tepat di titik snap. Cocok untuk carousel gambar yang memang harus pas satu per satu. Kekurangannya, kalau ada slide yang lebih lebar dari layar, bagian tengahnya bisa sulit dibaca karena browser terus menarik posisi scroll ke titik snap.

Nilai `proximity` lebih santai. Browser hanya menempel kalau posisi berhenti sudah dekat dengan titik snap. Untuk deretan kartu produk atau testimoni, `proximity` biasanya terasa lebih enak karena pengguna bebas berhenti di mana saja.

```css
.carousel {
  scroll-snap-type: x proximity;
}
```

## Haluskan tampilannya

Scrollbar bawaan di container horizontal sering merusak tampilan. Sembunyikan dengan cara yang tetap menjaga aksesibilitas, dan tambahkan `scroll-behavior: smooth` supaya lompatan antar slide terasa halus saat dipicu dari tautan.

```css
.carousel {
  scrollbar-width: none;
  scroll-behavior: smooth;
}

.carousel::-webkit-scrollbar {
  display: none;
}
```

![Contoh tampilan komponen carousel slider](https://files.santrionline.com/digital-products/komponen-carousel-slider/komponen-carousel-slider-cover.webp)

Satu detail yang sering terlupa adalah `scroll-padding`. Kalau container punya padding, titik snap dihitung dari tepi container, bukan dari padding. Akibatnya slide pertama bisa terlihat bergeser sedikit. Atur `scroll-padding-inline` senilai padding container supaya sejajar.

```css
.carousel {
  padding-inline: 16px;
  scroll-padding-inline: 16px;
}
```

## Tombol navigasi tanpa JavaScript

Tombol prev dan next bisa dibuat murni dengan tautan anchor. Beri `id` ke tiap slide, lalu tombolnya adalah tautan ke id tersebut. Browser akan menggeser container ke slide tujuan, dan scroll snap memastikan posisinya pas.

```html
<div class="carousel">
  <article class="slide" id="slide-1">Slide 1</article>
  <article class="slide" id="slide-2">Slide 2</article>
  <article class="slide" id="slide-3">Slide 3</article>
</div>

<nav>
  <a href="#slide-1">1</a>
  <a href="#slide-2">2</a>
  <a href="#slide-3">3</a>
</nav>
```

Kekurangan cara ini, URL akan berubah mengikuti hash dan halaman bisa ikut melompat vertikal dalam beberapa situasi. Untuk carousel sederhana di landing page, itu biasanya masih bisa diterima. Kalau butuh tombol yang benar-benar rapi plus indikator aktif, di titik itu JavaScript kecil memang lebih masuk akal.

## Aksesibilitas jangan dilupakan

Karena container ini pada dasarnya area scroll biasa, pengguna keyboard bisa menekan tombol Tab untuk masuk ke dalamnya lalu memakai tombol panah untuk menggeser, selama tidak ada elemen interaktif lain yang menghalangi. Beri label yang jelas pada container, misalnya `aria-label="Galeri produk"`, supaya pengguna pembaca layar tahu area ini berisi apa.

Satu hal yang perlu dihindari adalah menyembunyikan scrollbar lalu tidak memberi petunjuk apa pun bahwa area bisa digeser. Slide berikutnya yang mengintip di tepi, seperti contoh 80 persen tadi, adalah petunjuk paling sederhana dan paling mudah dipahami. Di layar lebar, kamu bisa menaikkan lebar slide jadi lebih kecil, misalnya 40 persen, supaya beberapa kartu terlihat sekaligus. Media query biasa sudah cukup untuk itu, tidak perlu JavaScript untuk menghitung ulang ukuran.

## Kapan scroll snap tidak cukup

Scroll snap tidak punya autoplay, tidak tahu slide mana yang sedang aktif, dan tidak bisa looping tanpa henti. Kalau kebutuhanmu sampai di sana, library tetap pilihan yang wajar. Tapi untuk galeri foto, deretan kartu, atau testimoni yang bisa digeser, versi CSS ini lebih ringan, tidak menambah beban unduhan, dan tidak akan rusak hanya karena JavaScript gagal dimuat. Sering kali itu sudah lebih dari cukup.
