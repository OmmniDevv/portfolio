---
title: WeakMap JavaScript: Simpan Data Tanpa Bocor Memori
date: 2026-12-21
excerpt: WeakMap menyimpan data tambahan menempel pada objek tanpa menahan objek itu di memori. Contoh cache, data privat, dan bedanya dengan Map biasa di sini.
tags: javascript, tutorial, weakmap, memori
image: https://www.psychologyinaction.org/wp-content/uploads/sites/290/2020/08/tracy-adams-TEemXOpR3cQ-unsplash-scaled.jpg
---

Kamu punya objek dari library orang lain, lalu ingin menempelkan data tambahan ke objek itu tanpa mengubah isinya. Cara paling cepat biasanya menambah properti baru, atau menyimpan pasangan objek dan data di Map. Dua-duanya bisa jadi sumber masalah. Properti tambahan bisa bentrok dengan nama yang dipakai library. Map biasa menahan objek sebagai key selamanya, jadi objek yang sudah tidak dipakai di mana pun tetap tinggal di memori karena Map masih memegangnya.

WeakMap dibuat untuk kasus persis seperti ini. Key-nya harus objek, dan pegangan WeakMap terhadap key itu bersifat lemah. Kalau tidak ada lagi bagian kode yang memegang objek tersebut, garbage collector boleh membuangnya, dan entri di WeakMap ikut hilang sendiri.

## Pemakaian paling dasar

API-nya mirip Map, tapi lebih ramping. Ada set, get, has, dan delete. Tidak ada size, tidak ada iterasi, dan itu disengaja. Karena entri bisa hilang kapan pun saat garbage collector bekerja, daftar isi WeakMap tidak pernah bisa dijamin stabil.

```javascript
const catatan = new WeakMap();

function tandai(user, pesan) {
  catatan.set(user, { pesan, waktu: Date.now() });
}

function baca(user) {
  return catatan.get(user);
}

const budi = { nama: "Budi" };
tandai(budi, "sudah verifikasi email");
console.log(baca(budi).pesan); // sudah verifikasi email
```

Perhatikan objek budi tidak berubah sama sekali. Tidak ada properti baru yang menempel, jadi kalau objek itu dikirim ke fungsi lain atau di-JSON-kan, isinya tetap bersih.

![Laptop menampilkan kode JavaScript di layar](https://www.bitovi.com/hubfs/people-process-tools/ppt-tools.jpg)

## Contoh nyata: cache hasil hitungan

Kasus yang sering muncul adalah menyimpan hasil perhitungan mahal untuk objek yang sama. Misalnya menghitung ringkasan dari data besar, dan fungsi yang sama dipanggil berkali-kali dengan objek yang sama.

```javascript
const cache = new WeakMap();

function ringkasan(data) {
  if (cache.has(data)) {
    return cache.get(data);
  }
  const hasil = {
    total: data.items.reduce((sum, item) => sum + item.harga, 0),
    jumlah: data.items.length,
  };
  cache.set(data, hasil);
  return hasil;
}
```

Kalau pakai Map biasa, setiap objek data yang pernah masuk cache akan tertahan selamanya. Di aplikasi yang berjalan lama, misalnya dashboard yang menerima data baru tiap menit, cache seperti itu pelan-pelan membengkak. Dengan WeakMap, begitu data lama tidak dirujuk lagi oleh kode lain, entrinya ikut dibersihkan. Kamu tidak perlu menulis logika penghapusan manual.

Pola yang sama berguna untuk menyimpan metadata elemen DOM, misalnya status animasi atau jumlah klik per tombol. Elemen yang sudah dihapus dari halaman tidak akan tertahan hanya karena metadata-nya masih disimpan.

## Data privat sebelum ada tanda pagar

Sebelum JavaScript punya field privat dengan tanda pagar, WeakMap adalah cara umum menyembunyikan data internal sebuah class.

```javascript
const rahasia = new WeakMap();

class Dompet {
  constructor(saldoAwal) {
    rahasia.set(this, { saldo: saldoAwal });
  }

  lihatSaldo() {
    return rahasia.get(this).saldo;
  }
}

const dompet = new Dompet(50000);
console.log(dompet.lihatSaldo()); // 50000
console.log(dompet.saldo); // undefined
```

Sekarang field privat sudah tersedia dan biasanya lebih enak dibaca. Tapi pola WeakMap masih muncul di banyak library lama, jadi mengenalnya membantu saat membaca kode orang lain.

## Kapan jangan pakai WeakMap

WeakMap bukan pengganti Map untuk semua hal. Kalau kamu perlu menghitung jumlah entri, mengulang isinya, atau key-nya berupa string dan angka, pakai Map biasa. WeakMap juga tidak cocok untuk data yang harus bertahan lama, karena entrinya bisa hilang begitu key tidak dirujuk lagi. Itu memang tujuannya, tapi akan jadi bug kalau kamu mengharap datanya tetap ada.

Aturan praktisnya begini. Kalau data tambahan itu umurnya mengikuti umur sebuah objek, dan kamu tidak mau mengotori objeknya, WeakMap pilihan yang tepat. Kalau datanya berdiri sendiri dan perlu dikelola aktif, Map biasa lebih jujur.

Kebocoran memori di JavaScript sering bukan karena hal rumit, tapi karena referensi kecil yang lupa dilepas. WeakMap menghilangkan satu kelas referensi lupa itu dari tanganmu, dan membiarkan garbage collector yang mengurus sisanya.

Satu hal lagi yang layak diingat, WeakMap hanya menerima objek sebagai key, termasuk array dan fungsi. String, angka, dan boolean akan ditolak dengan error. Batasan itu masuk akal, karena nilai primitif tidak punya identitas yang bisa dilacak garbage collector. Kalau kamu merasa butuh key berupa teks, itu tanda datanya memang lebih cocok dikelola Map biasa.
