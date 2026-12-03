---
title: "Laptop Lemot Setelah Update Windows? Ini Penyebabnya"
date: 2026-12-03
excerpt: Laptop terasa lemot setelah update Windows bukan kebetulan. Biasanya update masih berjalan di latar, driver belum cocok, atau disk penuh. Ini cara mengecek dan memperbaikinya.
tags: windows, laptop, tips, troubleshooting
image: https://scanditek.dk/wp-content/uploads/yootheme/cache/d7/d77c65e7.webp
---

Update Windows selesai, laptop restart, lalu semuanya terasa lambat. Aplikasi lama dibuka, kursor kadang tersendat, kipas berisik padahal tidak ada program berat yang jalan. Kejadian ini umum sekali, dan kabar baiknya kebanyakan penyebabnya bisa dicek sendiri tanpa bawa ke tukang servis.

Sebelum panik, beri laptop waktu dulu. Beberapa jam pertama setelah update besar, Windows masih menyelesaikan pekerjaan di latar. Kalau setelah satu atau dua hari masih lemot, barulah ada yang perlu diperbaiki.

## Update masih bekerja di latar

Alasan paling sering adalah yang paling sederhana: update belum benar-benar selesai. Windows Update bisa terus mengunduh atau memasang komponen setelah restart pertama. Ditambah lagi, Windows melakukan pengindeksan ulang file supaya pencarian tetap cepat, dan proses ini memakan CPU dan disk cukup besar.

Cara mengeceknya gampang. Buka Settings, lalu Windows Update, dan lihat apakah ada tulisan update sedang diunduh atau menunggu restart. Di saat yang sama, buka Task Manager dengan Ctrl + Shift + Esc dan lihat tab Processes. Kalau proses bernama Windows Update, TiWorker, atau Search Indexer memakan CPU dan disk tinggi, biarkan saja dulu. Colok charger, sambungkan ke WiFi, dan tunggu sampai proses itu selesai sendiri.

![Laptop menampilkan layar update Windows di angka 27 persen](https://mobilecurated.com/wp-content/uploads/2025/04/clint-patterson-ygpxcyps8h4-unsplash-065345-full.webp)

## Driver lama yang belum cocok dengan update

Update Windows kadang membawa perubahan yang membuat driver lama bermasalah, terutama driver grafis dan driver chipset. Gejalanya khas: tampilan patah-patah saat scroll, video tersendat, atau laptop panas tanpa sebab yang jelas.

Periksa lewat Device Manager. Cari perangkat yang bertanda seru kuning. Kalau ada, klik kanan lalu Update driver. Untuk driver grafis, lebih aman unduh langsung dari situs produsennya, NVIDIA, AMD, atau Intel, daripada mengandalkan Windows Update saja. Produsen biasanya merilis driver yang sudah diuji dengan update Windows terbaru dalam hitungan hari setelah update itu keluar.

## Disk yang tiba-tiba penuh

Update besar menyimpan salinan sistem lama supaya bisa rollback kalau ada masalah. Folder Windows.old ini bisa berukuran puluhan GB, dan kalau disk sudah mepet, Windows akan melambat karena tidak punya ruang untuk file sementara dan virtual memory.

Cek di Settings, System, Storage. Kalau ruang kosong tinggal sedikit, bersihkan lewat Disk Cleanup. Pilih "Clean up system files", centang "Previous Windows installation(s)" dan "Temporary Windows installation files", lalu jalankan. Folder Windows.old juga terhapus otomatis setelah 10 hari, jadi kalau tidak terburu-buru, menunggu juga bisa. Tapi kalau disk sudah di bawah 10 persen kapasitas kosong, bersihkan sekarang.

## Aplikasi startup yang ikut bertambah

Beberapa update mengaktifkan kembali aplikasi bawaan atau menambahkan layanan baru yang jalan saat startup. Hasilnya, waktu booting memanjang dan RAM terpakai sebelum kamu membuka apa pun.

Buka Task Manager, tab Startup apps, dan lihat kolom Startup impact. Nonaktifkan aplikasi yang berdampak High tapi tidak kamu butuhkan setiap hari, misalnya aplikasi chat atau launcher game. Jangan nonaktifkan yang tidak kamu kenali, apalagi yang berhubungan dengan audio atau keamanan. Kalau ragu, biarkan menyala dan cari namanya dulu.

## File sistem yang rusak saat update

Kadang update terganggu, misalnya laptop mati mendadak saat instalasi, dan sebagian file sistem jadi rusak. Gejalanya bisa macam-macam: aplikasi crash tanpa pola, menu Start lambat, atau fitur Windows tertentu tidak merespons.

Windows punya alat perbaikan bawaan untuk ini. Buka Command Prompt sebagai administrator, lalu jalankan dua perintah ini satu per satu:

```
sfc /scannow
DISM /Online /Cleanup-Image /RestoreHealth
```

Perintah pertama memindai dan memperbaiki file sistem yang rusak. Perintah kedua memperbaiki komponen yang dipakai perintah pertama. Keduanya butuh waktu beberapa menit dan koneksi internet untuk DISM. Setelah selesai, restart laptop dan rasakan bedanya.

## Kapan harus curiga ke hardware

Kalau semua langkah di atas sudah dicoba dan laptop tetap lemot berminggu-minggu, ada kemungkinan masalahnya bukan di update sama sekali. Cek kesehatan disk lewat aplikasi dari produsen SSD atau lewat perintah `wmic diskdrive get status` di Command Prompt. Status "OK" berarti disk sehat. Kalau suhu CPU tinggi terus, mungkin pasta thermal sudah kering atau kipas penuh debu, dan itu butuh dibersihkan secara fisik.

Yang penting, jangan buru-buru install ulang Windows sebagai langkah pertama. Install ulang memang menyelesaikan hampir semua masalah software, tapi dia juga menghapus semua aplikasi dan pengaturan. Coba dulu urutan yang murah: tunggu proses latar selesai, perbarui driver, bersihkan disk, rapikan startup, lalu perbaiki file sistem. Sembilan dari sepuluh kasus lemot setelah update selesai di salah satu langkah itu, tanpa perlu install ulang.
