---
title: "Cek Kesehatan Baterai Laptop Windows dengan Battery Report"
date: 2026-12-05
excerpt: Laptop yang dulu tahan lima jam sekarang dua jam? Windows punya laporan baterai bawaan untuk melihat kapasitas bateraimu sekarang dibanding saat masih baru.
tags: windows, laptop, baterai, tips, teknologi
image: https://smahospital.jp/content/uploads/2026/07/shutterstock_2480939543-1-560x372.jpg
---

Perasaan "baterai laptopku kok makin boros" itu sulit dibuktikan cuma dari ingatan. Dulu rasanya tahan lama, sekarang baru dipakai sebentar sudah minta colokan. Kabar baiknya, Windows menyimpan catatan kesehatan baterai dan kamu bisa membacanya sendiri tanpa aplikasi tambahan. Namanya battery report, dan cara membuatnya cuma satu perintah.

## Membuat laporannya

Buka Command Prompt atau Windows Terminal. Tidak perlu mode administrator untuk perintah ini. Lalu ketik:

```text
powercfg /batteryreport
```

Windows akan membuat file bernama `battery-report.html` dan menunjukkan lokasinya di layar, biasanya di folder pengguna kamu, misalnya `C:\Users\namamu\battery-report.html`. Buka file itu dengan browser. Isinya laporan lengkap soal baterai laptopmu, disusun dari catatan yang dikumpulkan Windows selama pemakaian.

Kalau perintah ini menghasilkan pesan error bahwa tidak ada baterai terdeteksi, kemungkinan kamu menjalankannya di PC desktop atau di dalam mesin virtual. Di laptop biasa, perintah ini hampir selalu berhasil.

## Dua angka yang paling penting

Di bagian atas laporan ada tabel Installed batteries. Di situ ada dua baris yang menentukan segalanya.

Design Capacity adalah kapasitas baterai saat masih baru dari pabrik, diukur dalam mWh. Full Charge Capacity adalah kapasitas maksimal yang bisa ditampung bateraimu sekarang saat diisi penuh. Baterai lithium memang kehilangan kapasitas seiring umur dan jumlah siklus pengisian, jadi angka kedua hampir selalu lebih kecil.

Kesehatan baterai tinggal dihitung dari perbandingan keduanya. Misalnya Design Capacity laptopmu 50.000 mWh dan Full Charge Capacity sekarang 38.000 mWh, berarti kesehatan baterainya 38.000 dibagi 50.000, yaitu 76 persen. Itu contoh hitungan, angka aslimu tentu berbeda. Sebagai patokan kasar, di atas 80 persen masih tergolong sehat untuk laptop yang sudah dipakai beberapa tahun. Di bawah 70 persen, penurunan daya tahan biasanya sudah sangat terasa dan mulai masuk akal untuk mempertimbangkan ganti baterai, apalagi kalau laptop sering dibawa keluar.

![Ilustrasi mengisi daya laptop](https://www.evgreat.com/wp-content/uploads/2026/08/01-featured-24.png)

## Membaca bagian lain laporan

Di bawah tabel utama ada beberapa bagian yang juga berguna. Recent usage menunjukkan riwayat pemakaian beberapa hari terakhir, termasuk kapan laptop memakai baterai dan kapan terhubung ke listrik. Battery usage memberi gambaran berapa lama baterai bertahan di tiap sesi.

Bagian Battery capacity history mencatat bagaimana Full Charge Capacity berubah dari waktu ke waktu. Dari sini kamu bisa melihat apakah penurunan kapasitasnya berjalan pelan dan wajar, atau tiba-tiba anjlok dalam waktu singkat. Penurunan mendadak yang besar dalam beberapa minggu bisa jadi tanda baterai mulai bermasalah, bukan sekadar menua.

Ada juga angka Cycle Count di sebagian laptop, yaitu berapa kali baterai sudah melewati siklus pengisian penuh. Tidak semua produsen melaporkan angka ini ke Windows, jadi kalau kolomnya kosong atau berisi tanda strip, itu bukan error.

Di bagian paling bawah laporan ada juga perkiraan daya tahan baterai berdasarkan pola pemakaianmu, lengkap dengan perbandingan antara kondisi saat baterai masih baru dan kondisi sekarang. Angka perkiraan ini bukan janji, karena daya tahan nyata sangat tergantung beban kerja, kecerahan layar, dan aplikasi yang berjalan. Tapi sebagai gambaran apakah penurunan yang kamu rasakan sejalan dengan data, bagian ini cukup jujur.

Satu kebiasaan kecil yang membantu: simpan laporan ini dan buat laporan baru beberapa bulan lagi, lalu bandingkan Full Charge Capacity-nya. Dengan dua titik data saja, kamu bisa melihat laju penurunan bateraimu sendiri, bukan menebak dari cerita orang lain. Kalau penurunannya stabil dan lambat, tidak ada yang perlu dikhawatirkan. Kalau dalam tiga bulan kapasitasnya jatuh jauh, itu sinyal untuk mulai menabung buat baterai pengganti sebelum laptop benar-benar tidak bisa lepas dari colokan.

## Kapan harus ganti, kapan cukup dirawat

Angka kesehatan bukan satu-satunya penentu. Kalau baterai mulai menggembung sampai casing laptop terangkat atau touchpad terasa menonjol, berhenti memakai laptop itu dan bawa ke tempat servis. Baterai yang menggembung adalah masalah keamanan, bukan sekadar masalah daya tahan, dan tidak ada pengaturan yang bisa memperbaikinya.

Untuk perawatan sehari-hari, dua hal sederhana cukup membantu. Hindari membiarkan baterai kosong total dalam waktu lama, dan kalau laptopmu punya fitur pembatas pengisian di aplikasi bawaan produsen, misalnya berhenti mengisi di 80 persen untuk pemakaian yang selalu terhubung listrik, fitur itu layak diaktifkan.

Satu mitos yang boleh ditinggalkan: mengosongkan baterai sampai 0 persen demi kalibrasi secara rutin. Baterai lithium modern tidak butuh perlakuan itu, dan pengosongan penuh berulang justru menambah keausan.

Jadi sebelum menyalahkan Windows atau menginstal aplikasi penghemat baterai, jalankan dulu `powercfg /batteryreport` dan lihat angkanya. Lima menit, dan kamu tahu persis apakah masalahnya ada di baterai yang memang sudah menua, atau di hal lain yang masih bisa diperbaiki.
