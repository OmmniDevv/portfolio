---
title: HTTP/3 dan QUIC, Kenapa Web Pindah dari TCP
date: 2026-12-31
excerpt: HTTP/2 sudah cepat, tapi ia masih menumpang TCP sehingga satu paket hilang bisa menahan semuanya. HTTP/3 pindah ke QUIC di atas UDP untuk mengatasi itu.
tags: teknologi, internet, http3, jaringan
image: https://www.swedishnomad.com/wp-content/images/2019/08/Worlds-fastest-internet-speed.jpg
---

Kalau kamu membuka tab Network di DevTools browser dan melihat kolom Protocol, situs besar sekarang sering menampilkan `h3`. Itu HTTP/3, versi terbaru protokol yang mengantar halaman web ke browser kamu. Perubahan terbesarnya bukan di format HTTP-nya, melainkan di fondasi di bawahnya. HTTP/3 tidak lagi berjalan di atas TCP, tapi di atas QUIC yang memakai UDP.

Kedengarannya seperti detail dapur jaringan. Padahal alasan pindahnya cukup konkret dan bisa dirasakan, terutama di koneksi yang tidak stabil.

## Masalah lama bernama head-of-line blocking

HTTP/2 membawa perbaikan besar: banyak request bisa berjalan bersamaan dalam satu koneksi, tidak lagi antre satu per satu seperti HTTP/1.1. Tapi semua stream itu tetap berbagi satu koneksi TCP. TCP menjamin data sampai berurutan, jadi kalau satu paket hilang di tengah jalan, TCP menahan semua data setelahnya sampai paket yang hilang itu dikirim ulang. Stream yang datanya sebenarnya sudah sampai ikut tertahan, padahal tidak ada hubungannya dengan paket yang hilang.

Di jaringan kabel yang stabil, kejadian ini jarang. Di Wi-Fi ramai atau sinyal seluler yang naik turun, paket hilang itu urusan biasa. Hasilnya halaman terasa tersendat sesaat, bukan karena servernya lambat, tapi karena satu paket yang hilang memblokir antrean di belakangnya.

QUIC memecah masalah ini di akarnya. Setiap stream di QUIC berdiri sendiri. Kalau paket milik stream A hilang, hanya stream A yang menunggu kiriman ulang. Stream B, C, dan seterusnya tetap mengalir. Inilah keuntungan utama yang dikejar HTTP/3, dan alasan kenapa ia dibangun di atas UDP. UDP sendiri tidak menjamin apa-apa, jadi QUIC menambahkan jaminan pengiriman, urutan per stream, dan kontrol kemacetan di lapisannya sendiri.

![Kabel jaringan di pusat data](https://midias.inforchannel.com.br/wp-content/uploads/2026/03/data-center-768x432.jpg.webp)

## Koneksi lebih cepat dibuka, dan tidak putus saat pindah jaringan

Membuka koneksi TCP plus TLS butuh beberapa kali bolak-balik paket sebelum data pertama bisa dikirim. QUIC menggabungkan jabat tangan transport dan enkripsi TLS 1.3 dalam satu proses, jadi koneksi baru bisa mulai lebih cepat. Enkripsi di QUIC juga bukan pilihan tambahan. Semua koneksi QUIC terenkripsi secara bawaan, termasuk sebagian metadata transport yang di TCP masih terlihat oleh perantara jaringan.

Ada satu fitur lagi yang terasa di pemakaian harian: migrasi koneksi. Koneksi TCP dikenali dari alamat IP dan port kedua pihak. Begitu HP kamu pindah dari Wi-Fi ke data seluler, alamat IP berubah dan koneksi lama mati, aplikasi harus menyambung ulang. QUIC memberi tiap koneksi ID tersendiri yang tidak terikat alamat IP, jadi koneksi bisa berlanjut meski jaringan di bawahnya berganti. Untuk unduhan besar atau panggilan yang sedang berjalan, bedanya nyata.

QUIC juga mendukung 0-RTT, yaitu mengirim data sejak paket pertama saat menyambung ke server yang pernah dikunjungi. Ini mempercepat kunjungan berulang, tapi ada catatan keamanan: data 0-RTT bisa diputar ulang oleh penyerang, jadi hanya request yang aman diulang, seperti mengambil halaman, yang layak memakai jalur ini. Request yang mengubah data, misalnya mengirim pembayaran, tidak boleh.

## Kenapa belum semua situs memakainya

Pindah ke UDP membawa masalah praktis. Sebagian firewall perusahaan dan jaringan lama memblokir atau memperlambat UDP, sehingga browser harus punya jalan mundur ke HTTP/2 di atas TCP. Mekanisme itu ada dan bekerja otomatis, tapi artinya server perlu melayani dua jalur sekaligus.

Di sisi server, QUIC juga lebih berat dijalankan. Logika yang dulu ditangani kernel sistem operasi lewat TCP sekarang berjalan di ruang pengguna, jadi pemakaian CPU per koneksi cenderung lebih tinggi. Untuk situs kecil dengan trafik rendah, keuntungan HTTP/3 hampir tidak terasa, sementara kerumitan konfigurasinya terasa. Banyak penyedia hosting dan CDN sudah menanganinya di lapisan mereka, jadi situs yang memakai CDN besar sering mendapat HTTP/3 tanpa pemiliknya mengubah apa pun.

Cara mengecek situsmu sendiri sederhana. Buka DevTools, tab Network, aktifkan kolom Protocol, lalu muat ulang halaman. Nilai `h3` berarti HTTP/3, `h2` berarti HTTP/2. Kalau situsmu di belakang CDN dan masih `h2`, periksa pengaturan CDN-nya, karena di situlah biasanya saklarnya berada.

## Jadi, perlu peduli atau tidak

Untuk pengguna, HTTP/3 adalah perbaikan yang bekerja diam-diam: halaman lebih tahan terhadap jaringan yang buruk, dan perpindahan Wi-Fi ke seluler tidak lagi memutus segalanya. Untuk pemilik situs, ini bukan prioritas pertama. Gambar yang terlalu besar dan JavaScript yang menumpuk masih jauh lebih menentukan kecepatan halaman daripada protokol di bawahnya.

Tapi arahnya jelas. Web perlahan meninggalkan TCP bukan karena TCP buruk, melainkan karena jaminan urutannya yang kaku tidak lagi cocok dengan cara halaman modern memuat puluhan sumber daya sekaligus. QUIC memberi jaminan yang sama, tapi per stream, dan itu perbedaan yang masuk akal.
