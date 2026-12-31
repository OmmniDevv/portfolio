---
title: Dataclass Python, Class Data Tanpa Boilerplate
date: 2026-12-31
excerpt: Class yang isinya cuma menyimpan data tidak perlu __init__ dan __repr__ manual. Dataclass Python menuliskan keduanya, lengkap dengan nilai default yang aman.
tags: python, tutorial, dataclass, pemrograman
image: https://aiitech.in/Images/courses/python-programming-v2.jpg
---

Banyak class di Python sebenarnya cuma wadah data. Isinya nama, harga, stok, lalu selesai. Tapi menulisnya tetap butuh `__init__` yang menyalin tiap parameter ke `self`, ditambah `__repr__` supaya hasil print tidak berupa alamat memori yang tidak berguna. Sepuluh baris kode untuk sesuatu yang maksudnya cuma "simpan tiga nilai ini".

Dataclass, yang masuk pustaka standar sejak Python 3.7, menghapus pekerjaan repetitif itu. Kamu menulis deklarasi field-nya saja, dan Python membangkitkan `__init__`, `__repr__`, serta `__eq__` untukmu.

## Dari class biasa ke dataclass

Bandingkan dua versi berikut. Keduanya berperilaku sama untuk pemakaian dasar:

```python
class ProdukBiasa:
    def __init__(self, nama, harga, stok=0):
        self.nama = nama
        self.harga = harga
        self.stok = stok

    def __repr__(self):
        return f"ProdukBiasa(nama={self.nama!r}, harga={self.harga!r}, stok={self.stok!r})"
```

```python
from dataclasses import dataclass

@dataclass
class Produk:
    nama: str
    harga: int
    stok: int = 0

kopi = Produk("Kopi Tubruk", 15000, stok=20)
print(kopi)
# Produk(nama='Kopi Tubruk', harga=15000, stok=20)

print(kopi == Produk("Kopi Tubruk", 15000, stok=20))
# True
```

Perhatikan `__eq__` yang ikut terbangkit. Dua objek dataclass dianggap sama kalau semua field-nya sama, tanpa kamu menulis perbandingan apa pun. Untuk data yang sering dibandingkan di pengujian, ini menghemat banyak kode. Anotasi tipe seperti `str` dan `int` di sini tidak divalidasi saat runtime, tapi membantu editor dan pemeriksa tipe seperti mypy menangkap kesalahan lebih awal.

![Menulis kode Python di laptop](https://mostservs.com/wp-content/uploads/2026/03/python-programming.webp)

## Jebakan nilai default yang bisa berubah

Bagian yang paling sering menjebak pemula adalah nilai default berupa list atau dict. Di fungsi biasa, `def f(items=[])` membuat satu list yang dipakai bersama oleh semua pemanggilan. Dataclass menolak pola ini secara eksplisit dan memintamu memakai `field(default_factory=...)`:

```python
from dataclasses import dataclass, field

@dataclass
class Keranjang:
    pembeli: str
    items: list[str] = field(default_factory=list)

    def tambah(self, nama: str) -> None:
        self.items.append(nama)

a = Keranjang("Rani")
b = Keranjang("Bimo")
a.tambah("Kopi")
print(b.items)  # [] tetap kosong, tidak ikut terisi
```

`default_factory` dipanggil setiap objek baru dibuat, jadi tiap keranjang mendapat list-nya sendiri. Error yang dilempar dataclass saat kamu mencoba `items: list = []` memang disengaja. Itu bug klasik Python yang dicegat sebelum sempat kejadian.

## Frozen, validasi, dan konversi ke dict

Tiga fitur lain yang layak dikenal sejak awal. Pertama, `frozen=True` membuat objek tidak bisa diubah setelah dibuat, cocok untuk data konfigurasi atau koordinat:

```python
@dataclass(frozen=True)
class Titik:
    x: float
    y: float

p = Titik(1.0, 2.0)
p.x = 3.0  # FrozenInstanceError
```

Objek frozen juga otomatis bisa di-hash, jadi bisa dipakai sebagai kunci dict atau anggota set, selama semua field-nya juga bisa di-hash.

Kedua, `__post_init__` berjalan tepat setelah `__init__` bawaan selesai. Tempat ini pas untuk validasi atau menghitung field turunan:

```python
@dataclass
class Produk:
    nama: str
    harga: int
    stok: int = 0

    def __post_init__(self):
        if self.harga < 0:
            raise ValueError("harga tidak boleh negatif")
```

Ketiga, `asdict()` mengubah dataclass menjadi dict biasa, termasuk dataclass yang bersarang di dalamnya. Ini berguna saat data mau dikirim sebagai JSON:

```python
from dataclasses import asdict
import json

print(json.dumps(asdict(kopi)))
# {"nama": "Kopi Tubruk", "harga": 15000, "stok": 20}
```

Ada juga `replace()` untuk membuat salinan dengan sebagian field diganti, yang terasa alami dipasangkan dengan `frozen=True` karena objek aslinya memang tidak boleh diubah.

Sejak Python 3.10 ada juga opsi `slots=True`. Secara bawaan, tiap objek Python menyimpan atributnya dalam dict, yang fleksibel tapi memakan memori. Dengan slots, atribut dibatasi hanya pada field yang dideklarasikan, sehingga objeknya lebih ramping dan akses atributnya sedikit lebih cepat. Ini terasa kalau kamu membuat objek dalam jumlah besar, misalnya ratusan ribu baris data hasil membaca file CSV. Untuk pemakaian biasa, bedanya tidak akan terasa, jadi anggap saja bonus yang boleh dipakai saat memang dibutuhkan.

## Kapan dataclass bukan pilihan tepat

Dataclass tidak memvalidasi tipe. `Produk("Kopi", "lima belas ribu")` akan lolos tanpa protes, dan errornya baru muncul jauh di tempat lain. Kalau data datang dari luar, misalnya body request API atau file konfigurasi yang ditulis manusia, kamu butuh validasi sungguhan. Di situ pustaka seperti Pydantic lebih cocok, dan memang itu alasan Pydantic ada.

Dataclass juga kurang pas untuk class yang perilakunya jauh lebih penting daripada datanya. Class koneksi database atau pengelola sesi tidak butuh `__eq__` berbasis field, dan memaksakannya justru membingungkan.

Untuk wadah data internal yang kamu buat sendiri di dalam program, dataclass adalah pilihan bawaan yang masuk akal. Deklarasinya pendek, repr-nya terbaca, dan tidak ada dependensi tambahan yang perlu dipasang.
