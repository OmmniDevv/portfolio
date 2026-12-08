---
title: Embedding: Cara AI Mengubah Teks Jadi Angka
date: 2026-12-08
excerpt: Embedding mengubah teks menjadi deretan angka sehingga komputer bisa membandingkan makna, bukan cuma huruf. Ini cara kerjanya dan contoh hitungannya.
tags: ai, embedding, pencarian, tutorial
image: https://archimindai.icu/images/abstract_neural_network.jpg
---

Cari kata "kucing" di dokumen yang isinya "hewan peliharaan berkaki empat yang suka mengeong", dan pencarian kata biasa akan bilang tidak ketemu. Padahal buat manusia dua teks itu jelas berhubungan. Embedding adalah trik yang membuat komputer bisa menangkap hubungan semacam itu. Caranya, teks diubah menjadi deretan angka, lalu kedekatan makna diukur dari kedekatan angka-angkanya.

Kedengarannya abstrak, tapi ide dasarnya sederhana. Bayangkan tiap teks dipetakan jadi satu titik di ruang berdimensi banyak. Teks yang maknanya mirip akan mendarat berdekatan, teks yang tidak berhubungan akan berjauhan. Deretan angka yang menjadi koordinat titik itulah yang disebut embedding, atau vektor embedding.

## Dari kata ke koordinat

Model embedding dilatih membaca teks dalam jumlah besar. Selama pelatihan, model belajar pola sederhana: kata dan kalimat yang sering muncul dalam konteks mirip cenderung bermakna mirip. "Kucing" dan "anjing" sama-sama muncul di kalimat soal hewan peliharaan, makanan hewan, dan dokter hewan. "Kucing" dan "truk" hampir tidak pernah berbagi konteks. Hasil belajar itu disimpan sebagai angka. Tiap teks yang masuk diubah jadi vektor berisi ratusan sampai ribuan angka, tergantung modelnya.

Kamu tidak perlu tahu arti tiap angka satu per satu. Angka ke-17 bukan berarti "tingkat kelucuan" dan angka ke-203 bukan berarti "jumlah kaki". Maknanya tersebar di seluruh vektor. Yang bisa dibaca manusia hanyalah jarak antarvektor.

![Titik-titik data yang tersebar pada grafik, mirip cara teks dipetakan sebagai titik di ruang angka](https://www.scichart.com/wp-content/uploads/2025/01/Scatter-Chart-1.png?v=1)

## Mengukur kemiripan dengan cosine similarity

Cara paling umum membandingkan dua vektor adalah cosine similarity. Rumusnya mengukur sudut antara dua vektor. Hasilnya mendekati 1 kalau arahnya sama, mendekati 0 kalau tidak berhubungan, dan negatif kalau berlawanan arah. Contoh kecil di Python, memakai vektor tiga dimensi buatan supaya gampang diikuti:

```python
import math

def cosine(a, b):
    dot = sum(x * y for x, y in zip(a, b))
    panjang_a = math.sqrt(sum(x * x for x in a))
    panjang_b = math.sqrt(sum(y * y for y in b))
    return dot / (panjang_a * panjang_b)

# Angka contoh buatan, bukan keluaran model asli
kucing = [0.9, 0.8, 0.1]
anjing = [0.85, 0.75, 0.15]
mobil = [0.1, 0.2, 0.95]

print(round(cosine(kucing, anjing), 3))  # 0.999
print(round(cosine(kucing, mobil), 3))   # 0.293
```

Di aplikasi nyata, vektornya tidak dibuat manual seperti itu. Kamu memanggil model embedding, misalnya lewat API atau library lokal, lalu menyimpan vektor hasilnya di database khusus vektor atau kolom vektor di database biasa. Saat pengguna mencari sesuatu, pertanyaan pengguna diubah jadi vektor dengan model yang sama, lalu sistem mengambil dokumen yang vektornya paling dekat.

## Dipakai di mana saja

Pencarian semantik adalah pemakaian yang paling terasa. Toko online bisa menampilkan "sepatu buat lari pagi" saat kamu mengetik "sneakers jogging", walau tidak ada kata yang sama persis. Mesin pencari dokumen internal kantor juga terbantu, karena karyawan jarang mengingat kata persis yang dipakai penulis dokumen.

Embedding juga jadi fondasi RAG, pola yang membuat chatbot menjawab berdasarkan dokumenmu sendiri. Dokumen dipotong jadi bagian-bagian kecil, tiap potongan diubah jadi vektor dan disimpan. Saat ada pertanyaan, sistem mencari potongan yang paling relevan, lalu potongan itu diserahkan ke model bahasa sebagai bahan jawaban. Tanpa embedding, chatbot harus membaca seluruh dokumen tiap kali ditanya, yang lambat dan mahal.

Di luar teks, ide yang sama dipakai untuk gambar dan suara. Foto yang mirip secara visual akan berdekatan di ruang vektor, makanya aplikasi galeri bisa mengelompokkan foto pantai tanpa kamu memberi label satu per satu.

## Batas yang perlu diingat

Embedding bukan pemahaman. Dua kalimat yang kata-katanya mirip tapi maknanya berlawanan, misalnya "obat ini aman untuk anak" dan "obat ini tidak aman untuk anak", bisa menghasilkan vektor yang berdekatan karena hampir semua katanya sama. Sistem yang hanya mengandalkan kedekatan vektor bisa mengambil dokumen yang salah dengan penuh percaya diri.

Ada juga soal konsistensi model. Vektor dari model A tidak bisa dibandingkan dengan vektor dari model B, karena ruang angkanya berbeda. Kalau kamu ganti model embedding, semua dokumen lama harus dihitung ulang. Ini biaya yang sering dilupakan saat merancang sistem pencarian.

Terakhir, kualitas hasil sangat tergantung cara dokumen dipotong. Potongan yang terlalu panjang mencampur banyak topik jadi satu titik yang kabur. Potongan yang terlalu pendek kehilangan konteks. Tidak ada ukuran yang selalu benar, jadi bagian ini biasanya perlu dicoba dengan data aslimu sendiri.

Kalau diringkas, embedding adalah cara mengubah makna jadi geometri. Sekali teks jadi titik di ruang angka, pertanyaan "mana yang paling mirip" berubah jadi soal jarak, dan soal jarak adalah hal yang komputer kerjakan dengan sangat cepat.
