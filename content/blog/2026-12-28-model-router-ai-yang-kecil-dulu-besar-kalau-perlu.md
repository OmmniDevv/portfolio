---
title: "Model Router AI: yang Kecil Dulu, Besar Kalau Perlu"
date: 2026-12-28
excerpt: "Tidak semua pertanyaan butuh model AI terbesar. Model router memilah tugas ringan ke model kecil yang cepat, lalu meneruskan yang sulit ke model besar."
tags: ai, model-router, llm, efisiensi
image: https://ravoid.com/images/posts/smart-routing-self-hosted-ai-cost-savings.webp
---

Mengirim semua pertanyaan ke model AI paling besar itu seperti menyewa truk kontainer untuk mengantar satu amplop. Sampai sih, tapi ongkosnya tidak masuk akal, dan di jalan juga lebih lambat. Padahal sebagian besar permintaan yang masuk ke sebuah aplikasi AI itu ringan: merapikan kalimat, mengklasifikasikan sentimen, mengekstrak nama dari teks pendek, atau menjawab pertanyaan yang jawabannya sudah ada di dokumen.

Di sinilah model router bekerja. Router adalah lapisan kecil di depan model yang memutuskan, permintaan ini cukup ditangani model kecil, atau memang perlu model besar?

## Cara router mengambil keputusan

Ada beberapa cara yang umum dipakai, dari yang paling sederhana sampai yang paling canggih.

Cara pertama, aturan manual. Pengembang menulis aturan berdasarkan jenis tugas. Tugas klasifikasi dan ekstraksi selalu ke model kecil. Tugas menulis esai panjang atau memecahkan soal bertahap selalu ke model besar. Sederhana, bisa diprediksi, dan sering kali sudah cukup.

Cara kedua, melihat ciri permintaannya. Panjang teks, ada tidaknya kode, jumlah langkah yang diminta, bahasa yang dipakai. Permintaan pendek tanpa kode biasanya aman di model kecil. Permintaan yang mengandung kata seperti "analisis", "bandingkan", dan "jelaskan langkah demi langkah" cenderung lebih berat.

Cara ketiga, memakai model penilai. Sebuah model kecil yang dilatih khusus membaca permintaan lalu memberi skor kesulitan. Skor rendah dikirim ke model kecil, skor tinggi ke model besar. Pendekatan ini yang dipakai layanan router khusus, dan biasanya lebih akurat daripada aturan manual, tapi menambah satu langkah proses di depan.

![Ilustrasi jaringan server AI yang saling terhubung](https://regenerativeaitool.dev/assets/ai_infrastructure_visualization-BDSNjW-9.png)

## Contoh alurnya dalam kode

Bayangkan sebuah chatbot layanan pelanggan. Alur sederhananya bisa ditulis seperti ini:

```js
async function jawab(pesan) {
  const sulit = pesan.length > 500 || pesan.includes("```");

  if (!sulit) {
    const hasil = await modelKecil(pesan);
    if (hasil.yakin) return hasil.teks;
  }

  return modelBesar(pesan);
}
```

Perhatikan pola cadangannya. Model kecil dicoba dulu, dan kalau dia tidak yakin, permintaan diteruskan ke model besar. Pola ini sering disebut cascade. Keuntungannya, tugas yang ternyata lebih sulit dari perkiraan tetap dapat jawaban bagus. Kerugiannya, permintaan sulit jadi diproses dua kali, jadi lebih lambat dan tetap membayar biaya model kecil di awal.

Karena itu ambang keputusannya penting. Terlalu pelit mengirim ke model besar, kualitas jawaban turun dan pengguna yang menanggung. Terlalu royal, penghematannya hilang. Angka yang pas hanya bisa ditemukan dengan mengukur data pemakaian sendiri, bukan menebak.

## Yang perlu diukur sebelum percaya

Router yang bagus tidak dinilai dari klaim penghematan di halaman pemasaran, tapi dari tiga hal di aplikasi kamu sendiri.

Kualitas jawaban pada tugas yang dialihkan. Ambil sampel permintaan nyata, jalankan ke model kecil dan model besar, lalu nilai mana yang masih layak. Kalau model kecil gagal di jenis tugas tertentu, jenis itu jangan dialihkan.

Biaya per permintaan yang berhasil, bukan per permintaan yang masuk. Permintaan yang gagal lalu diulang ke model besar tetap memakan biaya dua kali.

Waktu tunggu yang dirasakan pengguna. Router menambah langkah penilaian di depan. Kalau penilaian itu lambat, penghematan biaya bisa dibayar dengan pengalaman yang terasa berat, terutama untuk chat yang mengandalkan balasan cepat.

Satu hal lagi yang sering dilupakan: log keputusan router. Catat permintaan mana yang pergi ke model mana dan bagaimana hasilnya. Tanpa catatan itu, kamu tidak akan tahu apakah router sedang menghemat uang atau diam-diam menurunkan kualitas.

## Kapan router tidak perlu

Kalau volume permintaanmu masih kecil, biaya model besar mungkin belum terasa, dan menambah router hanya menambah bagian yang bisa rusak. Router juga kurang berguna kalau hampir semua tugasmu memang berat, misalnya aplikasi yang khusus menganalisis dokumen hukum panjang. Di situ model kecil jarang sanggup, jadi hampir semua permintaan akhirnya naik kelas juga.

Router paling terasa manfaatnya di aplikasi dengan campuran tugas yang lebar: banyak permintaan ringan, sebagian kecil permintaan berat. Chatbot umum, asisten menulis, dan alat bantu layanan pelanggan biasanya masuk kategori ini.

Intinya bukan memakai model sekecil mungkin. Intinya memakai model yang ukurannya pas untuk tugasnya, dan punya data untuk membuktikan pilihan itu benar.
