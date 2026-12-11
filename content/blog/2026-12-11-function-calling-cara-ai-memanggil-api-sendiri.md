---
title: Function Calling: Cara AI Memanggil API Sendiri
date: 2026-12-11
excerpt: Function calling membuat AI bisa meminta data cuaca, stok, atau jadwal lewat fungsi yang kamu definisikan, lalu menyusun jawaban dari hasil nyatanya.
tags: ai, api, tutorial, llm
image: https://pbs.twimg.com/media/GhhfnCEW0AA2oc8.jpg
---

Model bahasa itu pintar ngobrol, tapi dia tidak tahu stok barang di tokomu hari ini. Dia juga tidak tahu cuaca di Bandung jam ini, atau apakah jadwal doktermu besok masih kosong. Data seperti itu berubah terus dan tidak mungkin ikut terlatih ke dalam model.

Function calling adalah jembatan untuk masalah itu. Kamu memberi tahu model fungsi apa saja yang tersedia di aplikasimu, lengkap dengan nama, deskripsi, dan parameternya. Saat pengguna bertanya sesuatu yang butuh data nyata, model tidak mengarang jawaban. Dia membalas dengan permintaan terstruktur: panggil fungsi ini, dengan argumen sekian. Kode kamulah yang menjalankan fungsi itu, mengambil data dari API atau database, lalu mengirim hasilnya kembali ke model untuk dirangkai jadi kalimat yang enak dibaca.

## Alurnya, langkah demi langkah

Bayangkan chatbot toko yang bisa menjawab pertanyaan stok. Kamu definisikan satu tool bernama `cek_stok` yang menerima parameter `nama_produk`. Pengguna bertanya, "Sepatu lari ukuran 42 masih ada?" Model membaca daftar tool, merasa pertanyaan ini cocok dengan `cek_stok`, lalu mengembalikan panggilan fungsi berisi argumen produknya. Aplikasimu menjalankan query ke database, dapat angka stok, dan mengirim angka itu kembali. Barulah model menjawab dengan bahasa manusia: masih ada sekian pasang, dan sebagainya.

Perhatikan pembagian tugasnya. Model tidak pernah menyentuh database-mu langsung. Dia hanya memilih fungsi dan mengisi argumen. Eksekusi tetap di tangan kodemu, jadi kamu bisa memasang validasi, batas akses, dan pencatatan log seperti biasa.

![Diagram alur function calling dari pertanyaan pengguna sampai jawaban akhir](https://us1.discourse-cdn.com/openai1/optimized/3X/2/8/284c8d008388647e8e063dcf3a45a4ccff740596_2_689x1024.png)

## Bentuk definisi tool-nya

Di kebanyakan API model saat ini, definisi tool ditulis sebagai JSON Schema. Kurang lebih seperti ini:

```json
{
  "name": "cek_stok",
  "description": "Cek jumlah stok produk berdasarkan nama dan ukuran",
  "parameters": {
    "type": "object",
    "properties": {
      "nama_produk": { "type": "string" },
      "ukuran": { "type": "string" }
    },
    "required": ["nama_produk"]
  }
}
```

Bagian yang paling menentukan kualitasnya justru `description`. Model memutuskan memakai tool atau tidak berdasarkan deskripsi itu, jadi tulislah dengan jelas kapan fungsi ini dipakai dan kapan tidak. Deskripsi yang kabur seperti "ambil data" akan membuat model sering salah pilih, apalagi kalau tool-nya sudah belasan.

## Kenapa ini penting buat aplikasi nyata

Tanpa function calling, cara lama menyambungkan AI ke data adalah menebak-nebak dari teks. Kamu meminta model menjawab dalam format tertentu, lalu mem-parsing teksnya dengan regex, dan berdoa formatnya tidak berubah. Function calling mengganti tebakan itu dengan struktur yang memang dirancang untuk dibaca mesin. Argumen datang sebagai JSON, tipe datanya jelas, dan kamu bisa menolak argumen yang tidak masuk akal sebelum fungsi dijalankan.

Pola ini juga yang membuat AI agent bisa bekerja. Agent pada dasarnya adalah loop: model memilih tool, kode menjalankan, hasilnya dikembalikan, model memilih langkah berikutnya. Cari file, baca isinya, jalankan tes, perbaiki kode. Semua itu rangkaian function call yang diulang sampai tugas selesai atau batas langkah tercapai.

## Jebakan yang sering kejadian

Ada beberapa hal yang perlu dijaga. Model bisa mengisi argumen yang kelihatan meyakinkan padahal salah, misalnya nama produk yang tidak ada di katalog. Karena itu validasi di sisi kodemu tetap wajib, jangan percaya argumen mentah-mentah.

Fungsi yang mengubah data, seperti membuat pesanan atau menghapus catatan, sebaiknya minta konfirmasi pengguna dulu sebelum dieksekusi. Model boleh mengusulkan, manusia yang menyetujui. Terakhir, batasi jumlah putaran loop-nya. Agent yang terjebak memanggil tool yang sama berulang kali bisa menghabiskan kuota API tanpa hasil.

Satu kebiasaan yang membantu saat mulai: catat setiap panggilan fungsi yang terjadi, termasuk argumen dan hasilnya. Log sederhana ini sangat berguna saat ada jawaban yang terasa janggal, karena kamu bisa melihat apakah masalahnya ada di pilihan model, di argumen yang dia isi, atau di data yang dikembalikan fungsimu. Tanpa catatan itu, menebak sumber masalahnya bisa makan waktu lama.

Kalau kamu sedang membangun chatbot atau fitur AI apa pun yang butuh data segar, function calling hampir selalu jadi fondasinya. Mulai dari satu tool yang sederhana, tulis deskripsinya dengan serius, dan biarkan model yang memutuskan kapan memakainya. Rasanya beda jauh dibanding chatbot yang hanya bisa menjawab dari ingatan.
