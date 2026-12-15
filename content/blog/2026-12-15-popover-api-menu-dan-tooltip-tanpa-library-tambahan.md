---
title: Popover API: Menu dan Tooltip Tanpa Library Tambahan
date: 2026-12-15
excerpt: Popover API bawaan browser menangani menu kecil dan tooltip tanpa library. Ini contoh popovertarget, styling, dan bedanya dengan elemen dialog HTML.
tags: html, javascript, tutorial, frontend, web
image: https://fluent2.microsoft.design/_image?href=https%3A%2F%2Ffluent2websitecdn.azureedge.net%2Fcdn%2Fpopover3.BTPbWXVo.webp&w=1536&h=840&f=png
---

Menu kecil yang muncul saat tombol diklik itu kelihatannya sepele, sampai kamu harus membuatnya sendiri. Kamu perlu menangani klik di luar menu untuk menutupnya, tombol Escape, fokus keyboard, dan z-index yang entah kenapa selalu kalah dari elemen lain. Dulu jawaban praktisnya adalah memasang library. Sekarang browser sudah menyediakan Popover API, dan untuk banyak kasus sederhana itu sudah cukup.

Popover adalah elemen yang tampil melayang di atas konten lain, misalnya menu akun, panel bantuan singkat, atau tooltip yang isinya lebih dari sekadar teks. Browser mengurus penumpukannya lewat top layer, lapisan khusus yang selalu berada di atas halaman. Jadi kamu tidak perlu lagi berperang dengan z-index 9999 yang ditimpa z-index 10000 oleh komponen sebelah.

## Contoh paling dasar

Bagian enaknya, versi paling sederhana tidak butuh JavaScript sama sekali. Kamu cukup memberi atribut `popover` pada elemen yang mau dimunculkan, lalu menghubungkan tombolnya dengan `popovertarget`.

```html
<button popovertarget="menu-akun">Akun</button>

<div id="menu-akun" popover>
  <a href="/profil">Profil</a>
  <a href="/pengaturan">Pengaturan</a>
  <button popovertarget="menu-akun" popovertargetaction="hide">
    Tutup
  </button>
</div>
```

Klik tombol Akun, menu muncul. Klik di luar menu, menu tertutup. Tekan Escape, menu juga tertutup. Perilaku menutup saat klik di luar itu disebut light dismiss, dan browser sudah menyediakannya secara bawaan untuk popover jenis auto, yang merupakan jenis default-nya.

Kalau kamu butuh kontrol dari JavaScript, misalnya membuka popover setelah data selesai dimuat, ada method yang bisa dipanggil langsung pada elemennya.

```js
const menu = document.querySelector("#menu-akun");

menu.showPopover();
menu.hidePopover();
menu.togglePopover();

menu.addEventListener("toggle", (event) => {
  console.log(event.newState); // "open" atau "closed"
});
```

Event `toggle` itu berguna untuk menyinkronkan keadaan lain, contohnya memutar ikon panah pada tombol atau mencatat analitik saat panel bantuan dibuka.

![Contoh tooltip dan popover yang terbuka di atas konten halaman web](https://snapshots.chromatic.com/snapshots/5e1bf4b385e3fb0020b7073c-689bb140bf7fbe997c6cffd6/capture-503a530e.png)

## Styling tanpa melawan browser

Secara bawaan, popover tampil di tengah layar dengan margin otomatis. Untuk menu yang menempel di dekat tombol, kamu perlu mengatur posisinya sendiri dengan CSS. Cara paling sederhana adalah memakai posisi fixed dan menentukan koordinatnya, atau memakai anchor positioning bila browser targetmu sudah mendukungnya.

```css
#menu-akun {
  border: 1px solid #ddd;
  border-radius: 12px;
  padding: 12px;
  box-shadow: 0 12px 32px rgb(0 0 0 / 0.15);
}

#menu-akun::backdrop {
  background: rgb(0 0 0 / 0.2);
}
```

Pseudo-element `::backdrop` memberi lapisan di belakang popover, mirip seperti pada dialog. Bedanya, pada popover lapisan ini tidak mengunci interaksi halaman. Pengguna tetap bisa mengklik elemen lain, dan klik itu sekalian menutup popover-nya. Untuk menu kecil, backdrop biasanya dibuat transparan atau tidak dipakai sama sekali. Untuk panel yang lebih besar, sedikit gelap di belakang membantu fokus mata.

Animasi masuk juga bisa ditambah, tapi ada detail kecil yang sering menjebak. Elemen popover yang tertutup memakai `display: none`, jadi transisi biasa tidak akan jalan begitu saja. Kamu perlu `transition-behavior: allow-discrete` dan aturan `@starting-style` supaya browser tahu keadaan awal sebelum popover terbuka. Tanpa dua hal itu, animasimu akan terasa seperti tidak ditulis.

## Bedanya dengan dialog

Pertanyaan yang wajar: kalau sudah ada elemen `dialog`, buat apa popover? Jawabannya ada pada sifat interaksinya. Dialog modal mengunci halaman. Pengguna harus menyelesaikan urusannya di dalam dialog sebelum bisa menyentuh hal lain, cocok untuk konfirmasi hapus data atau form penting. Popover bersifat ringan dan tidak mengunci. Pengguna bisa mengabaikannya dengan satu klik di tempat lain, cocok untuk menu, tooltip kaya, dan panel bantuan.

Aturan praktisnya begini. Kalau pengguna wajib mengambil keputusan sebelum lanjut, pakai dialog. Kalau elemen itu hanya informasi tambahan atau jalan pintas yang boleh diabaikan, pakai popover. Memilih yang tepat membuat antarmuka terasa lebih sopan, karena pengguna tidak dipaksa berhenti untuk hal yang sebenarnya sepele.

Satu catatan terakhir soal dukungan browser. Popover API sudah tersedia di browser modern berbasis Chromium, Safari, dan Firefox versi terbaru, tapi kalau pengguna situsmu masih memakai browser lama, siapkan fallback sederhana, misalnya menu yang selalu terlihat atau tautan biasa ke halaman terpisah. Dengan begitu fitur barunya jadi peningkatan, bukan sumber halaman rusak. Untuk proyek baru yang targetnya browser modern, popover layak dicoba sebelum menambah library hanya demi satu menu kecil.
