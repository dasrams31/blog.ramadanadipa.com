---
title: Cara Membuat Portfolio Developer yang Dilirik Recruiter
description: Portfolio developer yang dilirik recruiter bukan yang paling ramai animasinya. Ini struktur, isi project, dan contoh kode yang benar-benar meyakinkan.
cover: /assets/img/covers/cara-membuat-portfolio-developer-yang-dilirik-recruiter.jpg
date: 2026-12-13
tags: [Portfolio Developer, Karier Developer, Web Development, Freelance, Belajar Programming]
faq:
  - Berapa project yang harus ada di portfolio developer pemula?
  - Tiga sampai empat project yang selesai dan bisa dibuka online jauh lebih meyakinkan daripada sepuluh project setengah jadi. Pilih project yang menunjukkan skill berbeda, misalnya satu aplikasi CRUD, satu integrasi API, dan satu project dengan autentikasi.
  - Apakah portfolio developer harus pakai domain sendiri?
  - Tidak wajib, tapi sangat membantu. Domain sendiri terlihat profesional dan mudah diingat recruiter. Kalau belum punya, subdomain gratis dari Vercel, Netlify, atau GitHub Pages sudah cukup asalkan situsnya cepat dan tidak error.
  - Project hasil tutorial boleh masuk portfolio?
  - Boleh sebagai bahan belajar, tapi jangan jadikan andalan. Ubah dulu fiturnya, ganti datanya, dan tambahkan satu fitur buatanmu sendiri supaya terlihat kamu paham, bukan cuma mengikuti video.
  - Apa bedanya portfolio dengan CV untuk developer?
  - CV merangkum riwayat dan skill dalam satu halaman untuk seleksi awal. Portfolio membuktikan skill itu lewat project yang bisa dibuka, dibaca kodenya, dan dicoba langsung oleh recruiter.
---

Recruiter tidak membuka portfolio kamu untuk mengagumi animasi. Mereka membuka portfolio untuk menjawab tiga pertanyaan dalam waktu kurang dari satu menit: orang ini bisa bikin apa, buktinya mana, dan cara menghubunginya bagaimana. Kalau tiga pertanyaan itu tidak terjawab cepat, tab portfolio kamu ditutup dan mereka lanjut ke kandidat berikutnya.

Aku menulis ini sebagai full stack developer yang pernah ada di posisi pengirim lamaran dan juga pernah membantu menilai kandidat. Kesimpulan jujurnya sederhana: portfolio yang dilirik bukan yang paling canggih teknologinya, tapi yang paling jelas buktinya. Artikel ini membahas struktur yang bekerja, isi project yang meyakinkan, dan contoh kode nyata yang bisa langsung kamu pakai.

## Apa yang Sebenarnya Dilihat Recruiter

Urutan baca recruiter biasanya begini. Pertama, judul dan satu kalimat tentang siapa kamu. Kedua, daftar project, dan mereka akan mengklik satu atau dua project yang paling relevan. Ketiga, link GitHub untuk melihat apakah kodenya rapi dan commit-nya masuk akal. Terakhir, kontak.

Artinya, halaman depan portfolio kamu harus menjawab semuanya tanpa perlu scroll jauh. Nama, peran, dan teknologi utama di bagian atas. Project terbaik langsung di bawahnya. Tombol kontak yang jelas. Itu saja. Bagian "tentang saya" yang panjang lebar justru jarang dibaca, jadi tulis singkat saja, tiga sampai empat kalimat.

Satu hal yang sering dilupakan: recruiter banyak yang membuka portfolio dari HP sambil berpindah aplikasi. Situs yang berat, lambat, atau tampilannya rusak di layar kecil langsung memberi kesan buruk, sebagus apa pun project di dalamnya.

## Struktur Portfolio yang Bekerja

Struktur yang aku rekomendasikan untuk developer pemula sampai menengah hanya lima bagian:

1. **Header**: nama, peran, satu kalimat nilai jual, dan tombol kontak.
2. **Project pilihan**: 3 sampai 4 project terbaik, masing-masing dengan gambar, deskripsi singkat, teknologi, link demo, dan link kode.
3. **Skill**: daftar teknologi yang benar-benar kamu kuasai, dikelompokkan, tanpa persen-persenan.
4. **Pengalaman atau perjalanan belajar**: singkat, fokus pada hasil.
5. **Kontak**: email yang aktif, GitHub, dan LinkedIn bila ada.

Perhatikan yang tidak ada di daftar itu: grafik skill berbentuk bar dengan angka 90 persen, testimoni palsu, dan daftar semua teknologi yang pernah kamu sentuh sekali. Angka persen skill itu tidak punya arti, karena 90 persen JavaScript itu diukur dari apa? Recruiter yang berpengalaman justru curiga melihatnya.

## Project: Kualitas Mengalahkan Kuantitas

Ini bagian terpenting. Tiga project yang selesai, ter-deploy, dan bisa dicoba jauh lebih kuat daripada sepuluh repo kosong berisi hasil fork tutorial.

Project yang bagus untuk portfolio punya ciri berikut:

- **Bisa dibuka online.** Link demo yang hidup adalah bukti paling meyakinkan. Project yang hanya ada di laptop kamu tidak bisa diverifikasi siapa pun.
- **Menyelesaikan masalah nyata**, sekecil apa pun. Aplikasi kasir untuk warung, pencatat stok untuk toko teman, atau alat bantu untuk komunitasmu sendiri terasa jauh lebih hidup daripada aplikasi to-do list ke seribu.
- **Menunjukkan skill yang berbeda-beda.** Satu project CRUD dengan autentikasi, satu project yang mengonsumsi API publik, satu project dengan database dan relasi yang benar. Kombinasi ini menunjukkan keluasan tanpa harus punya banyak project.
- **Kodenya bisa dibaca.** Nama variabel yang jelas, struktur folder yang wajar, dan README yang menjelaskan cara menjalankan project.

Untuk setiap project, tulis deskripsi dengan pola yang sama: masalahnya apa, kamu membangun apa, teknologi apa yang dipakai, dan apa hasil atau pelajaran terbesarnya. Pola ini disebut studi kasus mini, dan inilah yang membedakan portfolio serius dari sekadar galeri screenshot.

Contohnya seperti ini:

```markdown
### Aplikasi Stok Toko Sembako

Masalah: pemilik toko mencatat stok di buku tulis, sering selisih
saat barang masuk dan keluar di hari yang sama.

Solusi: aplikasi web Laravel dengan login admin, CRUD produk,
pencatatan barang masuk dan keluar, dan laporan stok menipis.

Teknologi: Laravel 12, MySQL, Blade, Tailwind CSS.

Hasil: dipakai harian oleh satu toko, waktu cek stok turun dari
sekitar 30 menit menjadi di bawah 5 menit.
```

Deskripsi seperti itu menjawab pertanyaan recruiter sebelum mereka sempat bertanya. Bandingkan dengan deskripsi "Project Laravel menggunakan MySQL dan Bootstrap" yang tidak memberi informasi apa pun tentang kemampuanmu.

## Kode Nyata: Fondasi Halaman Portfolio

Kamu tidak butuh framework berat untuk portfolio. HTML dan CSS yang rapi sudah cukup, dan justru membuktikan kamu paham fondasi. Berikut kerangka halaman portfolio yang benar secara teknis, lengkap dengan meta tag agar tautanmu tampil bagus saat dibagikan ke WhatsApp atau LinkedIn:

```html
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Rama: Full Stack Developer (Laravel dan React)</title>
  <meta name="description" content="Full stack developer yang membangun aplikasi web dengan Laravel, React, dan PostgreSQL. Lihat project dan hubungi saya.">
  <meta property="og:title" content="Rama: Full Stack Developer">
  <meta property="og:description" content="Project Laravel, React, dan PostgreSQL yang bisa langsung dicoba.">
  <meta property="og:image" content="https://contoh-domainmu.com/og-image.jpg">
  <meta property="og:type" content="website">
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header>
    <h1>Rama</h1>
    <p>Full stack developer. Saya membangun aplikasi web dengan
       Laravel, React, dan PostgreSQL, dari database sampai deploy.</p>
    <a href="mailto:emailkamu@gmail.com">Hubungi saya</a>
    <a href="https://github.com/usernamekamu">GitHub</a>
  </header>

  <main>
    <section id="project">
      <h2>Project Pilihan</h2>
      <article>
        <h3>Aplikasi Stok Toko Sembako</h3>
        <p>Aplikasi Laravel untuk mencatat stok barang masuk dan
           keluar, dipakai harian oleh satu toko.</p>
        <p>Teknologi: Laravel 12, MySQL, Tailwind CSS</p>
        <a href="https://demo.contoh.com">Lihat demo</a>
        <a href="https://github.com/usernamekamu/stok-toko">Lihat kode</a>
      </article>
    </section>
  </main>
</body>
</html>
```

Perhatikan beberapa detail yang sering dilewatkan pemula. Atribut `lang="id"` membantu mesin pencari dan pembaca layar. Meta `viewport` wajib ada supaya tampilan di HP tidak mengecil. Meta Open Graph (`og:`) menentukan gambar dan teks yang muncul saat link portfolio dibagikan, dan ini sering jadi kesan pertama recruiter sebelum situsmu dibuka. Terakhir, setiap project punya dua link: demo dan kode. Keduanya sama penting.

Kalau kamu lebih nyaman dengan React atau Next.js, silakan pakai. Tapi ingat, portfolio adalah bukti kemampuan, bukan tempat pamer teknologi. Situs statis yang cepat selalu mengalahkan aplikasi React yang loading-nya tiga detik.

## README GitHub adalah Portfolio Kedua

Banyak recruiter mengklik GitHub sebelum membaca portfolio sampai habis. Artinya profil GitHub kamu ikut dinilai. Tiga hal yang paling berpengaruh:

- **README profil** yang singkat: siapa kamu, fokus teknologimu, dan project terbaikmu.
- **Pin repository terbaik**, maksimal enam, dan pastikan semuanya punya README yang jelas.
- **Riwayat commit yang wajar.** Commit kecil dan rutin terlihat jauh lebih sehat daripada satu commit raksasa bertuliskan "update".

README project yang baik minimal berisi: project ini apa, screenshot, teknologi, cara menjalankan secara lokal, dan link demo. Contoh bagian cara menjalankannya:

```bash
git clone https://github.com/usernamekamu/stok-toko.git
cd stok-toko
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate --seed
php artisan serve
```

Kalau recruiter atau sesama developer bisa menjalankan projectmu hanya dengan mengikuti README, itu sinyal kuat bahwa kamu bekerja dengan rapi.

## Kesalahan Umum Pemula

Berikut kesalahan yang paling sering aku lihat, beserta cara menghindarinya:

- **Link demo mati.** Ini kesalahan paling fatal dan paling umum. Cek semua link portfolio kamu sebulan sekali. Project yang demo-nya mati lebih baik diturunkan sementara daripada dibiarkan.
- **Terlalu banyak project tutorial yang identik.** Aplikasi cuaca, to-do list, dan clone Netflix dari tutorial yang sama persis langsung dikenali. Ubah fitur dan datanya, atau ganti dengan project masalah nyata.
- **Mengaku menguasai segalanya.** Daftar skill berisi 30 teknologi membuat recruiter tidak percaya satu pun. Tulis yang benar-benar bisa kamu jelaskan saat interview.
- **Tidak ada cara menghubungi.** Email tersembunyi di footer dengan huruf kecil adalah cara tercepat kehilangan peluang. Taruh kontak di header dan di bagian akhir.
- **Desain mengorbankan kecepatan.** Animasi dan gambar raksasa yang membuat situs lambat justru merugikan. Kompres gambar, batasi animasi, dan uji di HP kelas menengah.
- **Bahasa yang berlebihan.** Kalimat seperti "passionate developer yang berdedikasi tinggi" tidak membuktikan apa-apa. Ganti dengan fakta: apa yang sudah kamu bangun dan untuk siapa.

## Langkah Praktis yang Bisa Langsung Dicoba

Kalau portfolio kamu belum ada atau masih berantakan, kerjakan urutan ini dalam satu sampai dua minggu:

1. Pilih 3 project terbaikmu. Kalau belum punya, bangun satu project masalah nyata minggu ini, sekecil apa pun.
2. Deploy ketiganya sampai bisa dibuka dari HP orang lain. Gunakan Vercel atau Netlify untuk frontend, dan VPS atau layanan gratis untuk backend.
3. Tulis studi kasus mini untuk tiap project dengan pola masalah, solusi, teknologi, hasil.
4. Buat halaman portfolio sederhana dengan struktur lima bagian di atas. HTML dan CSS saja cukup untuk versi pertama.
5. Rapikan GitHub: README profil, pin repo terbaik, README tiap project.
6. Minta satu teman membuka portfolio kamu dari HP-nya dan ceritakan kesan pertamanya dalam 30 detik pertama. Perbaiki yang membingungkan.
7. Taruh link portfolio di CV, LinkedIn, dan bio GitHub. Portfolio yang tidak disebarkan tidak akan dilihat siapa pun.

Setelah versi pertama tayang, perbarui portfolio setiap selesai project baru, bukan setahun sekali. Portfolio yang hidup, dengan project terbaru beberapa bulan terakhir, memberi sinyal kamu aktif belajar dan bekerja.

## Penutup

Portfolio yang dilirik recruiter pada dasarnya adalah portfolio yang memudahkan pekerjaan mereka: jelas siapa kamu, jelas buktinya, jelas cara menghubunginya. Kamu tidak perlu desain pemenang penghargaan. Kamu perlu tiga project nyata yang bisa dibuka, deskripsi yang jujur dan spesifik, kode yang rapi di GitHub, dan situs yang cepat di HP.

Mulai dari versi paling sederhana minggu ini, lalu perbaiki sambil jalan. Portfolio terbaik bukan yang paling sempurna, tapi yang sudah tayang dan terus diperbarui.
