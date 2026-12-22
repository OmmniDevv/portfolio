---
title: CSS clamp(): Ukuran Font Responsif Tanpa Media Query
date: 2026-12-22
excerpt: Satu baris clamp() menggantikan tumpukan media query untuk font dan spacing. Pelajari cara hitung nilai tengahnya dan jebakan aksesibilitas yang sering lolos.
tags: css, tutorial, frontend, responsif
image: https://www.atiba.com/wp-content/uploads/2023/01/Platform-Development.png
---

Judul halaman yang ukurannya 48px di desktop akan terlihat raksasa di HP. Cara lama mengatasinya adalah menulis media query berlapis: satu untuk tablet, satu untuk HP, kadang satu lagi untuk HP kecil. Hasilnya lompatan ukuran yang kasar dan file CSS yang makin gemuk.

Fungsi clamp() menyelesaikan ini dalam satu baris. Ukuran font mengalir mengikuti lebar layar, tapi tidak pernah keluar dari batas minimum dan maksimum yang kamu tentukan.

## Tiga nilai, satu keputusan

Sintaksnya menerima tiga argumen: nilai minimum, nilai ideal, dan nilai maksimum.

```css
h1 {
  font-size: clamp(1.75rem, 1.2rem + 2.5vw, 3rem);
}
```

Browser menghitung nilai tengah, lalu memaksanya tetap di antara batas bawah dan atas. Di layar sempit, hasil hitungan jatuh di bawah 1.75rem, jadi yang dipakai 1.75rem. Di layar lebar, hitungan melewati 3rem dan berhenti di 3rem. Di antaranya, ukuran font tumbuh mulus mengikuti lebar viewport. Tidak ada lompatan.

Bagian yang paling sering bikin bingung adalah nilai tengah. Kalau kamu menulis `5vw` saja, font memang responsif, tapi pengguna yang memperbesar zoom browser tidak akan melihat teks membesar, karena vw tidak peduli zoom. Itu masalah aksesibilitas nyata. Menambahkan komponen rem seperti `1.2rem + 2.5vw` membuat ukuran tetap merespons pengaturan font dan zoom pengguna, sementara vw memberi efek mengalirnya.

## Menghitung nilai tengah tanpa menebak

Menebak angka tengah itu melelahkan. Lebih enak dihitung dari dua titik yang kamu inginkan. Misalkan judul harus 28px pada lebar layar 375px, dan 48px pada 1280px.

Kemiringan garisnya adalah selisih ukuran dibagi selisih lebar: (48 - 28) / (1280 - 375) = 20 / 905, sekitar 0.0221. Dikalikan 100 untuk satuan vw, dapat 2.21vw. Titik potongnya: 28 - (0.0221 x 375) = 28 - 8.29 = 19.71px, atau sekitar 1.23rem. Jadi nilai tengahnya `1.23rem + 2.21vw`, dan clamp lengkapnya:

```css
h1 {
  font-size: clamp(1.75rem, 1.23rem + 2.21vw, 3rem);
}
```

Sekali paham polanya, kamu bisa menerapkannya ke semua level heading dan membuat skala tipografi yang konsisten. Simpan sebagai variabel CSS supaya tidak menulis ulang di mana-mana:

```css
:root {
  --text-h1: clamp(1.75rem, 1.23rem + 2.21vw, 3rem);
  --text-h2: clamp(1.375rem, 1.1rem + 1.2vw, 2rem);
  --text-body: clamp(1rem, 0.95rem + 0.25vw, 1.125rem);
}
```

![Kode yang sama tampil di laptop, tablet, dan ponsel](https://hashi.agency/wp-content/uploads/2024/08/web-designing-scaled-e1723247163722.jpeg)

## Bukan cuma untuk font

clamp() bekerja di properti apa pun yang menerima panjang. Padding section yang lega di desktop tapi ringkas di HP:

```css
section {
  padding-block: clamp(2.5rem, 1.5rem + 5vw, 6rem);
}
```

Lebar kontainer juga enak: `width: clamp(320px, 90vw, 1200px)` membuat kontainer mengikuti layar tapi tidak melebar tanpa batas di monitor ultrawide. Gap antar kartu, margin, bahkan ukuran ikon, semua bisa memakai pola yang sama.

## Jebakan yang sering lolos

Batas minimum jangan terlalu kecil. Teks body di bawah 1rem (16px) menyulitkan banyak orang, dan di iOS, input dengan font di bawah 16px memicu zoom otomatis yang mengganggu. Jaga minimum body text di 1rem.

Jebakan kedua: clamp() untuk layout yang sebenarnya butuh perubahan struktur. Kalau di HP menu harus berubah jadi hamburger dan kolom harus menumpuk, itu tetap tugas media query atau container query. clamp() mengurus ukuran yang mengalir, bukan susunan yang berubah.

Terakhir, uji di lebar ekstrem. Buka DevTools, tarik viewport dari 320px sampai 1920px, dan perhatikan apakah ada titik di mana teks terasa kekecilan atau judul membengkak. Karena ukurannya mengalir, masalah biasanya muncul di tengah, bukan di ujung, dan itu justru yang tidak akan tertangkap kalau kamu hanya mengecek dua ukuran perangkat.

Satu hal lagi yang membuat clamp() enak dipakai: ia didukung semua browser modern sejak beberapa tahun lalu, jadi kamu tidak perlu fallback untuk proyek baru. Kalau masih harus mendukung browser sangat lama, tulis ukuran tetap dulu sebelum baris clamp(), dan browser lama akan memakai baris pertama itu sementara browser modern menimpanya. Pola dua baris ini murah dan aman.

Satu fungsi kecil, tapi efeknya terasa di seluruh halaman: tipografi yang tenang di semua layar, dan CSS yang jauh lebih pendek daripada tumpukan breakpoint.
