---
title: lru_cache Python: Simpan Hasil, Hemat Hitungan
date: 2027-01-02
excerpt: Fungsi yang dipanggil berulang dengan argumen sama tidak perlu dihitung ulang. Begini cara pakai lru_cache dari functools, lengkap dengan jebakannya.
tags: python, tutorial, cache, performa
image: https://i.pinimg.com/736x/73/91/16/73911620cae55716dba1111bf72405df.jpg
---

Ada jenis lambat yang sebenarnya tidak perlu terjadi: fungsi yang sama dipanggil berkali-kali dengan argumen yang sama, lalu setiap kali ia menghitung ulang dari nol. Python punya obat bawaan untuk itu, namanya `lru_cache` dari modul `functools`. Satu baris dekorator, dan hasil panggilan sebelumnya disimpan untuk dipakai lagi.

LRU singkatan dari least recently used. Artinya, kalau tempat penyimpanannya penuh, entri yang paling lama tidak dipakai akan dibuang duluan.

## Contoh paling terasa: Fibonacci

Fungsi Fibonacci rekursif adalah contoh klasik karena ia menghitung submasalah yang sama berulang-ulang.

```python
from functools import lru_cache

@lru_cache(maxsize=None)
def fib(n):
    if n < 2:
        return n
    return fib(n - 1) + fib(n - 2)

print(fib(60))
```

Tanpa dekorator, `fib(60)` praktis tidak akan selesai dalam waktu wajar karena jumlah panggilannya meledak. Dengan `lru_cache`, tiap nilai `n` hanya dihitung sekali, sisanya diambil dari cache. Hasilnya keluar seketika.

`maxsize=None` artinya cache tidak dibatasi. Kalau kamu menulis `@lru_cache(maxsize=128)`, cache menyimpan paling banyak 128 hasil, dan yang paling lama tidak disentuh akan digeser keluar. Untuk fungsi dengan argumen yang variasinya terbatas, batas kecil seperti itu sudah cukup dan memori tetap terkendali.

Ada juga jalan pintasnya. Sejak Python 3.9, `functools.cache` adalah alias untuk `lru_cache(maxsize=None)`, jadi kamu bisa menulis `@cache` saja kalau memang tidak butuh batas.

## Melihat isi cache bekerja

Dekorator ini menempelkan beberapa metode bantuan ke fungsimu. Yang paling berguna saat debugging adalah `cache_info()`.

```python
print(fib.cache_info())
# CacheInfo(hits=58, misses=61, maxsize=None, currsize=61)
```

`hits` adalah jumlah panggilan yang dilayani dari cache, `misses` jumlah yang harus dihitung beneran, dan `currsize` jumlah entri yang sedang disimpan. Kalau hits jauh lebih besar dari misses, cache-mu bekerja. Kalau misses terus naik dan hits hampir nol, kemungkinan argumenmu hampir tidak pernah berulang, dan cache hanya jadi beban memori.

Untuk mengosongkan cache, panggil `fib.cache_clear()`. Ini berguna di pengujian, atau saat data yang mendasari perhitungan berubah dan hasil lama tidak boleh dipakai lagi.

![Seseorang menulis kode Python di laptop](https://freecoursesites.com/wp-content/uploads/2022/01/Learn-Python-Programming-from-Scratch.jpg)

## Syaratnya: argumen harus bisa di-hash

Cache menyimpan hasil dengan argumen sebagai kunci, jadi argumennya harus hashable. Angka, string, dan tuple aman. List dan dict tidak bisa, dan kamu akan kena `TypeError: unhashable type`.

Kalau fungsimu menerima list, ubah dulu jadi tuple sebelum masuk, atau pisahkan fungsi intinya yang menerima tuple. Pola yang sering dipakai seperti ini:

```python
@lru_cache(maxsize=None)
def total_skor(nilai_tuple):
    return sum(nilai_tuple)

skor = [80, 90, 75]
print(total_skor(tuple(skor)))
```

Hal lain yang perlu diingat, nilai balik yang disimpan adalah objek yang sama, bukan salinan. Kalau fungsi mengembalikan list lalu pemanggil mengubah list itu, isi cache ikut berubah dan panggilan berikutnya menerima data yang sudah tercemar. Untuk hasil berupa koleksi, kembalikan tuple, atau buat salinan di sisi pemanggil.

## Kapan jangan dipakai

Cache cocok untuk fungsi murni: argumen sama selalu menghasilkan keluaran sama, dan tidak ada efek samping. Di luar itu, hati-hati.

Fungsi yang membaca file, memanggil API, atau mengambil data dari database bisa berubah hasilnya dari waktu ke waktu. Meng-cache-nya berarti kamu membekukan data lama tanpa sadar. Kalau memang mau, batasi dengan `maxsize` kecil dan sediakan cara membersihkannya, atau pakai cache dengan masa kedaluwarsa dari library lain.

Fungsi yang punya efek samping, misalnya menulis log atau menambah counter setiap dipanggil, juga akan berperilaku aneh karena panggilan dari cache tidak menjalankan badan fungsi sama sekali.

Terakhir, cache bukan pengganti algoritma yang benar. Ia menolong saat submasalah memang berulang. Kalau setiap panggilan argumennya selalu baru, dekorator ini tidak memberi apa-apa selain pemakaian memori.

Di luar contoh Fibonacci, pola yang sama muncul di pekerjaan sehari-hari. Misalnya fungsi yang mengubah string konfigurasi menjadi objek, menghitung harga dari kombinasi produk dan wilayah, atau memformat data referensi yang isinya jarang berubah. Selama masukannya berulang dan keluarannya stabil, cache kecil bisa memangkas banyak hitungan yang sebenarnya mubazir, tanpa kamu perlu menulis struktur penyimpanan sendiri.

Aturan praktisnya begini. Kalau kamu menemukan fungsi yang mahal, murni, dan sering dipanggil dengan argumen yang sama, pasang `lru_cache`, lalu buktikan dengan `cache_info()` bahwa hits memang mendominasi. Satu baris kode, tapi keputusannya tetap pakai data.
