---
title: "NVIDIA Nemotron 4: Model Multimodal untuk Agen AI"
date: 2026-12-03
excerpt: NVIDIA mengumumkan Nemotron 4 di GTC Washington pada 1 Desember 2026, keluarga model multimodal untuk coding dan kerja agen AI, plus model keputusan 8B yang rilis pertengahan Desember.
tags: ai, nvidia, nemotron, model-ai, berita
image: https://www.nvidia.com/content/dam/en-zz/Solutions/Data-Center/hgx-1/data-center-hgx-nvlink-625-ut.jpg
---

NVIDIA membuka Desember 2026 dengan pengumuman model baru di GTC Washington. Pada 1 Desember 2026, perusahaan itu memperkenalkan Nemotron 4, keluarga model multimodal yang dirancang untuk coding dan kerja agen AI di perusahaan. Bukan satu model saja, melainkan keluarga yang anggotanya rilis bertahap.

Yang menarik dari pengumuman ini adalah pembagian tugasnya. NVIDIA tidak memaksakan satu model besar untuk semua pekerjaan. Ada model besar untuk tugas berat, dan ada model kecil yang khusus mengambil keputusan cepat. Pendekatan ini masuk akal kalau kita lihat cara agen AI bekerja di dunia nyata. Agen tidak hanya menulis kode, dia juga harus memilih langkah berikutnya, mengecek hasil, lalu memutuskan apakah perlu mencoba lagi.

## Nemotron 4 Super, anggota pertama

Nemotron 4 Super jadi anggota pertama yang direncanakan dari keluarga ini. Model ini multimodal, jadi bisa memproses lebih dari satu jenis input, dan sasarannya jelas: coding dan pekerjaan pengetahuan di perusahaan. Jadwalnya awal 2027, jadi masih beberapa minggu dari pengumuman.

Kenapa multimodal penting untuk agen coding? Karena pekerjaan developer jarang murni teks. Ada screenshot error, ada diagram arsitektur, ada potongan log, ada tabel di dokumen. Agen yang hanya membaca teks akan kesulitan saat konteksnya ada di gambar. Model multimodal bisa menerima semua itu sebagai satu konteks yang sama, lalu memberi jawaban yang nyambung.

![Akselerator NVIDIA di dalam rak server data center](https://cdn.mos.cms.futurecdn.net/9qzh6KNM38G5k4VFDPnHTR-750-80.jpg)

## Nemotron 3.5 Decision, si pengambil keputusan

Di samping model besar itu, NVIDIA menyiapkan Nemotron 3.5 Decision, model 8 miliar parameter yang dijadwalkan rilis pertengahan Desember 2026. Tugasnya beda. Model ini dibuat untuk keputusan rutin di dalam alur kerja agen, misalnya memilih tool mana yang dipakai, menilai apakah satu langkah sudah cukup, atau menentukan apakah jawaban sudah layak dikirim ke pengguna.

Model kecil seperti ini penting karena keputusan kecil terjadi berkali-kali dalam satu tugas agen. Kalau setiap keputusan harus menunggu model raksasa, latensi menumpuk dan biayanya membengkak. Model 8B yang fokus pada satu jenis tugas bisa menjawab cepat dengan biaya jauh lebih rendah. Pola ini sudah terlihat di industri, model besar untuk penalaran berat, model kecil untuk langkah rutin, dan keduanya bekerja sama dalam satu sistem.

## Konteksnya: Desember yang ramai untuk model terbuka

Nemotron 4 bukan satu-satunya rilis di awal Desember. Pada hari yang sama, Amazon merilis Ergo, model open weight 1,1 triliun parameter untuk agen coding, dan Ai2 merilis DR Tulu 2, agen riset terbuka 4 miliar parameter. Sehari sebelumnya, Mistral merilis Clipstral, model embedding multimodal 1,24 miliar parameter. Semuanya, termasuk Nemotron, bergerak ke arah yang sama: model yang terbuka, bisa dijalankan sendiri, dan dirancang untuk agen, bukan sekadar chatbot.

NVIDIA sendiri juga mengumumkan hal lain di GTC Washington, antara lain sistem komputasi orbital Kyber Galaxy yang dikembangkan bersama SpaceX, dan Model Risk Bench, perangkat evaluasi risiko untuk model terbuka yang dibuat bersama Microsoft. Tapi untuk developer, Nemotron 4 yang paling relevan karena menyentuh langsung cara agen AI dibangun.

## Apa yang bisa diharapkan developer

Sampai artikel ini ditulis, detail teknis Nemotron 4 Super seperti jumlah parameter dan hasil benchmark belum dipublikasikan secara lengkap. Yang sudah jelas adalah arahnya. NVIDIA memposisikan keluarga ini untuk dua hal: coding dan knowledge work di perusahaan. Dua hal itu butuh konteks panjang, ketelitian, dan kemampuan mengikuti instruksi yang rumit.

Buat developer yang membangun agen, ada dua pelajaran dari pengumuman ini. Yang pertama, pisahkan tugas penalaran berat dan keputusan rutin ke model yang berbeda. Tidak semua langkah butuh model terbesar. Yang kedua, multimodal bukan lagi fitur tambahan. Agen yang bekerja di perusahaan akan menemui dokumen, gambar, dan tabel, dan model yang bisa membaca semuanya dalam satu konteks akan jauh lebih berguna.

Nemotron 3.5 Decision rilis pertengahan Desember 2026, jadi kita tidak perlu menunggu lama untuk melihat apakah model keputusan kecil ini benar-benar mempercepat agen. Nemotron 4 Super menyusul awal 2027. Kalau keduanya sesuai janji, tahun depan agen AI di perusahaan akan terasa lebih cepat, lebih murah, dan lebih nyambung dengan cara developer bekerja.
