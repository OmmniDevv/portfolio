---
title: Attention: Cara AI Memilih Kata yang Paling Penting
date: 2026-12-21
excerpt: Attention membuat model AI menimbang kata mana yang relevan untuk tiap kata lain. Ini cara kerja query, key, dan value dengan contoh kalimat sederhana.
tags: ai, attention, transformer, llm
image: https://habrastorage.org/r/w1560/getpro/habr/upload_files/eb0/2f9/a5f/eb02f9a5f79d13a817b46be13312f9f1.png
---

Kalimat "bank itu tutup, jadi dia pergi ke bank lain untuk duduk" terdengar aneh dalam bahasa Indonesia, tapi versi bahasa Inggrisnya terkenal dipakai untuk menjelaskan masalah lama di pemrosesan bahasa. Kata bank bisa berarti lembaga keuangan, bisa juga tepi sungai. Manusia membedakan dari kata-kata di sekitarnya. Model AI perlu cara yang sama, dan cara itu namanya attention.

Tanpa attention, model membaca kalimat seperti antrean. Informasi dari kata pertama harus bertahan melewati semua kata berikutnya, dan makin panjang kalimatnya, makin mudah detail awalnya hilang. Attention memotong jalan itu. Setiap kata boleh langsung melihat kata lain di kalimat yang sama, lalu menimbang mana yang paling berguna untuk memahami dirinya.

## Contoh yang gampang dilihat

Ambil kalimat: "Kucing itu mengejar tikus karena dia lapar."

Kata "dia" di situ merujuk ke siapa? Kemungkinan besar kucing, bukan tikus. Untuk memutuskan itu, model perlu menghubungkan "dia" dengan "kucing" dan "lapar", bukan dengan kata "itu" atau "karena". Attention memberi bobot besar pada hubungan yang masuk akal dan bobot kecil pada sisanya.

Bobot ini bukan ditulis manual oleh programmer. Model mempelajarinya dari data latih. Selama pelatihan, bobot yang membantu tebakan kata berikutnya diperkuat, yang mengganggu dikurangi. Lama-lama pola seperti "kata ganti menoleh ke subjek yang cocok" muncul sendiri dari proses itu.

![Diagram mekanisme attention pada jaringan saraf](https://velog.velcdn.com/images%2Fjaehyeong%2Fpost%2F82dd446a-6067-4368-85cf-d225fecfec36%2Fattention_mechanism.png)

## Query, key, dan value

Di dalam transformer, tiap kata diubah jadi tiga vektor berbeda. Namanya query, key, dan value. Analoginya mirip perpustakaan. Query adalah pertanyaan yang kamu bawa, misalnya "siapa subjek kalimat ini". Key adalah label di punggung tiap buku yang menunjukkan isinya tentang apa. Value adalah isi buku itu sendiri.

Model membandingkan query milik satu kata dengan key milik semua kata lain. Hasil perbandingan itu jadi skor. Skor yang tinggi berarti dua kata itu cocok. Skor lalu diubah jadi bobot lewat fungsi softmax, sehingga semua bobot berjumlah satu. Terakhir, value tiap kata dikalikan bobotnya dan dijumlahkan. Hasil penjumlahan itulah representasi baru si kata, yang sudah dicampur konteks dari kata-kata penting di sekitarnya.

Perhatikan bedanya dengan sekadar membaca urutan. Kata "dia" tidak lagi berdiri sendiri. Representasinya sekarang membawa sebagian informasi dari "kucing" dan "lapar". Lapisan berikutnya mengulang proses yang sama, jadi hubungan yang lebih rumit bisa dibangun bertahap, misalnya menghubungkan sebab dan akibat yang terpisah jauh.

## Kenapa disebut self-attention

Disebut self karena query, key, dan value semuanya berasal dari kalimat yang sama. Kata menoleh ke sesama kata dalam satu teks. Ini beda dari attention versi awal yang dipakai untuk penerjemahan, di mana kata hasil terjemahan menoleh ke kalimat sumber dalam bahasa lain.

Transformer biasanya menjalankan banyak attention sekaligus secara paralel, namanya multi-head attention. Tiap head bisa fokus ke jenis hubungan yang berbeda. Satu head mungkin mengurus hubungan subjek dan kata kerja, head lain mengurus kata sifat dan benda yang diterangkannya, head lain lagi memperhatikan posisi. Hasil semua head digabung sebelum lanjut ke lapisan berikutnya.

## Harga yang harus dibayar

Attention tidak gratis. Karena tiap kata dibandingkan dengan semua kata lain, beban hitungnya naik kuadratik terhadap panjang teks. Teks dua kali lebih panjang berarti perbandingan kira-kira empat kali lebih banyak. Inilah alasan konteks panjang itu mahal, dan kenapa banyak riset AI belakangan sibuk mencari cara memangkas biaya attention tanpa merusak kualitas jawaban.

Ada juga batas yang sering disalahpahami. Bobot attention menunjukkan kata mana yang ditimbang model, tapi itu bukan penjelasan lengkap kenapa model menjawab begitu. Bobot besar tidak selalu berarti sebab utama, karena masih ada banyak lapisan dan perhitungan lain setelahnya. Jadi peta attention enak buat intuisi, kurang cocok dijadikan bukti tunggal.

Meski begitu, ide dasarnya sederhana dan kuat. Daripada memaksa model mengingat semuanya secara berurutan, beri tiap kata kesempatan bertanya langsung ke kata lain, lalu biarkan pelatihan menentukan pertanyaan mana yang layak diajukan. Hampir semua model bahasa besar yang kamu pakai sekarang berdiri di atas ide itu.

Kalau nanti kamu membaca istilah attention di artikel soal model gambar atau suara, idenya sama. Bagian-bagian data saling menimbang relevansi, entah itu kata dalam kalimat, potongan gambar, atau potongan suara. Yang berubah hanya jenis datanya, bukan prinsip dasarnya.
