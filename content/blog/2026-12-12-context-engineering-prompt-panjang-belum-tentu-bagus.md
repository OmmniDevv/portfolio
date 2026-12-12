---
title: Context Engineering: Prompt Panjang Belum Tentu Bagus
date: 2026-12-12
excerpt: Context engineering soal memilih info yang masuk ke AI, bukan menumpuk prompt. Ini cara menyusun konteks yang rapi supaya jawaban AI lebih tepat sasaran.
tags: ai, prompt, llm, tips
image: https://opendatascience.com/wp-content/uploads/2023/09/shutterstock_2284816139.jpg
---

Banyak orang mengira jawaban AI yang buruk harus diperbaiki dengan prompt yang lebih panjang. Ditambah aturan, ditambah contoh, ditambah larangan, sampai promptnya mirip dokumen kontrak. Kadang hasilnya membaik. Seringnya malah makin aneh, karena model harus memilah mana instruksi yang penting dan mana yang cuma pengulangan.

Di sinilah istilah context engineering mulai sering dipakai. Intinya sederhana: yang menentukan kualitas jawaban bukan cuma kalimat perintahmu, tapi seluruh informasi yang masuk ke model saat itu. Isinya bisa berupa instruksi sistem, riwayat chat, dokumen yang ditempel, hasil pencarian, sampai keluaran dari tool. Semua itu berebut tempat di jendela konteks yang ukurannya terbatas.

## Konteks itu seperti meja kerja

Bayangkan model AI sebagai orang yang bekerja di meja dengan luas tertentu. Kamu bisa menaruh banyak kertas di atasnya, tapi kalau kertasnya bertumpuk dan tidak teratur, orang itu akan kesulitan menemukan catatan yang benar-benar dibutuhkan. Menambah kertas baru tidak otomatis membantu. Yang membantu adalah kertas yang tepat, ditaruh di tempat yang gampang dilihat.

Masalah yang sama muncul di chat yang sudah sangat panjang. Di awal kamu bilang format jawaban harus singkat. Di tengah kamu menempel artikel panjang. Di akhir kamu minta ringkasan. Model harus menebak aturan mana yang masih berlaku. Kadang aturan lama yang sudah tidak relevan ikut memengaruhi jawaban, dan kamu bingung kenapa hasilnya melenceng.

## Contoh nyata: minta bantuan menulis email

Prompt versi menumpuk biasanya berbunyi begini: kamu adalah ahli komunikasi profesional berpengalaman, tuliskan email yang sopan, profesional, efektif, tidak bertele-tele, gunakan bahasa yang baik dan benar, jangan terlalu kaku, jangan terlalu santai, pastikan ada salam pembuka dan penutup, dan seterusnya. Kedengarannya lengkap, tapi hampir tidak ada informasi konkret di dalamnya. Model tetap tidak tahu email ini untuk siapa dan mau menyampaikan apa.

Bandingkan dengan versi yang konteksnya dipilih dengan sengaja:

```text
Tulis email ke dosen pembimbing.
Situasi: saya minta geser jadwal bimbingan dari Kamis ke Jumat
karena ada ujian di jam yang sama.
Nada: sopan, singkat, maksimal 5 kalimat.
Jangan pakai kata "mohon maaf sebesar-besarnya".
```

Prompt kedua jauh lebih pendek, tapi isinya jauh lebih berguna. Ada penerima, ada alasan, ada batas panjang, ada satu larangan spesifik. Model tidak perlu menebak-nebak.

![Laptop dengan antarmuka chatbot AI di meja kerja](https://www.flyydesign.de/wp-content/uploads/StudioFlyydesign-Positionierung-KI-ChatGPT-1536x768.jpg)

## Yang layak masuk konteks, yang sebaiknya dibuang

Aturan praktisnya: masukkan informasi yang mengubah jawaban, buang yang tidak. Data konkret seperti nama, tanggal, angka, dan contoh format yang kamu mau itu mengubah jawaban. Kata sifat seperti profesional, berkualitas, dan terbaik hampir tidak mengubah apa-apa, karena model sudah menganggap itu sebagai bawaan.

Contoh format termasuk yang paling berpengaruh. Kalau kamu mau jawaban dalam bentuk tabel dengan kolom tertentu, tunjukkan satu baris contohnya. Satu contoh nyata biasanya lebih jelas daripada tiga kalimat penjelasan tentang format. Hal yang sama berlaku untuk gaya bahasa. Tempel satu paragraf tulisanmu, lalu minta model meniru ritmenya. Itu lebih efektif daripada menulis daftar sifat gaya yang kamu inginkan.

Sebaliknya, riwayat yang sudah basi sebaiknya dibuang. Kalau topik chat sudah berganti total, mulai chat baru sering lebih bersih daripada melanjutkan chat lama yang penuh konteks sisa. Ini juga alasan kenapa aplikasi AI yang serius biasanya memangkas atau meringkas riwayat lama, bukan menyimpannya utuh selamanya.

## Urutan juga berpengaruh

Informasi yang ditaruh di awal dan akhir konteks cenderung lebih diperhatikan daripada yang terkubur di tengah tumpukan panjang. Jadi kalau ada aturan yang benar-benar penting, jangan selipkan di tengah dokumen raksasa. Taruh instruksi utama di awal, data pendukung di tengah, lalu ulangi permintaan intinya secara singkat di akhir. Pola ini sederhana dan sering terasa bedanya, terutama saat kamu menempel teks panjang lalu bertanya tentang isinya.

Kebiasaan lain yang membantu: pisahkan bagian dengan label yang jelas. Misalnya pakai penanda seperti "Data:", "Aturan:", dan "Pertanyaan:". Model lebih mudah membedakan mana bahan mentah dan mana perintah, sehingga kecil kemungkinan data ikut diperlakukan sebagai instruksi.

## Mulai dari yang kecil

Kamu tidak perlu langsung merancang sistem yang rumit. Coba tiga kebiasaan ini dulu. Tulis permintaan dalam kalimat yang menyebut hasil akhir yang kamu mau. Tambahkan hanya data yang memang dibutuhkan untuk hasil itu. Terakhir, kalau jawabannya melenceng, periksa konteks yang kamu berikan sebelum menambah aturan baru. Sering kali masalahnya bukan kurang instruksi, tapi ada informasi lama atau contoh yang bertabrakan dengan permintaanmu.

Prompt yang bagus itu bukan yang paling panjang. Prompt yang bagus adalah yang isinya pas: cukup untuk model bekerja, tanpa tumpukan kertas yang menghalangi pandangan.
