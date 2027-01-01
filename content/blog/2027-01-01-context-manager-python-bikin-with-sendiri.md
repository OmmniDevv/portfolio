---
title: Context Manager Python: Bikin with Sendiri
date: 2027-01-01
excerpt: Pernyataan with di Python memastikan file dan koneksi ditutup rapi. Pelajari cara membuat context manager sendiri dengan class dan contextlib.
tags: python, tutorial, pemrograman
image: https://freecoursesites.com/wp-content/uploads/2022/01/Learn-Python-Programming-from-Scratch.jpg
---

Kamu pasti pernah menulis `with open("data.txt") as berkas:` lalu tidak perlu memanggil `berkas.close()`. Yang bekerja di belakang layar namanya context manager. Pola ini berguna setiap kali ada sesuatu yang harus dibuka di awal dan dibereskan di akhir, misalnya file, koneksi basis data, kunci thread, atau folder sementara.

Kabar baiknya, kamu bisa membuat context manager sendiri. Ada dua jalan yang umum: menulis class dengan metode `__enter__` dan `__exit__`, atau memakai dekorator `@contextmanager` dari modul `contextlib`. Keduanya menghasilkan perilaku yang sama, hanya gaya menulisnya berbeda.

## Cara kerja with sebenarnya

Saat blok `with` dimulai, Python memanggil `__enter__`. Nilai yang dikembalikan metode itu masuk ke variabel setelah kata `as`. Saat blok selesai, entah selesai normal atau karena error, Python memanggil `__exit__`.

Contoh paling kecil adalah pengukur waktu:

```python
import time

class UkurWaktu:
    def __enter__(self):
        self.mulai = time.perf_counter()
        return self

    def __exit__(self, jenis_error, nilai_error, traceback):
        durasi = time.perf_counter() - self.mulai
        print(f"Selesai dalam {durasi:.3f} detik")
        return False

with UkurWaktu():
    total = sum(range(1_000_000))
    print(total)
```

Perhatikan `return False` di `__exit__`. Nilai itu berarti error di dalam blok tidak ditelan. Kalau ada pembagian dengan nol di dalam `with`, error tetap muncul setelah durasi dicetak. Mengembalikan `True` akan menyembunyikan error, dan itu hanya masuk akal bila memang itu tujuan context manager kamu.

![Laptop menampilkan kode Python di meja kerja](https://i.pinimg.com/736x/73/91/16/73911620cae55716dba1111bf72405df.jpg)

## Versi ringkas dengan contextlib

Untuk kasus sederhana, class terasa panjang. Modul `contextlib` menyediakan dekorator yang mengubah fungsi generator menjadi context manager. Bagian sebelum `yield` adalah persiapan, bagian sesudahnya adalah pemberesan.

```python
from contextlib import contextmanager
import time

@contextmanager
def ukur_waktu():
    mulai = time.perf_counter()
    try:
        yield
    finally:
        durasi = time.perf_counter() - mulai
        print(f"Selesai dalam {durasi:.3f} detik")

with ukur_waktu():
    total = sum(range(1_000_000))
    print(total)
```

Blok `finally` penting. Tanpa itu, kode pemberesan bisa terlewat ketika blok `with` melempar error. Dengan `finally`, durasi tetap dicetak dan error tetap diteruskan ke pemanggil.

Nilai yang di-`yield` menjadi isi variabel setelah `as`. Jadi `yield koneksi` membuat pemakai bisa menulis `with buka_koneksi() as koneksi:`.

## Contoh yang lebih nyata: transaksi

Context manager terasa manfaatnya saat pemberesan punya dua kemungkinan hasil. Transaksi basis data adalah contoh klasik: bila semua perintah berhasil, data disimpan dengan commit. Bila ada yang gagal, perubahan dibatalkan dengan rollback.

```python
from contextlib import contextmanager

@contextmanager
def transaksi(koneksi):
    try:
        yield koneksi
    except Exception:
        koneksi.rollback()
        raise
    else:
        koneksi.commit()
```

Pemakaiannya ringkas dan maksudnya terbaca:

```python
with transaksi(koneksi) as db:
    db.execute("UPDATE stok SET jumlah = jumlah - 1 WHERE id = ?", (42,))
    db.execute("INSERT INTO riwayat (produk_id) VALUES (?)", (42,))
```

Kalau perintah kedua gagal, rollback berjalan dan error diteruskan. Pemanggil tidak perlu mengingat urutan commit dan rollback di setiap tempat. Aturan itu tinggal di satu fungsi, jadi lebih mudah diuji dan diubah.

Pola yang sama cocok untuk mengganti folder kerja sementara, mematikan log selama pengujian, atau memasang pengaturan lalu mengembalikannya. Kuncinya selalu sama: persiapan di awal, pemberesan yang pasti jalan, dan error yang tidak disembunyikan tanpa alasan.

## Kesalahan yang sering terjadi

Lupa memakai `try` dan `finally` adalah kesalahan pertama. Akibatnya, pemberesan hanya berjalan saat blok selesai normal, padahal justru saat error pemberesan paling dibutuhkan.

Kesalahan kedua adalah menelan error tanpa sengaja. Di versi class, `__exit__` yang tidak mengembalikan apa apa akan mengembalikan `None`, dan itu dianggap falsy sehingga error diteruskan. Itu perilaku yang aman. Masalah muncul bila seseorang menulis `return True` hanya karena terlihat rapi, lalu bug di dalam blok hilang tanpa jejak.

Kesalahan ketiga adalah memakai ulang objek yang sudah selesai. Context manager yang membuka file sebaiknya dibuat baru setiap kali `with` dipakai. Menyimpan satu instance lalu memakainya berulang bisa membuat status lama ikut terbawa.

## Kapan perlu membuat sendiri

Tidak semua hal butuh context manager. Fungsi biasa cukup bila tidak ada sumber daya yang harus dibereskan. Buat context manager ketika kamu melihat pola buka, pakai, tutup yang berulang, atau ketika lupa menutup sesuatu bisa menimbulkan masalah nyata seperti file terkunci dan koneksi habis.

Mulailah dari versi `contextlib` karena pendek dan mudah dibaca. Pindah ke class bila context manager perlu menyimpan banyak status atau dipakai sebagai objek yang bisa dipanggil ulang dengan cara tertentu. Dengan begitu, kode pemakai tetap bersih: satu baris `with`, lalu fokus ke pekerjaan sebenarnya.
