---
title: Discriminated Union TypeScript Tanpa Boolean Kacau
date: 2026-12-30
excerpt: Status loading, sukses, dan error sering dicampur boolean sampai kacau. Discriminated union di TypeScript membuat tiap status punya bentuk data yang jelas.
tags: typescript, tutorial, javascript, frontend
image: https://d3f1iyfxxz8i1e.cloudfront.net/courses/course_image/f62bd3f2cd20.jpg
---

Pernah menulis state seperti ini? Ada `isLoading`, ada `data`, ada `error`, semuanya dalam satu objek. Awalnya rapi. Lalu suatu hari `isLoading` bernilai true tapi `data` juga terisi sisa request sebelumnya, dan `error` ikut terisi. Komponenmu bingung harus menampilkan apa, dan kamu bingung status mana yang sebenarnya sedang terjadi.

Masalahnya bukan di komponen. Masalahnya tipe datanya mengizinkan kombinasi yang seharusnya mustahil. Di sinilah discriminated union membantu: tiap status jadi bentuk data yang terpisah, dan TypeScript yang menjaga supaya kamu tidak mencampurnya.

## Bentuk lama yang mengundang bug

```ts
type State = {
  isLoading: boolean;
  data: User[] | null;
  error: string | null;
};
```

Dengan tipe ini, ada delapan kombinasi boolean dan null yang mungkin, padahal yang masuk akal cuma tiga: lagi memuat, berhasil, atau gagal. Enam kombinasi sisanya adalah sumber bug yang menunggu giliran. TypeScript tidak akan protes, karena secara tipe semuanya sah.

## Satu field penanda, tiga bentuk

Discriminated union memakai satu field bersama, biasanya bernama `status`, yang nilainya berbeda di tiap bentuk. Field itulah penandanya, alias diskriminannya.

```ts
type State =
  | { status: "loading" }
  | { status: "success"; data: User[] }
  | { status: "error"; message: string };
```

Sekarang status loading tidak punya `data` sama sekali. Status error wajib punya `message`, dan tidak mungkin punya `data`. Kombinasi mustahil tadi tidak bisa ditulis, karena tipenya memang tidak menyediakan tempatnya.

![Layar laptop menampilkan kode TypeScript](https://app.bitbybit.dev/assets/school/bitbybit-school-typescript.jpeg)

## TypeScript mempersempit tipe untukmu

Bagian enaknya terasa saat kamu membaca state ini. Begitu kamu memeriksa `status`, TypeScript tahu persis bentuk mana yang sedang kamu pegang.

```ts
function render(state: State) {
  switch (state.status) {
    case "loading":
      return "Memuat...";
    case "success":
      return `${state.data.length} pengguna ditemukan`;
    case "error":
      return `Gagal: ${state.message}`;
  }
}
```

Di cabang `"success"`, `state.data` aman diakses tanpa cek null, karena bentuk itu memang selalu membawa data. Di cabang `"loading"`, kalau kamu iseng menulis `state.data`, editor langsung menandainya merah. Kesalahan ketahuan saat menulis kode, bukan saat user membuka halaman.

## Jaga supaya tidak ada status yang terlupa

Ada trik kecil yang membuat pola ini makin kuat. Tambahkan cabang `default` yang memaksa TypeScript memeriksa kelengkapan switch.

```ts
function assertNever(value: never): never {
  throw new Error(`Status tidak dikenal: ${JSON.stringify(value)}`);
}

// di akhir switch:
default:
  return assertNever(state);
```

Kalau besok kamu menambah status baru, misalnya `"empty"` untuk hasil kosong, semua switch yang belum menangani status itu akan error saat kompilasi. Kamu dipaksa mengunjungi tiap tempat yang perlu diubah. Tanpa trik ini, status baru bisa lolos diam-diam dan tampil sebagai halaman kosong di production.

## Mengubah state tanpa drama

Saat memakai pola ini di React, perubahan state jadi terasa lebih tegas. Kamu tidak lagi menyalakan dan mematikan beberapa boolean dalam urutan yang harus benar. Kamu cukup mengganti seluruh state dengan bentuk berikutnya.

```tsx
const [state, setState] = useState<State>({ status: "loading" });

async function muat() {
  setState({ status: "loading" });
  try {
    const res = await fetch("/api/users");
    if (!res.ok) throw new Error(`HTTP ${res.status}`);
    const data: User[] = await res.json();
    setState({ status: "success", data });
  } catch (err) {
    setState({ status: "error", message: String(err) });
  }
}
```

Perhatikan bahwa tidak ada langkah membersihkan error lama atau mengosongkan data lama secara manual. Bentuk baru menggantikan bentuk lama sepenuhnya, jadi tidak ada sisa status sebelumnya yang tertinggal dan ikut tampil. Ini menghilangkan satu kelas bug yang biasanya muncul saat request kedua gagal setelah request pertama berhasil.

## Di mana pola ini paling terasa

Selain state fetch, pola yang sama cocok untuk banyak hal: hasil validasi form yang bisa sukses atau gagal dengan daftar error, status pembayaran yang bisa pending, lunas, atau ditolak, sampai bentuk pesan chat yang bisa berupa teks, gambar, atau stiker. Setiap kali kamu tergoda menulis beberapa boolean yang saling meniadakan, itu tanda discriminated union layak dipertimbangkan.

Aturan praktisnya gampang diingat. Kalau sebuah data hanya bisa berada di satu keadaan pada satu waktu, buat keadaannya jadi tipe yang terpisah. Biarkan compiler yang mengingat aturan itu, supaya kamu tidak perlu mengingatnya di kepala setiap kali menulis komponen baru.
