---
title: IndexedDB: Simpan Data Besar di Browser Tanpa Backend
date: 2026-12-19
excerpt: localStorage cepat mentok untuk data besar. IndexedDB menyimpan objek dan file di browser secara async, dan contoh ini menunjukkan cara pakainya.
tags: javascript, tutorial, indexeddb, browser
image: https://code-log.org/wp-content/uploads/2022/05/clement-helardot-95YRwf6CNw8-unsplash.jpg
---

Aplikasi web yang harus tetap jalan saat offline butuh tempat menyimpan data di browser. Untuk data kecil seperti tema atau token pengaturan, localStorage cukup. Begitu datanya berupa ratusan catatan, draf artikel, atau file gambar, localStorage mulai terasa sempit dan lambat karena semuanya disimpan sebagai string dan dibaca secara sinkron.

IndexedDB adalah jawaban bawaan browser untuk kebutuhan itu. Ia database sungguhan di dalam browser: bisa menyimpan objek JavaScript, punya index untuk pencarian, dan operasinya async sehingga tidak memblokir tampilan.

## Kapan IndexedDB masuk akal?

Pakai IndexedDB kalau datamu berbentuk kumpulan record, misalnya catatan, daftar tugas, cache hasil API, atau antrean kiriman yang belum terkirim. Kalau datanya cuma beberapa kunci sederhana, localStorage tetap lebih enak karena API-nya jauh lebih singkat.

Satu hal yang perlu diterima dari awal: API bawaan IndexedDB terkenal bertele-tele. Ia berbasis event dan request, bukan Promise. Kabar baiknya, membungkusnya jadi Promise itu mudah, dan setelah dibungkus kodenya jadi wajar dibaca.

## Membuka database dan membuat store

Contoh berikut membuat database bernama `catatan-app` dengan satu object store bernama `catatan`. Store ini mirip tabel, dan `keyPath: "id"` artinya tiap record dikenali dari properti `id` miliknya.

```js
function bukaDB() {
  return new Promise((resolve, reject) => {
    const request = indexedDB.open("catatan-app", 1);

    request.onupgradeneeded = () => {
      const db = request.result;
      if (!db.objectStoreNames.contains("catatan")) {
        db.createObjectStore("catatan", { keyPath: "id" });
      }
    };

    request.onsuccess = () => resolve(request.result);
    request.onerror = () => reject(request.error);
  });
}
```

Event `onupgradeneeded` hanya jalan saat database pertama kali dibuat atau nomor versinya naik. Di situlah struktur store dibuat atau diubah. Kalau nanti kamu menambah store baru, naikkan angka versi dan tangani perubahannya di event yang sama.

![Laptop developer dengan kode JavaScript di layar](https://needintech.com/wp-content/uploads/2026/05/Full-Stack-666x450.png)

## Menambah dan membaca data

Operasi baca tulis selalu lewat transaction. Transaction menentukan store mana yang diakses dan apakah modenya `readonly` atau `readwrite`. Kedengarannya formal, tapi polanya berulang terus, jadi sekali paham akan terasa rutin.

```js
async function simpanCatatan(catatan) {
  const db = await bukaDB();
  return new Promise((resolve, reject) => {
    const tx = db.transaction("catatan", "readwrite");
    tx.objectStore("catatan").put(catatan);
    tx.oncomplete = () => resolve();
    tx.onerror = () => reject(tx.error);
  });
}

async function ambilSemuaCatatan() {
  const db = await bukaDB();
  return new Promise((resolve, reject) => {
    const tx = db.transaction("catatan", "readonly");
    const request = tx.objectStore("catatan").getAll();
    request.onsuccess = () => resolve(request.result);
    request.onerror = () => reject(request.error);
  });
}
```

Method `put` akan menambah record baru atau menimpa record lama dengan `id` yang sama, jadi cocok untuk simpan dan update sekaligus. Untuk menghapus, pakai `delete(id)` pada store yang sama.

Pemakaiannya tinggal seperti fungsi async biasa:

```js
await simpanCatatan({
  id: crypto.randomUUID(),
  judul: "Belanja mingguan",
  isi: "Kopi, beras, telur",
  dibuatPada: Date.now(),
});

const semua = await ambilSemuaCatatan();
console.log(semua);
```

## Hal yang sering bikin bingung

Data di IndexedDB terikat pada origin, jadi situs lain tidak bisa membacanya. Data juga bisa dihapus browser saat ruang penyimpanan perangkat menipis, terutama untuk situs yang jarang dibuka. Artinya IndexedDB cocok untuk cache dan data kerja, tapi bukan satu-satunya tempat menyimpan data yang tidak boleh hilang. Untuk data penting, tetap sinkronkan ke server saat koneksi tersedia.

Di mode private atau incognito, perilaku penyimpanan bisa berbeda antar browser dan data biasanya hilang setelah sesi ditutup. Jadi jangan kaget kalau catatan yang disimpan saat pengujian incognito tidak ditemukan lagi.

Terakhir, untuk proyek yang lebih besar, banyak orang memakai library pembungkus seperti idb yang mengubah API event tadi menjadi Promise secara rapi. Memahami API aslinya dulu tetap berguna, karena saat ada error, pesan dan perilakunya merujuk ke konsep yang sama.

Satu kebiasaan yang membantu sejak awal adalah memisahkan kode IndexedDB ke file tersendiri, misalnya `db.js`, yang mengekspor fungsi seperti `simpanCatatan` dan `ambilSemuaCatatan`. Komponen tampilan cukup memanggil fungsi itu tanpa tahu detail transaction dan request di dalamnya. Kalau suatu hari struktur store berubah atau kamu beralih ke library pembungkus, perubahan cukup dilakukan di satu file.

Pola ini juga memudahkan pengujian. Fungsi database bisa diuji terpisah dengan data contoh, sementara logika tampilan diuji dengan data palsu tanpa menyentuh IndexedDB sama sekali. Untuk aplikasi kecil memang terasa berlebihan, tapi begitu jumlah store bertambah, pemisahan ini menghemat banyak waktu saat mencari sumber bug.

IndexedDB memang tidak sepopuler localStorage, tapi untuk aplikasi offline yang datanya tumbuh, ia alat yang tepat dan sudah tersedia di semua browser modern tanpa perlu backend tambahan.
