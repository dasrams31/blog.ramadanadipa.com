---
title: Biaya AI Code Review 2026: AI Credits dan Kontrol Anggaran
description: Satu review AI Copilot bisa makan 25 sampai 1.000 AI credits. Pelajari harga Lite, Balanced, dan Max, plus cara mengunci anggaran tim agar tidak jebol.
cover: /assets/img/covers/biaya-ai-code-review-2026-ai-credits-actions-minutes-kontrol-anggaran.jpg
date: 2026-12-01
tags: [ai-code-review, github-copilot, ai-credits, github-actions, biaya-ai]
faq:
  - Berapa biaya satu kali AI code review GitHub Copilot?
  - GitHub memperkirakan rata-rata sekitar 0,25 dolar per review di level Lite, 1,50 dolar di Balanced yang menjadi default, dan 10 dolar di Max. Angka itu hanya untuk AI credits, belum termasuk GitHub Actions minutes di repository privat.
  - Apakah Copilot Free bisa memakai code review?
  - Tidak. Code review hanya tersedia di paket berbayar, mulai dari Copilot Pro 10 dolar per bulan. Paket Free tidak menyertakan fitur ini sama sekali.
  - Apa itu AI credits GitHub dan berapa harganya?
  - AI credits adalah unit penagihan Copilot sejak 1 Juni 2026, menggantikan premium requests. Satu credit bernilai 0,01 dolar, dan setiap paket menyertakan jatah credit bulanan, misalnya 1.500 credit di Copilot Pro.
  - Bagaimana cara membatasi biaya AI code review di tim?
  - Turunkan effort level ke Lite untuk PR kecil, batasi review otomatis hanya untuk PR yang siap merge, tulis instruksi review yang fokus, dan pasang budget cap di pengaturan organisasi agar pemakaian berhenti saat menyentuh batas.
---

Awal tahun ini aku mengaktifkan Copilot code review di semua repository tanpa pernah mengecek tagihannya. Tiga bulan kemudian angka di halaman billing membuatku berhenti sejenak: satu review dibayar dari dua meteran sekaligus, dan salah satunya tidak terlihat di dashboard Copilot.

Sejak 1 Juni 2026 GitHub mengganti penagihan Copilot dari premium requests menjadi AI credits, dan perubahan ini mengubah cara code review dihitung. Kalau kamu masih memakai angka lama dari artikel 2025, anggaranmu bisa meleset jauh. Artikel ini menjelaskan harga yang berlaku sekarang dan kontrol anggaran yang kupakai di projectku.

## Dua tagihan dalam satu review

Satu kali Copilot code review menagih dua hal yang berbeda. Ini poin yang paling sering dilewatkan, karena dokumentasi GitHub menyebutnya singkat dan kebanyakan orang hanya membaca harga paketnya.

Tagihan pertama adalah **AI credits**, bayaran untuk model yang membaca dan menilai kodemu. Satu credit bernilai 0,01 dolar, dan jumlah yang dipakai tergantung ukuran pull request, banyaknya konteks repository yang dibaca model, dan level effort yang kamu pilih.

Tagihan kedua adalah **GitHub Actions minutes**, bayaran untuk mesin yang menjalankan agen review sebagai workflow `copilot-pull-request-reviewer`. Di repository publik, menit ini gratis. Di repository privat, menit ini memotong jatah Actions di paket GitHub-mu, lalu ditagih 0,006 dolar per menit setelah jatah habis.

Artinya, menghitung biaya code review hanya dari harga paket Copilot adalah kesalahan pertama. Paket 19 dolar per seat belum tentu berarti total 19 dolar per orang, karena credit dan menit Actions dihitung di luar harga dasar begitu jatahnya habis.

## Berapa harga satu review: Lite, Balanced, dan Max

GitHub menyediakan empat level effort untuk code review, dan level ini langsung menentukan harga. Perkiraan resmi GitHub per 18 November 2026:

| Level | Cara kerja | Kisaran per review | Rata-rata |
| --- | --- | --- | --- |
| Lite | Umpan balik cepat untuk bug umum dan gaya kode | 0,05 sampai 1 dolar | 0,25 dolar |
| Balanced | Reasoning lebih tinggi untuk logika kompleks | 0,25 sampai 5 dolar | 1,50 dolar |
| Max | Beberapa model reasoning tinggi, pemeriksaan paling ketat | 1,50 sampai 25 dolar | 10 dolar |
| Adaptive | Copilot memilih level per pull request | Tergantung pilihan | Tidak pernah di atas batas maksimum |

Balanced adalah default sejak 28 September 2026, jadi kalau kamu tidak pernah mengubah pengaturan, setiap review otomatis memakai Balanced dengan rata-rata 1,50 dolar. Review besar atau yang memakai instruksi custom bisa menyentuh ujung atas kisaran, yaitu 5 dolar per review. Angka di atas adalah perkiraan GitHub, bukan tarif tetap, tapi cukup sebagai patokan anggaran.

Satu catatan untuk yang masih memakai penagihan lama: pelanggan Pro dan Pro+ tahunan yang dibeli sebelum perubahan masih memakai premium requests, dan sejak 1 Juni 2026 setiap review memakan 13 premium requests. Dengan jatah 300 requests per bulan di Pro, jatah itu habis hanya dalam sekitar 23 review.

## Jatah credit tiap paket

Setiap paket Copilot menyertakan jatah AI credits bulanan yang dipakai bersama oleh semua fitur bermeter: chat, agent mode, coding agent, dan code review. Code completion tidak memakan credit dan tetap unlimited di semua paket berbayar.

| Paket | Harga per bulan | AI credits per bulan |
| --- | --- | --- |
| Free | 0 dolar | Terbatas, tanpa code review |
| Pro | 10 dolar | 1.500 credit (15 dolar) |
| Pro+ | 39 dolar | 7.000 credit (70 dolar) |
| Max | 100 dolar | 20.000 credit (200 dolar) |
| Business | 19 dolar per seat | 1.900 credit per user, dikumpulkan di organisasi |
| Enterprise | 39 dolar per seat | 3.900 credit per user, dikumpulkan di organisasi |

Untuk developer solo, hitungannya sederhana. Copilot Pro memberi 1.500 credit, dan dengan rata-rata 150 credit per review di Balanced, jatah itu cukup untuk sekitar 10 review per bulan, sebelum kamu memakai chat atau agent mode sama sekali. Kalau kamu membuka 20 PR sebulan dan semuanya direview otomatis, credit habis di tengah bulan, lalu kamu ditagih 0,01 dolar per credit tambahan atau pemakaian dijeda sampai siklus berikutnya.

Untuk tim, Business lebih masuk akal karena credit dikumpulkan: tim 10 orang mendapat 19.000 credit bersama. Tapi yang membayar review otomatis adalah penulis PR, kecuali organisasi mengubah pengaturannya, jadi satu developer yang rajin membuka PR besar bisa menghabiskan jatah bersama tanpa disadari.

## Simulasi tagihan tim 10 orang

Contoh nyata: tim 10 developer, masing-masing membuka 20 PR per bulan. Total 200 review per bulan, semuanya otomatis di Balanced.

Biaya AI credits: 200 review dikali 1,50 dolar sama dengan 300 dolar per bulan. Paket Business 10 seat seharga 190 dolar sudah termasuk 19.000 credit, setara 190 dolar nilai pemakaian, jadi kekurangannya sekitar 110 dolar ditagih sebagai overage.

Biaya Actions minutes: asumsikan setiap review memakai runner Linux selama 3 menit, total 600 menit per bulan. GitHub Team menyertakan 3.000 menit per bulan, jadi dalam contoh ini masih tertutup jatah. Tapi kalau timmu juga menjalankan CI yang berat, menit ini cepat habis dan ditagih 0,006 dolar per menit.

Total kasar: sekitar 300 dolar per bulan untuk 200 review, atau 1,50 dolar per review. Angka ini naik cepat kalau kamu memakai Max atau PR-mu besar.

## Kesalahan umum yang bikin tagihan membengkak

Kesalahan pertama adalah membiarkan review otomatis aktif di semua PR, termasuk draft PR dan PR dependabot. Draft PR berubah berkali-kali dan setiap push bisa memicu review baru, jadi biarkan review berjalan hanya saat PR ditandai siap.

Kesalahan kedua adalah memakai Balanced atau Max untuk semua PR. PR yang hanya mengubah teks, konfigurasi, atau dependensi cukup direview di Lite. Selisihnya besar: rata-rata 0,25 dolar lawan 1,50 dolar, atau enam kali lipat.

Kesalahan ketiga adalah instruksi review yang terlalu panjang. Copilot membaca file instruksi custom di setiap review, dan setiap tokennya ikut dihitung. Instruksi 500 baris berisi seluruh standar coding perusahaanmu akan dibaca ulang di setiap review, jadi tulis yang pendek dan fokus.

Kesalahan keempat adalah tidak pernah melihat siapa yang membayar. Di pengaturan default, review otomatis dibebankan ke penulis PR, jadi credit habis tidak merata dan sulit dilacak. Pindahkan penagihan ke organisasi.

Kesalahan kelima adalah mengabaikan Actions minutes. Banyak tim kaget bukan karena credit, tapi karena menit Actions habis di tengah bulan. Periksa workflow `copilot-pull-request-reviewer` di tab Actions dan catat berapa menit yang dipakainya per review.

## Kontrol anggaran yang bisa langsung dipasang

Semua tuas kontrol ada di pengaturan organisasi atau repository. Yang paling penting adalah budget cap: batasi jumlah credit per bulan, dan tentukan apakah pemakaian berhenti atau lanjut dengan overage saat batas tercapai. Untuk tim kecil, pasang budget cap sedikit di atas jatah paket.

Langkah kedua adalah memilih effort level per repository. Repository dokumentasi dan config memakai Lite, repository inti yang menyentuh pembayaran memakai Balanced, dan Max hanya dipakai manual untuk PR kritis.

Langkah ketiga adalah menulis instruksi review yang hemat. File `.github/copilot-instructions.md` dibaca Copilot di setiap review, jadi simpan hanya aturan yang memengaruhi kualitas review, dan hapus aturan yang sudah ditangkap linter:

```markdown
# Copilot review instructions

Focus on:
- SQL injection and unvalidated user input in controllers
- N+1 queries in Eloquent relationships
- Missing authorization checks on new routes

Ignore formatting, handled by Pint.
```

Instruksi di atas pendek, spesifik, dan tidak mengulang pekerjaan linter. Bandingkan dengan instruksi 300 baris yang akan dibaca ulang dan ditagih di setiap review.

Langkah keempat adalah memantau pemakaian lewat API, bukan menunggu tagihan datang. Panggil endpoint Copilot usage dengan GitHub CLI:

```bash
gh api orgs/NAMA_ORG/copilot/usage \
  --jq '.[] | {date: .date, tokens: .total_tokens, users: .total_active_users}'
```

Jalankan perintah itu seminggu sekali. Kalau total token naik dua kali lipat dalam seminggu tanpa kenaikan jumlah PR yang sepadan, ada yang salah: mungkin review otomatis menyala di draft PR, atau ada satu repository yang PR-nya selalu besar.

## Langkah praktis hari ini

Pertama, buka pengaturan Copilot di organisasimu dan catat tiga angka: paket yang dipakai, jumlah credit bulanan, dan apakah overage aktif. Kedua, ubah effort level default ke Lite untuk repository yang PR-nya kecil dan sering, lalu naikkan ke Balanced hanya untuk repository inti. Perubahan lima menit ini bisa memangkas biaya review sampai enam kali lipat. Ketiga, matikan review otomatis untuk draft PR dan PR dependabot. Keempat, rapikan `.github/copilot-instructions.md` supaya pendek dan fokus. Kelima, jadwalkan pengecekan mingguan memakai perintah `gh api` di atas. Lima menit seminggu cukup untuk menghindari kejutan di akhir bulan.

## Penutup

AI code review di 2026 bukan lagi fitur gratis yang menempel di paket Copilot. Ia punya harga sendiri, dihitung dari dua meteran, dan naik mengikuti ukuran PR serta level effort yang kamu pilih. Kabar baiknya, semua tuas kontrolnya ada di tanganmu. Aturan praktis yang kupakai sendiri: Lite untuk PR rutin, Balanced untuk PR inti, Max hanya manual untuk PR kritis, dan budget cap selalu menyala. Dengan pola itu, tagihan review tim kecil tetap bisa ditebak di awal bulan, bukan ditemukan di akhir bulan.

Sumber angka: LeanOps, "GitHub Copilot Code Review Pricing", November 2026; Dev.to, "AI Code Review Pricing (2026)", Oktober 2026; Cubic.dev, "GitHub Copilot code review", Oktober 2026. Harga GitHub dapat berubah, jadi verifikasi di halaman pricing GitHub sebelum mengambil keputusan anggaran.
