---
title: LLM-as-a-Judge, AI Menilai Jawaban AI Lain
date: 2026-12-30
excerpt: Menilai ribuan jawaban AI dengan manusia itu mahal dan lambat. LLM-as-a-judge memakai model lain sebagai penilai, tapi cara ini punya bias yang perlu dijaga.
tags: ai, evaluasi, llm, machine-learning
image: https://static.flowhunt.io/images/blog/llm-as-a-judge.webp
---

Bayangkan kamu mengubah prompt chatbot toko online, lalu ingin tahu apakah jawaban barunya lebih bagus dari yang lama. Cara paling jujur adalah membaca ratusan contoh percakapan sendiri. Masalahnya, itu makan waktu berjam-jam, dan minggu depan kamu mengubah prompt lagi.

Di sinilah LLM-as-a-judge dipakai. Idenya sederhana: model bahasa lain diberi tugas menilai keluaran model pertama, lengkap dengan rubrik penilaian yang jelas. Jadi yang menilai bukan manusia satu per satu, melainkan AI yang sudah dibekali kriteria.

## Kenapa tidak pakai skor otomatis biasa

Untuk tugas seperti klasifikasi, penilaian itu gampang. Jawaban benar atau salah, tinggal dicocokkan. Tapi jawaban chatbot itu teks bebas. Dua jawaban bisa sama-sama benar dengan kalimat yang sangat berbeda, jadi pencocokan kata per kata tidak cukup.

Metrik lama seperti BLEU dan ROUGE menghitung kemiripan kata dengan jawaban acuan. Cara itu masuk akal untuk terjemahan, tapi lemah untuk menilai apakah sebuah jawaban sopan, lengkap, dan tidak mengarang. Model penilai bisa membaca konteksnya, bukan cuma menghitung kata yang sama.

## Cara kerjanya dalam praktik

Biasanya ada tiga bahan yang dikirim ke model penilai: pertanyaan pengguna, jawaban yang dinilai, dan rubrik. Rubrik ini yang paling menentukan kualitas hasil. Prompt penilai yang asal-asalan akan menghasilkan skor yang asal-asalan juga.

Contoh rubrik yang cukup konkret untuk chatbot toko:

```text
Kamu penilai kualitas jawaban chatbot toko.
Nilai jawaban berikut dengan skala 1 sampai 5 untuk tiap aspek:
- Akurasi: apakah info produk dan harga sesuai data acuan?
- Kelengkapan: apakah semua bagian pertanyaan terjawab?
- Nada: apakah sopan dan tidak memaksa membeli?

Tulis alasan singkat dulu untuk tiap aspek, baru beri skor.
Balas dalam format JSON: {"akurasi": 0, "kelengkapan": 0, "nada": 0, "alasan": "..."}
```

Perhatikan urutannya: alasan dulu, skor belakangan. Model yang diminta memberi skor langsung cenderung menembak angka, lalu mengarang alasan yang cocok dengan angka itu. Kalau alasan ditulis dulu, skornya lebih sering mengikuti pertimbangan yang baru saja dia buat.

![Ilustrasi robot hakim menilai jawaban AI](https://blog.consol.de/wp-content/uploads/2025/10/craig-judge-1024x683.png)

Ada juga mode perbandingan berpasangan. Model penilai diberi dua jawaban, A dan B, lalu diminta memilih yang lebih baik. Mode ini sering terasa lebih stabil daripada skor angka, karena memilih satu dari dua itu lebih mudah daripada menentukan apakah sesuatu pantas dapat 3 atau 4.

## Bias yang harus diwaspadai

Model penilai bukan hakim yang netral sepenuhnya. Ada beberapa kecenderungan yang sudah sering dilaporkan peneliti dan praktisi.

Yang paling terkenal adalah bias posisi. Dalam mode perbandingan, jawaban yang ditaruh pertama kadang lebih sering dipilih, bukan karena lebih bagus, tapi karena posisinya. Obatnya sederhana: jalankan penilaian dua kali dengan posisi ditukar, lalu hanya hitung hasil yang konsisten.

Ada juga bias panjang. Jawaban yang lebih panjang dan terlihat rapi sering dinilai lebih baik, walaupun isinya berputar-putar. Kalau rubrikmu tidak menyebut soal keringkasan, model penilai akan menganggap panjang itu tanda usaha.

Bias terakhir yang agak lucu: model cenderung menyukai jawaban yang gaya bahasanya mirip dengan gaya bahasanya sendiri. Jadi kalau model penilai dan model yang dinilai berasal dari keluarga yang sama, skornya bisa terasa lebih murah hati.

## Kapan cara ini layak dipakai

LLM-as-a-judge paling berguna sebagai alat saring cepat. Kamu punya 500 contoh percakapan, ingin tahu apakah perubahan prompt membuat keadaan membaik atau memburuk secara umum. Penilai AI bisa memproses semuanya dalam hitungan menit, lalu manusia cukup memeriksa contoh yang skornya anjlok atau yang hasilnya meragukan.

Supaya hasilnya bisa dibandingkan dari minggu ke minggu, simpan kumpulan contoh yang tetap, sering disebut dataset emas. Isinya pertanyaan nyata yang pernah masuk, lengkap dengan data acuan untuk memeriksa akurasinya. Setiap kali prompt atau model diganti, jalankan penilai ke kumpulan yang sama. Kalau skor rata-rata turun, kamu tahu perubahan terakhir patut dicurigai sebelum sampai ke pengguna. Tanpa kumpulan tetap seperti ini, perbandingan antarversi hanya mengandalkan ingatan dan perasaan.

Yang tidak boleh dilakukan adalah memperlakukan skor itu sebagai kebenaran mutlak. Untuk keputusan penting, misalnya mengganti model di produk yang dipakai banyak orang, tetap perlu sampel yang dinilai manusia beneran. Anggap penilai AI itu asisten yang rajin tapi punya selera sendiri. Dia mempercepat pekerjaan, bukan menggantikan pertimbanganmu.
