---
title: Guardrail AI: Pagar Sebelum Jawaban Keluar
date: 2027-01-01
excerpt: Guardrail AI memeriksa masukan, jawaban, dan aksi alat sebelum sampai ke pengguna. Kenali lapisannya, contoh kodenya, dan batas yang sering dilupakan.
tags: ai, keamanan, guardrail, llm
image: https://www.perfecxion.ai/images/articles/intentguard-hero.png
---

Model bahasa bisa menjawab dengan percaya diri, termasuk saat jawabannya salah, bocor, atau tidak pantas. Guardrail adalah pemeriksaan yang dipasang di sekeliling model supaya kesalahan seperti itu lebih sering tertahan sebelum sampai ke pengguna. Pagarnya bukan satu filter ajaib. Biasanya ada beberapa pemeriksaan kecil yang masing masing punya tugas jelas.

Bayangkan aplikasi layanan pelanggan berbasis AI. Pengguna menanyakan status pesanan, model menyusun jawaban, lalu aplikasi menampilkan jawaban itu. Di antara langkah tersebut, sistem bisa memeriksa apakah pertanyaan mengandung data pribadi, apakah jawaban menyebut nomor pesanan orang lain, dan apakah model mencoba memanggil alat yang tidak seharusnya. Kalau pemeriksaan hanya dilakukan di akhir, sebagian risiko sudah terlanjur berjalan.

## Pagar di pintu masuk

Pemeriksaan masukan bekerja sebelum prompt dikirim ke model. Tugasnya bisa berupa membuang nomor kartu, menyamarkan alamat email, menolak permintaan yang jelas melanggar aturan, atau menandai percakapan yang butuh petugas manusia.

Contoh sederhana di JavaScript bisa terlihat seperti ini:

```js
function periksaMasukan(teks) {
  const polaKartu = /\b(?:\d[ -]*?){13,16}\b/;
  if (polaKartu.test(teks)) {
    return { aman: false, alasan: "terdeteksi nomor yang mirip kartu" };
  }
  return { aman: true };
}
```

Kode itu bukan sistem keamanan lengkap. Pola angka bisa salah mengenali nomor resi, dan pengguna bisa menulis angka dengan cara lain. Nilainya ada pada keputusan yang jelas: data yang dicurigai tidak diteruskan begitu saja, lalu aplikasi bisa meminta pengguna menghapusnya.

![Ilustrasi perisai yang menyaring risiko sebelum masuk ke sistem AI](https://williamspurlock.com/images/blog/anthropic-openai-safety-jan-2025.webp)

## Pagar di pintu keluar

Jawaban model juga perlu diperiksa. Pemeriksaan keluaran dapat mencari kata terlarang, format yang rusak, tautan yang tidak dikenal, atau klaim yang tidak punya sumber dari dokumen yang diberikan. Untuk aplikasi yang menjawab berdasarkan dokumen perusahaan, sistem bisa membandingkan jawaban dengan potongan dokumen yang dipakai. Jika jawaban menyebut kebijakan yang tidak ada di potongan itu, jawaban ditahan atau diganti dengan kalimat yang lebih hati hati.

Ada juga pemeriksaan format. Misalnya aplikasi meminta model mengembalikan JSON dengan kolom `status` dan `alasan`. Guardrail dapat menolak JSON yang kolomnya kurang, nilainya di luar daftar yang diizinkan, atau berisi perintah tambahan. Ini terdengar membosankan, tetapi justru pemeriksaan membosankan seperti inilah yang mencegah aplikasi menerima data aneh lalu menampilkannya sebagai fakta.

## Pagar saat model memakai alat

Risiko naik ketika model tidak hanya menulis teks, tetapi juga memanggil alat: membaca basis data, mengirim email, mengubah status pesanan, atau menjalankan kode. Di titik ini, guardrail harus membatasi alat yang boleh dipakai, parameter yang boleh diisi, dan tindakan yang wajib meminta persetujuan manusia.

Contohnya, model boleh membaca status pesanan milik pengguna yang sedang login, tetapi tidak boleh menghapus pesanan. Model boleh menyusun draf email, tetapi pengiriman tetap menunggu tombol yang ditekan petugas. Batasan seperti ini lebih kuat daripada sekadar menulis di prompt, "tolong jangan menghapus data". Prompt adalah instruksi. Izin alat adalah aturan yang ditegakkan program.

Prinsip yang sama berlaku untuk akses data. Jika pengguna A sedang login, alat pencarian harus mengunci pencarian ke akun A di sisi server. Jangan percaya pada model untuk memilih ID pengguna yang benar, karena teks dari luar bisa mencoba membelokkannya.

## Kenapa satu filter tidak cukup

Filter kata mudah dilewati dengan ejaan berbeda, bahasa lain, atau kalimat yang maksudnya berbahaya tetapi kata katanya bersih. Sebaliknya, filter yang terlalu ketat membuat aplikasi menolak pertanyaan biasa. Pengguna yang bertanya soal keamanan akun bisa ikut tertahan hanya karena ada kata "sandi" di kalimatnya.

Karena itu guardrail yang baik biasanya berlapis dan punya jalan keluar. Masukan berisiko bisa diminta diperbaiki. Jawaban yang ragu bisa diturunkan menjadi jawaban umum. Tindakan berisiko bisa dialihkan ke manusia. Catatan kejadian juga penting supaya tim tahu pagar mana yang sering menahan permintaan sah dan mana yang sering kecolongan.

Catatan itu sendiri harus hati hati. Menyimpan seluruh prompt demi audit bisa berarti menyimpan data pribadi pengguna lebih lama dari perlu. Simpan ringkasan kejadian, jenis pelanggaran, dan waktu kejadian bila itu sudah cukup untuk memperbaiki sistem.

## Cara mulai tanpa membuat sistem rumit

Mulailah dari risiko paling nyata di aplikasi kamu. Kalau AI hanya menulis draf, pemeriksaan format dan data pribadi mungkin sudah cukup. Kalau AI bisa mengubah data, batas izin alat dan persetujuan manusia harus datang lebih dulu. Tulis daftar tindakan yang tidak boleh dilakukan model dalam keadaan apa pun, lalu tegakkan daftar itu di kode, bukan hanya di prompt.

Setelah itu, buat contoh uji yang nakal dan contoh uji yang normal. Contoh nakal memastikan pagar bekerja. Contoh normal memastikan pagar tidak menghalangi pekerjaan sehari hari. Keduanya sama penting, karena sistem yang menolak semua hal memang aman dengan cara yang tidak berguna.

Guardrail tidak membuat model menjadi benar. Ia membuat kesalahan model lebih sulit berubah menjadi kerugian. Bedanya penting: model tetap perlu data yang baik, instruksi yang jelas, dan evaluasi rutin. Pagar hanya memastikan ketika model keliru, aplikasi masih punya kesempatan untuk berhenti sebelum pengguna menanggung akibatnya.
