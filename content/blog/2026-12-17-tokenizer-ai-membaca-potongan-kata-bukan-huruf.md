---
title: Tokenizer: AI Membaca Potongan Kata, Bukan Huruf
date: 2026-12-17
excerpt: Model AI tidak membaca huruf atau kata utuh, tapi token. Kenali cara tokenizer memotong teks dan kenapa bahasa Indonesia sering lebih boros token.
tags: ai, llm, tokenizer, nlp
image: https://cdn.marblism.com/nBMijR6rsy_.webp
---

Pernah minta AI menghitung jumlah huruf "r" di kata "strawberry" lalu jawabannya salah? Itu bukan karena modelnya bodoh. Masalahnya ada di cara model membaca teks sejak awal. Model bahasa tidak melihat huruf satu per satu, dan juga tidak selalu melihat kata secara utuh. Yang dia lihat adalah token, yaitu potongan teks hasil kerja sebuah komponen bernama tokenizer.

## Token itu potongan, bukan kata

Tokenizer memecah teks menjadi potongan-potongan kecil, lalu tiap potongan diganti angka ID. Angka itulah yang masuk ke model. Kata yang sering muncul dalam data latih biasanya utuh jadi satu token. Kata yang jarang muncul dipecah jadi beberapa potongan, kadang sampai per suku kata atau per huruf.

Contoh kasarnya, kalimat "saya belajar pemrograman" bisa terpotong menjadi potongan seperti "saya", " belajar", " pem", "rogram", "an". Perhatikan spasi ikut menempel di awal potongan. Itu sebabnya spasi di awal dan di tengah kalimat bisa menghasilkan token yang berbeda.

Karena yang dilihat model adalah potongan itu, model sebenarnya tidak punya akses langsung ke huruf di dalam sebuah token. Saat ditanya berapa huruf "r" di "strawberry", model harus menebak dari pola yang dia hafal selama latihan, bukan menghitung dari teks yang dia lihat. Di situlah jawaban ngawur sering muncul.

## Kenapa dipotong, tidak per huruf saja?

Kalau per huruf, urutan yang harus diproses model jadi sangat panjang. Satu paragraf bisa jadi ribuan langkah, dan komputasinya membengkak. Kalau per kata utuh, masalahnya lain: kata baru, typo, nama orang, dan istilah teknis yang tidak ada di kamus tidak akan bisa dibaca sama sekali.

Token adalah jalan tengah. Teknik yang paling umum dipakai namanya Byte Pair Encoding, disingkat BPE. Cara kerjanya sederhana secara konsep. Mulai dari karakter dasar, lalu pasangan potongan yang paling sering muncul berdampingan digabung jadi satu token baru. Proses penggabungan ini diulang ribuan kali sampai ukuran kamus token mencapai target, misalnya puluhan sampai ratusan ribu token.

Hasilnya, kata umum jadi satu token, kata langka tetap bisa dibaca karena dipecah jadi potongan yang dikenal. Tidak ada teks yang benar-benar tidak terbaca, selama karakternya bisa diwakili byte.

![Ilustrasi model bahasa besar memproses teks menjadi token](https://www.azoai.com/images/news/ImageForNews_5177_17276611873638646.jpg)

## Kenapa bahasa Indonesia terasa lebih boros

Kamus token dibangun dari data latih, dan data latih model besar masih didominasi bahasa Inggris. Akibatnya kata bahasa Inggris yang umum cenderung utuh satu token, sedangkan kata bahasa Indonesia yang sama panjangnya lebih sering dipecah jadi dua atau tiga potongan. Imbuhan seperti "mem-", "ber-", "-kan", dan "-nya" juga menambah jumlah potongan.

Dampaknya terasa di tiga hal. Biaya API dihitung per token, jadi teks Indonesia bisa lebih mahal untuk isi yang sama. Jendela konteks lebih cepat penuh. Dan model harus bekerja dengan potongan yang lebih kecil, yang kadang membuat ejaan dan hitungan huruf makin tidak akurat.

Ini juga menjelaskan kenapa angka sering terasa aneh buat AI. Angka panjang seperti 1234567 biasanya dipecah jadi beberapa token, bukan dibaca sebagai satu bilangan utuh. Perbandingan besar kecil dan aritmetika jadi lebih sulit dari yang kita kira.

## Coba lihat sendiri potongannya

Kalau kamu penasaran, banyak penyedia model menyediakan halaman tokenizer untuk mencoba. Tempel teks bahasa Indonesia dan teks bahasa Inggris dengan arti sama, lalu bandingkan jumlah tokennya. Selisihnya sering cukup terasa, terutama untuk teks teknis yang penuh istilah.

Buat yang menulis prompt atau membangun aplikasi di atas API model bahasa, ada beberapa kebiasaan yang membantu:

- Tulis prompt sepadat mungkin. Basa-basi panjang ikut memakan token di setiap panggilan.
- Untuk dokumen panjang, buang header, footer, dan spasi berlebih sebelum dikirim ke model.
- Kalau aplikasi kamu memproses banyak teks Indonesia, ukur pemakaian token dari data asli, jangan pakai perkiraan dari teks Inggris.

Memahami token juga bikin banyak perilaku AI terasa masuk akal. Kenapa dia salah hitung huruf, kenapa harga API dihitung per token, kenapa konteks cepat penuh. Semua berawal dari potongan kecil ini, sebelum modelnya sendiri mulai berpikir.
