---
title: FormData: Upload File dari Form Tanpa Ribet
date: 2026-12-07
excerpt: FormData membuat upload file dan kirim data form jadi satu paket lewat fetch, tanpa menyusun body manual. Ini contoh lengkapnya dari HTML sampai server.
tags: javascript, tutorial, frontend, web
image: https://trendymen.ru/images/article1/140250/attachments/christina-wocintechchat-com-m-6Dv3pe-JnSg-unsplash4.jpg
---

Upload file sering terasa lebih ribet daripada kirim data biasa. Data teks bisa dikirim sebagai JSON, tapi file biner tidak bisa diselipkan begitu saja ke JSON. Di sinilah FormData masuk. API bawaan browser ini membungkus teks dan file dalam satu format bernama multipart/form-data, format yang memang dirancang untuk form berisi file.

Kabar baiknya, kamu tidak perlu menyusun format itu manual. Browser yang mengurus batas antar bagian dan header-nya. Tugasmu cuma mengumpulkan datanya.

## Mulai dari form HTML biasa

Buat form dengan input teks dan input file. Atribut name pada tiap input penting, karena nama itulah yang jadi kunci data saat sampai di server.

```html
<form id="form-profil">
  <label>
    Nama
    <input type="text" name="nama" required>
  </label>
  <label>
    Foto profil
    <input type="file" name="foto" accept="image/*">
  </label>
  <button type="submit">Simpan</button>
</form>
```

Atribut accept="image/*" membuat pemilih file menyaring gambar saja. Itu bantuan untuk pengguna, bukan pengaman. Validasi jenis file tetap wajib dilakukan di server, karena accept bisa diakali dengan mudah.

![Input file bawaan browser dengan tombol Choose File](https://mrd0x.com/static/18628938ed42235e6f59e159bf658b85/8c557/upload.png)

## Mengirim dengan fetch

Saat form dikirim, buat FormData langsung dari elemen form-nya. Semua input yang punya name akan ikut terbawa, termasuk file yang dipilih pengguna.

```js
const form = document.querySelector("#form-profil");

form.addEventListener("submit", async (event) => {
  event.preventDefault();

  const data = new FormData(form);

  const respons = await fetch("/api/profil", {
    method: "POST",
    body: data,
  });

  if (!respons.ok) {
    console.error("Gagal menyimpan, status:", respons.status);
    return;
  }

  console.log("Profil tersimpan");
});
```

Perhatikan yang tidak ada di kode itu: header Content-Type. Saat body berupa FormData, browser otomatis mengisi Content-Type multipart/form-data beserta boundary, yaitu penanda pemisah antar bagian data. Kalau kamu mengisi header itu manual tanpa boundary yang benar, server akan gagal membaca isinya. Ini jebakan paling umum saat pertama kali memakai FormData, jadi biarkan saja kosong.

## Menambah data di luar form

Kadang ada data yang tidak berasal dari input, misalnya id pengguna atau token. FormData punya method append untuk itu. Kamu juga bisa membangun FormData kosong tanpa form sama sekali, berguna saat file didapat dari drag and drop.

```js
const data = new FormData();
data.append("nama", "OmniDev");
data.append("foto", fileDariDrop);
data.append("sumber", "drag-drop");

// Melihat isi sebelum dikirim, untuk debugging
for (const [kunci, nilai] of data.entries()) {
  console.log(kunci, nilai);
}
```

Method lain yang sering kepakai adalah get untuk membaca satu nilai, has untuk mengecek kunci ada atau tidak, dan delete untuk membuang entri. Untuk beberapa file sekaligus, append kunci yang sama berkali-kali, lalu di server baca sebagai daftar.

```js
const input = document.querySelector('input[type="file"]');
const data = new FormData();

for (const file of input.files) {
  data.append("dokumen", file);
}
```

## Preview gambar sebelum upload

Pengguna biasanya ingin melihat foto yang dipilih sebelum menekan tombol simpan. URL.createObjectURL membuat alamat sementara untuk file lokal, cukup untuk ditampilkan di elemen img.

```js
const inputFoto = document.querySelector('input[name="foto"]');
const preview = document.querySelector("#preview");

inputFoto.addEventListener("change", () => {
  const file = inputFoto.files[0];
  if (!file) return;

  preview.src = URL.createObjectURL(file);
});
```

Alamat sementara itu menempel di memori sampai halaman ditutup atau kamu melepasnya dengan URL.revokeObjectURL. Untuk satu foto profil tidak masalah, tapi kalau pengguna mengganti file berkali-kali, lepas alamat lama sebelum membuat yang baru.

## Sisi server dan batas ukuran

Di server, data multipart perlu diurai dengan parser khusus. Di Node.js pilihan umumnya multer untuk Express, atau formData() bawaan di runtime modern dan framework seperti Next.js route handler. Di PHP, file yang terupload otomatis tersedia lewat $_FILES. Apa pun stack-nya, dua hal jangan dilewatkan: batasi ukuran file dan periksa jenis file dari isinya, bukan cuma dari ekstensi nama.

Batas ukuran juga perlu dipikirkan di sisi pengguna. File 50 MB yang diupload lewat koneksi lambat akan terasa seperti aplikasi macet. Tampilkan indikator proses, atau kecilkan gambar di browser sebelum dikirim memakai canvas. FormData tidak membatasi apa pun secara bawaan, jadi batas itu keputusan aplikasimu.

Singkatnya, FormData adalah jembatan antara form HTML dan fetch. Kumpulkan data, serahkan ke browser, dan jangan sentuh header Content-Type. Sisanya tinggal urusan server membaca paket yang datang.
