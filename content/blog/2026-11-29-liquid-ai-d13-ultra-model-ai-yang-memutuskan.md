---
title: Liquid AI d1.3-Ultra, Model AI yang Memutuskan
date: 2026-11-29
excerpt: Liquid AI merilis d1.3-ultra pada 27 November 2026. Model ini tidak menulis jawaban, melainkan mengambil keputusan, dan kini memuncaki Decision Index.
tags: ai, liquid-ai, model-ai, berita, teknologi
image: https://scx2.b-cdn.net/gfx/news/hires/2025/robot-hand.jpg
---

Liquid AI merilis d1.3-ultra pada 27 November 2026, sebelas hari setelah d1.2. Model ini bukan chatbot. Ia tidak menulis paragraf atau mengarang jawaban panjang. Tugasnya satu: menerima masukan, lalu mengambil keputusan. Artificial Analysis menempatkannya di peringkat pertama dari 27 model pada Decision Index v2.1, dengan skor 76,4.

Buat yang belum mengikuti lini ini, Liquid AI adalah perusahaan spin-out dari laboratorium ilmu komputer MIT. Para pendirinya antara lain Ramin Hasani, Mathias Lechner, Alexander Amini, dan Daniela Rus. Perusahaan ini mengumpulkan pendanaan Seri A sebesar 250 juta dolar AS pada Desember 2024, dengan AMD Ventures sebagai pemimpin strategis. Lini model keputusannya bergerak cepat. Model d1 pertama muncul 5 Oktober, d1-ultra menyusul 15 Oktober, d1.2 pada 16 November, dan kini d1.3-ultra menutup November.

![Ilustrasi diagram pohon keputusan](https://www.b0sh.net/wp-content/uploads/2025/09/decision-tree-1024x683.jpg)

## Bukan chatbot, tapi pengambil keputusan

Model bahasa biasa bekerja dengan menghasilkan token demi token sampai terbentuk jawaban. Model keputusan bekerja sebaliknya. Ia menerima dokumen, gambar, atau audio, lalu mengembalikan hasil yang terstruktur: setuju atau tolak, peringkat, nilai yang diekstrak, atau rentang waktu di dalam rekaman. Tidak ada token yang dihasilkan, dan keluarannya berupa probabilitas yang terkalibrasi.

Pola ini cocok untuk pekerjaan yang selama ini ditangani aturan kaku atau peninjau manusia. Verifikasi dokumen, klasifikasi tiket dukungan, penyaringan lamaran, dan persetujuan transaksi adalah contohnya. Di semua kasus itu, yang dibutuhkan bukan karangan yang luwes, melainkan jawaban yang konsisten dan bisa diaudit.

Soal biaya, Liquid mematok 0,042 dolar AS per satu juta token input, tanpa biaya untuk token output, karena memang tidak ada output berupa teks yang dihasilkan. Artificial Analysis mencatat biaya sekitar 133 dolar AS per satu juta tugas, dengan waktu rata-rata 191 milidetik per tugas. Angka itu penting karena model keputusan dipakai dalam volume besar, di jalur yang dilewati setiap transaksi atau dokumen. Selisih kecil per tugas akan terasa saat skalanya jutaan.

## Apa yang baru dibanding d1.2

Ada tiga kemampuan baru yang diumumkan Liquid. Yang pertama adalah rankings. Model kini bisa mengurutkan sekumpulan opsi atau mengembalikan beberapa hasil teratas, bukan hanya menyetujui atau menolak satu item dalam satu waktu. Ini berguna saat sistem harus memilih kandidat terbaik dari banyak pilihan, misalnya mengurutkan klaim asuransi berdasarkan risiko atau memilih antrean pekerjaan yang paling mendesak.

Yang kedua adalah extraction yang diperluas. Fitur ini sudah ada di d1.2 untuk dokumen, tapi kini bisa membaca angka dan tanggal langsung dari gambar dan audio. Total belanja dari foto struk atau tanggal yang diucapkan dalam rekaman suara bisa diambil tanpa transkripsi manual terlebih dahulu. Data latihnya pun diperluas dengan dokumen hasil pindai, struk, tabel, dan laporan panjang, tanggal dalam format lokal, serta lebih banyak bahasa.

Yang ketiga adalah spans untuk audio. Fitur spans di d1.2 dipakai untuk menemukan bagian teks di dalam dokumen. Di d1.3-ultra, spans mengembalikan waktu mulai dan selesai saat sesuatu diucapkan dalam rekaman. Jadi bukan sekadar tahu bahwa suatu kata disebut, tapi juga kapan tepatnya ia disebut. Liquid menyebut model ini "recursively improved from d1-ultra" dan melaporkan peningkatan di lebih dari 100 benchmark internal.

Satu detail data latih yang menarik: Liquid memasukkan instruksi yang ditanam di dalam input, dengan tujuan agar model memperlakukan instruksi itu sebagai data, bukan sebagai perintah. Ini relevan untuk aplikasi yang memproses dokumen dari pihak luar, karena dokumen seperti itu kadang berisi teks yang mencoba memengaruhi perilaku sistem.

## Catatan jujur sebelum mencoba

Ada beberapa hal yang perlu dicatat sebelum menganggap d1.3-ultra sebagai pilihan utama. Model ini hanya tersedia sebagai API yang di-hosting. Tidak ada bobot terbuka, tidak ada model card, dan tidak ada technical report yang bisa dibaca. Dukungan OpenRouter dan Vercel disebut "segera" oleh Liquid, tapi belum ada tanggalnya. Per 28 November, dokumentasi Liquid sendiri masih mencantumkan d1.2-ultra sebagai model paling mumpuni, jadi dokumentasi resminya tertinggal dari pengumuman.

Skornya juga perlu dibaca dengan teliti. Angka 76,4 memang menempatkan d1.3-ultra di puncak, tapi Bison 31B menampilkan skor 76 bila dibulatkan ke bilangan bulat. Beberapa liputan menyebut hasilnya seri karena pembulatan itu. Angka mentah tetap menempatkan d1.3-ultra di atas, tapi selisihnya tipis, dan benchmark internal perusahaan bukan pengganti pengujian di data sendiri.

Buat developer yang membangun sistem klasifikasi atau ekstraksi dokumen, model seperti ini layak diuji berdampingan dengan model bahasa biasa. Bandingkan akurasi, biaya per tugas, dan latensi di data yang sama, lalu putuskan berdasarkan angka itu. Model keputusan tidak menggantikan chatbot. Ia mengisi celah yang selama ini diisi aturan if else yang makin panjang dan rapuh, atau antrean peninjauan manual yang tidak pernah habis.

## Penutup

d1.3-ultra menunjukkan arah yang berbeda dari perlombaan model besar. Bukan jawaban yang lebih panjang, melainkan keputusan yang lebih cepat, lebih murah, dan lebih konsisten. Kalau pekerjaanmu adalah memilah, menyetujui, mengurutkan, atau mengekstrak, model seperti ini mungkin lebih tepat daripada model bahasa raksasa. Uji di datamu sendiri, karena skor benchmark hanyalah undangan untuk mencoba, bukan bukti bahwa ia bekerja di kasusmu.
