---
title: "ResizeObserver: Pantau Ukuran Elemen di JavaScript"
date: 2026-12-05
excerpt: Event resize di window tidak tahu kalau sidebar dibuka. ResizeObserver memantau ukuran elemen tertentu dan memberi tahu kamu setiap kali ukurannya berubah.
tags: javascript, tutorial, web-api, frontend, pemula
image: https://burst.shopifycdn.com/photos/finger-pointing-at-javascript-code.jpg?width=746&format=pjpg&exif=0&iptc=0
---

Bayangkan kamu membuat kartu produk yang tampilannya harus berubah saat lebarnya menyempit. Masalahnya, lebar kartu itu tidak selalu mengikuti lebar window. Sidebar bisa dibuka, panel samping bisa muncul, atau konten di sebelahnya bisa mendorong kartu jadi lebih sempit, sementara window sama sekali tidak berubah ukuran. Event `resize` di window tidak akan pernah memberi tahu kamu soal itu.

Di sinilah `ResizeObserver` berguna. API bawaan browser ini memantau elemen tertentu, lalu memanggil fungsi kamu setiap kali ukuran elemen tersebut berubah, apa pun penyebabnya. Sudah didukung semua browser modern, jadi tidak perlu library tambahan.

## Cara pakai paling dasar

Polanya mirip `IntersectionObserver`. Kamu buat observer dengan sebuah callback, lalu daftarkan elemen yang mau dipantau dengan `observe`.

```js
const kartu = document.querySelector(".kartu");

const observer = new ResizeObserver((entries) => {
  for (const entry of entries) {
    const lebar = entry.contentRect.width;
    console.log("Lebar kartu sekarang:", lebar);
  }
});

observer.observe(kartu);
```

Callback menerima array `entries` karena satu observer bisa memantau banyak elemen sekaligus. Tiap entry punya properti `target` yang menunjuk elemennya, dan `contentRect` yang berisi lebar dan tinggi area konten elemen saat ini. Callback juga langsung dipanggil sekali saat pertama kali `observe` dijalankan, jadi kamu dapat ukuran awal tanpa perlu mengukur manual.

## Contoh nyata: kartu yang menyesuaikan diri

Kasus yang paling sering kepakai adalah komponen yang berubah tampilan berdasarkan lebarnya sendiri, bukan lebar layar. Misalnya kartu yang menyembunyikan deskripsi saat ruangnya sempit.

```js
const observer = new ResizeObserver((entries) => {
  for (const entry of entries) {
    const lebar = entry.contentRect.width;
    entry.target.classList.toggle("kartu-sempit", lebar < 320);
  }
});

document.querySelectorAll(".kartu").forEach((el) => observer.observe(el));
```

```css
.kartu-sempit .deskripsi {
  display: none;
}

.kartu-sempit {
  flex-direction: column;
}
```

Dengan cara ini, kartu yang sama bisa tampil lega di area konten utama dan ringkas di sidebar, tanpa kamu menulis media query untuk tiap kemungkinan penempatan. Ini pada dasarnya versi JavaScript dari container query di CSS, berguna saat kamu butuh logika, bukan cuma gaya. Contoh lain yang cocok: menggambar ulang grafik canvas saat wadahnya berubah ukuran, atau menyesuaikan jumlah kolom galeri berdasarkan ruang yang tersedia.

![Tampilan web responsif di berbagai ukuran layar](https://cdn.mos.cms.futurecdn.net/u2zWWJAT2AVgWZjWKQaMrD-970-80.jpg.webp)

## contentRect bukan satu-satunya ukuran

Selain `contentRect`, tiap entry juga menyediakan `borderBoxSize` dan `contentBoxSize`. Bedanya ada di apa yang ikut dihitung. `contentBoxSize` mengukur area konten saja, sedangkan `borderBoxSize` ikut menghitung padding dan border. Untuk kebanyakan kasus tampilan, `contentRect.width` sudah cukup. Tapi kalau kamu menggambar grafik di canvas dan butuh ukuran persis termasuk padding wadahnya, `borderBoxSize` memberi angka yang lebih tepat dan menghindarkan grafik yang meleset beberapa piksel dari wadahnya.

Kamu juga bisa memilih kotak mana yang memicu callback saat membuat observer, lewat opsi `box` pada `observe`. Pilihan bawaannya adalah content box. Kalau elemenmu sering berubah padding tapi ukuran luarnya tetap, memilih border box membuat callback tidak terpanggil untuk perubahan yang sebenarnya tidak mengubah ruang yang tersedia.

## Berhenti memantau

Observer yang dibiarkan hidup akan terus bekerja meski elemennya sudah tidak dipakai. Ada dua cara menghentikannya. `unobserve` melepas satu elemen tertentu, sedangkan `disconnect` melepas semuanya sekaligus.

```js
observer.unobserve(kartu); // berhenti pantau elemen ini saja
observer.disconnect();     // berhenti pantau semua elemen
```

Di React, tempat yang tepat adalah fungsi cleanup di `useEffect`, supaya observer dibersihkan saat komponen dilepas dari halaman.

```jsx
useEffect(() => {
  const el = ref.current;
  if (!el) return;

  const observer = new ResizeObserver(([entry]) => {
    setLebar(entry.contentRect.width);
  });

  observer.observe(el);
  return () => observer.disconnect();
}, []);
```

## Satu jebakan yang perlu dihindari

Jangan mengubah ukuran elemen yang sedang dipantau di dalam callback-nya sendiri secara langsung. Itu bisa memicu callback lagi, yang mengubah ukuran lagi, dan browser akhirnya melempar peringatan "ResizeObserver loop completed with undelivered notifications" di console. Peringatan ini tidak merusak halaman, tapi menandakan ada loop yang tidak sehat.

Kalau memang harus mengubah ukuran sebagai respons, tunda perubahan itu ke frame berikutnya dengan `requestAnimationFrame`. Cara yang lebih bersih biasanya adalah mengubah class seperti contoh kartu di atas, lalu membiarkan CSS yang mengatur tampilannya, karena perubahan class yang tidak mengubah ukuran elemen yang dipantau tidak akan memicu loop.

Singkatnya, pakai event `resize` di window untuk hal yang memang soal window, dan pakai `ResizeObserver` untuk hal yang soal elemen. Begitu komponenmu mulai hidup di banyak tempat dengan lebar berbeda-beda, API kecil ini menghemat banyak tebakan.
