---
title: Kenapa DNS Bisa Bikin Internet Terasa Lemot
date: 2026-12-15
excerpt: DNS menerjemahkan nama situs menjadi alamat IP sebelum halaman dimuat. Kalau server DNS lambat, internet terasa lemot walau kecepatan paketmu kencang.
tags: dns, internet, jaringan, tips, teknologi
image: https://brasilcloud.com.br/wp-content/uploads/2022/11/263429-entenda-o-que-e-e-como-funciona-o-servico-de-dns-gratuito-768x440.jpg
---

Kamu pernah merasa internet lemot padahal hasil speed test menunjukkan angka yang bagus? Halaman web lama sekali mulai terbuka, tapi begitu terbuka, isinya mengalir cepat. Pola seperti itu sering bukan soal bandwidth. Tersangkanya adalah DNS, langkah kecil di awal yang menentukan berapa lama browser menunggu sebelum koneksi ke situs tujuan bahkan dimulai.

DNS adalah singkatan dari Domain Name System. Tugasnya menerjemahkan nama yang mudah diingat manusia, misalnya nama sebuah situs, menjadi alamat IP yang dimengerti komputer. Browser tidak bisa menghubungi nama. Ia butuh alamat angka. Jadi setiap kali kamu membuka situs baru, perangkatmu bertanya dulu ke server DNS: alamat IP untuk nama ini apa? Jawabannya datang, baru koneksi dibuka.

## Kenapa langkah sekecil itu bisa terasa

Satu halaman web modern jarang hanya mengambil data dari satu alamat. Ada domain untuk halaman utamanya, domain lain untuk gambar, font, skrip, dan iklan. Setiap domain baru berarti pertanyaan DNS baru. Kalau satu pertanyaan butuh waktu lama karena server DNS-nya jauh atau sedang sibuk, halaman terasa menggantung di awal, padahal setelah semua alamat ketemu, unduhannya sendiri cepat.

Untungnya hasil terjemahan itu disimpan sementara dalam cache, baik di browser, sistem operasi, maupun router. Setiap jawaban DNS punya masa berlaku yang disebut TTL. Selama masa itu belum habis, perangkat memakai jawaban lama tanpa bertanya lagi. Itu sebabnya kunjungan kedua ke situs yang sama biasanya terasa lebih sigap daripada kunjungan pertama setelah perangkat baru dinyalakan.

![Ilustrasi laptop yang bertanya ke server DNS sebelum terhubung ke server situs tujuan](https://www.testdebit.fr/_data/news/436/main.jpg)

Masalah muncul kalau server DNS bawaan dari penyedia internetmu lambat merespons atau kadang tidak menjawab sama sekali. Browser akan menunggu, mencoba lagi, dan selama itu tab terlihat kosong. Di HP, gejalanya mirip: aplikasi lama sekali memuat daftar isi, tapi video yang sudah mulai diputar berjalan lancar. Yang lambat adalah pintu masuknya, bukan jalannya.

## Cara memeriksa dan menggantinya

Kamu bisa menguji kecepatan jawaban DNS dari terminal. Perintah berikut menanyakan alamat sebuah domain dan menunjukkan berapa lama jawabannya datang.

```bash
dig contoh-situs.com
# perhatikan baris: Query time: xx msec

nslookup contoh-situs.com
```

Jalankan beberapa kali untuk domain yang berbeda. Kalau waktu query sering berada di angka ratusan milidetik atau permintaannya gagal, itu tanda server DNS yang kamu pakai kurang sehat. Bandingkan dengan menanyakan langsung ke resolver publik yang dikenal, misalnya dengan menambahkan alamat servernya di akhir perintah `dig`.

Kalau hasilnya memang jauh lebih cepat, kamu bisa mengganti DNS di pengaturan Wi-Fi HP atau laptop. Resolver publik yang umum dipakai antara lain 1.1.1.1 dari Cloudflare dan 8.8.8.8 dari Google. Di Android versi baru ada juga pengaturan Private DNS yang memakai enkripsi, sehingga pertanyaan DNS-mu tidak mudah dibaca pihak lain di jaringan yang sama. Fitur itu berguna terutama saat kamu memakai Wi-Fi publik di kafe atau bandara.

Ada hal yang perlu diluruskan supaya tidak salah berharap. Mengganti DNS tidak menambah kecepatan unduh. File besar tetap diunduh dengan kecepatan paketmu. Yang membaik adalah waktu tunggu di awal saat membuka banyak situs dan aplikasi. Buat pemakaian sehari-hari yang isinya berpindah-pindah halaman, perbaikan kecil di awal itu justru yang paling terasa.

## Kapan DNS bukan biangnya

Kalau semua situs lambat dari awal sampai akhir, termasuk unduhan file dan streaming, masalahnya kemungkinan bukan DNS. Bisa jadi sinyal Wi-Fi lemah, router kepanasan, atau jaringan penyedia sedang padat di jam sibuk. DNS juga tidak akan menolong kalau situs tujuannya sendiri yang sedang bermasalah.

Catat juga pengaturan lamamu sebelum mengganti apa pun, supaya kamu bisa kembali dengan mudah kalau hasilnya ternyata tidak lebih baik di jaringanmu. Resolver yang cepat di kota lain belum tentu paling cepat di tempatmu, jadi ukuran yang dipakai tetap pengalamanmu sendiri setelah dicoba beberapa hari, bukan klaim di halaman promosi penyedianya.

Jadi sebelum menyalahkan paket internet atau buru-buru upgrade, cek dulu bagian yang sering dilupakan ini. Satu pertanyaan kecil yang dijawab lambat bisa membuat seluruh internet terasa berat, dan memperbaikinya kadang cukup dengan mengganti dua baris angka di pengaturan jaringanmu.
