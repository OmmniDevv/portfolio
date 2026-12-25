---
title: "Structured Output: Paksa AI Balas JSON Sesuai Skema"
date: 2026-12-25
excerpt: AI sering membalas JSON dengan format yang berubah-ubah. Structured output memaksa balasan mengikuti skema, jadi kode kamu tidak perlu menebak-nebak lagi.
tags: ai, json, llm, api, tutorial
image: https://www.imageconvertlab.com/guides/img/hero-json-format.png
---

Siapa pun yang pernah menyambungkan aplikasi ke model AI pasti pernah mengalami ini. Kamu minta balasan dalam format JSON, model menurut, tapi kadang field-nya berganti nama. Hari ini `nama`, besok `name`. Kadang ada koma berlebih di akhir, kadang JSON-nya dibungkus blok kode markdown, kadang ada kalimat pembuka seperti "Berikut hasilnya:" sebelum kurung kurawal pertama. Kode yang mem-parse balasan itu jadi penuh tambal sulam.

Structured output adalah jawaban resmi untuk masalah tersebut. Alih-alih berharap model patuh pada instruksi di prompt, kamu menyerahkan skema JSON ke API, dan penyedia model menjamin balasan mengikuti skema itu. Nama field tetap, tipe data tetap, field wajib selalu ada.

## Bedanya dengan sekadar minta di prompt

Meminta lewat prompt sifatnya saran. Model membaca instruksi "balas hanya dengan JSON" sebagai teks biasa, sama seperti instruksi lain, dan sesekali ia melanggarnya, apalagi kalau percakapannya panjang atau pertanyaannya rumit. Pelanggaran kecil saja sudah cukup membuat `JSON.parse()` melempar error.

Dengan structured output, skema diteruskan sebagai parameter terpisah di luar prompt. Di balik layar, penyedia biasanya membatasi token yang boleh dihasilkan model pada setiap langkah, sehingga token yang akan merusak struktur JSON tidak pernah dipilih. Hasilnya bukan "kemungkinan besar valid", melainkan valid secara konstruksi.

![Ilustrasi data JSON terstruktur yang diolah sistem AI](https://webtekmarketing.com/wp-content/uploads/2026/04/AI-Image-Schema-Markup.png)

## Contoh skemanya

Misalkan kamu membuat fitur yang mengekstrak data kontak dari teks bebas. Skema yang kamu kirim kurang lebih seperti ini:

```json
{
  "type": "object",
  "properties": {
    "nama": { "type": "string" },
    "email": { "type": "string" },
    "kota": { "type": "string" },
    "minat": {
      "type": "array",
      "items": { "type": "string" }
    }
  },
  "required": ["nama", "email", "kota", "minat"],
  "additionalProperties": false
}
```

Bagian `additionalProperties: false` penting. Tanpa itu, model masih boleh menyelipkan field tambahan yang tidak kamu minta. Dengan itu, balasan hanya berisi empat field di atas, tidak lebih.

Di sisi kode, pemakaiannya terasa membosankan, dan itu justru kabar baik:

```js
const hasil = JSON.parse(balasanModel);
console.log(hasil.nama, hasil.email);
```

Tidak ada lagi regex untuk memotong blok markdown. Tidak ada lagi tebakan apakah field-nya `kota` atau `city`.

## Kapan fitur ini paling terasa

Ekstraksi data adalah kasus paling jelas: mengubah struk belanja, formulir bebas, atau email panjang menjadi baris database. Klasifikasi juga cocok, misalnya menentukan sentimen ulasan dengan pilihan terbatas memakai `enum`, sehingga model hanya boleh menjawab "positif", "negatif", atau "netral", bukan variasi kreatif seperti "cenderung positif".

Kasus lain yang sering luput: antarmuka yang digerakkan AI. Kalau model harus memilih komponen apa yang ditampilkan, misalnya kartu produk atau tabel perbandingan, skema membuat pilihan itu bisa diproses kode dengan aman. Model mengisi data, aplikasi kamu yang menggambar tampilannya.

## Batas yang perlu diketahui

Skema menjamin bentuk, bukan kebenaran isi. Model tetap bisa mengisi email yang salah eja atau kota yang tidak pernah disebut di teks sumber, hanya saja sekarang kesalahannya rapi dan bertipe benar. Validasi isi tetap tugas kamu, misalnya memeriksa format email atau memastikan nilai angka masuk akal.

Skema yang terlalu rumit juga bisa merepotkan. Nesting yang dalam dan banyak field opsional membuat model lebih sering mengisi nilai asal-asalan demi memenuhi struktur. Kalau sebuah field memang boleh kosong, lebih jujur menandainya boleh `null` daripada memaksa model mengarang isinya.

Terakhir, tidak semua model dan penyedia mendukung fitur ini dengan cara yang sama. Nama parameternya berbeda-beda, dan sebagian hanya mendukung mode JSON longgar, yaitu menjamin balasan berupa JSON valid tanpa menjamin skemanya. Baca dokumentasi penyedia yang kamu pakai sebelum mengandalkan jaminannya di produksi.

Satu hal lagi yang terasa setelah beberapa minggu memakai fitur ini: pengujian jadi jauh lebih tenang. Karena bentuk balasan tidak berubah-ubah, kamu bisa menulis tes yang memeriksa isi, bukan tes yang memeriksa apakah model hari ini sedang patuh. Kalau suatu saat kamu mengganti model ke versi yang lebih murah, skema yang sama tetap berlaku, dan perbedaan kualitasnya terlihat pada isinya saja, bukan pada format yang tiba-tiba berantakan.

Biaya juga ikut terbantu dengan cara yang tidak langsung. Prompt tidak lagi perlu dipenuhi contoh format yang panjang dan peringatan berulang soal jangan menambah teks di luar JSON. Token yang tadinya habis untuk mengajari model cara membalas bisa dipakai untuk konteks yang benar-benar penting, misalnya dokumen sumber yang harus diekstrak.

Intinya sederhana. Prompt cocok untuk mengarahkan isi jawaban. Untuk bentuk jawaban, serahkan ke skema. Kode kamu jadi lebih pendek, dan error parsing yang muncul tengah malam berkurang banyak.
