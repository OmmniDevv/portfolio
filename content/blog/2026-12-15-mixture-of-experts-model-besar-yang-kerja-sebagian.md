---
title: Mixture of Experts: Model Besar, yang Kerja Sebagian
date: 2026-12-15
excerpt: Mixture of Experts membuat model AI besar tetap cepat karena hanya sebagian expert yang aktif per token. Ini cara router memilih dan trade-off-nya.
tags: ai, llm, moe, arsitektur, inference
image: https://digital-m.fr/wp-content/uploads/2026/08/mixture_of_experts.jpg
---

Kalau kamu membaca pengumuman model AI baru, angkanya sering terdengar tidak masuk akal. Parameternya ratusan miliar, tapi kecepatan menjawabnya masih terasa wajar. Salah satu penjelasan yang sering muncul adalah Mixture of Experts, disingkat MoE. Intinya sederhana: modelnya besar, tapi untuk setiap token yang diproses, hanya sebagian kecil bagiannya yang benar-benar bekerja.

Bayangkan sebuah kantor besar dengan banyak spesialis. Ada yang jago matematika, ada yang paham kode, ada yang kuat di bahasa tertentu. Saat pertanyaan masuk, kamu tidak memanggil semua orang ke ruang rapat. Kamu memanggil dua atau tiga orang yang paling relevan, lalu menggabungkan jawaban mereka. MoE bekerja dengan pola yang mirip, hanya saja yang memilih bukan manusia, melainkan jaringan kecil bernama router atau gating network.

## Cara router memilih expert

Di dalam model bahasa, teks dipecah menjadi token. Setiap token melewati banyak layer. Pada model biasa yang disebut dense, semua parameter di layer itu ikut menghitung setiap token. Pada MoE, sebagian layer diganti dengan kumpulan expert. Satu expert pada dasarnya adalah jaringan feed-forward biasa. Router melihat representasi token saat itu, memberi skor ke tiap expert, lalu memilih yang skornya tertinggi, biasanya satu atau beberapa expert saja.

Hasil dari expert terpilih kemudian digabung dengan bobot dari router. Token berikutnya bisa saja dikirim ke expert yang berbeda. Jadi dalam satu kalimat, token untuk kata "function" mungkin lebih sering mampir ke expert yang terbiasa menangani pola kode, sedangkan token berikutnya yang berisi bahasa Indonesia bisa lewat jalur lain. Pembagian ini tidak ditulis manual oleh programmer. Polanya terbentuk sendiri selama training karena router belajar expert mana yang membuat prediksi berikutnya paling akurat.

![Diagram arsitektur Mixture of Experts dengan router yang mengarahkan token ke expert terpilih](https://618media.com/wp-content/uploads/2025/03/mixture-of-experts-moe-architecture-1.webp)

Karena itu ada dua angka yang perlu dibedakan saat membaca spesifikasi model MoE. Angka pertama adalah total parameter, yaitu semua expert ditambah bagian lain model. Angka kedua adalah parameter aktif per token, yaitu bagian yang benar-benar dipakai untuk satu langkah perhitungan. Model bisa punya total parameter sangat besar, tapi parameter aktifnya jauh lebih kecil. Di situlah hematnya: kapasitas pengetahuan model membesar tanpa membuat biaya hitung per token naik sebanding.

## Kenapa tidak semua model dibuat seperti ini

Kalau MoE sehemat itu, kenapa model dense masih dibuat? Karena ada harga yang dibayar di tempat lain. Pertama, semua expert tetap harus disimpan di memori. Modelnya cepat dihitung, tapi tetap berat untuk dimuat. Di laptop atau HP, masalahnya sering bukan kecepatan hitung, melainkan RAM yang tidak cukup untuk menampung seluruh expert, termasuk yang sedang tidak dipakai.

Kedua, router bisa pilih kasih. Kalau sejak awal training satu expert terlihat sedikit lebih bagus, router akan makin sering mengirim token ke sana. Expert itu makin terlatih, expert lain makin jarang dapat giliran, dan akhirnya sebagian kapasitas model terbuang. Peneliti mengatasi ini dengan loss tambahan yang mendorong pembagian beban lebih merata, plus trik seperti membatasi jumlah token yang boleh diterima satu expert dalam satu batch. Kalau expert favorit sudah penuh, token berikutnya terpaksa lewat expert lain.

Ketiga, menjalankan MoE di banyak GPU itu rumit. Expert yang berbeda bisa tinggal di GPU yang berbeda, sehingga token harus dikirim bolak-balik lewat jaringan antar GPU. Kalau komunikasinya lambat, keuntungan hemat hitung tadi bisa habis di perjalanan. Makanya desain MoE yang bagus bukan cuma soal arsitektur model, tapi juga soal bagaimana expert disebar dan bagaimana token dikelompokkan supaya pengirimannya efisien.

## Apa artinya buat pengguna biasa

Buat kamu yang memakai AI lewat aplikasi chat atau API, MoE terasa dalam dua hal. Jawaban bisa datang cepat walaupun model di belakangnya besar, dan penyedia layanan bisa menekan biaya per token karena GPU mereka tidak menghitung seluruh parameter untuk setiap kata. Itu salah satu alasan model kelas besar makin sering ditawarkan dengan harga yang dulu hanya masuk akal untuk model kecil.

Tapi ada sisi lain yang perlu diingat. Parameter aktif yang kecil bukan berarti modelnya otomatis lebih pintar dari model dense dengan ukuran aktif yang sama. Kualitasnya tergantung data training, cara router dilatih, dan seberapa seimbang beban expert-nya. Dua model dengan angka total parameter mirip bisa terasa beda jauh saat dipakai menulis kode atau menjawab soal logika.

Kalau nanti kamu memilih model open weight untuk dijalankan sendiri, jangan hanya lihat angka total di judul rilisnya. Cek tiga hal: berapa parameter aktif per token, berapa memori yang dibutuhkan untuk memuat semua expert, dan apakah format kuantisasi yang tersedia masih menjaga kualitas jawabannya. Angka besar di sampul memang menarik, tapi yang menentukan pengalamanmu adalah bagian yang benar-benar bekerja dan apakah perangkatmu sanggup menampung sisanya.
