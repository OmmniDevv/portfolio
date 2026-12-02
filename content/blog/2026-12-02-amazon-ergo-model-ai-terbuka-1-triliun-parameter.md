---
title: "Amazon Ergo: Model AI 1,1 Triliun Parameter yang Terbuka"
date: 2026-12-02
excerpt: Amazon merilis Ergo di AWS re:Invent, model open weight 1,1 triliun parameter untuk agen AI, plus chip Trainium3SR yang diklaim lima kali lebih cepat.
tags: ai, amazon, ergo, open-weight, berita
image: https://www.kavout.com/wp-content/uploads/2024/12/20241205130759.jpg
---

Amazon kembali ke arena model bahasa besar, dan kali ini caranya beda. Di AWS re:Invent pada 1 Desember 2026, perusahaan itu merilis Ergo, model AI baru yang dirancang khusus untuk agen yang menulis kode dan menangani pekerjaan bertahap yang panjang. Bobotnya dibuka, jadi siapa pun bisa mengunduh, memodifikasi, dan menjalankannya di perangkat sendiri, termasuk untuk produk komersial, di bawah lisensi Amazon.

Ini perubahan arah yang cukup jelas. Model Amazon sebelumnya, keluarga Nova, tidak pernah diposisikan sebagai model frontier. Ergo justru diperkenalkan langsung sebagai model frontier oleh Peter DeSantis, yang memimpin tim model dan chip AI Amazon. Pesannya sederhana: Amazon tidak lagi mau cuma jadi penyewa model orang lain, mereka mau ikut balapan dengan model sendiri.

![Interior pusat data AWS dengan deretan rak server](https://www.beartai.com/wp-content/uploads/2025/12/AWS-991x556.webp)

## Angka di balik Ergo

Ergo adalah model mixture of experts dengan total 1,1 triliun parameter, dan hanya 55 miliar parameter yang aktif untuk setiap token yang diproses. Arsitektur seperti ini memang sengaja dipilih. Modelnya besar di atas kertas, tapi biaya komputasi per token tetap terkendali karena hanya sebagian kecil ahli yang bekerja dalam satu waktu.

Amazon memposisikan Ergo sebagai model tercepat dan termurah untuk agen enterprise dan pengembangan perangkat lunak berbasis agen. Di Bedrock, harganya dipatok 1 dolar per satu juta token input dan 3 dolar per satu juta token output. Sebagai gambaran, itu tarif yang jauh di bawah model frontier tertutup yang biasa dipakai untuk tugas agen.

Soal performa, Amazon mengutip penilaian Artificial Analysis yang memberi Ergo skor 38 di Intelligence Index, berbanding 47 untuk Kimi K3.1 Pro. Angka itu saja membuat Ergo terlihat kalah, tapi Amazon menambahkan klaim lain. Ron Diamant, VP dan distinguished engineer AWS Trainium, menyebut Ergo yang 1,1 triliun parameter itu mengalahkan Kimi K3.1 Pro yang 2,8 triliun parameter di banyak benchmark. Ia juga mengklaim Ergo menyelesaikan tugas 3,5 kali lebih cepat dari Opus 5.5 dengan biaya sepersepuluhnya.

Klaim seperti ini memang perlu dibaca dengan hati-hati. Benchmark yang dipilih vendor hampir selalu menguntungkan produknya sendiri, dan skor Artificial Analysis yang lebih rendah menunjukkan Ergo belum tentu menang di semua tugas. Yang lebih menarik justru adalah kombinasi harga dan kecepatannya. Buat tim yang menjalankan agen coding dalam volume besar, selisih biaya sepersepuluh bisa jauh lebih penting daripada selisih beberapa poin skor.

## Trainium3SR dan strategi chipnya

Bersamaan dengan Ergo, Amazon mengumumkan Trainium3SR, sistem chip baru yang diklaim menjalankan Ergo sekitar lima kali lebih cepat dibanding chip Trainium3 yang ada sekarang. Trainium3SR tersedia dalam preview terbatas, dengan kapasitas tambahan yang menyusul dalam beberapa bulan ke depan.

Di sini terlihat strategi Amazon yang sebenarnya: modelnya digratiskan, kecepatannya yang dijual. Ergo open weight, tapi menjalankannya dengan performa penuh paling mudah di atas chip Amazon sendiri. Amazon juga berencana membuat Trainium3 tersedia untuk pelanggan di luar AWS pada 2027, langkah yang menempatkan chip mereka sebagai alternatif langsung untuk GPU Nvidia.

Konteksnya, Nvidia sehari sebelumnya juga mengumumkan keluarga model terbuka Nemotron 4 di GTC Washington. Persaingan model terbuka sekarang bukan lagi soal siapa yang paling pintar di benchmark, tapi siapa yang memberi paket paling lengkap: model, chip, dan harga yang masuk akal.

## Cara mencoba Ergo

Bobot Ergo sudah tersedia di Hugging Face, lengkap dengan container untuk menjalankannya lewat vLLM dan SGLang, dua alat yang sudah umum dipakai untuk serving model terbuka. Artinya tim yang punya GPU sendiri bisa mencoba Ergo tanpa harus lewat Bedrock.

Ada satu catatan soal lisensi. Lisensi open weight Ergo mewajibkan penyedia model-as-a-service dengan pendapatan kotor gabungan di atas 20 juta dolar dalam 12 bulan berturut-turut untuk memperoleh perjanjian tertulis terpisah dari Amazon sebelum menawarkan Ergo sebagai layanan. Buat pemakaian biasa, penelitian, dan produk komersial yang bukan layanan model, syarat itu tidak berlaku.

Ergo juga disebut sebagai model pertama dari pipeline baru yang Amazon mulai sekitar 11 bulan lalu, dan versi lain sudah direncanakan menyusul tahun depan. Kalau Amazon konsisten, Ergo bukan sekadar satu rilis, melainkan awal dari keluarga model yang akan terus diperbarui. Buat pengembang, ini kabar baik. Makin banyak model terbuka yang bagus, makin kecil ketergantungan pada satu penyedia, dan makin murah biaya menjalankan agen AI di produksi.
