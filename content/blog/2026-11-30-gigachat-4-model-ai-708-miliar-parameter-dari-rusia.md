---
title: "GigaChat 4: Model AI 708 Miliar Parameter dari Rusia"
date: 2026-11-30
excerpt: Sber merilis GigaChat 4 pada 26 November 2026. Model 708 miliar parameter ini memakai lisensi MIT, menggabungkan mode instan dan mode penalaran dalam satu checkpoint.
tags: ai, gigachat, model-ai, open-source, berita
image: https://habrastorage.org/r/w1560/getpro/habr/upload_files/d49/03c/8e2/d4903c8e23903c0ce4ad22d73d8378ef.jpg
---

Sber merilis GigaChat 4 pada 26 November 2026. Model ini membawa 708 miliar parameter total, konteks satu juta token, dan bobot terbuka di bawah lisensi MIT untuk varian utamanya. Buat yang mengikuti peta model open weight, ini salah satu rilis terbesar dari Rusia sejauh ini, dan skornya di beberapa benchmark coding cukup menarik untuk diperhatikan.

Yang membuat GigaChat 4 agak berbeda dari rilis sejenis adalah dua mode kerja yang digabung dalam satu checkpoint. Ada mode instan untuk jawaban cepat dan ada mode penalaran untuk tugas yang butuh berpikir lebih panjang. Pengguna tidak perlu memuat dua model berbeda, cukup memilih mode saat memanggilnya.

![Robot GigaChat di acara AI Journey Sber](https://www.techjuice.pk/wp-content/uploads/2023/04/GigaChat.webp)

## Angka yang diumumkan Sber

Sber mempublikasikan skor dari pengujian yang mereka jalankan sendiri, jadi baca angka ini sebagai klaim pembuat, bukan hasil pengujian independen. Di SWE-bench Verified, mode penalaran mencetak 80,89 dan mode instan 80,82. Selisihnya kecil sekali, yang artinya mode instan ternyata hampir sama kuat untuk tugas perbaikan kode. Di Terminal-Bench 2.0 skornya 71,26, dan di Terminal-Bench 2.1 sebesar 69,66. Humanity's Last Exam, benchmark yang terkenal sulit, menghasilkan 23,91.

Konteks satu juta token menempatkannya sejajar dengan model-model besar lain yang rilis November ini. Dokumen panjang, codebase besar, atau riwayat percakapan yang panjang bisa masuk tanpa dipotong terlalu agresif. Lisensi MIT untuk bobot utama juga penting. Artinya perusahaan bisa mengunduh, menjalankan, dan memakai model ini untuk produk komersial tanpa membayar biaya lisensi model. Sber juga merilis varian 37 miliar parameter di bawah lisensi non-komersial, yang lebih cocok untuk percobaan dan riset.

Sebagai perbandingan, November 2026 memang bulan yang padat. Ada GPT-6.2 dari OpenAI, Gemini 4 dari Google, ERNIE 5.5 dari Baidu, dan Kimi K3.1 Pro dari Moonshot AI. GigaChat 4 masuk ke kelompok open weight bersama ERNIE 5.5 dan Kimi, dan skor SWE-bench-nya menempatkannya di papan atas kelompok itu.

## Buat siapa model ini relevan

Ada tiga kelompok yang paling mungkin merasakan manfaat langsung. Yang pertama adalah tim engineering yang butuh model coding kuat tapi tidak mau terikat pada API tertutup. Dengan bobot terbuka, mereka bisa menjalankan GigaChat 4 di infrastruktur sendiri, menjaga kode tetap di dalam jaringan mereka, dan menyesuaikan perilaku model tanpa menunggu izin vendor.

Yang kedua adalah perusahaan di kawasan yang memakai bahasa Rusia atau bahasa Eropa Timur. GigaChat lahir dari ekosistem Sber, jadi kemampuan bahasa Rusianya menjadi nilai jual yang nyata dibanding model yang latihannya didominasi bahasa Inggris.

Yang ketiga adalah peneliti dan penghobi yang menguji arsitektur sparse MoE. Model ini memakai arsitektur mixture-of-experts, jadi hanya sebagian parameter yang aktif untuk tiap token. Itu sebabnya model 708 miliar parameter bisa dijalankan dengan biaya komputasi yang jauh lebih kecil dari angka totalnya.

## Hal yang masih perlu diuji

Rilis ini masih segar, jadi ada beberapa hal yang belum bisa dijawab hari ini. Belum ada laporan independen yang membandingkan GigaChat 4 dengan model lain di beban kerja yang sama. Skor benchmark dari pembuatnya sendiri selalu perlu diuji ulang di data milik kita. Dukungan tooling juga masih berkembang. Integrasi dengan framework serving populer, kuantisasi ke ukuran yang muat di GPU konsumen, dan dokumentasi berbahasa Inggris yang lengkap, semuanya masih menunggu komunitas mengejar ketertinggalan.

Ukuran modelnya juga bukan main-main. Bobot 708 miliar parameter butuh infrastruktur serius, bahkan dalam bentuk terkuantisasi. Varian 37 miliar parameter lebih realistis untuk kebanyakan tim, tapi lisensinya non-komersial, jadi tidak bisa langsung dipakai untuk produk berbayar.

## Cara mencoba

Bobot model tersedia untuk diunduh, dan Sber menyediakan API untuk yang tidak mau repot menjalankan sendiri. Kalau mau menilai sendiri, cara paling jujur adalah menyiapkan satu set tugas dari pekerjaanmu sehari-hari, misalnya 20 issue perbaikan bug atau 10 tugas refactoring, lalu menjalankan GigaChat 4 dan satu model pembanding di tugas yang sama. Bandingkan hasilnya, waktu yang dibutuhkan, dan biayanya. Angka benchmark memberi gambaran, tapi keputusan tetap harus datang dari pengujian di data sendiri.

GigaChat 4 tidak mengubah peta AI dalam semalam, tapi ia menambah satu pilihan serius di kelompok open weight. Model besar, lisensi terbuka, dan skor coding yang kuat adalah kombinasi yang jarang muncul bersamaan. Yang menentukan akhirnya adalah seberapa cepat komunitas membangun tooling di sekitarnya.
