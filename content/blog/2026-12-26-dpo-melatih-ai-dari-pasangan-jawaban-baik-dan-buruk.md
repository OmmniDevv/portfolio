---
title: "DPO: Melatih AI dari Pasangan Jawaban Baik dan Buruk"
date: 2026-12-26
excerpt: DPO melatih model AI langsung dari pasangan jawaban yang dipilih dan ditolak manusia, tanpa model reward terpisah seperti di RLHF klasik yang ribet.
tags: ai, llm, dpo, rlhf, training
image: https://file1.jyes.com.tw/data/editor/files/what-is-RLHF.jpg
---

Model bahasa yang baru selesai dilatih dari teks internet itu pintar, tapi belum tentu enak diajak ngobrol. Ia bisa menjawab panjang lebar padahal ditanya singkat, atau malah melanjutkan pertanyaan kamu seolah itu awal sebuah artikel. Supaya perilakunya sesuai keinginan manusia, model perlu tahap penyelarasan. Cara yang paling terkenal adalah RLHF. Cara yang sekarang banyak dipakai karena lebih sederhana namanya DPO, singkatan dari Direct Preference Optimization.

Keduanya berangkat dari data yang sama: pasangan jawaban. Untuk satu prompt, manusia (atau model lain yang jadi juri) memilih jawaban A lebih baik daripada jawaban B. Bedanya ada di apa yang dilakukan dengan pasangan itu sesudahnya.

## RLHF itu tiga tahap dan gampang goyah

Di RLHF klasik, pasangan jawaban dipakai melatih model reward, yaitu model terpisah yang tugasnya memberi skor pada jawaban. Setelah itu model bahasa dilatih dengan reinforcement learning, biasanya PPO, untuk mengejar skor tinggi dari model reward tadi. Di tengah jalan ada model referensi yang menjaga supaya model bahasa tidak berubah terlalu jauh dari versi awalnya.

Masalahnya, ada banyak bagian yang bergerak sekaligus. Model reward bisa salah menilai, lalu model bahasa belajar mengeksploitasi kesalahan itu, menghasilkan jawaban yang skornya tinggi tapi isinya aneh. Fenomena ini sering disebut reward hacking. Menyetel semua hyperparameter-nya juga makan waktu, dan satu run yang gagal bisa membuang GPU berhari-hari.

![Ilustrasi manusia menilai keluaran AI untuk memperbaiki model](https://softwarecurated.com/wp-content/uploads/2025/10/2025-10-14-132225-gpt-image-1-162238-full.webp)

## Ide DPO: lewati model reward-nya

Paper DPO terbit tahun 2023 dari tim Stanford. Gagasan utamanya terdengar nekat: model reward terpisah itu sebenarnya tidak perlu dilatih sama sekali. Secara matematis, hubungan antara model bahasa yang optimal dan fungsi reward bisa dibalik. Artinya, preferensi manusia bisa langsung dipakai untuk menggeser probabilitas jawaban yang dipilih naik, dan jawaban yang ditolak turun, dalam satu fungsi loss yang mirip klasifikasi biasa.

Praktiknya jadi jauh lebih mirip fine-tuning biasa. Kamu siapkan dataset berisi prompt, jawaban terpilih (chosen), dan jawaban tertolak (rejected). Lalu jalankan training dengan loss DPO. Tidak ada loop reinforcement learning, tidak ada model reward yang harus dijaga tetap waras. Yang tetap ada adalah model referensi, salinan beku dari model awal, untuk mengukur seberapa jauh model bergeser. Parameter beta mengatur seberapa ketat pergeseran itu dijaga. Beta kecil berarti model bebas berubah banyak, beta besar berarti model ditahan dekat ke titik awal.

Format datanya kira-kira seperti ini:

```json
{
  "prompt": "Jelaskan fotosintesis dalam satu kalimat.",
  "chosen": "Fotosintesis adalah proses tumbuhan mengubah cahaya, air, dan karbon dioksida menjadi gula dan oksigen.",
  "rejected": "Fotosintesis adalah hal yang dilakukan tumbuhan. Proses ini sangat penting dan sudah diteliti sejak lama oleh para ilmuwan di berbagai negara."
}
```

Jawaban tertolak di contoh itu tidak salah, hanya tidak menuruti instruksi satu kalimat dan bertele-tele. Justru pasangan seperti inilah yang berguna. Model belajar bukan cuma soal benar atau salah, tapi soal gaya dan kepatuhan pada instruksi.

## Kenapa banyak tim pindah ke DPO

Alasan pertamanya biaya dan kesederhanaan. Satu tahap training yang stabil lebih mudah diulang daripada pipeline tiga tahap. Untuk tim kecil yang fine-tune model terbuka, DPO bisa dijalankan dengan tool yang sama seperti SFT, misalnya TRL dari Hugging Face yang menyediakan DPOTrainer. Kamu tinggal menyiapkan dataset pasangan dan model awal yang sudah di-SFT.

Alasan kedua, hasil di banyak benchmark penyelarasan ternyata sebanding, kadang lebih baik, dibanding PPO untuk tugas yang sama. Itu yang membuat DPO cepat menyebar ke resep training model terbuka. Varian-variannya juga bermunculan, misalnya IPO dan KTO, yang mengubah bentuk loss-nya untuk menangani data preferensi yang berisik atau data yang hanya berupa label bagus dan jelek tanpa pasangan.

## Batasnya tetap ada

DPO bukan sulap. Kualitasnya mentok di kualitas data preferensi. Kalau pasangan jawabanmu dibuat asal, misalnya jawaban terpilih selalu yang lebih panjang, model akan belajar jadi cerewet. Bias panjang ini keluhan yang sering muncul. DPO juga cenderung menurunkan probabilitas jawaban tertolak secara agresif, dan dalam kasus tertentu probabilitas jawaban terpilih ikut turun, hanya turunnya lebih pelan. Model jadi lebih baik secara relatif, tapi bisa kehilangan sebagian kemampuan aslinya kalau training-nya kebablasan.

Ada juga hal yang tidak bisa dilakukan DPO: menjelajahi jawaban baru di luar dataset. PPO, karena sifatnya online, menghasilkan jawaban sendiri selama training lalu dinilai model reward, jadi ia bisa menemukan perilaku yang tidak ada di data awal. DPO murni offline, belajar dari pasangan yang sudah dikumpulkan. Makanya pipeline modern sering menggabungkan keduanya, atau mengumpulkan data preferensi baru dari model hasil DPO lalu mengulang prosesnya.

Singkatnya, DPO memangkas bagian paling rapuh dari RLHF dan menyisakan intinya: ajari model memilih jawaban yang manusia sukai. Buat kebanyakan orang yang fine-tune model terbuka, itu pertukaran yang sangat masuk akal.
