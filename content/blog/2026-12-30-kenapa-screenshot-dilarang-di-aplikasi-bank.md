---
title: Kenapa Screenshot Dilarang di Aplikasi Bank
date: 2026-12-30
excerpt: Tombol screenshot ditekan, aplikasi bank menolak. Penolakan itu disengaja untuk melindungi saldo, PIN, dan data pribadi dari aplikasi jahat pengintai layar.
tags: keamanan, android, tips, mobile-banking
image: https://securityjournaluk.com/wp-content/uploads/2025/02/shutterstock_1243497631-2-1-1.jpg.webp
---

Kamu baru saja transfer, ingin menyimpan bukti untuk dikirim ke teman. Tombol power dan volume ditekan bersamaan, tapi yang muncul justru pesan bahwa screenshot tidak diizinkan. Menyebalkan, memang. Tapi penolakan itu bukan bug, dan bukan pula bank yang pelit. Itu fitur keamanan yang bekerja persis seperti dirancang.

## Layar adalah data, dan data bisa dicuri

Banyak orang menganggap screenshot cuma gambar. Padahal bagi aplikasi jahat, isi layar adalah tambang informasi. Saldo, nomor rekening, nama lengkap, riwayat transaksi, sampai kode OTP yang muncul sebagai notifikasi, semuanya terbaca dari gambar layar.

Android punya izin khusus untuk merekam layar dan membaca isi layar lewat layanan aksesibilitas. Izin ini sebenarnya dibuat untuk membantu pengguna disabilitas, tapi sering disalahgunakan malware. Sekali aplikasi jahat dapat izin itu, dia bisa mengintai apa pun yang tampil, termasuk saat kamu membuka aplikasi bank dan mengetik PIN.

Di sinilah penolakan screenshot berperan. Sistem operasi diberi tahu bahwa jendela aplikasi ini bersifat rahasia. Hasilnya, screenshot ditolak, perekaman layar menampilkan area hitam, dan tampilan aplikasi di daftar aplikasi terakhir biasanya diburamkan atau dikosongkan.

## Cara teknisnya, secara sederhana

Di Android, pengembang menandai jendela aplikasinya dengan sebuah flag bernama FLAG_SECURE. Satu baris penanda itu cukup untuk membuat sistem menolak tangkapan layar dari jendela tersebut. Di iOS caranya sedikit berbeda, karena tidak ada flag yang sama persis, jadi pengembang biasanya menyembunyikan isi layar saat aplikasi pindah ke latar belakang dan mendeteksi saat perekaman layar berjalan.

![Ilustrasi keamanan transaksi mobile banking di smartphone](https://seyahafm.com/wp-content/uploads/2026/08/ezgif-893456210e0a609d-600x403.jpg)

Perlu dicatat, perlindungan ini hanya menutup jalur digital. Dia tidak bisa menghentikan orang yang memotret layarmu dengan HP lain. Makanya bank tetap mengingatkan untuk tidak membuka aplikasi keuangan di tempat ramai dengan orang asing berdiri terlalu dekat di belakangmu.

## Lalu bukti transfer bagaimana

Hampir semua aplikasi bank dan dompet digital menyediakan tombol bagikan atau unduh bukti di halaman riwayat transaksi. Bukti resmi itu justru lebih baik daripada screenshot, karena formatnya rapi, ada nomor referensinya, dan tidak ikut menampilkan saldo atau data lain yang tidak perlu diketahui penerima.

Kalau tombol bagikan tidak ketemu, cari transaksinya di riwayat, buka detailnya, biasanya ada ikon bagikan di pojok. Dari sana kamu bisa kirim sebagai gambar atau PDF ke WhatsApp dan email.

## Bukan cuma aplikasi bank

Kalau kamu perhatikan, aplikasi lain juga memakai perlindungan yang sama. Pengelola kata sandi menolak screenshot saat menampilkan sandi yang tersimpan. Aplikasi autentikator menyembunyikan kode enam digitnya dari tangkapan layar. Sebagian aplikasi pesan dengan mode rahasia juga melakukannya, dan mode samaran di beberapa browser mengosongkan tampilan di daftar aplikasi terakhir.

Pola pikirnya sama di semua tempat itu: ada informasi yang cukup sensitif sehingga tidak boleh meninggalkan layar dalam bentuk gambar, kecuali lewat jalur resmi yang disediakan aplikasi. Sekali gambar itu tersimpan di galeri, dia bisa ikut terunggah ke penyimpanan awan, terkirim ke orang yang salah, atau terbaca aplikasi lain yang punya izin akses foto. Perlindungan layar memutus rantai itu dari awal.

## Kebiasaan kecil yang membantu

Selain mengandalkan perlindungan aplikasi, ada beberapa kebiasaan yang mengurangi risiko. Jangan pernah membagikan tangkapan layar yang memuat kode OTP, PIN, atau kata sandi, kepada siapa pun yang mengaku dari bank sekalipun. Periksa daftar aplikasi yang punya izin aksesibilitas di pengaturan HP, dan cabut izin untuk aplikasi yang tidak kamu kenali. Terakhir, unduh aplikasi keuangan hanya dari toko aplikasi resmi, lalu periksa nama pengembangnya sebelum memasang.

## Tanda yang perlu diwaspadai

Ada satu hal yang layak diingat. Kalau aplikasi bank yang biasanya menolak screenshot tiba-tiba mengizinkannya, jangan langsung senang. Bisa jadi kamu sedang membuka aplikasi palsu yang meniru tampilan bankmu. Aplikasi tiruan tidak akan repot-repot memasang perlindungan layar, karena tujuan mereka justru mencuri data yang kamu ketik.

Jadi lain kali screenshot ditolak, anggap itu tanda aplikasinya serius menjaga uangmu. Repotnya cuma beberapa detik mencari tombol bagikan. Bandingkan dengan repotnya mengurus rekening yang dibobol karena layar bocor ke aplikasi yang salah.
