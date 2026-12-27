---
title: "CSS Nesting: Tulis CSS Bersarang Tanpa Sass"
date: 2026-12-27
excerpt: CSS nesting sekarang bawaan browser, jadi selector anak bisa ditulis di dalam induknya tanpa Sass. Ini sintaksnya, contoh kartu, dan batasan yang perlu tahu.
tags: css, tutorial, frontend, web
image: https://images.pexels.com/photos/2653362/pexels-photo-2653362.jpeg?auto=compress&cs=tinysrgb&dpr=2&h=650&w=940
---

Kalau kamu pernah memakai Sass, kamu pasti kenal enaknya menulis selector bersarang. Style untuk kartu, judul di dalamnya, dan tombol di dalamnya berkumpul di satu tempat, tidak berserak di file. Kabar baiknya, sekarang itu bisa dilakukan dengan CSS biasa. Namanya CSS nesting, dan browser modern sudah mendukungnya sejak 2023, jadi untuk proyek baru kamu bisa memakainya tanpa alat tambahan.

Artikel ini membahas sintaks dasarnya, cara memakai tanda &, dan beberapa batasan yang sering bikin orang kaget.

## Bentuk paling sederhana

Misalkan kamu punya komponen kartu. Cara lama, tiap selector ditulis lengkap dari awal:

```css
.card {
  padding: 16px;
  border: 1px solid #ddd;
  border-radius: 12px;
}

.card h2 {
  font-size: 20px;
  margin: 0 0 8px;
}

.card p {
  color: #555;
  line-height: 1.6;
}
```

Dengan nesting, dua aturan terakhir pindah ke dalam .card:

```css
.card {
  padding: 16px;
  border: 1px solid #ddd;
  border-radius: 12px;

  h2 {
    font-size: 20px;
    margin: 0 0 8px;
  }

  p {
    color: #555;
    line-height: 1.6;
  }
}
```

Hasilnya sama persis. Browser membaca h2 di dalam .card sebagai .card h2. Bedanya cuma di cara menulis, dan cara menulis ini membuat hubungan antaraturan langsung kelihatan. Mau menghapus komponen kartu dari proyek? Hapus satu blok, selesai. Tidak ada sisa selector yatim yang tertinggal di bagian lain file.

![Kode CSS di layar editor](https://cambridgeopenacademy.com/wp-content/uploads/2021/08/Web-Cover-9.png)

## Tanda & untuk menempel ke induk

Selector anak biasa selalu dianggap turunan. Kalau kamu mau menempelkan sesuatu langsung ke elemen induk, misalnya keadaan hover atau class tambahan, pakai tanda & yang mewakili selector induk:

```css
.button {
  background: #6d28d9;
  color: white;
  padding: 10px 18px;
  border-radius: 8px;

  &:hover {
    background: #5b21b6;
  }

  &.disabled {
    opacity: 0.5;
    pointer-events: none;
  }
}
```

&:hover berarti .button:hover, dan &.disabled berarti elemen yang punya kedua class itu sekaligus. Tanpa &, menulis :hover saja di dalam .button akan diartikan sebagai turunan .button yang sedang di-hover, yang jelas beda maksudnya.

Tanda & juga bisa ditaruh di belakang. Pola seperti ini berguna saat gaya komponen berubah tergantung konteks di luarnya:

```css
.card {
  background: white;

  .dark & {
    background: #1f2937;
    color: #f9fafb;
  }
}
```

Artinya, kartu yang berada di dalam elemen berclass dark memakai latar gelap.

## Media query ikut masuk ke dalam

Ini bagian yang paling terasa manfaatnya. Aturan responsif untuk satu komponen bisa tinggal bersama komponennya, tidak perlu melompat ke blok media query besar di dasar file:

```css
.card {
  display: grid;
  grid-template-columns: 1fr;
  gap: 12px;

  @media (min-width: 640px) {
    grid-template-columns: 1fr 1fr;
  }
}
```

Di dalam @media itu, deklarasi langsung menempel ke .card. Kalau perlu mengubah anaknya sekalian, tulis selector anak di dalam blok media query yang sama. Satu komponen, satu tempat, termasuk perilaku layar kecil dan besarnya.

## Batasan yang perlu kamu tahu

Nesting bawaan browser tidak selengkap Sass. Tidak ada variabel Sass, tidak ada mixin, tidak ada fungsi. Untuk variabel, CSS punya custom property sendiri yang memang sudah lama didukung. Tapi kalau proyekmu mengandalkan mixin Sass di mana-mana, pindah ke nesting murni bukan pengganti satu banding satu.

Soal kedalaman, jangan bersarang terlalu dalam. Tiga tingkat masih wajar dibaca. Lima tingkat biasanya tanda struktur HTML atau pembagian komponennya yang perlu dirapikan. Selector yang terlalu spesifik juga bikin style sulit ditimpa nanti, sama seperti masalah selector panjang pada umumnya.

Satu lagi, perhatikan urutan deklarasi. Deklarasi biasa dan aturan bersarang bisa dicampur, tapi supaya tidak bingung saat membaca ulang, biasakan menulis deklarasi induk dulu, baru aturan anak di bawahnya, seperti contoh-contoh di atas.

## Kapan layak dipakai

Untuk proyek baru yang target browsernya modern, nesting layak jadi bawaan. File CSS jadi lebih pendek, komponen lebih mudah dipindah dan dihapus, dan kamu tidak perlu memasang Sass hanya untuk satu fitur ini.

Kalau proyekmu masih harus mendukung browser lama, periksa dulu daftar targetnya. Di situlah alat seperti Sass atau PostCSS masih punya tempat, karena mereka mengubah nesting menjadi CSS datar saat build. Pilih berdasarkan kebutuhan nyata proyekmu, bukan karena kebiasaan lama.
