---
title: "URLSearchParams: Baca dan Ubah Query URL Tanpa Regex"
date: 2026-12-01
excerpt: URLSearchParams adalah API bawaan browser dan Node.js untuk membaca, menambah, dan mengubah query string. Tidak perlu regex, tidak perlu split manual yang rawan salah.
tags: javascript, tutorial, web, api
image: https://media2.dev.to/dynamic/image/width=1000,height=420,fit=cover,gravity=auto,format=auto/https%3A%2F%2Fimages.unsplash.com%2Fphoto-1517694712202-14dd9538aa97%3Fixlib%3Drb-1.2.1%26ixid%3DeyJhcHBfaWQiOjEyMDd9%26auto%3Dformat%26fit%3Dcrop%26w%3D1500%26q%3D80
---

Query string adalah bagian URL setelah tanda tanya, misalnya `?page=2&sort=harga&cari=kopi`. Hampir semua aplikasi web memakainya, untuk filter, pencarian, paginasi, sampai token dari link reset password. Cara lama mengolahnya adalah split manual atau regex, dan keduanya gampang salah begitu nilainya mengandung karakter spesial. URLSearchParams adalah API bawaan yang menyelesaikan ini dengan bersih, tersedia di browser modern dan Node.js.

API ini mengubah query string menjadi objek yang bisa dibaca dan diubah seperti Map. Tidak perlu library tambahan, dan cara pakainya mirip dengan method array yang sudah familiar.

![Kode JavaScript di layar laptop](https://tsi.lv/wp-content/uploads/2020/02/Computer-Sciences-MSc.jpg)

## Membaca query dari URL

Titik masuknya biasanya `window.location.search`, yang berisi query string dari URL halaman yang sedang dibuka.

```js
// URL: https://toko.example/produk?page=2&sort=harga&cari=kopi%20tubruk
const params = new URLSearchParams(window.location.search);

params.get("page"); // "2"
params.get("sort"); // "harga"
params.get("cari"); // "kopi tubruk"
```

Perhatikan dua hal. Nilai yang dikembalikan selalu string, jadi `page` perlu diubah ke angka kalau mau dipakai berhitung. Dan karakter yang di-encode seperti `%20` sudah otomatis di-decode menjadi spasi, jadi tidak perlu memanggil `decodeURIComponent` sendiri.

Untuk memeriksa apakah sebuah parameter ada atau tidak, pakai `has`. Untuk nilai yang muncul lebih dari sekali, seperti `?tag=kopi&tag=gula`, `get` hanya mengambil yang pertama, sedangkan `getAll` mengambil semuanya sebagai array.

```js
const params = new URLSearchParams("?tag=kopi&tag=gula&tag=susu");

params.has("tag"); // true
params.has("diskon"); // false
params.get("tag"); // "kopi"
params.getAll("tag"); // ["kopi", "gula", "susu"]
```

## Mengubah dan membangun query

URLSearchParams bukan cuma untuk membaca. Method `set` menambah atau menimpa nilai, `append` menambah nilai kedua untuk kunci yang sama, dan `delete` menghapusnya. Hasilnya bisa diubah kembali menjadi string query dengan `toString`.

```js
const params = new URLSearchParams("page=2&sort=harga");

// Ubah halaman ke 3
params.set("page", "3");

// Tambah filter baru
params.set("kategori", "minuman");

// Hapus parameter sort
params.delete("sort");

params.toString(); // "page=3&kategori=minuman"
```

Pola ini berguna untuk tombol filter atau paginasi. Ketika pengguna memilih filter baru, ubah parameternya, lalu arahkan browser ke URL baru dengan `history.pushState` atau dengan mengubah `window.location.search`. Tidak perlu merangkai string query dengan tangan, dan risiko lupa meng-encode karakter spesial hilang karena `toString` mengurusnya.

Membuat query dari nol juga sama mudahnya. Teruskan objek ke konstruktor, dan hasilnya siap ditempel ke URL fetch.

```js
const params = new URLSearchParams({
  q: "kopi tubruk",
  limit: "10",
});

fetch(`/api/produk?${params}`);
// GET /api/produk?q=kopi+tubruk&limit=10
```

Perlu dicatat, konstruktor dari objek hanya menerima satu nilai per kunci. Kalau butuh kunci yang sama berulang, buat objek kosong dulu lalu panggil `append` beberapa kali.

## Iterasi dan cara yang sering dipakai

URLSearchParams bisa diiterasi seperti Map. Method `forEach`, `keys`, `values`, dan `entries` semuanya tersedia, dan urutan kuncinya mengikuti urutan di query string aslinya.

```js
const params = new URLSearchParams("page=2&sort=harga&cari=kopi");

for (const [kunci, nilai] of params) {
  console.log(kunci, "=", nilai);
}
// page = 2
// sort = harga
// cari = kopi
```

Satu pola yang sering dipakai adalah membaca state filter dari URL saat halaman dimuat, lalu menulisnya kembali setiap kali pengguna mengubah filter. Dengan begitu, link halaman bisa dibagikan dan penerimanya melihat filter yang sama persis. Ini juga membuat tombol back di browser bekerja dengan benar, karena setiap perubahan filter adalah entri riwayat baru.

```js
function bacaFilterDariURL() {
  const params = new URLSearchParams(window.location.search);
  return {
    halaman: Number(params.get("page")) || 1,
    urutan: params.get("sort") || "terbaru",
    kataKunci: params.get("cari") || "",
  };
}

function tulisFilterKeURL(filter) {
  const params = new URLSearchParams();
  params.set("page", String(filter.halaman));
  params.set("sort", filter.urutan);
  if (filter.kataKunci) params.set("cari", filter.kataKunci);
  history.pushState(null, "", `?${params}`);
}
```

## Hal yang perlu diingat

Nilai yang dikembalikan selalu string, jadi angka dan boolean harus dikonversi sendiri. `Number(params.get("page"))` yang menghasilkan `NaN` saat parameter tidak ada perlu ditangani dengan nilai default, seperti contoh di atas.

URLSearchParams tidak menangani bagian URL lain, seperti hash setelah tanda pagar. Kalau butuh hash juga, pakai objek `URL` yang lebih lengkap dan ambil `searchParams` darinya.

```js
const url = new URL("https://toko.example/produk?page=2#ulasan");
url.searchParams.get("page"); // "2"
url.hash; // "#ulasan"
```

Untuk tugas sehari-hari, URLSearchParams menutupi hampir semua kebutuhan soal query string. Kode jadi lebih pendek, lebih mudah dibaca, dan tidak lagi menyimpan regex yang hanya penulisnya sendiri yang paham.
