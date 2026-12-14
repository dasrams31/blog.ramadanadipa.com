---
title: 10 Pertanyaan Interview Programmer Pemula + Jawaban
description: Sepuluh pertanyaan interview programmer pemula yang paling sering keluar, lengkap dengan contoh jawaban, kode latihan, dan kesalahan yang harus dihindari.
cover: /assets/img/covers/10-pertanyaan-interview-programmer-pemula.jpg
date: 2026-12-14
tags: [Interview Kerja, Karier Developer, Belajar Programming, Programmer Pemula, Tips Kerja]
faq:
  - Pertanyaan interview programmer pemula apa yang paling sering keluar?
  - Yang paling sering adalah ceritakan tentang diri kamu, project apa yang pernah kamu buat, perbedaan frontend dan backend, apa itu API, dan cara kamu menyelesaikan error. Perusahaan pemula lebih menilai cara berpikir dan kemauan belajar daripada hafalan istilah.
  - Bagaimana cara menjawab pertanyaan teknis yang tidak saya tahu?
  - Jujur saja, lalu tunjukkan cara kamu mencari jawabannya. Sebutkan yang kamu tahu sebagian, jelaskan langkah debugging atau dokumentasi yang akan kamu baca, dan jangan mengarang jawaban yang terdengar meyakinkan tapi salah.
  - Apakah interview programmer pemula pasti ada live coding?
  - Tidak selalu, tapi banyak perusahaan memberi soal kecil seperti FizzBuzz, membalik string, atau query SQL sederhana. Soal itu untuk melihat logika dasar dan cara kamu menjelaskan proses berpikir, bukan untuk menjebak.
  - Berapa lama persiapan interview kerja programmer untuk pemula?
  - Dua sampai empat minggu cukup kalau fokus. Ulangi dasar bahasa yang kamu pakai, siapkan cerita dua project terbaik, latihan soal logika sederhana, dan riset perusahaan yang kamu lamar supaya jawabanmu nyambung dengan kebutuhan mereka.
---

Interview pertama sebagai programmer pemula itu menegangkan bukan karena soalnya susah, tapi karena kamu belum tahu apa yang sebenarnya dinilai. Kabar baiknya, pertanyaan yang keluar hampir selalu itu-itu saja. Perusahaan tahu kamu pemula, jadi mereka tidak mengharapkan jawaban setingkat senior. Yang mereka cari adalah dasar yang benar, cara berpikir yang runtut, dan bukti bahwa kamu bisa belajar tanpa harus disuapi terus.

Aku menulis daftar ini dari pengalaman melamar dan membantu menilai kandidat. Sepuluh pertanyaan di bawah adalah yang paling sering muncul, lengkap dengan cara menjawabnya yang jujur dan tetap meyakinkan.

## 1. Ceritakan Tentang Diri Kamu

Ini pertanyaan pembuka yang hampir pasti ada, dan di sinilah banyak pemula mulai berantakan karena menceritakan riwayat hidup dari SD. Jawab dengan pola tiga bagian: siapa kamu sekarang, apa yang sudah kamu buat, dan kenapa kamu melamar di sini. Cukup satu sampai dua menit.

Contohnya: "Saya fresh graduate informatika, enam bulan terakhir fokus belajar Laravel dan React. Project terakhir saya aplikasi stok toko yang sudah dipakai satu toko sembako, lengkap dengan login dan laporan. Saya melamar di sini karena stack perusahaan ini sama dengan yang saya pelajari, jadi saya bisa cepat berkontribusi sambil belajar standar tim."

Perhatikan, contoh itu menyebut bukti konkret, bukan klaim seperti "saya pekerja keras dan cepat belajar" tanpa contoh.

## 2. Project Apa yang Pernah Kamu Buat?

Jangan sebutkan semua project. Pilih dua yang terbaik dan kuasai ceritanya: masalahnya apa, teknologi apa yang dipakai, bagian tersulitnya apa, dan bagaimana kamu menyelesaikannya. Interviewer hampir selalu menggali dari jawaban ini, jadi pastikan kamu benar-benar paham kode yang kamu tulis sendiri.

Kalau project kamu hasil tutorial, akui saja, lalu jelaskan bagian yang kamu ubah atau tambahkan sendiri. Kejujuran seperti itu jauh lebih baik daripada mengaku-ngaku, karena pertanyaan lanjutan akan membongkarnya dalam dua menit.

## 3. Apa Bedanya Frontend dan Backend?

Jawaban yang diharapkan sederhana: frontend adalah bagian yang dilihat dan disentuh user di browser, backend adalah bagian di server yang mengolah data, mengatur logika bisnis, dan berbicara ke database. Beri contoh dari project kamu supaya tidak terdengar seperti hafalan.

Misalnya form login: frontend menampilkan form dan memvalidasi input kosong, backend memeriksa email dan password ke database lalu membuat session. Satu contoh nyata seperti ini menunjukkan kamu paham alurnya, bukan cuma definisinya.

## 4. Apa Itu API dan Pernah Pakai?

API adalah cara dua aplikasi berkomunikasi lewat aturan yang disepakati, biasanya lewat HTTP dengan format JSON. Kalau pernah fetch data dari API publik atau membuat REST API sendiri, ceritakan. Kalau belum pernah, katakan belum, tapi jelaskan pemahamanmu dan rencana belajarmu.

Contoh kode kecil yang sering ditanyakan cara bacanya:

```javascript
async function ambilProduk() {
  const response = await fetch("https://api.contoh.com/produk");
  if (!response.ok) {
    throw new Error("Gagal mengambil data: " + response.status);
  }
  const data = await response.json();
  return data;
}
```

Kalau kamu bisa menjelaskan kenapa ada `await`, kenapa status response perlu dicek, dan apa isi `data`, itu sudah nilai plus besar untuk level pemula.

## 5. Bagaimana Cara Kamu Menyelesaikan Error?

Ini pertanyaan favorit saya, karena jawabannya menunjukkan apakah kamu akan jadi beban atau aset di tim. Jawaban yang bagus menyebut langkah runtut: baca pesan error sampai selesai, cari baris yang ditunjuk, periksa perubahan terakhir, buat kasus terkecil yang memicu error, baru cari di dokumentasi atau tanya dengan konteks yang jelas.

Jawaban yang buruk adalah "saya copy errornya ke Google atau tanya AI". Bukan karena itu dilarang, semua developer melakukannya, tapi karena itu menunjukkan kamu melewatkan langkah memahami masalahnya dulu.

## 6. Soal Live Coding: FizzBuzz dan Teman-temannya

Soal klasik untuk pemula adalah FizzBuzz: cetak angka 1 sampai 100, ganti kelipatan 3 dengan Fizz, kelipatan 5 dengan Buzz, dan kelipatan keduanya dengan FizzBuzz. Kedengarannya sepele, tapi soal ini menyaring kandidat yang benar-benar bisa menulis logika dasar.

```javascript
for (let i = 1; i <= 100; i++) {
  if (i % 15 === 0) {
    console.log("FizzBuzz");
  } else if (i % 3 === 0) {
    console.log("Fizz");
  } else if (i % 5 === 0) {
    console.log("Buzz");
  } else {
    console.log(i);
  }
}
```

Kunci saat live coding bukan langsung menulis jawaban sempurna. Ucapkan pikiranmu keras-keras: "Saya cek kelipatan 15 dulu, karena kalau cek 3 duluan, angka 15 akan tertangkap sebagai Fizz." Interviewer menilai proses berpikir itu, dan diam total selama lima menit adalah sinyal yang buruk walau akhirnya benar.

Soal lain yang setara levelnya: membalik string, menghitung huruf vokal, mencari angka terbesar di array, dan query SQL sederhana seperti mengambil user yang terdaftar bulan ini.

## 7. Apa Bedanya SQL dan NoSQL, atau MySQL dan PostgreSQL?

Untuk pemula, cukup jawab inti: database relasional seperti MySQL dan PostgreSQL menyimpan data dalam tabel yang saling berhubungan dan cocok untuk data terstruktur seperti transaksi dan user. NoSQL seperti MongoDB menyimpan dokumen fleksibel dan cocok saat struktur data sering berubah.

Yang dinilai bukan kedalaman, tapi apakah kamu tahu kapan memilih yang mana. Menyebut foreign key dan relasi tabel sebagai alasan memilih SQL sudah cukup meyakinkan.

## 8. Pernah Pakai Git? Jelaskan Alur Kerjamu

Hampir semua tim memakai Git, jadi pertanyaan ini hampir pasti muncul. Siapkan jawaban tentang alur dasar: clone repo, buat branch untuk fitur, commit dengan pesan yang jelas, push, lalu buat pull request untuk direview.

```bash
git checkout -b fitur/login-user
git add .
git commit -m "Tambah form login dan validasi email"
git push origin fitur/login-user
```

Kalau kamu selama ini hanya commit langsung ke main untuk project pribadi, akui dan jelaskan bahwa kamu paham alur branch dari belajar. Itu jauh lebih baik daripada pura-pura berpengalaman kerja tim.

## 9. Kenapa Kami Harus Memilih Kamu?

Jangan jawab dengan sifat umum. Hubungkan tiga hal: skill yang relevan dengan lowongan, bukti dari project, dan kesiapan belajar hal spesifik yang dipakai perusahaan. Riset dulu perusahaan itu sebelum interview: produknya apa, stacknya apa, dan sebutkan satu hal yang membuatmu tertarik.

Jawaban seperti "saya sudah membangun aplikasi CRUD dengan Laravel dan MySQL yang mirip dengan produk internal perusahaan ini, jadi masa adaptasi saya lebih singkat" terdengar jauh lebih kuat daripada "saya rajin dan bertanggung jawab".

## 10. Ada Pertanyaan untuk Kami?

Selalu ada, dan jawab "tidak ada" adalah kesalahan. Pertanyaan yang bagus menunjukkan kamu serius: teknologi apa yang dipakai tim, bagaimana proses review kode, seperti apa mentoring untuk junior, dan apa target tiga bulan pertama untuk posisi ini.

Hindari menanyakan gaji dan cuti di interview pertama kecuali mereka yang membuka topiknya. Itu urusan tahap HR, bukan tahap teknis.

## Kesalahan Umum Pemula Saat Interview

Beberapa pola yang sering membuat kandidat bagus gagal:

- **Mengarang jawaban.** Interviewer berpengalaman langsung tahu. Jujur tidak tahu, lalu jelaskan cara mencarinya, selalu menang.
- **Menjelekkan tempat lama atau dosen.** Sekecil apa pun, itu membuat interviewer membayangkan kamu menjelekkan mereka nanti.
- **Tidak riset perusahaan.** Datang tanpa tahu produk mereka menunjukkan lamaranmu asal sebar.
- **Diam saat live coding.** Proses berpikir yang diucapkan lebih penting daripada kode yang langsung sempurna.
- **Terlalu merendah.** Mengatakan "saya tidak bisa apa-apa" berulang kali membuat interviewer percaya. Sebutkan yang bisa kamu lakukan, dengan bukti.

## Langkah Praktis Persiapan Dua Minggu

Kalau jadwal interviewmu dua minggu lagi, ini rencana yang realistis. Hari pertama sampai ketiga, tulis dan latih jawaban sepuluh pertanyaan di atas dengan suara keras, bukan hanya dibaca. Hari keempat sampai ketujuh, kerjakan satu soal logika kecil per hari dan ulangi dasar bahasa utamamu. Minggu kedua, rapikan dua project terbaikmu: pastikan bisa dibuka online, README jelas, dan kamu hafal cerita di baliknya. Sehari sebelum interview, riset perusahaan dan siapkan tiga pertanyaan untuk mereka.

Interview pemula pada dasarnya adalah percakapan untuk membuktikan tiga hal: dasarmu benar, cara berpikirmu runtut, dan kamu enak diajak kerja sama. Sepuluh pertanyaan ini mencakup hampir semuanya. Latih jawabannya dengan jujur, siapkan bukti projectmu, dan masuk ruangan dengan tenang. Sisanya adalah jam terbang, dan itu hanya bisa didapat dengan berani melamar.
