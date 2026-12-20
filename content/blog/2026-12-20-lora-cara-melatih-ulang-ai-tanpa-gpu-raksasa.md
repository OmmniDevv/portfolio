---
title: LoRA: Cara Melatih Ulang AI Tanpa GPU Raksasa
date: 2026-12-20
excerpt: LoRA melatih sebagian kecil parameter model AI saja, jadi fine-tuning bisa jalan di GPU yang lebih kecil. Ini cara kerja adapter dan batasnya.
tags: ai, lora, fine-tuning, llm
image: https://aimlinsights.com/wp-content/uploads/2026/05/llm-fine-tuning-basics-simple-guide-for-beginners.jpg
---

Melatih ulang model bahasa yang sudah jadi, atau fine-tuning, dulu terdengar seperti pekerjaan yang hanya masuk akal kalau kamu punya GPU besar. Masalahnya bukan cuma ukuran modelnya. Saat semua parameter dilatih, komputer juga harus menyimpan gradien dan keadaan optimizer untuk tiap parameter. Beban memorinya jadi berlipat dari ukuran model itu sendiri.

LoRA, singkatan dari Low-Rank Adaptation, memotong beban itu dengan cara yang cukup cerdik. Model aslinya dibekukan. Yang dilatih hanya tambahan kecil bernama adapter, lalu hasil adapter itu ditambahkan ke keluaran model asli saat dipakai.

## Bekukan model, latih sisipannya

Bayangkan model asli seperti buku tebal yang sudah dicetak. Fine-tuning penuh berarti mencetak ulang seluruh buku hanya karena kamu ingin mengubah gaya bahasa di beberapa bab. LoRA lebih mirip menempelkan catatan kecil di halaman tertentu. Bukunya tidak berubah, tapi cara membacanya jadi beda.

Secara teknis, banyak lapisan di model bahasa berupa matriks bobot besar. LoRA tidak mengubah matriks itu secara langsung. Ia menambahkan dua matriks yang jauh lebih ramping di sampingnya. Hasil kali kedua matriks ramping itu menjadi koreksi terhadap bobot asli.

Kata low-rank merujuk ke matriks ramping tadi. Rank adalah ukuran seberapa lebar jalur koreksinya. Rank kecil berarti adapter sangat ringkas, tapi ruang geraknya sempit. Rank lebih besar memberi ruang belajar lebih luas, dengan biaya memori dan waktu latih yang naik juga.

![Workstation GPU untuk melatih model AI](https://www.ant-pc.com/ui_assets/customer/images/banner-imgs/webp/AI-Deep-Learning-GPU.webp)

## Kenapa ini menghemat banyak memori

Penghematan terbesar datang dari parameter yang tidak dilatih. Kalau bobot asli dibekukan, optimizer tidak perlu menyimpan keadaan untuk miliaran parameter itu. Yang disimpan hanya keadaan untuk parameter adapter, yang jumlahnya jauh lebih sedikit.

Hasil simpanannya juga kecil. Satu adapter LoRA biasanya berupa file yang jauh lebih ringan daripada salinan penuh model. Itu membuka pola yang praktis: satu model dasar dipakai bersama, lalu tiap kebutuhan punya adapter sendiri. Adapter untuk gaya menjawab customer service, adapter untuk format laporan, adapter untuk bahasa tertentu. Tinggal tukar file kecilnya, model dasarnya tetap sama.

Di sisi lain, model dasar tetap harus dimuat saat pelatihan dan saat dipakai. LoRA mengurangi beban latih, bukan menghilangkan kebutuhan memori untuk menjalankan modelnya. Kalau model dasarnya saja sudah tidak muat di GPU, LoRA sendirian tidak menyelesaikan masalah. Di titik itu orang biasanya menggabungkan LoRA dengan kuantisasi, yaitu menyimpan bobot model dasar dalam format angka yang lebih ringkas.

## Contoh bentuk konfigurasinya

Di library seperti PEFT dari Hugging Face, konfigurasi LoRA terlihat kurang lebih seperti ini:

```python
from peft import LoraConfig

config = LoraConfig(
    r=16,
    lora_alpha=32,
    lora_dropout=0.05,
    target_modules=["q_proj", "v_proj"],
    task_type="CAUSAL_LM",
)
```

Nilai r adalah rank-nya. lora_alpha mengatur skala koreksi adapter, dan sering diset dua kali rank sebagai titik awal. target_modules menentukan lapisan mana yang diberi adapter. Pada contoh di atas, adapter dipasang di proyeksi query dan value pada mekanisme attention, tempat yang umum dipilih untuk model bahasa.

Angka-angka itu bukan resep sakti. Rank 16 bisa terasa kurang untuk tugas yang sangat berbeda dari data latih awal model, dan bisa terasa berlebihan untuk tugas sederhana seperti menyeragamkan format jawaban. Cara menentukannya tetap sama seperti urusan machine learning lain: mulai dari yang kecil, ukur hasilnya di data uji, lalu naikkan kalau memang mentok.

## Yang LoRA tidak bisa lakukan

LoRA bagus untuk menyesuaikan perilaku model: gaya bahasa, format keluaran, cara menjawab domain tertentu, atau kebiasaan mengikuti instruksi. Ia kurang cocok kalau kamu berharap model menyerap pengetahuan baru dalam jumlah besar yang belum pernah ia lihat. Koreksi ramping punya kapasitas terbatas, dan memaksanya menghafal banyak fakta baru biasanya berujung hafalan yang rapuh.

Untuk pengetahuan yang berubah-ubah, misalnya isi dokumen perusahaan atau harga terbaru, pendekatan yang lebih masuk akal adalah memberi model akses ke data saat menjawab, bukan menanamkan data itu ke bobot. LoRA mengurus cara model berperilaku. Urusan fakta segar lebih baik diserahkan ke pencarian data.

Kualitas data latih juga tetap menentukan. Adapter kecil yang dilatih dari contoh yang berantakan akan menghasilkan perilaku yang berantakan, hanya saja lebih hemat memori. LoRA tidak memperbaiki dataset yang buruk.

## Kapan layak dipakai

LoRA layak dicoba kalau kamu punya model terbuka yang perilakunya ingin disesuaikan, GPU yang terbatas, dan kebutuhan untuk menyimpan beberapa varian perilaku tanpa menyalin model berkali-kali. Untuk eksperimen pribadi dan proyek kecil, kombinasi ini membuat fine-tuning terasa jauh lebih terjangkau daripada beberapa tahun lalu.

Kalau kebutuhanmu hanya mengubah nada jawaban sesekali, prompt yang ditulis rapi mungkin sudah cukup dan jauh lebih murah. Fine-tuning, termasuk versi hematnya, baru terasa untung saat perilaku yang sama harus muncul konsisten di ribuan jawaban tanpa prompt panjang yang diulang terus.
