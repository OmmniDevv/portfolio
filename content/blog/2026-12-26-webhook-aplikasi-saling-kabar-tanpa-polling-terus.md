---
title: "Webhook: Aplikasi Saling Kabar Tanpa Polling Terus"
date: 2026-12-26
excerpt: Webhook membuat server lain mengabari aplikasi kamu saat ada kejadian, jadi tidak perlu polling tiap beberapa detik. Ini cara kerja dan contoh kodenya.
tags: webhook, api, backend, javascript, tutorial
image: https://www.aidiagrammaker.com/_astro/feb-what-is-a-webhook.rFXqJFXj.png
---

Bayangkan aplikasi kamu menunggu pembayaran dari payment gateway. Cara paling polos: tiap lima detik, aplikasi bertanya ke API gateway, "sudah dibayar belum?" Sembilan puluh sembilan persen jawabannya "belum", tapi request tetap jalan, kuota API tetap terpakai, dan status pesanan tetap telat berubah sampai polling berikutnya. Cara bertanya berulang seperti itu namanya polling, dan webhook adalah kebalikannya.

Webhook itu sederhana. Kamu memberi satu URL ke layanan lain, lalu saat kejadian yang kamu pedulikan terjadi, layanan itu mengirim HTTP POST ke URL tersebut berisi data kejadiannya. Bukan kamu yang bertanya, mereka yang mengabari. GitHub memakai pola ini untuk memberi tahu server kamu saat ada push. Stripe dan Midtrans memakainya untuk status pembayaran. Bot Telegram juga bisa menerima update lewat webhook alih-alih polling.

## Bentuk datanya cuma JSON biasa

Payload webhook umumnya JSON dengan field tipe kejadian dan data terkait. Contoh yang mirip notifikasi pembayaran:

```json
{
  "event": "payment.paid",
  "order_id": "INV-2026-0042",
  "amount": 150000,
  "paid_at": "2026-12-26T07:39:00+07:00"
}
```

Di sisi penerima, kamu membuat satu endpoint POST. Contoh minimal pakai Express:

```js
import express from "express";

const app = express();
app.use(express.json());

app.post("/webhook/pembayaran", (req, res) => {
  const { event, order_id } = req.body;

  if (event === "payment.paid") {
    // tandai pesanan sebagai lunas di database
    console.log(`Pesanan ${order_id} sudah dibayar`);
  }

  res.status(200).send("ok");
});

app.listen(3000);
```

Balas 200 secepatnya. Pengirim biasanya menunggu respons dalam hitungan detik, dan kalau endpoint kamu lambat atau error, mereka akan mencoba lagi nanti. Jadi pekerjaan berat seperti mengirim email atau memproses file sebaiknya dilempar ke antrean, bukan dikerjakan sebelum membalas.

![Developer menulis kode backend di laptop](https://blog.zyston.com/hubfs/Imported_Blog_Media/programmer-laptop-codes.jpg)

## Dua jebakan yang paling sering kena

Jebakan pertama: endpoint webhook itu publik. Siapa pun yang tahu URL-nya bisa mengirim POST palsu berisi "payment.paid" dan pesanan gratis pun lunas. Karena itu layanan serius menyertakan tanda tangan di header, biasanya HMAC-SHA256 dari body mentah memakai secret yang hanya diketahui kamu dan pengirim. Tugas kamu menghitung ulang tanda tangannya dan membandingkan.

```js
import crypto from "node:crypto";

function tandaTanganValid(bodyMentah, header, secret) {
  const hitungan = crypto
    .createHmac("sha256", secret)
    .update(bodyMentah)
    .digest("hex");
  return crypto.timingSafeEqual(
    Buffer.from(hitungan),
    Buffer.from(header)
  );
}
```

Perhatikan kata body mentah. Tanda tangan dihitung dari byte persis yang dikirim, jadi kamu harus membaca body sebelum di-parse jadi JSON. Di Express, itu berarti memakai `express.raw()` khusus untuk route webhook, atau menyimpan raw body lewat opsi `verify` di `express.json()`. Kalau kamu parse dulu lalu stringify ulang, urutan field bisa berubah dan tanda tangan tidak akan cocok, padahal datanya sama. Ini sumber error verifikasi yang paling sering bikin orang bingung berjam-jam.

Jebakan kedua: pengiriman ulang. Karena jaringan bisa putus di tengah, pengirim yang baik akan retry kalau tidak menerima 200. Artinya event yang sama bisa datang dua atau tiga kali. Endpoint kamu harus idempotent, maksudnya memproses event yang sama berkali-kali hasilnya tetap sama seperti sekali. Cara praktisnya, simpan `event_id` atau `order_id` yang sudah diproses, lalu abaikan duplikatnya. Menandai pesanan lunas dua kali memang tidak berbahaya, tapi mengirim voucher atau menambah saldo dua kali jelas masalah.

## Menguji webhook dari laptop

Masalah klasik saat pengembangan: server kamu di localhost tidak bisa dijangkau internet. Solusinya tunnel seperti ngrok atau Cloudflare Tunnel, yang memberi URL publik sementara yang meneruskan request ke localhost. Daftarkan URL tunnel itu di dashboard layanan, lalu picu event uji. Banyak layanan juga menyediakan tombol "kirim event contoh" supaya kamu tidak perlu transaksi sungguhan.

Kalau tunnel terasa ribet, ada layanan penangkap webhook seperti webhook.site. Kamu dapat URL sekali pakai, arahkan webhook ke sana, dan lihat persis payload serta header yang dikirim. Berguna untuk memastikan bentuk datanya sebelum menulis kode penerima.

## Kapan webhook bukan jawaban

Webhook cocok untuk kejadian yang jarang tapi penting: pembayaran masuk, push ke repo, formulir terkirim. Untuk data yang berubah tiap detik, misalnya posisi kurir di peta, webhook akan membanjiri server kamu, dan polling atau WebSocket lebih masuk akal. Webhook juga tidak menjamin urutan. Event "pesanan dibuat" dan "pesanan dibayar" bisa tiba terbalik kalau salah satunya kena retry, jadi logika kamu jangan mengasumsikan urutan kedatangan sama dengan urutan kejadian. Pakai timestamp dari payload kalau urutan itu penting.

Intinya, webhook memindahkan beban dari "bertanya terus" menjadi "dikabari saat perlu". Sekali endpoint-nya aman dan idempotent, pola ini menghemat banyak request dan membuat status di aplikasi kamu berubah hampir seketika.
