---
title: requestAnimationFrame: Animasi Halus Tanpa setInterval
date: 2026-12-09
excerpt: requestAnimationFrame menyelaraskan animasi JavaScript dengan refresh layar, jadi gerakan lebih halus dan berhenti sendiri saat tab tidak aktif.
tags: javascript, tutorial, animasi, frontend
image: https://raw.githubusercontent.com/matthoffner/codetree-ai/master/public/preview-image.png
---

Animasi pertama yang dibuat banyak orang di JavaScript biasanya memakai `setInterval`. Kotak digeser 2 piksel setiap 16 milidetik, kelihatan jalan, lalu selesai. Masalahnya baru terasa belakangan: gerakannya kadang patah-patah, di layar 120 Hz terasa lambat, dan animasinya tetap bekerja keras walau tab-nya sedang tidak dibuka. Browser sebenarnya sudah menyediakan alat yang memang dibuat untuk urusan ini, namanya `requestAnimationFrame`.

Fungsi ini sederhana. Kamu memberinya sebuah fungsi callback, lalu browser memanggil callback itu tepat sebelum menggambar frame berikutnya ke layar. Jadi animasimu bergerak mengikuti irama layar, bukan mengikuti tebakan timer.

## Kenapa setInterval sering meleset

Layar menggambar ulang tampilannya dengan kecepatan tertentu, umumnya 60 kali per detik, sebagian layar gaming dan HP kelas atas bisa 90, 120, bahkan lebih. Interval 16 milidetik yang kamu tulis di `setInterval` tidak punya hubungan apa pun dengan irama itu. Timer bisa berbunyi di tengah-tengah siklus gambar, sehingga perubahan posisi yang kamu buat baru tampil di frame berikutnya, atau malah dua perubahan menumpuk dalam satu frame. Hasilnya gerakan terlihat tidak rata, kadang seperti tersendat kecil.

`requestAnimationFrame` menghilangkan tebakan itu. Callback dipanggil sekali per frame, sesaat sebelum browser menggambar. Setiap perubahan yang kamu buat di dalam callback akan langsung terlihat pada frame tersebut. Di layar 60 Hz callback berjalan sekitar 60 kali per detik, di layar 120 Hz ia berjalan 120 kali per detik, otomatis menyesuaikan.

Ada bonus lain yang tidak kalah penting. Saat tab tidak aktif atau jendela diminimalkan, browser berhenti memanggil callback. Animasimu ikut berhenti dan tidak membuang baterai serta CPU untuk sesuatu yang tidak dilihat siapa pun. Begitu tab dibuka lagi, animasi lanjut dari sana.

![Garis waktu animasi dengan keyframe, mirip cara browser menggambar frame demi frame](https://jamiepeak.co.uk/site/img/projects/motion-canvas/motion-canvas-7.png)

## Pola dasarnya

Bentuk paling umum adalah fungsi yang memanggil dirinya sendiri lewat `requestAnimationFrame`. Browser juga mengirimkan timestamp ke callback, yaitu waktu saat frame mulai digambar, dan timestamp ini berguna untuk menghitung gerakan berdasarkan waktu, bukan berdasarkan jumlah frame.

```js
const kotak = document.querySelector(".kotak");
let posisi = 0;
let waktuTerakhir = null;

function gerakkan(timestamp) {
  if (waktuTerakhir === null) waktuTerakhir = timestamp;
  const selisih = timestamp - waktuTerakhir;
  waktuTerakhir = timestamp;

  // kecepatan 200 piksel per detik
  posisi += (200 * selisih) / 1000;
  kotak.style.transform = `translateX(${posisi}px)`;

  if (posisi < 400) {
    requestAnimationFrame(gerakkan);
  }
}

requestAnimationFrame(gerakkan);
```

Perhatikan cara posisinya dihitung. Gerakan tidak ditambah angka tetap per frame, melainkan dihitung dari selisih waktu antarframe. Ini penting karena jumlah frame per detik berbeda-beda di tiap layar. Kalau kamu menambah 3 piksel per frame, di layar 120 Hz kotak akan bergerak dua kali lebih cepat dibanding layar 60 Hz. Dengan hitungan berbasis waktu, kecepatannya sama di mana pun, yang berbeda hanya kehalusannya.

Dua detail lain di contoh itu layak diperhatikan. Posisi diubah lewat `transform`, bukan `left` atau `margin`, karena `transform` tidak memicu browser menghitung ulang layout halaman. Dan animasi berhenti dengan sendirinya saat posisi mencapai batas, cukup dengan tidak memanggil `requestAnimationFrame` lagi.

## Menghentikan animasi di tengah jalan

Kadang animasi perlu dibatalkan, misalnya saat pengguna menekan tombol berhenti atau komponennya dicabut dari halaman. Setiap panggilan `requestAnimationFrame` mengembalikan sebuah id, dan id itu bisa dibatalkan dengan `cancelAnimationFrame`.

```js
let idAnimasi;

function putar(timestamp) {
  // logika animasi di sini
  idAnimasi = requestAnimationFrame(putar);
}

idAnimasi = requestAnimationFrame(putar);

// nanti, saat mau berhenti:
cancelAnimationFrame(idAnimasi);
```

Pola ini wajib diingat kalau kamu memakai React atau framework lain. Animasi yang dimulai di dalam `useEffect` harus dibatalkan di fungsi cleanup, kalau tidak callback-nya akan terus berjalan dan menyentuh elemen yang sudah tidak ada.

## Kapan tetap pakai cara lain

Tidak semua animasi butuh JavaScript. Transisi sederhana seperti tombol yang membesar saat di-hover atau menu yang meluncur masuk lebih enak ditulis dengan CSS `transition` dan `animation`, karena browser bisa mengoptimalkannya dan kodenya jauh lebih ringkas. `requestAnimationFrame` bersinar saat gerakannya bergantung pada hitungan, misalnya animasi canvas, grafik yang mengikuti data, efek parallax yang membaca posisi scroll, atau fisika sederhana seperti benda memantul.

Satu jebakan terakhir: jangan melakukan pekerjaan berat di dalam callback. Callback punya jatah waktu yang pendek, sekitar 16 milidetik di layar 60 Hz, dan itu sudah termasuk urusan browser menggambar. Kalau hitunganmu memakan waktu lebih lama, frame akan terlewat dan animasi kembali patah-patah, persis masalah yang mau kamu hindari. Simpan callback untuk mengubah tampilan, dan pindahkan hitungan berat ke tempat lain.

Singkatnya, kalau animasimu digerakkan JavaScript, biarkan browser yang menentukan kapan frame berikutnya digambar. Kamu cukup fokus pada apa yang berubah di setiap frame, dan berapa cepat perubahan itu terjadi.
