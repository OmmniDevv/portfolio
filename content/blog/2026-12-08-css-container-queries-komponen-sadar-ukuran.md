---
title: CSS Container Queries: Komponen Sadar Ukuran
date: 2026-12-08
excerpt: Container queries membuat komponen CSS berubah mengikuti lebar wadahnya, bukan lebar layar. Ini contoh kartu produk yang rapi di sidebar maupun halaman utama.
tags: css, tutorial, frontend, web
image: https://framerusercontent.com/images/NzH2s48WD5exTUYLoCPgnIRxBA.jpg
---

Kartu produk yang sama sering harus tampil di dua tempat: lebar di halaman utama, sempit di sidebar. Dulu solusinya media query, tapi media query membaca lebar layar, bukan lebar tempat kartu itu berada. Di layar lebar, kartu di sidebar yang sempit tetap dianggap "layar besar" dan layoutnya jadi berantakan. Container queries menyelesaikan masalah ini dengan cara yang masuk akal: komponen bereaksi terhadap ukuran wadahnya sendiri.

Fitur ini sudah didukung browser modern, jadi kamu bisa memakainya tanpa library tambahan. Ada dua langkah: tandai elemen wadah, lalu tulis aturan berdasarkan lebar wadah itu.

## Menandai wadah

Wadah ditandai dengan properti `container-type`. Nilai yang paling sering dipakai adalah `inline-size`, artinya browser memantau lebar wadah saja, bukan tingginya.

```css
.wadah-kartu {
  container-type: inline-size;
}
```

Setelah itu, aturan di dalam `@container` akan berlaku berdasarkan lebar `.wadah-kartu`, di mana pun wadah itu diletakkan.

```css
.kartu {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

@container (min-width: 480px) {
  .kartu {
    flex-direction: row;
    align-items: center;
  }

  .kartu img {
    width: 160px;
  }
}
```

Kartu di sidebar selebar 300px akan tampil bertumpuk ke bawah. Kartu yang sama di area utama selebar 700px akan tampil menyamping. Satu komponen, satu file CSS, tanpa kelas tambahan dari JavaScript dan tanpa menebak-nebak breakpoint layar.

![Contoh tampilan web yang menyesuaikan diri di berbagai ukuran layar dan wadah](https://www.vernee.cc/wp-content/uploads/2022/08/responsive-design.jpg)

## Memberi nama pada wadah

Kalau halamanmu punya banyak wadah bersarang, aturan `@container` tanpa nama akan memakai wadah terdekat. Kadang kamu justru ingin membaca wadah tertentu. Beri nama lewat `container-name`, lalu sebut namanya di query.

```css
.sidebar {
  container-type: inline-size;
  container-name: sidebar;
}

@container sidebar (max-width: 320px) {
  .judul-widget {
    font-size: 14px;
  }
}
```

Dengan nama, aturan ini hanya bereaksi terhadap wadah bernama sidebar, bukan wadah lain yang kebetulan lebih dekat.

## Satuan cqi untuk ukuran yang ikut wadah

Container queries juga membawa satuan baru. `cqi` adalah 1 persen dari lebar wadah. Ini berguna untuk ukuran huruf atau jarak yang ingin membesar dan mengecil mengikuti wadah, bukan layar.

```css
.kartu h3 {
  font-size: clamp(16px, 6cqi, 24px);
}
```

Fungsi `clamp()` menjaga ukuran huruf tetap di antara 16px dan 24px, sementara nilai tengahnya bergerak mengikuti lebar wadah. Kartu sempit dapat huruf kecil, kartu lebar dapat huruf besar, dan tidak ada yang meledak jadi raksasa di layar ultrawide.

## Hal yang perlu diperhatikan

Ada satu jebakan yang sering membuat orang bingung: elemen yang menjadi wadah tidak bisa membaca ukurannya sendiri. Query selalu berlaku untuk keturunan wadah, bukan wadahnya langsung. Jadi struktur HTML-nya perlu satu lapis pembungkus, seperti contoh `.wadah-kartu` di atas. Kalau kamu menaruh `container-type` dan aturan `@container` pada elemen yang sama, aturannya tidak akan pernah jalan.

`container-type: inline-size` juga membuat lebar wadah tidak lagi ditentukan oleh isinya. Dalam praktiknya ini jarang bermasalah untuk layout blok biasa, tapi bisa terasa di elemen yang lebarnya mengandalkan konten, misalnya item flex yang menyusut mengikuti isi. Kalau wadahmu tiba-tiba jadi sempit, kemungkinan besar ini penyebabnya, dan solusinya memberi lebar eksplisit pada wadah atau memindahkan tanda wadah ke elemen pembungkus lain.

Untuk browser lama yang belum mendukung, sediakan tampilan dasar yang tetap layak dibaca di luar `@container`, lalu perlakukan aturan container sebagai peningkatan. Pola ini sama seperti yang selama ini dipakai untuk fitur CSS baru lainnya.

Cara gampang mengingatnya, tanyakan dulu apa yang sebenarnya berubah. Kalau yang berubah adalah kerangka halaman, misalnya jumlah kolom grid utama atau posisi navigasi, itu urusan media query. Kalau yang berubah adalah isi satu komponen, misalnya foto kartu pindah dari atas ke samping, itu urusan container queries. Pertanyaan sederhana ini biasanya langsung menunjukkan alat mana yang tepat, dan mencegah breakpoint layar yang bertumpuk tanpa alasan jelas di file CSS kamu.

Media query tidak jadi usang. Untuk hal yang memang soal layar, seperti menyembunyikan menu desktop dan menampilkan tombol hamburger, media query tetap alat yang tepat. Container queries mengambil alih urusan komponen yang dipakai ulang di banyak tempat. Membagi tugas dengan benar seperti itu membuat CSS-mu jauh lebih gampang dirawat, karena tiap komponen membawa aturan responsifnya sendiri ke mana pun ia dipasang.
