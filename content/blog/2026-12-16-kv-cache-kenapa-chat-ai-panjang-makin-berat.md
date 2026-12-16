---
title: KV Cache: Kenapa Chat AI Panjang Makin Berat
date: 2026-12-16
excerpt: KV cache menyimpan hasil hitung token lama agar model AI tidak mengulang dari nol. Ini cara kerjanya dan kenapa chat panjang tetap menghabiskan memori.
tags: ai, llm, kv-cache, inference, transformer
image: https://techblog.gr/wp-content/uploads/2026/02/AI-memory-wall-problem-1024x683.jpg.webp
---

Pernah merasa chat AI yang awalnya ngebut lama-lama jadi berat, apalagi setelah kamu menempel dokumen panjang atau ngobrol puluhan giliran? Itu bukan perasaan saja. Di balik layar, server yang menjalankan model harus menyimpan catatan untuk setiap token yang sudah lewat. Catatan itu namanya KV cache, dan ukurannya tumbuh terus selama percakapan berjalan.

Tanpa KV cache, model bahasa akan jauh lebih lambat. Setiap kali menghasilkan satu token baru, model harus menghitung ulang seluruh teks sebelumnya dari awal. Untuk jawaban sepanjang ratusan token, hitungan yang sama diulang ratusan kali. KV cache memotong pengulangan itu dengan menyimpan hasil hitungan perantara.

## Apa yang sebenarnya disimpan

Model transformer membaca teks token demi token. Di setiap layer, tiap token diubah menjadi tiga vektor: query, key, dan value. Sederhananya, query adalah pertanyaan token saat ini, key adalah label dari token-token sebelumnya, dan value adalah isi yang diambil kalau labelnya cocok. Mekanisme ini namanya attention.

Masalahnya, key dan value milik token lama tidak berubah ketika token baru datang. Jadi menghitungnya ulang itu mubazir. KV cache menyimpan key dan value semua token sebelumnya di memori GPU. Saat token baru diproses, model cukup menghitung query-nya, lalu mencocokkannya dengan key yang sudah tersimpan. Hematnya besar, terutama untuk teks panjang.

![Ilustrasi pusat data AI dengan deretan server dan jaringan saraf](https://aicurated.com/wp-content/uploads/2026/04/gr-1777464565667-120931-full.webp)

## Kenapa cache ini bisa membengkak

Cache terdengar seperti solusi gratis, padahal ia menukar komputasi dengan memori. Setiap token menambah satu key dan satu value di setiap layer. Percakapan dengan konteks 100 ribu token berarti cache-nya 100 kali lebih besar dibanding konteks seribu token, untuk model yang sama. Belum lagi kalau server melayani banyak pengguna sekaligus, tiap percakapan punya cache sendiri-sendiri.

Di sinilah batas konteks yang besar jadi mahal. Memori GPU itu terbatas, dan sebagian besarnya sudah dipakai menyimpan bobot model. Sisa ruang untuk KV cache menentukan berapa banyak percakapan panjang yang bisa dilayani bersamaan. Kalau cache penuh, server harus antre, memotong konteks, atau menolak permintaan baru.

Itu juga alasan kenapa memulai chat baru sering terasa lebih cepat. Konteksnya kosong, cache-nya kecil, dan model tidak perlu membaca ulang riwayat yang panjang. Sebaliknya, menempel satu file besar di awal membuat semua jawaban berikutnya ikut menanggung beban file itu, walaupun pertanyaanmu sudah pindah topik.

## Trik yang dipakai server modern

Para insinyur inference tidak tinggal diam. Ada beberapa cara menekan ukuran KV cache. Salah satunya grouped-query attention, yaitu beberapa query berbagi satu key dan value yang sama, jadi yang disimpan lebih sedikit. Cara lain adalah menyimpan cache dalam presisi angka yang lebih rendah, misalnya 8 bit, dengan penurunan kualitas yang kecil.

Ada juga teknik pengelolaan memori seperti PagedAttention, yang membagi cache menjadi blok-blok kecil mirip cara sistem operasi mengelola RAM. Dengan begitu, memori tidak terbuang karena fragmentasi, dan server bisa menampung lebih banyak percakapan dalam GPU yang sama. Prefix caching juga populer: kalau banyak pengguna mengirim awalan prompt yang sama, misalnya instruksi sistem yang identik, cache untuk bagian itu dipakai bersama.

Ada sisi lain yang jarang dibahas: cache ini juga menjelaskan kenapa harga API sering dihitung per token masukan, bukan hanya token jawaban. Token yang kamu kirim harus diproses dan disimpan, jadi konteks yang panjang memang memakan sumber daya nyata di server, walaupun jawabannya cuma satu kalimat. Fitur prompt caching yang ditawarkan beberapa penyedia pada dasarnya memberi diskon untuk bagian awalan yang cache-nya sudah ada, karena server tidak perlu menghitungnya ulang. Jadi menghemat konteks bukan cuma membuat jawaban lebih cepat, tapi juga bisa membuat tagihan lebih ringan.

Untuk pengguna biasa, pelajaran praktisnya sederhana. Kalau chat sudah sangat panjang dan mulai lambat atau jawabannya mulai melantur, mulai percakapan baru dan rangkum konteks penting di pesan pertama. Itu bukan cuma soal kerapian. Kamu benar-benar mengosongkan cache dan memberi model ruang bernapas.

Jadi KV cache adalah alasan model bisa menjawab secepat sekarang, sekaligus alasan kenapa konteks panjang tetap punya harga. Setiap token yang kamu kirim tidak hilang begitu saja. Ia duduk di memori server, menunggu, dan ikut dihitung setiap kali model menulis kata berikutnya.
