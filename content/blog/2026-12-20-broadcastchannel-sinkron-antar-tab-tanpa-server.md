---
title: BroadcastChannel: Sinkron Antar Tab Tanpa Server
date: 2026-12-20
excerpt: BroadcastChannel mengirim pesan antar tab di origin yang sama tanpa server dan tanpa polling. Contoh logout, tema, dan keranjang belanja ada di sini.
tags: javascript, tutorial, browser, broadcastchannel
image: https://niixer.com/wp-content/uploads/2024/09/PROGRAMA-2-1024x576.png
---

Kamu logout di satu tab, lalu pindah ke tab lain yang masih menampilkan nama dan foto profilmu seolah tidak terjadi apa-apa. Halaman itu tidak bohong, ia hanya belum tahu. Tanpa mekanisme khusus, tiap tab hidup di dunianya sendiri.

BroadcastChannel adalah API bawaan browser untuk mengirim pesan antar tab, jendela, iframe, dan worker yang berada di origin yang sama. Tidak perlu server, tidak perlu polling localStorage, dan kodenya pendek.

## Cara paling dasar

Buat channel dengan nama tertentu, kirim pesan dengan postMessage, dan dengarkan pesan masuk lewat event message. Semua konteks yang membuka channel dengan nama sama akan menerima pesannya, kecuali pengirimnya sendiri.

```javascript
const channel = new BroadcastChannel("sesi");

channel.onmessage = (event) => {
  console.log("Pesan dari tab lain:", event.data);
};

// Di tab lain, atau dari aksi pengguna:
channel.postMessage({ type: "logout" });
```

Data yang dikirim bisa berupa string, angka, objek, array, bahkan Blob dan ArrayBuffer. Browser menyalinnya dengan structured clone, mekanisme yang sama seperti postMessage antar jendela. Fungsi dan elemen DOM tidak bisa dikirim, jadi kirim datanya saja, bukan perilakunya.

Satu detail yang sering bikin bingung: tab yang mengirim tidak menerima pesannya sendiri. Itu memang disengaja. Kalau tab pengirim juga perlu memperbarui tampilannya, lakukan langsung di kode yang sama setelah postMessage, jangan menunggu event.

## Contoh nyata: logout dan tema

Kasus logout tadi selesai dengan beberapa baris. Saat pengguna menekan tombol logout, tab itu membersihkan sesi lalu menyiarkan kabarnya. Tab lain yang mendengar langsung mengarahkan pengguna ke halaman login atau mengganti tampilan jadi mode tamu.

```javascript
const channel = new BroadcastChannel("sesi");

channel.onmessage = (event) => {
  if (event.data.type === "logout") {
    window.location.href = "/login";
  }
  if (event.data.type === "tema") {
    document.documentElement.dataset.tema = event.data.tema;
  }
};

function logout() {
  localStorage.removeItem("token");
  channel.postMessage({ type: "logout" });
  window.location.href = "/login";
}

function gantiTema(tema) {
  document.documentElement.dataset.tema = tema;
  localStorage.setItem("tema", tema);
  channel.postMessage({ type: "tema", tema });
}
```

Pola yang sama enak dipakai untuk keranjang belanja. Tambah barang di tab katalog, angka keranjang di tab lain ikut berubah. Atau editor dokumen: draf yang disimpan di satu tab memberi tahu tab lain agar tidak menimpa perubahan yang lebih baru.

![Ilustrasi data yang berpindah antar perangkat](https://droplr.com/wp-content/uploads/2019/12/iStock-1093459412-e1635363904540.jpg)

## Batasan yang perlu diingat

BroadcastChannel hanya bekerja di origin yang sama. Tab dari domain lain tidak bisa ikut mendengar, dan itu memang batas keamanan yang benar. Ia juga tidak menyimpan pesan. Tab yang baru dibuka setelah pesan terkirim tidak akan menerima pesan lama, jadi untuk keadaan awal tetap baca dari localStorage atau server, lalu pakai channel untuk perubahan berikutnya.

Pesan juga tidak dijamin sampai ke tab yang sedang dibekukan browser untuk menghemat memori. Anggap channel ini sebagai pemberitahuan cepat, bukan sumber kebenaran. Sumber kebenarannya tetap data yang tersimpan, channel hanya membuat tab lain segera sadar ada yang berubah.

Jangan lupa menutup channel saat komponen dibongkar, terutama di aplikasi satu halaman yang sering memasang dan melepas listener:

```javascript
channel.close();
```

Di React, tempat yang wajar adalah fungsi cleanup pada useEffect. Tanpa itu, listener lama menumpuk dan satu pesan bisa diproses berkali-kali.

## Dibanding cara lama

Cara lama yang masih sering dipakai adalah mendengarkan event storage pada localStorage. Cara itu bekerja, tapi kamu harus menulis data hanya untuk memicu event, dan pesannya terbatas pada string. BroadcastChannel memang dibuat untuk kebutuhan ini, jadi kodenya lebih jujur dibaca: ada pesan, ada penerima, selesai.

Dukungan browsernya sudah luas di browser modern. Kalau kamu masih harus mendukung browser sangat lama, cek keberadaan API-nya dulu dan sediakan jalan cadangan:

```javascript
if ("BroadcastChannel" in window) {
  // pakai channel
} else {
  // cadangan: dengarkan event storage
}
```

Untuk sinkronisasi antar tab di aplikasi yang sama, ini salah satu API kecil yang langsung terasa manfaatnya. Sepuluh baris kode, dan tab-tabmu berhenti saling ketinggalan kabar.
