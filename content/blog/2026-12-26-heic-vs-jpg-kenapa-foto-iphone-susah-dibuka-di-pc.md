---
title: "HEIC vs JPG: Kenapa Foto iPhone Susah Dibuka di PC"
date: 2026-12-26
excerpt: Foto iPhone berformat HEIC ukurannya kecil tapi sering gagal dibuka di Windows dan Android lama. Ini penyebabnya dan cara mengubahnya jadi JPG biasa.
tags: heic, jpg, iphone, foto, tips
image: https://cdn.lifehacker.ru/wp-content/uploads/2014/07/through-the-iphone-07.jpg
---

Kamu menerima kiriman foto dari teman yang pakai iPhone, lalu file-nya bernama IMG_2041.HEIC dan Windows bilang format ini tidak didukung. Di HP Android lama kejadiannya mirip, galeri menampilkan ikon rusak atau file-nya tidak muncul sama sekali. Padahal di iPhone pengirim, foto itu terbuka normal seperti foto biasa.

Penyebabnya bukan file rusak. Sejak iOS 11, iPhone menyimpan foto dalam format HEIC secara default, bukan JPG. HEIC adalah wadah HEIF yang memakai kompresi HEVC, teknologi yang sama dengan video H.265. Hasilnya, foto dengan kualitas setara bisa berukuran jauh lebih kecil daripada JPG, sering kali sekitar separuhnya. Buat penyimpanan HP yang cepat penuh, itu keuntungan besar. Buat kompatibilitas, itu sumber masalah.

## Kenapa perangkat lain sering gagal membukanya

JPG itu format tua yang didukung semua perangkat sejak puluhan tahun lalu. HEIC jauh lebih muda, dan dukungannya tidak merata. Windows 10 dan 11 tidak selalu bisa membukanya bawaan, kadang kamu diarahkan memasang ekstensi HEIF dan HEVC dari Microsoft Store, dan ekstensi HEVC-nya sendiri bisa berbayar karena urusan lisensi paten. Android versi baru umumnya sudah mendukung HEIC, tapi aplikasi galeri pihak ketiga dan HP lama belum tentu. Situs web juga banyak yang menolak unggahan HEIC, jadi formulir pendaftaran atau lampiran email bisa gagal hanya karena format ini.

Ada satu hal lagi yang bikin bingung. HEIC bisa menyimpan lebih dari sekadar satu gambar diam, misalnya rangkaian foto Live Photo, peta kedalaman untuk mode potret, dan versi HDR. Saat dikonversi ke JPG, data tambahan itu hilang dan yang tersisa gambar datanya saja. Untuk kebanyakan keperluan itu tidak masalah, tapi jangan heran kalau hasil konversi tidak bisa lagi diedit blur latarnya seperti di iPhone.

![Memotret pemandangan memakai kamera iPhone](https://blog.phowd.com/wp-content/uploads/2017/10/Iphone-Photography-Hand-Mobile-Phone-Photo-Camera.jpg)

## Cara mengubahnya jadi JPG

Kalau kamu pemilik iPhone-nya dan sering berbagi foto ke pengguna Windows atau Android, cara paling bersih adalah mengubah pengaturan kamera. Buka Pengaturan, masuk ke Kamera, lalu Format, dan pilih "Paling Kompatibel". Sesudah itu foto baru akan disimpan sebagai JPG. Konsekuensinya ukuran file membesar dan beberapa fitur seperti video 4K 60 fps atau mode sinematik bisa terbatas, jadi pertimbangkan dulu kalau penyimpanan kamu sempit.

Ada pengaturan tengah yang sering luput. Di Pengaturan, bagian Foto, ada opsi transfer ke Mac atau PC. Pilih "Otomatis" supaya saat foto disalin lewat kabel ke komputer, iPhone mengonversinya ke JPG di perjalanan. File asli di HP tetap HEIC yang hemat ruang, yang sampai di PC sudah JPG. Ini pilihan yang enak kalau kamu jarang berbagi lewat chat tapi sering memindahkan foto ke laptop.

Kalau file HEIC-nya sudah terlanjur ada di tangan kamu, konversi satuan bisa dilakukan tanpa aplikasi tambahan di beberapa tempat. Di Windows, setelah ekstensi HEIF terpasang, aplikasi Foto bisa membuka lalu menyimpan ulang sebagai JPG. Di macOS, aplikasi Preview bisa mengekspor HEIC ke JPG langsung. Pengguna Linux bisa memakai libheif, yang menyediakan perintah `heif-convert`:

```bash
heif-convert IMG_2041.HEIC IMG_2041.jpg
```

Untuk banyak file sekaligus, ImageMagick yang sudah mendukung HEIC bisa mengonversi satu folder:

```bash
magick mogrify -format jpg *.HEIC
```

Situs konverter online juga banyak, tapi pikirkan dulu sebelum mengunggah foto pribadi ke server orang. Foto KTP, dokumen, atau foto keluarga sebaiknya dikonversi di perangkat sendiri. Selain soal privasi, konverter gratis sering membatasi jumlah file dan menurunkan kualitas hasil tanpa memberi tahu. Untuk satu dua foto pemandangan mungkin tidak terasa, tapi untuk foto yang mau dicetak, penurunan kualitas itu kelihatan.

Satu catatan soal kualitas saat konversi. JPG adalah format lossy, jadi setiap kali menyimpan ulang, sedikit detail hilang. Mengonversi HEIC ke JPG satu kali dengan kualitas tinggi hasilnya praktis tidak bisa dibedakan dari aslinya. Yang merusak adalah mengonversi berulang-ulang, misalnya JPG hasil konversi diedit lalu disimpan lagi berkali-kali. Simpan file HEIC aslinya sebagai arsip, dan perlakukan JPG sebagai salinan untuk dibagikan.

## Jadi, mana yang lebih baik

Untuk arsip pribadi di ekosistem Apple, HEIC menang soal ukuran dan fitur. Untuk berbagi ke siapa saja, JPG menang soal kepastian terbuka di mana pun. Aturan praktisnya sederhana: simpan asli dalam HEIC kalau ruang penyimpanan penting, tapi kirim dan unggah dalam JPG. Dan kalau kamu yang menerima file HEIC dari teman, sekarang kamu tahu itu bukan file rusak, hanya format yang belum didukung perangkatmu.
