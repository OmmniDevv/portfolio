---
title: "Olmicro: 5 Model AI Kecil Ai2 yang Terbuka Total"
date: 2026-12-01
excerpt: Ai2 merilis Olmicro pada 30 November 2026, lima model bahasa kecil dari 275 juta sampai 2,7 miliar parameter dengan data latih, kode, dan 1.707 checkpoint yang semuanya dibuka.
tags: ai, olmicro, model-ai, open-source, berita
image: https://capwolf.com/wp-content/uploads/2025/09/why-small-language-models-are-ais-next-big-thing-768x419.jpeg
---

Allen Institute for AI, atau Ai2, merilis Olmicro pada 30 November 2026. Ini bukan satu model, melainkan keluarga berisi lima model bahasa dasar yang ukurannya kecil, dari 275 juta sampai 2,7 miliar parameter. Yang membuat rilis ini layak diperhatikan bukan ukurannya, melainkan seberapa jauh Ai2 membuka semuanya. Model, data latih, kode, hasil evaluasi, sampai 1.707 checkpoint perantara selama pelatihan, semuanya dipublikasikan.

Kebanyakan rilis model open weight berhenti di bobot akhir dan kartu model singkat. Olmicro justru memberi akses ke prosesnya. Peneliti bisa melihat bagaimana kemampuan model berubah dari checkpoint ke checkpoint, dan menguji hipotesis soal kapan sebuah kemampuan muncul selama pelatihan. Buat riset yang mempelajari cara model belajar, ini bahan yang jarang tersedia.

![Ilustrasi model bahasa kecil di atas chip](https://itrexgroup-website-media-storage.s3.amazonaws.com/wp-content/uploads/2025/05/small-language-models-slms.jpg)

## Lima ukuran, satu resep pelatihan

Keluarga Olmicro terdiri dari lima ukuran: 275 juta, 590 juta, 1 miliar, 1,7 miliar, dan 2,7 miliar parameter. Semuanya model dasar, bukan model instruksi. Artinya model ini dilatih untuk memprediksi teks berikutnya, bukan untuk langsung menjawab perintah seperti chatbot. Pengguna yang mau memakainya untuk aplikasi perlu fine tuning atau pemakaian lewat prompt yang dirancang dengan hati-hati.

Ai2 membangun Olmicro untuk satu tujuan yang jelas: mempelajari bagaimana model belajar dengan perangkat yang sederhana. Model kecil memang tidak akan mengalahkan model raksasa di semua tugas, tapi ukurannya membuat eksperimen jadi murah. Sebuah lab kampus atau peneliti independen bisa menjalankan pelatihan ulang dan mengulang eksperimen tanpa menyewa klaster GPU besar.

Pendekatan hybrid juga jadi ciri rilis ini. Hugging Face memperkenalkan Olmicro sebagai model hybrid kecil yang efisien dan dibangun secara terbuka. Detail arsitekturnya dipublikasikan bersama kode, jadi siapa pun bisa memeriksa bagian mana yang memakai attention biasa dan bagian mana yang memakai lapisan lain yang lebih hemat komputasi.

## Angka yang diumumkan Ai2

Ai2 mengklaim Olmicro 2,7B mencetak rata-rata 56,5 di OlmoBaseEval, rangkaian evaluasi internal mereka untuk model dasar. Sebagai pembanding, SmolLM3 3B mencetak 56,7 di evaluasi yang sama. Selisihnya kecil sekali, tapi ada satu detail yang menarik: Olmicro dilatih dengan token yang jumlahnya kurang dari setengahnya. Ai2 menyebut 5,27 triliun token untuk Olmicro, berbanding 11,2 triliun token untuk SmolLM3.

Angka ini perlu dibaca dengan hati-hati. OlmoBaseEval adalah evaluasi milik Ai2 sendiri, jadi ada kemungkinan model ini memang dioptimalkan untuk tugas-tugas di dalamnya. Perbandingan antar model juga selalu bergantung pada rincian evaluasi yang dipakai. Yang bisa dikatakan dengan aman adalah efisiensi tokennya terlihat bagus di atas kertas, dan pembuktian independen dari komunitas akan menentukan apakah klaim ini bertahan.

Yang tidak bisa dibantah adalah kelengkapan rilisnya. Data latih dibuka, kode pelatihan dibuka, hasil evaluasi dibuka, dan 1.707 checkpoint perantara ikut dibuka. Buat peneliti yang ingin menelusuri titik ketika model mulai bisa melakukan sebuah tugas, checkpoint sebanyak itu adalah bahan kerja yang nyata.

## Buat siapa Olmicro berguna

Kelompok pertama adalah peneliti yang mempelajari dinamika pelatihan. Dengan checkpoint yang rapat, mereka bisa memetakan kapan kemampuan tertentu muncul, bagaimana performa berubah setelah data tertentu masuk, dan apakah ada fase pelatihan yang sia-sia. Penelitian seperti ini biasanya hanya bisa dilakukan lab besar yang melatih modelnya sendiri.

Kelompok kedua adalah pengembang yang butuh model kecil untuk perangkat dengan sumber daya terbatas. Model 275 juta sampai 1 miliar parameter bisa jalan di laptop biasa atau perangkat edge tanpa kartu grafis mahal. Untuk tugas sempit seperti klasifikasi teks, peringkasan pendek, atau pelengkap di dalam aplikasi, ukuran segini sering sudah cukup.

Kelompok ketiga adalah pengajar. Model yang kecil, terbuka, dan murah dijalankan adalah alat ajar yang bagus. Mahasiswa bisa memuat modelnya, melihat bobotnya, menjalankan evaluasi sendiri, dan memahami apa yang sebenarnya terjadi di dalam sebuah model bahasa tanpa harus percaya begitu saja pada klaim brosur.

## Model kecil bukan tren sampingan

November 2026 penuh dengan rilis model kecil. Ada Inkling 2 Mini 26B yang ringan, Bonsai 2.5 27B yang muat di laptop, dan Kolibri 1.1 yang fokus pada bahasa Inggris dan Jerman. Olmicro masuk ke arus yang sama, tapi dengan pendekatan yang lebih ilmiah. Model-model besar tetap mendominasi berita utama, tapi model kecil yang terbuka seperti ini justru yang paling sering dipakai untuk belajar dan bereksperimen.

Satu hal yang perlu diingat: model dasar bukan produk jadi. Jangan berharap Olmicro menjawab pertanyaan seperti asisten chat tanpa tambahan pekerjaan. Nilai utamanya ada di keterbukaan dan ukurannya. Buat yang mau belajar cara model bahasa bekerja dari dalam, atau membangun sesuatu di atas fondasi yang bisa diperiksa sampai ke checkpoint pertamanya, Olmicro adalah salah satu rilis paling dermawan tahun ini.
