---
title: Continuous Batching, Cara Server AI Layani Banyak User
date: 2026-12-29
excerpt: Satu GPU bisa menjawab ribuan chat sekaligus bukan karena ajaib. Kuncinya continuous batching, teknik menggabungkan request yang datang di waktu berbeda.
tags: ai, inference, gpu, server
image: https://www.fgtech.com.au/wp-content/uploads/2026/07/Enterprise-GPU-Server.jpg
---

Kamu menekan tombol kirim di aplikasi chat AI, jawaban mulai mengalir dalam hitungan detik. Di saat yang sama, ribuan orang lain juga sedang bertanya ke model yang sama. Pertanyaannya sederhana, kenapa servernya tidak antre satu per satu seperti loket?

Jawabannya ada di cara GPU bekerja. GPU memang dirancang untuk mengerjakan banyak hitungan kecil secara bersamaan. Masalahnya, pola chat itu tidak rapi. Ada yang bertanya pendek, ada yang minta esai panjang, ada yang baru datang di tengah jalan. Kalau server menunggu satu jawaban selesai dulu baru mulai yang berikutnya, sebagian besar tenaga GPU menganggur. Continuous batching adalah teknik yang mengisi celah kosong itu.

## Batch biasa itu kaku

Bayangkan cara paling naif. Server mengumpulkan, misalnya, 8 request, lalu memprosesnya sebagai satu kelompok sampai semuanya selesai. Kedengarannya efisien, tapi ada cacatnya. Kalau 7 request selesai dalam 20 token dan 1 request butuh 500 token, tujuh slot tadi diam saja menunggu yang paling lambat. Request baru yang datang juga harus menunggu kelompok ini beres dulu.

Di dunia nyata, panjang jawaban sangat tidak seragam. Ada yang cuma tanya "ibu kota Jepang apa", ada yang minta ringkasan dokumen 10 halaman. Mengikat mereka dalam satu kelompok kaku berarti membuang kapasitas.

## Continuous batching bekerja per token

Model bahasa menghasilkan jawaban token demi token. Setiap langkah, model membaca konteks yang ada lalu menebak token berikutnya. Nah, continuous batching memanfaatkan ritme ini. Di setiap langkah, server menyusun ulang siapa saja yang ikut dihitung.

Request yang sudah selesai langsung keluar dari kelompok, dan slotnya diisi request baru yang sedang antre, tanpa menunggu yang lain selesai. Jadi kelompoknya selalu penuh, tapi isinya terus berganti. Ibarat bus yang tidak menunggu semua penumpang turun di halte terakhir, melainkan berhenti di tiap halte untuk menurunkan dan menaikkan orang.

![Teknisi memasang modul GPU di server AI](https://cdn.dailysynapse.com/2026/11/file-925-1024x683.jpg)

Ada dua fase yang perlu dibedakan. Fase pertama namanya prefill, yaitu saat server membaca seluruh pertanyaanmu sekaligus untuk membangun konteks. Fase ini berat di hitungan. Fase kedua namanya decode, yaitu menghasilkan token satu per satu. Fase ini lebih banyak menunggu memori, karena tiap langkah harus membaca ulang bobot model yang ukurannya besar. Justru karena decode banyak menunggu, menggabungkan banyak request sekaligus terasa hampir gratis. Satu kali baca bobot bisa dipakai untuk menghitung token berikutnya bagi puluhan user sekaligus.

## Kenapa jawabanmu kadang melambat di jam ramai

Teknik ini juga menjelaskan pengalaman yang mungkin pernah kamu rasakan. Saat server sepi, token mengalir deras. Saat ramai, aliran melambat, tapi tetap jalan. Itu karena kelompoknya makin penuh, jadi tiap langkah hitungan dibagi ke lebih banyak orang. Server memilih memperlambat semua orang sedikit, daripada membuat sebagian orang menunggu lama sebelum mulai.

Ada trade-off yang diatur operator. Kelompok yang terlalu besar menaikkan total throughput, tapi membuat tiap individu merasa lebih lambat. Kelompok kecil terasa responsif, tapi GPU kurang termanfaatkan dan biaya per jawaban naik. Pengaturan ini biasanya disesuaikan dengan janji layanan, misalnya target waktu token pertama muncul.

Memori juga jadi batas nyata. Setiap percakapan yang sedang berjalan menyimpan KV cache, yaitu catatan konteks agar model tidak menghitung ulang dari nol. Makin banyak user dalam satu kelompok dan makin panjang chat mereka, makin besar memori yang terpakai. Kalau memori penuh, server harus menolak atau menunda request baru, sekuat apa pun GPU-nya.

## Yang bisa kamu ambil sebagai developer

Kalau kamu menjalankan model sendiri, misalnya dengan vLLM atau TGI, continuous batching biasanya sudah aktif secara bawaan. Yang perlu kamu perhatikan adalah batas jumlah request bersamaan dan panjang konteks maksimum, karena dua hal itu yang menentukan pemakaian memori.

Kalau kamu memakai API berbayar, pelajarannya beda. Harga per token yang terlihat murah sebagian adalah hasil teknik ini. Dan saat layanan terasa lambat di jam sibuk, itu bukan selalu tanda server rusak. Sering kali itu tanda kelompoknya sedang penuh, dan jawabanmu sedang berbagi GPU dengan banyak orang lain, persis seperti yang dirancang.
