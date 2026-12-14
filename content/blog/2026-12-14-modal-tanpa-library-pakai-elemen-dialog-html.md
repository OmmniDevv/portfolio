---
title: Modal Tanpa Library Pakai Elemen Dialog HTML
date: 2026-12-14
excerpt: Elemen dialog bawaan HTML sudah menangani modal, tombol Escape, dan fokus keyboard. Ini cara pakainya dengan sedikit JavaScript dan CSS, tanpa library.
tags: html, javascript, tutorial, frontend, web
image: https://img.mezha.ua/mezha/system/MediaPhoto/photo_gallery/v/e/28273/ventura-07.png
---

Modal adalah salah satu komponen yang paling sering dibuat ulang dari nol. Biasanya resepnya sama: div overlay, state buka tutup, handler klik di luar, handler tombol Escape, lalu urusan fokus keyboard yang sering terlupakan. Padahal browser sudah menyediakan elemen dialog yang menangani sebagian besar pekerjaan itu secara bawaan.

Elemen ini sudah didukung semua browser modern. Kamu tinggal menulis markupnya, lalu membuka dan menutupnya lewat JavaScript yang sangat pendek.

## Markup dasarnya

Struktur minimalnya seperti ini:

```html
<button id="buka">Hapus data</button>

<dialog id="konfirmasi">
  <h2>Yakin mau menghapus?</h2>
  <p>Data yang sudah dihapus tidak bisa dikembalikan.</p>
  <form method="dialog">
    <button value="batal">Batal</button>
    <button value="hapus">Ya, hapus</button>
  </form>
</dialog>
```

Perhatikan form dengan method dialog. Tombol di dalam form itu otomatis menutup dialog saat diklik, tanpa JavaScript tambahan. Nilai tombol yang diklik tersimpan di properti returnValue milik dialog, jadi kamu bisa tahu pengguna memilih apa.

## Membuka dan menutup dari JavaScript

```js
const dialog = document.querySelector("#konfirmasi");
const tombolBuka = document.querySelector("#buka");

tombolBuka.addEventListener("click", () => {
  dialog.showModal();
});

dialog.addEventListener("close", () => {
  if (dialog.returnValue === "hapus") {
    console.log("Pengguna mengonfirmasi hapus");
  }
});
```

Metode showModal membuka dialog sebagai modal sungguhan. Artinya halaman di belakangnya tidak bisa diklik atau dijangkau keyboard selama dialog terbuka, dan fokus berpindah masuk ke dalam dialog. Tombol Escape juga otomatis menutupnya. Semua perilaku yang biasanya harus kamu tulis manual itu sudah jadi bawaan.

Ada juga metode show biasa yang membuka dialog tanpa mengunci halaman, cocok untuk panel kecil yang tidak perlu memaksa perhatian. Dan untuk menutup dari kode, cukup panggil dialog.close(), boleh sambil mengirim nilai balikan seperti dialog.close("selesai").

![Contoh tampilan modal di browser](https://static.beebom.com/wp-content/uploads/2022/06/How-to-use-Passkeys-on-Windows-and-Android-.jpg?w=640)

## Styling dengan ::backdrop

Bagian gelap di belakang modal bisa diatur lewat pseudo-element ::backdrop:

```css
dialog {
  border: none;
  border-radius: 12px;
  padding: 24px;
  max-width: 400px;
  width: calc(100% - 32px);
}

dialog::backdrop {
  background: rgba(0, 0, 0, 0.5);
  backdrop-filter: blur(2px);
}
```

Dialog yang dibuka dengan showModal otomatis berada di tengah layar dan di lapisan paling atas, jadi kamu tidak perlu lagi bermain z-index melawan header atau dropdown lain. Itu saja sudah menghemat banyak sakit kepala.

Kalau mau animasi masuk, kamu bisa menganimasikan opacity dan transform pada dialog, plus transisi pada ::backdrop. Browser modern mendukung animasi saat elemen berpindah dari display none, jadi efeknya bisa halus tanpa trik tambahan.

## Klik di luar untuk menutup

Satu perilaku yang belum bawaan adalah menutup saat area gelap diklik. Untungnya pendek:

```js
dialog.addEventListener("click", (event) => {
  const rect = dialog.getBoundingClientRect();
  const diDalam =
    event.clientX >= rect.left &&
    event.clientX <= rect.right &&
    event.clientY >= rect.top &&
    event.clientY <= rect.bottom;
  if (!diDalam) dialog.close();
});
```

Klik pada backdrop terdaftar sebagai klik pada elemen dialog itu sendiri, jadi memeriksa apakah posisi klik berada di dalam kotak dialog sudah cukup.

## Kapan tetap butuh library

Untuk modal konfirmasi, form kecil, atau pemberitahuan, elemen dialog sudah lebih dari cukup, dan aksesibilitasnya lebih baik daripada kebanyakan modal buatan sendiri karena browser yang mengurus fokus. Library baru masuk akal kalau kamu butuh fitur khusus seperti modal bertumpuk yang rumit atau animasi keluar yang sangat terkontrol di semua browser lama.

Intinya, sebelum memasang paket baru untuk urusan modal, cek dulu apakah platformnya sudah menyediakan. Sering kali jawabannya iya, dan kodenya jauh lebih sedikit.

Satu catatan terakhir soal aksesibilitas. Karena dialog adalah elemen semantik, pembaca layar langsung tahu bahwa sebuah jendela modal sedang terbuka, apalagi kalau kamu memberi judul yang jelas di dalamnya. Tambahkan atribut aria-labelledby yang menunjuk ke id judul dialog agar pengumumannya makin tepat. Detail kecil seperti ini biasanya jadi pekerjaan tambahan yang melelahkan pada modal buatan sendiri, sedangkan di sini sebagian besar sudah ditangani browser. Hasil akhirnya kode lebih pendek, perilaku lebih konsisten, dan pengguna keyboard tidak terjebak di belakang overlay.
Coba sendiri di proyek kecilmu dan bandingkan jumlah kodenya dengan cara lama yang biasa kamu pakai selama ini.
