---
title: Temperature AI: Kenapa Jawaban yang Sama Bisa Beda
date: 2026-12-09
excerpt: Temperature mengatur seberapa berani AI memilih kata berikutnya. Nilai rendah bikin jawaban stabil, nilai tinggi bikin variatif tapi lebih rawan melantur.
tags: ai, llm, temperature, tutorial
image: https://files.core.today/storage/coredot/public/blog/llm-hallucination-temperature.webp
---

Tanya pertanyaan yang sama ke chatbot AI dua kali, jawabannya sering tidak persis sama. Kadang cuma beda susunan kalimat. Kadang contoh yang dipakai ikut berganti. Ini bukan karena AI-nya lupa atau sedang iseng. Ada satu pengaturan kecil di balik layar yang memang membuat jawaban bisa berubah, namanya temperature.

Kalau kamu pernah memakai API model bahasa, parameter ini biasanya muncul berdampingan dengan nama model dan batas token. Di aplikasi chat biasa, nilainya diatur oleh penyedia layanan dan tidak selalu bisa kamu ubah. Meski begitu, paham cara kerjanya membantu membaca perilaku AI dengan lebih masuk akal, terutama saat jawabannya terasa terlalu kaku atau malah terlalu liar.

## AI memilih kata dari daftar peluang

Model bahasa tidak menulis kalimat utuh dalam sekali jalan. Ia menghasilkan teks sepotong demi sepotong, potongan itu disebut token, bisa berupa kata utuh, potongan kata, atau tanda baca. Setiap langkah, model menghitung peluang untuk banyak token berikutnya. Misalnya setelah kalimat "Ibu kota Indonesia adalah", token "Jakarta" punya peluang sangat tinggi, sedangkan token "pisang" peluangnya nyaris nol.

Nah, dari daftar peluang itu, model harus memilih satu token untuk melanjutkan. Di sinilah temperature bekerja. Temperature mengubah bentuk daftar peluang sebelum pemilihan dilakukan. Nilai rendah membuat token berpeluang tinggi makin dominan, sehingga pilihan hampir selalu jatuh ke kandidat teratas. Nilai tinggi meratakan peluang, jadi token yang tadinya kecil kemungkinannya ikut punya kesempatan terpilih.

Bayangkan daftar peluang itu seperti undian. Temperature rendah berarti satu nama memenuhi hampir semua kupon. Temperature tinggi berarti kupon dibagi lebih merata ke banyak nama. Hasil undiannya jadi lebih sulit ditebak, dan karena setiap token yang terpilih mengubah konteks untuk langkah berikutnya, satu pilihan yang berbeda di awal bisa membuat seluruh kalimat berjalan ke arah lain.

![Ilustrasi spektrum temperature AI, dari jawaban yang mudah ditebak sampai yang lebih kreatif](https://blog.docsbot.ai/wp-content/uploads/2025/04/image-13-Large-1024x682.jpeg)

## Rendah itu stabil, tinggi itu variatif

Temperature mendekati 0 membuat jawaban cenderung konsisten. Pertanyaan yang sama, dengan konteks yang sama, akan menghasilkan jawaban yang sama atau sangat mirip. Sifat ini cocok untuk tugas yang menuntut ketepatan, misalnya mengubah data jadi format JSON, mengklasifikasikan teks, atau menjawab berdasarkan dokumen yang sudah diberikan. Pengembang biasanya memakai nilai rendah untuk pekerjaan semacam itu karena hasilnya gampang diuji.

Di ujung sebaliknya, temperature tinggi, misalnya mendekati 1 atau lebih, membuat jawaban lebih beragam. Untuk menulis cerita, mencari ide nama produk, atau membuat variasi pantun, keberagaman itu justru dicari. Kamu tidak mau sepuluh permintaan ide menghasilkan sepuluh daftar yang isinya sama persis.

Masalahnya, variasi dan ketepatan sering tarik-menarik. Makin tinggi temperature, makin besar peluang model memilih token yang kurang masuk akal. Kalimat bisa jadi aneh, fakta bisa meleset, dan format jawaban bisa berantakan. Jadi temperature tinggi bukan berarti AI lebih pintar. Ia hanya lebih berani mengambil pilihan yang tidak biasa, termasuk pilihan yang salah.

Di tengah ada wilayah yang paling sering dipakai untuk ngobrol biasa. Cukup stabil untuk tetap nyambung, cukup longgar supaya bahasanya tidak terasa seperti membaca formulir. Nilai pastinya beda-beda tiap layanan, dan sebagian model generasi baru bahkan tidak lagi membuka pengaturan ini ke pengguna API karena sudah diatur di dalam sistemnya.

## Contoh kecilnya begini

Misalkan kamu minta AI melengkapi kalimat pembuka cerita: "Pagi itu, Raka membuka pintu dan melihat...". Dengan temperature rendah, lanjutannya mungkin "matahari yang baru terbit di ufuk timur", pilihan yang paling umum. Dengan temperature tinggi, lanjutannya bisa "seekor kucing memakai dasi kupu-kupu duduk di keset", atau sesuatu yang lebih aneh lagi. Yang pertama aman dan membosankan. Yang kedua menarik, tapi kalau tugasnya menulis laporan resmi, jelas jadi masalah.

Contoh lain yang lebih dekat ke pekerjaan: kamu minta AI merangkum artikel. Temperature rendah membantu ringkasan tetap setia pada isi artikel. Temperature tinggi bisa menyelipkan tafsir atau detail yang tidak ada di sumbernya, karena model lebih leluasa memilih kata yang jauh dari konteks.

## Temperature bukan tombol kebenaran

Satu hal yang sering disalahpahami: menurunkan temperature tidak membuat AI otomatis benar. Kalau model memang tidak tahu jawabannya, ia tetap bisa menjawab dengan percaya diri, hanya saja jawabannya akan konsisten setiap kali ditanya. Konsisten dan benar itu dua hal berbeda. Sebaliknya, temperature tinggi juga tidak selalu buruk. Untuk tugas kreatif, ia memang alat yang tepat.

Jadi kalau suatu saat jawaban AI terasa berubah-ubah, itu bukan tanda sistemnya rusak. Itu tanda ada unsur undian dalam cara model memilih kata, dan temperature adalah kenop yang mengatur seberapa besar unsur undian itu. Kenali tugasmu dulu, baru tentukan kenopnya mau diputar ke mana: ke arah stabil untuk pekerjaan yang menuntut presisi, atau ke arah variatif untuk pekerjaan yang menuntut ide segar.
