---
title: Distillation: Model AI Besar Mengajari yang Kecil
date: 2026-12-19
excerpt: Model AI kecil bisa tetap pintar karena belajar dari model besar lewat distillation. Ini cara kerja guru dan muridnya, plus batas yang perlu diketahui.
tags: ai, distillation, llm, model-kecil
image: https://siliconopera.sfo3.cdn.digitaloceanspaces.com/siliconopera/media/articles/2026/06/why-shrinking-an-ai-model-often-makes-it-more-useful-3-featured.jpg
---

Model AI yang jalan di HP atau laptop biasa sekarang makin pintar, padahal ukurannya jauh lebih kecil dari model raksasa di server. Salah satu alasan utamanya adalah distillation, teknik melatih model kecil dengan bantuan model besar. Model besar berperan sebagai guru, model kecil sebagai murid.

Idenya sederhana, tapi efeknya besar. Daripada murid belajar hanya dari jawaban benar atau salah, murid juga meniru cara guru menimbang pilihan jawaban lain. Dari situ murid menyerap pola yang biasanya hanya muncul di model besar.

## Guru dan murid

Dalam distillation, model guru biasanya sudah dilatih duluan dan ukurannya besar. Model murid dibuat jauh lebih ramping, lalu dilatih untuk meniru keluaran guru pada banyak contoh.

Bayangkan guru menjawab soal pilihan ganda. Jawaban akhirnya mungkin B, tapi guru juga tahu kenapa A hampir benar, kenapa C jelas salah, dan kenapa D masuk akal untuk konteks lain. Informasi tambahan seperti itu jauh lebih kaya daripada sekadar label "jawaban benar adalah B".

Di model AI, keluaran guru berupa distribusi probabilitas atas banyak kemungkinan token atau kelas. Murid dilatih agar distribusinya mirip dengan guru. Proses ini sering disebut mencocokkan soft label, karena yang ditiru bukan satu jawaban keras, melainkan tingkat keyakinan guru di semua pilihan.

![Ilustrasi model AI besar mentransfer pengetahuan ke model kecil](https://www.unite.ai/wp-content/uploads/2026/08/41-model-distillation-1920x1080-1.jpg)

## Kenapa tidak melatih model kecil dari nol saja?

Bisa saja, dan kadang memang begitu. Masalahnya, model kecil punya kapasitas terbatas. Kalau dilatih dari data mentah yang sama, hasilnya sering kalah jauh dari model besar, terutama untuk tugas yang butuh penalaran atau bahasa yang halus.

Distillation memberi jalan pintas. Guru sudah menyaring pengetahuan dari data latih yang sangat besar menjadi perilaku yang lebih rapi. Murid tidak perlu menemukan semua pola itu sendiri, cukup meniru perilaku akhir guru pada contoh-contoh yang dipilih.

Analoginya mirip belajar dari catatan ringkasan teman yang sudah paham materi. Kamu tidak membaca semua buku dari awal, tapi tetap dapat inti yang penting. Tentu saja, ringkasan tidak pernah selengkap buku aslinya.

## Di mana distillation dipakai?

Pola ini muncul di banyak tempat. Model chat versi mini, model yang jalan offline di perangkat, sampai model khusus untuk satu tugas seperti klasifikasi teks atau ringkasan, banyak yang lahir dari proses semacam ini.

Alasannya praktis. Model kecil lebih murah dijalankan, lebih cepat menjawab, dan bisa muat di memori perangkat biasa. Untuk aplikasi yang melayani banyak pengguna, selisih biaya antara model raksasa dan model hasil distillation bisa menentukan apakah fitur itu layak dipertahankan atau tidak.

Ada juga varian di mana guru dan murid berasal dari keluarga model yang sama, ada pula yang gurunya model tertutup dan muridnya model terbuka. Detailnya beda-beda, tapi prinsip guru dan muridnya tetap sama.

## Batas yang perlu diingat

Distillation bukan sulap. Murid hampir tidak pernah melampaui gurunya, dan biasanya ada penurunan kualitas, terutama pada soal sulit yang jarang muncul di data latih distillation.

Murid juga ikut mewarisi kesalahan guru. Kalau guru punya bias, suka mengarang, atau lemah di topik tertentu, murid cenderung membawa sifat yang sama, kadang dalam bentuk yang lebih pekat karena kapasitasnya lebih kecil.

Kualitas data contoh yang dipakai untuk melatih murid juga menentukan hasil. Kalau contohnya sempit, murid akan pintar di area itu saja dan rapuh di luarnya. Jadi klaim "model kecil setara model besar" selalu perlu dibaca dengan pertanyaan lanjutan: setara di tugas apa, dan diuji dengan cara apa?

## Cara membaca rilis model kecil

Saat ada model kecil baru yang diklaim mendekati model besar, cek tiga hal. Pertama, tugas apa yang dipakai untuk pengujian. Kedua, apakah pengujian itu mirip dengan kebutuhanmu, misalnya bahasa Indonesia, coding, atau tanya jawab dokumen. Ketiga, berapa ukuran dan kebutuhan memorinya saat dijalankan, karena itu yang menentukan bisa dipakai di perangkatmu atau tidak.

Distillation menjelaskan kenapa AI makin bisa diakses dari perangkat biasa tanpa selalu bergantung ke server besar. Guru tetap dibutuhkan untuk belajar hal baru, tapi murid yang ramping membuat hasilnya sampai ke tangan lebih banyak orang.
