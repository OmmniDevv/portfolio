---
title: RLHF: Cara Manusia Mengajari AI Memilih Jawaban
date: 2026-12-23
excerpt: RLHF melatih AI dari pilihan manusia, bukan sekadar teks. Kenali cara kerja reward model, kenapa jawaban terasa lebih sopan, dan apa batasnya.
tags: ai, rlhf, machine-learning, llm
image: https://file1.jyes.com.tw/data/editor/files/what-is-RLHF.jpg
---

Model bahasa yang baru selesai membaca miliaran teks itu sebenarnya belum tahu cara ngobrol. Ia tahu pola kata. Kalau kamu tanya sesuatu, ia bisa saja melanjutkan teks dengan gaya forum, meniru soal ujian, atau menjawab seolah sedang menulis artikel. RLHF adalah tahap yang mengubah kemampuan menebak kata itu menjadi perilaku yang lebih mirip asisten.

RLHF singkatan dari Reinforcement Learning from Human Feedback. Intinya sederhana, manusia menilai jawaban mana yang lebih baik, lalu penilaian itu dipakai untuk melatih model supaya lebih sering menghasilkan jawaban seperti yang dipilih.

## Masalah yang mau diselesaikan

Bayangkan kamu minta ringkasan artikel tiga paragraf. Model dasar bisa memberi ringkasan yang benar, tapi juga bisa memberi ringkasan sepuluh paragraf, mengulang pertanyaanmu, atau menambahkan opini yang tidak kamu minta. Semua itu mungkin secara statistik, karena di data latih memang ada teks seperti itu.

Yang kurang bukan pengetahuan, melainkan selera. Mana jawaban yang membantu, mana yang bertele-tele, mana yang sopan, mana yang berbahaya. Selera seperti ini susah ditulis sebagai aturan kaku. Lebih gampang ditunjukkan lewat contoh perbandingan.

Di sinilah penilai manusia masuk. Mereka diberi satu prompt dan dua atau beberapa jawaban dari model, lalu diminta memilih yang lebih baik. Kadang kriterianya dipecah, misalnya mana yang lebih akurat, mana yang lebih jelas, mana yang lebih aman. Pilihan-pilihan itu dikumpulkan dalam jumlah besar.

![Ilustrasi manusia menilai keluaran AI untuk melatih model](https://www.geeky-gadgets.com/wp-content/uploads/2024/08/Reinforcement-Learning-from-Human-Feedback-explained-750x420.webp)

## Reward model, juri yang dilatih dari pilihan

Manusia tidak bisa menilai setiap jawaban selama pelatihan berjalan, itu terlalu lambat dan mahal. Jadi pilihan manusia dipakai melatih model kedua yang disebut reward model. Tugasnya menebak, untuk sebuah prompt dan jawaban, seberapa besar kemungkinan manusia akan menyukai jawaban itu. Keluarannya berupa skor.

Setelah reward model jadi, model bahasa dilatih lagi dengan reinforcement learning. Model menghasilkan jawaban, reward model memberi skor, lalu parameter model digeser sedikit supaya jawaban berskor tinggi jadi lebih mungkin muncul di lain waktu. Proses ini diulang banyak kali dengan prompt yang beragam.

Ada rem penting di sini. Kalau model dibiarkan mengejar skor saja, ia bisa menemukan jalan pintas yang aneh, misalnya jawaban yang sangat panjang dan penuh pujian karena penilai cenderung menyukainya. Karena itu pelatihan biasanya menahan model agar tidak menjauh terlalu jauh dari versi awalnya. Istilah teknisnya penalti KL, tapi idenya mirip tali pengaman.

## Kenapa hasilnya terasa beda

Efek yang paling terasa buat pengguna adalah gaya. Jawaban jadi lebih terstruktur, lebih sering mengakui ketidakpastian, dan lebih jarang melanjutkan teks tanpa arah. Model juga belajar menolak permintaan tertentu dengan cara yang sudah ditentukan pembuatnya.

Tapi perlu dicatat, RLHF tidak otomatis membuat jawaban jadi benar. Penilai manusia bisa lebih suka jawaban yang terdengar meyakinkan padahal salah. Kalau penilai tidak ahli di topiknya, jawaban yang rapi bisa menang atas jawaban yang akurat tapi kaku. Inilah salah satu alasan model kadang menjawab dengan percaya diri padahal isinya ngarang.

Ada juga masalah selera siapa yang dipakai. Penilai punya latar budaya, bahasa, dan pandangan sendiri. Panduan penilaian yang ditulis perusahaan ikut membentuk hasil akhir. Jadi dua model dengan kemampuan dasar mirip bisa terasa beda karakternya hanya karena data preferensinya beda.

## RLHF bukan satu-satunya jalan

Belakangan muncul variasi yang lebih murah, misalnya DPO atau Direct Preference Optimization. DPO memakai data pilihan yang sama, tapi melewatkan reward model terpisah dan langsung menggeser model bahasa berdasarkan pasangan jawaban yang dipilih dan ditolak. Hasilnya sering sebanding dengan biaya pelatihan yang lebih rendah, makanya banyak model terbuka memakainya.

Ada juga pendekatan memakai umpan balik dari AI lain, yang sering disebut RLAIF. Model penilai diberi prinsip tertulis, lalu menilai jawaban berdasarkan prinsip itu. Cara ini lebih mudah diskalakan, tapi kualitasnya tergantung prinsip dan model penilainya.

Buat kamu sebagai pengguna, pelajarannya praktis. Kalau jawaban AI terasa terlalu aman, terlalu panjang, atau terlalu sering minta maaf, itu bukan kebetulan. Itu hasil pelatihan preferensi. Dan kalau kamu memberi umpan balik jempol ke atas atau ke bawah di aplikasi chat, kamu sedang ikut menyumbang sinyal kecil ke proses semacam ini, walaupun jalurnya tidak selalu langsung.

RLHF pada dasarnya adalah cara mengajarkan selera. Model belajar bukan cuma apa yang mungkin dikatakan, tapi apa yang sebaiknya dikatakan. Bedanya tipis di kalimat, besar di pengalaman pakai.
