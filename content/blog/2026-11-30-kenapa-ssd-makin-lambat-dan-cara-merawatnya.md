---
title: "Kenapa SSD Makin Lambat dan Cara Merawatnya"
date: 2026-11-30
excerpt: SSD yang dulu terasa cepat bisa melambat setelah dipakai bertahun-tahun. Penyebabnya ada di cara sel NAND menyimpan data, dan sebagian besar bisa dicegah dengan kebiasaan sederhana.
tags: teknologi, ssd, hardware, tips, laptop
image: https://www.skynet-computer.hu/Images/Misc/ssd.png
---

SSD baru terasa seperti sulap. Laptop menyala dalam hitungan detik, aplikasi terbuka nyaris instan, dan file besar berpindah dengan cepat. Lalu dua atau tiga tahun berlalu, dan rasanya tidak secepat dulu. Booting sedikit lebih lama, salin file besar terasa tertahan, dan kadang ada jeda singkat yang dulu tidak ada. Ini bukan perasaanmu saja. SSD memang bisa melambat seiring pemakaian, dan penyebabnya bisa dijelaskan tanpa jargon yang berbelit.

## Sel NAND punya umur tulis

SSD menyimpan data di sel NAND flash. Setiap sel hanya bisa ditulis dan dihapus sekian kali sebelum mulai aus. Produsen mengukur daya tahan ini dengan TBW, total byte written, yang biasanya tercantum di spesifikasi. SSD 500 GB kelas konsumen umumnya punya TBW di kisaran 300 sampai 600 TB. Angka itu terdengar besar, dan memang besar untuk pemakaian normal. Menulis 50 GB per hari pun butuh belasan tahun untuk menghabiskan 300 TB. Tapi pemakaian berat seperti mengedit video 4K, menjalankan database, atau mengunduh dan menghapus file besar setiap hari bisa mempercepatnya.

Saat sel mulai aus, controller SSD harus bekerja lebih keras. Ia perlu memeriksa kondisi sel, memindahkan data ke sel yang lebih sehat, dan memperbaiki kesalahan baca dengan kode koreksi. Semua kerja tambahan ini memakan waktu, dan waktu itulah yang kamu rasakan sebagai lambat.

![SSD NVMe modern yang terpasang di slot M.2](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhfs0JBuL4cEj3H7SL6DR7iXl18gbWM1H2-AjBneeFZZQIWs3apgf7cMKUS4jDMJWx5-3UKDFGITxGUfdO4LpwE5lNJjzzDKgJ47a8twC0uIpIdXXNmN11KG7zW74YwMO4X3HUx2-c53Hs/w640-h426/NV1+NVMe+SSD+1.jpg)

## SSD yang hampir penuh jauh lebih lambat

Penyebab paling umum dan paling mudah diperbaiki adalah SSD yang hampir penuh. SSD butuh ruang kosong untuk bekerja. Saat kamu menulis data baru, controller tidak langsung menulis ke sel kosong begitu saja. Ia harus menghapus blok lama dulu, memindahkan data yang masih dipakai ke tempat lain, lalu menulis yang baru. Proses ini disebut garbage collection, dan ia butuh ruang kosong untuk bergerak.

Saat SSD terisi 90 persen ke atas, ruang gerak itu menyempit. Controller jadi sering menunggu, dan kecepatan tulis bisa jatuh drastis, kadang sampai secepat hard disk lama. Aturan praktis yang dipakai banyak teknisi adalah menyisakan 15 sampai 20 persen kapasitas tetap kosong. Untuk SSD 500 GB, itu berarti sekitar 75 sampai 100 GB yang jangan diisi.

Cek kondisi penyimpananmu sekarang. Kalau sudah di atas 85 persen, pindahkan file besar yang jarang dipakai, seperti arsip video atau installer lama, ke hard disk eksternal atau penyimpanan cloud. Efeknya sering terasa langsung setelah ruang kosong kembali tersedia.

## TRIM yang mati diam-diam

TRIM adalah perintah yang memberi tahu SSD blok mana yang sudah tidak dipakai lagi, supaya controller bisa membersihkannya saat senggang, bukan saat kamu sedang menulis data. Di Windows dan macOS modern, TRIM biasanya aktif secara default. Tapi ada beberapa situasi di mana ia tidak jalan. SSD yang dipasang lewat enclosure USB murah sering tidak meneruskan perintah TRIM. Begitu juga konfigurasi RAID tertentu dan sistem operasi lama.

Untuk memeriksa di Windows, buka Command Prompt sebagai administrator dan ketik:

```
fsutil behavior query DisableDeleteNotify
```

Kalau hasilnya 0, TRIM aktif. Kalau hasilnya 1, TRIM mati dan perlu diaktifkan. Di macOS, buka System Information, pilih NVMExpress atau SATA, dan cari baris TRIM Support. Kalau tertulis No padahal SSD-mu mendukungnya, aktifkan lewat perintah `sudo trimforce enable` di Terminal, lalu restart.

## Firmware dan suhu juga berperan

Produsen SSD merilis update firmware untuk memperbaiki bug dan meningkatkan kinerja. Update ini jarang sekali dibahas, padahal beberapa kasus SSD lambat ternyata selesai setelah firmware diperbarui. Cek aplikasi resmi dari produsen SSD-mu, misalnya Samsung Magician, Kingston SSD Manager, atau WD Dashboard, dan lihat apakah ada firmware baru.

Suhu juga sering diabaikan. SSD NVMe yang bekerja keras, misalnya saat menyalin file puluhan gigabyte, bisa menjadi panas sampai controller menurunkan kecepatan untuk melindungi diri. Ini disebut thermal throttling. Di laptop tipis, SSD yang terletak dekat prosesor lebih rentan. Kalau laptopmu terasa panas di bagian bawah saat transfer file besar, jeda sejenak atau pastikan ventilasi tidak tertutup. Untuk PC desktop, heatsink M.2 yang harganya tidak mahal bisa membantu.

## Kebiasaan yang memperpanjang umur SSD

Perawatan SSD sebenarnya tidak rumit, dan sebagian besar cukup dilakukan sekali lalu dibiarkan. Sisakan ruang kosong 15 sampai 20 persen. Pastikan TRIM aktif. Perbarui firmware saat ada versi baru. Hindari menulis dan menghapus file raksasa berulang kali kalau tidak perlu, misalnya jangan jadikan SSD sistem sebagai tempat unduhan sementara untuk file yang langsung dihapus lagi. Dan jangan jalankan defragmentasi pada SSD. Defrag dibuat untuk hard disk yang punya piringan berputar, dan di SSD ia hanya menambah tulisan yang tidak perlu tanpa manfaat apa pun. Windows sudah cukup pintar untuk tidak mendefrag SSD secara default, tapi jangan memaksanya secara manual.

SSD yang dirawat dengan cara ini umumnya bertahan melewati umur laptopnya sendiri. Kalau setelah semua langkah di atas kecepatan tetap jauh di bawah spesifikasi, saatnya memeriksa kesehatan SSD lewat aplikasi produsen atau alat seperti CrystalDiskInfo. Angka health di bawah 80 persen dan jumlah bad block yang terus bertambah adalah tanda untuk mulai memikirkan pengganti, sebelum data ikut jadi korban.
