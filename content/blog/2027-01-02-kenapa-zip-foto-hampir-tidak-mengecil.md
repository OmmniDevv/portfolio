---
title: Kenapa ZIP Foto Hampir Tidak Mengecil?
date: 2027-01-02
excerpt: Folder berisi foto JPEG di-zip, ukurannya nyaris sama. Itu bukan error. Begini cara kerja kompresi ZIP dan kenapa foto memang sudah padat sejak awal.
tags: teknologi, file, kompresi, tips
image: https://storage.ghost.io/c/c7/8e/c78e4b36-4930-4765-917f-f40bc2da20ee/content/images/size/w900/2024/12/How-to-Password-Protect-a-Zip-File.webp
---

Kamu mengumpulkan puluhan foto ke satu folder, mengklik kanan, memilih kompres jadi ZIP, lalu menunggu. Hasilnya mengecewakan: folder 48 MB berubah jadi arsip 47 MB. Rasanya seperti kompresinya tidak bekerja.

Sebenarnya ia bekerja persis seperti yang dirancang. Yang jadi masalah adalah ekspektasi kita. ZIP dan JPEG mengompresi dengan cara yang sangat berbeda, dan foto JPEG sudah diperas habis sebelum ZIP menyentuhnya.

## ZIP mencari pengulangan, lalu mencatatnya singkat

ZIP memakai algoritma DEFLATE, gabungan dari LZ77 dan Huffman coding. Ide dasarnya sederhana: cari pola byte yang berulang, lalu ganti pengulangan itu dengan catatan pendek yang berbunyi kurang lebih "salin sekian byte dari posisi sekian sebelumnya".

Cara ini ampuh untuk teks, dokumen, kode sumber, dan file log. Kata yang sama muncul ribuan kali, spasi dan struktur berulang di mana-mana, jadi banyak yang bisa diganti catatan singkat. File teks bisa menyusut jadi sepersepuluh ukuran aslinya, itu hal biasa.

Syaratnya satu: datanya harus punya pengulangan yang bisa dikenali. Kalau isinya acak, tidak ada pola untuk dicatat, dan hasil kompresi nyaris sama besar, kadang malah sedikit lebih besar karena ada overhead header arsip.

## Foto JPEG sudah dikompresi duluan, dengan cara membuang

JPEG adalah format kompresi lossy, artinya sebagian data gambar sengaja dibuang permanen saat foto disimpan. Detail halus yang mata manusia sulit membedakan, terutama di area warna yang mirip, disederhanakan atau dihilangkan. Setelah itu, sisa datanya masih dikompresi lagi dengan Huffman coding di dalam file JPEG itu sendiri.

Hasil akhirnya adalah aliran byte yang padat dan tampak acak. Pola berulang yang dicari DEFLATE sudah hampir tidak ada, karena JPEG sudah memerasnya lebih dulu. ZIP datang belakangan dan tidak menemukan apa-apa untuk dikerjakan.

Hal yang sama berlaku untuk format yang sudah terkompresi lainnya. MP3, MP4, PNG, dan PDF modern umumnya juga nyaris tidak menyusut di dalam ZIP. Sebaliknya file mentah seperti BMP, WAV, atau teks polos bisa menyusut jauh karena datanya masih penuh pengulangan.

![Ikon folder file di komputer](https://cdn-icons-png.flaticon.com/512/8046/8046641.png)

## Jadi ZIP untuk foto itu gunanya apa

Untuk mengecilkan ukuran, hampir tidak ada gunanya. Tapi ZIP tetap berguna sebagai wadah. Banyak file menjadi satu file, struktur folder ikut terbawa, dan penerima cukup mengunduh sekali. Untuk kirim tugas, backup, atau lampiran email, kemudahan itu sering lebih penting daripada selisih ukuran.

Ada juga nilai tambahnya: arsip ZIP menyimpan checksum untuk tiap file, jadi kerusakan saat transfer bisa terdeteksi saat file diekstrak. Itu fitur kecil yang terasa gunanya justru saat dibutuhkan.

## Kalau tujuannya memang mengecilkan foto

Kalau yang kamu kejar adalah ukuran, alatnya bukan ZIP, melainkan kompresor gambar. Ada tiga tuas yang bisa dimainkan, dan masing-masing punya harga.

Turunkan resolusi. Foto 4000 piksel yang hanya akan ditampilkan di layar HP tidak butuh sebesar itu. Mengecilkan dimensi adalah cara paling efektif memangkas ukuran, dengan konsekuensi detail untuk cetak besar ikut hilang.

Turunkan kualitas JPEG. Menyimpan ulang dengan kualitas lebih rendah membuang lebih banyak detail. Di kisaran menengah, penurunan ukuran terasa besar sementara perbedaan visualnya kecil, tapi jangan simpan ulang berkali-kali karena kerusakannya menumpuk tiap generasi.

Ganti format. WebP dan AVIF umumnya menghasilkan file lebih kecil daripada JPEG pada kualitas visual yang setara. Untuk foto yang akan diunggah ke web, ini pilihan yang masuk akal, selama platform tujuan mendukungnya.

Kamu bisa membuktikan sendiri dalam semenit. Ambil satu file teks besar dan satu foto JPEG dengan ukuran mirip, lalu zip keduanya secara terpisah dan bandingkan hasilnya. Teksnya akan menyusut jauh, fotonya hampir tidak bergerak. Perbedaan itu bukan karena salah satu file lebih penting, melainkan karena teks penuh pengulangan yang bisa dicatat singkat, sedangkan foto sudah padat dan acak di mata algoritma kompresi lossless seperti DEFLATE.

Satu hal yang sebaiknya dihindari: mengompresi foto yang sudah terkompresi dengan harapan besar, lalu kecewa. Sekarang kamu tahu kenapa. ZIP tidak gagal, ia hanya datang setelah pekerjaan selesai dilakukan JPEG. Pakai ZIP untuk membungkus, pakai kompresor gambar untuk mengecilkan, dan masing-masing akan terasa bekerja sebagaimana mestinya.
