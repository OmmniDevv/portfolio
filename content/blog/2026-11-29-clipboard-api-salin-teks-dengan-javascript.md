---
title: "Clipboard API: Salin Teks dengan JavaScript"
date: 2026-11-29
excerpt: Tombol salin di web modern memakai Clipboard API, bukan trik textarea tersembunyi. Ini cara memakai navigator.clipboard dan menangani izinnya.
tags: javascript, tutorial, web, clipboard, frontend
image: https://blog.everpuredata.com/wp-content/uploads/2023/09/Screen-Shot-2023-09-13-at-10.08.12-AM.png
---

Hampir semua situs modern punya tombol salin. Salin tautan, salin kode referral, salin potongan kode dari dokumentasi. Dulu, cara membuatnya adalah trik yang canggung: membuat textarea tersembunyi, memilih isinya, lalu memanggil perintah salin lama. Sekarang ada cara yang jauh lebih bersih, yaitu Clipboard API lewat `navigator.clipboard`. Artikel ini membahas cara memakainya, menangani izin, dan menyiapkan fallback untuk browser lama.

![Ilustrasi kode di layar](https://thecode.media/wp-content/uploads/2019/06/11-codeintel.gif)

## Menyalin teks, semudah itu

Fungsi intinya adalah `writeText`. Ia menerima string dan mengembalikan promise, jadi pakai `async` dan `await` atau `.then` untuk menangani hasilnya.

```js
async function salinTeks(teks) {
  try {
    await navigator.clipboard.writeText(teks);
    console.log("Teks berhasil disalin");
  } catch (error) {
    console.error("Gagal menyalin:", error);
  }
}

salinTeks("Halo, ini teks yang disalin");
```

Contoh nyata di halaman web: tombol salin tautan artikel. Ambil URL dari `location.href`, panggil fungsi di atas saat tombol diklik, lalu ubah label tombol sebentar sebagai umpan balik.

```js
const tombol = document.querySelector("#tombol-salin");

tombol.addEventListener("click", async () => {
  try {
    await navigator.clipboard.writeText(location.href);
    tombol.textContent = "Disalin";
    setTimeout(() => {
      tombol.textContent = "Salin tautan";
    }, 2000);
  } catch (error) {
    tombol.textContent = "Gagal menyalin";
  }
});
```

Umpan balik seperti ini penting. Menyalin itu tidak terlihat, jadi pengguna butuh tanda bahwa aksinya berhasil. Mengubah label tombol selama dua detik adalah cara paling sederhana, dan jauh lebih baik daripada tidak memberi tanda apa pun.

## Membaca isi clipboard

Clipboard API juga bisa membaca, lewat `readText`. Tapi di sinilah izin mulai berperan. Browser tidak akan membiarkan situs membaca clipboard seenaknya, karena clipboard bisa berisi kata sandi atau data pribadi yang baru saja disalin dari tempat lain.

```js
async function tempelTeks() {
  try {
    const teks = await navigator.clipboard.readText();
    console.log("Isi clipboard:", teks);
    return teks;
  } catch (error) {
    console.error("Tidak bisa membaca clipboard:", error);
    return null;
  }
}
```

Saat `readText` dipanggil, browser biasanya menampilkan permintaan izin kepada pengguna. Kalau pengguna menolak, promise ditolak dan kodenya masuk ke blok `catch`. Karena itu, jangan pernah memanggil `readText` tanpa menangani error. Dan jangan membaca clipboard secara otomatis saat halaman dimuat. Panggil hanya sebagai respons terhadap klik pengguna, misalnya tombol tempel di kolom formulir.

## Izin dan batasan yang wajib diketahui

Clipboard API punya dua batasan besar. Yang pertama, ia hanya tersedia di konteks aman, yaitu halaman HTTPS atau `localhost`. Kalau situsmu masih HTTP, `navigator.clipboard` akan bernilai `undefined` dan kodenya gagal. Ini bukan bug, melainkan keputusan keamanan yang disengaja.

Yang kedua, penulisan ke clipboard harus dipicu oleh gestur pengguna, seperti klik atau tekan tombol. Memanggil `writeText` otomatis saat halaman dimuat akan ditolak browser. Aturan ini mencegah situs diam-diam menimpa clipboard pengguna.

Untuk memeriksa status izin secara proaktif, ada Permissions API:

```js
async function cekIzin() {
  const hasil = await navigator.permissions.query({
    name: "clipboard-write",
  });
  console.log(hasil.state); // "granted", "denied", atau "prompt"
}
```

Nilai `granted` berarti situs boleh menulis tanpa bertanya lagi. Nilai `prompt` berarti browser akan bertanya saat pertama kali dipakai. Nilai `denied` berarti pengguna pernah menolak, dan situs harus mengarahkan pengguna ke pengaturan browser kalau ingin mengubahnya. Perlu dicatat, dukungan Permissions API untuk clipboard tidak merata di semua browser, jadi jangan jadikan hasil query ini sebagai satu-satunya penentu.

## Fallback untuk browser lama

Tidak semua browser mendukung Clipboard API, terutama versi lama. Fallback klasiknya adalah `document.execCommand("copy")` dengan textarea sementara. Cara ini sudah usang dan tidak direkomendasikan untuk kode baru, tapi masih berguna sebagai cadangan.

```js
function salinCaraLama(teks) {
  const area = document.createElement("textarea");
  area.value = teks;
  area.style.position = "fixed";
  area.style.opacity = "0";
  document.body.appendChild(area);
  area.select();

  let berhasil = false;
  try {
    berhasil = document.execCommand("copy");
  } catch (error) {
    berhasil = false;
  }

  document.body.removeChild(area);
  return berhasil;
}

async function salinUniversal(teks) {
  if (navigator.clipboard && window.isSecureContext) {
    try {
      await navigator.clipboard.writeText(teks);
      return true;
    } catch (error) {
      // lanjut ke fallback
    }
  }
  return salinCaraLama(teks);
}
```

Fungsi `salinUniversal` mencoba cara modern dulu, lalu jatuh ke cara lama kalau gagal. Cek `window.isSecureContext` memastikan kita tidak memanggil API yang tidak tersedia di halaman HTTP.

## Kapan tombol salin benar-benar membantu

Tombol salin paling berguna saat teksnya panjang dan rawan salah ketik. Kode referral, token undangan, alamat dompet kripto, perintah instalasi di terminal, dan potongan kode dari dokumentasi adalah contohnya. Pengguna tidak perlu memblok teks secara manual lalu menekan Ctrl C, cukup satu klik.

Satu hal yang sering dilupakan: jangan menyalin data sensitif tanpa alasan yang jelas. Menyalin kata sandi ke clipboard memang kadang diperlukan, tapi ingat bahwa isi clipboard bisa dibaca aplikasi lain di perangkat. Kalau tombol salinmu menyalin sesuatu yang rahasia, pastikan pengguna memang memintanya secara sadar, dan jangan menyalin diam-diam di latar.

## Penutup

Clipboard API membuat tombol salin jauh lebih sederhana daripada trik lama. `writeText` untuk menyalin, `readText` untuk membaca, dan selalu tangani error karena izin bisa ditolak. Pastikan halaman berjalan di HTTPS, panggil hanya dari gestur pengguna, dan sediakan fallback kalau targetmu termasuk browser lama. Dengan tiga hal itu, tombol salin di situsmu akan bekerja dengan tenang di sebagian besar perangkat.
