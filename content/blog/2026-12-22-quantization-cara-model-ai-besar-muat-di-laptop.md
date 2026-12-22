---
title: Quantization: Cara Model AI Besar Muat di Laptop Biasa
date: 2026-12-22
excerpt: Model AI 7 miliar parameter bisa muat di RAM laptop biasa berkat quantization. Begini cara kerja INT4, INT8, dan format GGUF, plus trade-off kualitasnya.
tags: ai, llm, quantization, gguf, tutorial
image: https://alirezamehrabi.com/uploads/cryptocurrency/d076cadd2e77f3a61089f1c5dc5cb86c.jpg
---

Model bahasa dengan 7 miliar parameter, kalau disimpan apa adanya, butuh sekitar 14 GB hanya untuk bobotnya. Angka itu datang dari hitungan sederhana: 7 miliar parameter dikali 2 byte per parameter pada format FP16. Belum termasuk memori untuk konteks percakapan dan proses hitungnya. Laptop dengan RAM 16 GB jelas sesak.

Padahal model yang sama sekarang bisa jalan di laptop seperti itu, bahkan tanpa GPU. Rahasianya quantization, teknik menyimpan bobot model dengan bit yang lebih sedikit. Artikel ini membedah cara kerjanya dan apa yang kamu korbankan.

## Bobot model itu pada dasarnya daftar angka

Di dalam model AI, yang tersimpan adalah miliaran angka desimal bernama bobot (weights). Saat model menjawab, ia mengalikan dan menjumlahkan angka-angka ini dalam jumlah masif. Format aslinya biasanya FP16 atau BF16, masing-masing 16 bit per angka, karena saat pelatihan presisi tinggi memang dibutuhkan.

Pertanyaan kuncinya: apakah saat model dipakai (inference), presisi setinggi itu masih perlu? Ternyata sebagian besar tidak. Nilai bobot yang bergeser sedikit karena pembulatan jarang mengubah jawaban akhir secara berarti. Di situlah quantization masuk.

## Dari 16 bit turun ke 8, lalu 4

Quantization memetakan rentang nilai bobot ke sejumlah level diskret yang lebih sedikit. Pada INT8, tiap bobot disimpan dalam 8 bit, jadi ukurannya separuh FP16. Model 7 miliar parameter turun dari 14 GB ke kisaran 7 GB.

Turun lagi ke INT4, tiap bobot hanya 4 bit. Ukuran file menyusut ke sekitar seperempatnya, kurang lebih 3,5 sampai 4,5 GB tergantung metode. Di titik ini model 7B muat nyaman di RAM 8 GB, dan model 13B mulai masuk akal di RAM 16 GB.

![Ilustrasi chip AI di layar laptop](https://chikav.ir/wp-content/uploads/2025/02/6-interesting-features-of-artificial-intelligence-in-Windows-11-11-min-768x432.jpg)

Cara pemetaannya tidak sesederhana membulatkan semua angka. Metode modern seperti GPTQ dan AWQ menganalisis bobot mana yang paling sensitif terhadap error, lalu memberi perlakuan khusus supaya kualitas jawaban tidak anjlok. Ada juga pendekatan yang mengelompokkan bobot dalam blok kecil, tiap blok punya faktor skala sendiri, sehingga rentang nilai lokal tetap terwakili dengan baik meski bitnya sedikit.

## Kenapa file GGUF yang paling sering kamu temui

Kalau kamu pernah mengunduh model untuk dijalankan lokal lewat Ollama atau LM Studio, formatnya hampir pasti GGUF. Format ini lahir dari proyek llama.cpp dan dirancang khusus untuk inference di CPU dan GPU konsumen. Satu file GGUF berisi bobot yang sudah ter-quantize plus metadata seperti tokenizer dan template chat, jadi tidak ada file pendukung yang tercecer.

Nama file GGUF biasanya membawa kode seperti Q4_K_M atau Q8_0. Huruf Q diikuti angka menunjukkan bit per bobot, sedangkan akhiran seperti K_M menandakan varian metode pengelompokannya. Aturan praktisnya: Q4_K_M adalah titik manis untuk kebanyakan orang, Q8_0 nyaris tanpa penurunan kualitas tapi file dua kali lebih besar, dan Q2 atau Q3 mulai terasa bodoh untuk tugas yang butuh penalaran.

## Apa yang dikorbankan

Quantization bukan sulap tanpa biaya. Semakin sedikit bit, semakin besar error pembulatan, dan error itu menumpuk di setiap lapisan model. Dampaknya paling terasa pada tugas yang sensitif: hitungan matematika bertahap, kode yang panjang, dan mengikuti instruksi yang rumit. Untuk ngobrol santai atau merangkum teks, bedanya sering tidak kelihatan.

Ada juga soal kecepatan. File lebih kecil berarti data yang dibaca dari RAM lebih sedikit per token, dan pada inference lokal, membaca bobot dari memori biasanya adalah bottleneck utama. Jadi model Q4 sering terasa lebih cepat daripada Q8 di mesin yang sama, bukan cuma lebih hemat tempat. Sebaliknya, sebagian metode quantization butuh langkah dequantize saat hitung, yang bisa menggerus keuntungan itu di hardware tertentu.

## Cara memilih yang waras

Mulai dari RAM yang kamu punya. Sisakan ruang untuk sistem operasi dan konteks, jangan penuhi RAM sampai mentok karena model akan memakai swap dan kecepatannya runtuh. Untuk RAM 16 GB, model 7B sampai 9B di Q4 atau Q5 adalah zona nyaman, dan 13B di Q4 masih bisa dicoba.

Kalau kualitas jawaban terasa turun, naikkan level quantization dulu sebelum menyalahkan modelnya. Banyak orang menilai model lokal itu payah padahal yang mereka jalankan versi Q2 yang memang sudah babak belur. Sebaliknya, kalau jawaban Q4 sudah cukup untuk kebutuhanmu, tidak ada alasan membakar RAM untuk Q8.

Intinya, quantization adalah alasan model AI yang dulu butuh server sekarang bisa diajak ngobrol offline di laptop kuliah. Kamu menukar sedikit presisi angka dengan ukuran dan kecepatan, dan untuk kebanyakan keperluan, tukarannya menguntungkan.
