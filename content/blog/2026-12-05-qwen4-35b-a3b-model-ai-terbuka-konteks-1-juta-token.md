---
title: "Qwen4-35B-A3B: Model AI Terbuka Konteks 1 Juta Token"
date: 2026-12-05
excerpt: Alibaba merilis Qwen4-35B-A3B pada 4 Desember 2026. Model terbuka ini membaca teks, gambar, dan video dengan konteks 1 juta token dan lisensi Apache 2.0.
tags: ai, qwen, alibaba, model-ai, open-source
image: https://megacore.net/wp-content/uploads/2026/01/may-chu-ai-1.webp
---

Tim Qwen dari Alibaba merilis Qwen4-35B-A3B di Hugging Face pada 4 Desember 2026. Ini model open-weight pertama dari keluarga Qwen4, dan posisinya menarik: bukan model raksasa untuk data center saja, tapi model yang memang disiapkan supaya bisa dijalankan di perangkat sendiri. Bobotnya dirilis dengan lisensi Apache 2.0, jadi siapa pun boleh mengunduh, menjalankan, memodifikasi, bahkan memakainya untuk produk komersial tanpa izin khusus.

Model ini menerima masukan teks, gambar, dan video, lalu menjawab dalam bentuk teks. Jendela konteksnya 1.048.576 token. Sebagai gambaran kasar, itu cukup untuk menampung dokumen yang sangat panjang dalam satu percakapan, misalnya satu repo kode kecil utuh atau transkrip video berjam-jam, tanpa harus memotongnya jadi beberapa bagian.

## Angka 35B yang tidak sesederhana itu

Nama 35B merujuk ke sekitar 35 miliar parameter utama. Tapi total bobot yang diunduh sebenarnya lebih besar. Hugging Face mencatat ada sekitar 20,5 miliar parameter tambahan berupa tabel n-gram embedding per layer, sehingga totalnya mendekati 56 miliar parameter. Jadi kalau kamu menghitung kebutuhan penyimpanan dari angka 35B saja, hitunganmu akan meleset.

Kabar baiknya ada di sisi komputasi. Qwen4-35B-A3B memakai arsitektur Mixture of Experts dengan 256 expert. Untuk tiap token, hanya 8 expert terpilih plus 1 expert bersama yang aktif, sehingga parameter yang benar-benar bekerja per token hanya sekitar 3,8 miliar. Itulah arti kode A3B di namanya. Modelnya besar di disk, tapi beban hitungnya jauh lebih ringan daripada model padat berukuran sama.

![Ilustrasi desktop untuk menjalankan model AI lokal](https://dreamridiculous.com/wp-content/uploads/2026/05/8-best-ai-desktops-for-local-models-in-2026-featured-800x430.jpg)

## Arsitektur hybrid supaya konteks panjang tetap murah

Konteks 1 juta token biasanya mahal karena mekanisme attention standar harus mengingat semua token sebelumnya. Qwen mengakalinya dengan desain hybrid. Model ini punya 40 layer dengan pola berulang: tiga layer Gated DeltaNet, lalu satu layer Qwen Sparse Attention, dan pola itu diulang sepuluh kali. Layer linear seperti DeltaNet menyimpan ringkasan berukuran tetap, sedangkan layer sparse attention sesekali melihat kembali token lama yang relevan secara detail.

Hasilnya, kebutuhan memori untuk cache tidak membengkak secepat model attention biasa saat konteks memanjang. Ini juga alasan kenapa konteks 1 juta token bisa ditawarkan di model yang ditargetkan untuk perangkat lokal, bukan cuma di API cloud.

Ada juga fitur tingkat berpikir yang bisa diatur dalam empat level, dari off, low, high, sampai xhigh, dengan high sebagai bawaan. Untuk tugas sederhana seperti merangkum teks, level rendah menghemat waktu dan token. Untuk soal yang butuh penalaran panjang, level tinggi memberi model ruang berpikir lebih lama sebelum menjawab.

## Bisa langsung dicoba di hari pertama

Satu hal yang sering jadi masalah model terbuka baru adalah dukungan alatnya tertinggal berminggu-minggu. Kali ini tidak. Qwen4-35B-A3B rilis dengan dukungan hari pertama di transformers, llama.cpp, vLLM, SGLang, dan MLX. Checkpoint yang tersedia mencakup format BF16, FP8, dan kuantisasi GGUF seperti Q4_K_M, Q6_K, dan Q8_0 untuk llama.cpp.

Soal perangkat, estimasi yang beredar menyebut versi kuantisasi 4-bit membutuhkan sekitar 17,5 GB VRAM, yang berarti masih masuk di kartu grafis 24 GB kelas konsumen. Angka itu estimasi pihak ketiga, bukan janji resmi, jadi anggap sebagai patokan awal sebelum kamu benar-benar mengunduh belasan gigabyte bobot model.

Kalau tidak punya GPU yang cukup, model yang sama juga tersedia lewat API Qwen Cloud dengan harga 0,06 dolar AS per 1 juta token masukan dan 0,36 dolar AS per 1 juta token keluaran. Untuk eksperimen sesekali, jalur API jauh lebih masuk akal daripada membeli perangkat baru.

## Benchmark tetap perlu dibaca dengan kepala dingin

Alibaba menerbitkan tabel benchmark yang membandingkan model ini dengan Qwen3.8-Flash-Next, Qwen3.8-27B, dan Inkling 2 Mini. Hasilnya campur aduk, yang justru membuatnya lebih bisa dipercaya daripada tabel yang menang di semua baris. Qwen4-35B-A3B unggul di beberapa tes seperti DeepSWE dan HealthBench, tapi kalah di tes lain seperti FrontierCode dan Terminal Bench.

Ingat juga bahwa semua angka itu dilaporkan oleh vendornya sendiri. Ujian sebenarnya baru datang saat komunitas menjalankan model ini untuk pekerjaan nyata selama beberapa minggu ke depan, termasuk menguji apakah konteks 1 juta token tetap akurat di bagian tengah dokumen, bukan hanya di awal dan akhir.

Yang sudah jelas sekarang: kombinasi lisensi Apache 2.0, masukan gambar dan video, konteks sangat panjang, dan dukungan alat yang langsung siap membuat Qwen4-35B-A3B jadi salah satu rilis terbuka paling praktis akhir tahun ini. Detail teknis lengkapnya bisa dibaca di blog Hugging Face, https://huggingface.co/blog/qwen4.
