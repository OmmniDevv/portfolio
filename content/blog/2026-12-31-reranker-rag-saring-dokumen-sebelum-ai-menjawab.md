---
title: Reranker RAG, Saring Dokumen Sebelum AI Menjawab
date: 2026-12-31
excerpt: Pencarian vektor di RAG sering mengambil dokumen yang mirip tapi tidak menjawab. Reranker membaca ulang kandidatnya dan menaruh yang paling relevan di atas.
tags: ai, rag, llm, pencarian
image: https://www.zonetechify.com/images/blog/ai-archive-search-optimization.webp
---

Chatbot yang memakai RAG bisa menjawab ngawur bukan karena modelnya bodoh, tapi karena dokumen yang disodorkan ke model memang salah pilih. Pencarian vektor mengambil potongan teks yang paling mirip secara makna dengan pertanyaan. Mirip belum tentu menjawab. Dokumen tentang "cara reset password" dan dokumen tentang "kebijakan password perusahaan" itu berdekatan di ruang vektor, padahal yang dibutuhkan pengguna cuma salah satunya.

Di titik ini reranker masuk. Tugasnya sempit: mengambil daftar kandidat dari pencarian awal, membaca ulang tiap kandidat bersama pertanyaannya, lalu mengurutkan ulang dari yang paling relevan. Model bahasa besar kemudian hanya menerima urutan teratas yang sudah bersih.

## Kenapa pencarian awal saja tidak cukup

Pencarian vektor biasanya memakai bi-encoder. Pertanyaan dan dokumen diubah jadi vektor secara terpisah, lalu dibandingkan jaraknya. Cara ini cepat karena vektor dokumen bisa dihitung sekali dan disimpan di indeks. Kelemahannya, pertanyaan dan dokumen tidak pernah benar-benar "bertemu" saat penilaian. Model tidak melihat keduanya berdampingan, jadi detail kecil seperti kata "tidak", nama produk yang mirip, atau tahun yang berbeda gampang terlewat.

Reranker umumnya berupa cross-encoder. Ia menerima pasangan pertanyaan dan dokumen dalam satu masukan, lalu mengeluarkan satu skor relevansi. Karena keduanya dibaca bersamaan, model bisa menangkap apakah dokumen itu benar-benar menjawab pertanyaan, bukan sekadar membahas topik yang sama. Harga yang dibayar adalah kecepatan. Cross-encoder tidak bisa diindeks di muka, jadi ia hanya sanggup menilai puluhan kandidat, bukan jutaan dokumen.

Makanya pola yang umum adalah dua tahap. Tahap pertama mengambil kandidat dalam jumlah agak banyak, misalnya 30 sampai 50 potongan, memakai pencarian vektor yang murah. Tahap kedua menyaringnya jadi 3 sampai 5 potongan terbaik untuk dikirim ke model bahasa. Angka persisnya tergantung ukuran potongan dan jendela konteks yang kamu pakai, tapi prinsipnya tetap: ambil longgar di awal, saring ketat di akhir.

![Ilustrasi dokumen yang diurutkan berdasarkan relevansi](https://www.astudioplus.com/_next/image?url=%2Fimages%2Fprojects%2Fsearcher%2Fcover.jpg&w=3840&q=75&dpl=dpl_GtdQmGmhGCYQk9WP3GVRPfhdLKvi)

## Contoh kode yang bisa dicoba

Pustaka sentence-transformers menyediakan cross-encoder siap pakai. Contoh berikut menilai beberapa kandidat terhadap satu pertanyaan, lalu mencetak urutan barunya:

```python
from sentence_transformers import CrossEncoder

model = CrossEncoder("cross-encoder/ms-marco-MiniLM-L-6-v2")

pertanyaan = "Bagaimana cara reset password akun?"
kandidat = [
    "Kebijakan password perusahaan mewajibkan 12 karakter.",
    "Buka menu Pengaturan, pilih Keamanan, lalu klik Reset Password.",
    "Password yang kuat sebaiknya unik untuk tiap layanan.",
    "Admin dapat memaksa reset password dari panel pengguna.",
]

pasangan = [(pertanyaan, teks) for teks in kandidat]
skor = model.predict(pasangan)

urutan = sorted(zip(skor, kandidat), reverse=True)
for nilai, teks in urutan:
    print(f"{nilai:.2f}  {teks}")
```

Hasilnya, potongan berisi langkah reset akan naik ke atas, sedangkan potongan soal kebijakan turun ke bawah, padahal keempatnya sama-sama mengandung kata password. Di aplikasi nyata, daftar `kandidat` datang dari basis data vektor kamu, dan yang diteruskan ke model bahasa hanya beberapa baris teratas dari `urutan`.

Satu hal yang sering dilupakan: skor cross-encoder bukan probabilitas. Nilainya bisa negatif dan rentangnya berbeda antar model. Jadi jangan memakai ambang tetap seperti 0,5 tanpa mengujinya di data kamu sendiri. Ambang yang masuk akal hanya bisa ditentukan dari contoh pertanyaan dan dokumen yang sudah kamu labeli relevansinya.

## Biaya dan kapan reranker tidak perlu

Reranker menambah latensi di setiap pertanyaan. Menilai 50 kandidat dengan model kecil di CPU masih terasa ringan, tapi kalau kandidatnya ratusan atau modelnya besar, pengguna akan merasakan jeda. Ada juga biaya komputasi kalau kamu memakai layanan rerank berbayar per panggilan. Untuk chatbot internal dengan trafik kecil, ini biasanya bukan masalah. Untuk fitur pencarian yang dipanggil ribuan kali per menit, hitung dulu.

Ada situasi di mana reranker tidak memberi banyak manfaat. Kalau koleksi dokumenmu kecil dan terstruktur rapi, misalnya 200 halaman FAQ yang judulnya jelas, pencarian vektor biasa mungkin sudah mengambil yang benar. Reranker paling terasa gunanya saat dokumennya banyak, isinya mirip-mirip, dan pertanyaan pengguna sering ambigu.

Kualitas potongan dokumen juga tetap menentukan. Reranker tidak bisa menyelamatkan potongan yang isinya tercampur dua topik, atau potongan yang kehilangan konteks karena judul babnya terpotong. Perbaiki cara memotong dokumen dulu, baru tambahkan reranker. Urutan terbalik hanya membuatmu membayar latensi untuk menyaring sampah dengan lebih akurat.

## Cara menilai apakah reranker membantu

Jangan percaya perasaan. Siapkan 30 sampai 50 pertanyaan nyata beserta dokumen yang seharusnya terambil, lalu bandingkan hasil sebelum dan sesudah reranker. Ukuran sederhana yang cukup jujur adalah seberapa sering dokumen yang benar masuk ke 5 teratas. Kalau angka itu naik jelas, reranker layak dipertahankan. Kalau naiknya tipis tapi latensi bertambah banyak, mungkin pencarian awalmu sudah cukup bagus.

Reranker bukan komponen wajib di semua RAG. Tapi saat jawaban chatbot terasa "nyambung tapi meleset", masalahnya sering bukan di model bahasanya. Masalahnya di daftar dokumen yang kamu berikan, dan menyaring daftar itu adalah pekerjaan yang memang dirancang untuk reranker.
