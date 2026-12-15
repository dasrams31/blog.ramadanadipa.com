---
title: Claude Ship: AI Approve PR Sendiri, Aman atau Tidak?
description: Claude Ship dari Anthropic bisa review, perbaiki, dan approve pull request di GitHub. Ini cara kerjanya, contoh policy file, biaya, dan risiko keamanannya.
cover: /assets/img/covers/claude-ship-ai-approve-pull-request-sendiri-aman.jpg
date: 2026-12-15
tags: [Claude Ship, Anthropic, Code Review AI, GitHub, Pull Request]
faq:
  - Apa itu Claude Ship?
  - Claude Ship adalah rangkaian tiga agent Anthropic untuk pull request di GitHub, diumumkan 23 November 2026. Code Review mencari masalah, PR Steward mendorong perbaikan, dan Claude Approvals memutuskan siapa yang masih harus approve berdasarkan policy file di repo.
  - Apakah Claude Ship bisa merge pull request sendiri?
  - Tidak secara langsung. PR Steward dirancang tidak approve dan tidak merge. Claude Approvals bisa memberi approval yang sah di GitHub bila policy mengizinkan, lalu merge tetap mengikuti branch protection rules. Kombinasi auto-merge dan policy tanpa manusia bisa membuat PR merge tanpa ada orang yang bertindak.
  - Berapa biaya Claude Ship?
  - Claude Ship ditagih berdasarkan token lewat usage credits organisasi, terpisah dari jatah plan. TechRepublic pada November 2026 menyebut estimasi dokumentasi Anthropic untuk satu code review tipikal sekitar 15 sampai 25 dolar, jadi biaya sangat tergantung ukuran dan frekuensi PR.
  - Apakah Claude Ship tersedia untuk developer individu?
  - Versi repo untuk tim tersedia di plan Claude Team dan Enterprise. Developer individu bisa mencoba alur serupa lewat perintah /ship di Claude Code versi 2.1.330 atau lebih baru, dengan GitHub CLI 2.63 atau lebih baru, dan merge tetap dilakukan sendiri.
---

Anthropic mengumumkan Claude Ship pada 23 November 2026, dan bagian yang paling banyak dibicarakan bukan kemampuan review-nya. Yang baru adalah langkah terakhirnya: dalam kondisi tertentu, Claude boleh memberi approval resmi pada pull request. Approval itu dihitung GitHub seperti approval manusia, jadi bisa memenuhi syarat merge di branch protection.

Pertanyaan yang wajar muncul: aman atau tidak? Jawaban jujurnya, tergantung policy yang kamu tulis. Claude Ship bukan satu bot yang mengambil alih repo. Ia tiga agent dengan tugas terpisah, dan yang memutuskan justru file konfigurasi milik tim kamu sendiri. Di situlah letak kekuatan sekaligus risikonya.

## Tiga Agent, Tiga Tugas yang Dipisah

Claude Ship membagi pekerjaan setelah pull request dibuka menjadi tiga tahap.

Pertama, **Code Review**. Bagian ini sudah generally available sebelum Claude Ship diumumkan. Ia membaca perubahan beserta kode di sekitarnya, memverifikasi temuannya sendiri, lalu memasang komentar inline yang diurutkan berdasarkan tingkat keparahan. Code Review tidak approve dan tidak memblokir merge dengan sendirinya. Ia hanya memberi temuan.

Kedua, **PR Steward**, masih beta. Tugasnya menjaga PR tetap hijau: menangani CI yang gagal, merge conflict, dan komentar review dari manusia maupun bot lain. Ia mendorong commit perbaikan, lalu berkomentar menjelaskan apa yang diubah dan cara membatalkannya. Poin desain yang penting: menurut dokumentasi Anthropic, PR Steward dirancang untuk tidak approve dan tidak merge pull request. Yang memperbaiki tidak ikut memutuskan.

Ketiga, **Claude Approvals**, juga beta. Inilah agent yang memutuskan. Ia membaca policy file `.claude/approvals.yml` di default branch, lalu menentukan berapa orang yang harus approve dan apakah Claude boleh ikut approve atau hanya boleh berkomentar. Anthropic menggambarkannya seperti CODEOWNERS yang lebih pintar, karena aturannya bisa mempertimbangkan isi diff, bukan hanya path file.

Pemisahan ini masuk akal. Masalah klasik AI code review adalah satu sistem yang menulis, memperbaiki, lalu menyetujui pekerjaannya sendiri. Di Claude Ship, tiga peran itu dipisah dan approval hanya datang dari agent ketiga, itupun bila policy kamu mengizinkan.

## Policy File: Di Sini Keputusan Sebenarnya Dibuat

Contoh policy minimal dari dokumentasi Anthropic meminta dua orang untuk setiap perubahan, dan Claude hanya boleh berkomentar:

```yaml
# .claude/approvals.yml
version: 1
mode: observe
rules:
  - purpose: "A change takes two people, and Claude doesn't approve."
    paths: ["**"]
    verdict: { claude: comments, seats: 2 }
    advisory: [claude/code_review]
```

Dua field yang wajib kamu pahami adalah `seats` dan `claude`. `seats` adalah jumlah manusia yang harus approve. `claude: comments` berarti Claude hanya berkomentar, sedangkan `claude: approves` berarti Claude boleh memberi approval resmi untuk rule tersebut.

Perhatikan juga baris `advisory: [claude/code_review]`. Baris ini mudah terlewat, padahal setelah policy file masuk ke default branch, code review otomatis bisa berhenti untuk file yang cocok dengan rule, kecuali rule tersebut menyebut classifier `claude/code_review`. Policy yang terlihat aman bisa diam-diam mematikan review yang selama ini kamu andalkan.

Untuk tim kecil, pola yang lebih masuk akal adalah membedakan path rutin dan path sensitif. Contoh berikut adalah adaptasi dari pola di dokumentasi, bukan salinan resmi, jadi uji dulu di mode observe sebelum dipakai:

```yaml
# .claude/approvals.yml
version: 1
mode: observe
rules:
  - purpose: "Docs dan test boleh diapprove Claude setelah review lolos."
    paths: ["docs/**", "tests/**"]
    verdict: { claude: approves, seats: 1 }
    advisory: [claude/code_review]
  - purpose: "Billing dan auth wajib dua manusia, Claude hanya komentar."
    paths: ["app/Billing/**", "app/Auth/**", ".claude/**"]
    verdict: { claude: comments, seats: 2 }
    advisory: [claude/code_review]
```

Perhatikan folder `.claude/**` ikut dikunci dua manusia. Itu bukan paranoia. Policy file adalah kunci pintu repo kamu, jadi perubahan pada policy tidak boleh diapprove oleh sistem yang diatur policy itu sendiri.

## Mode Observe: Fitur Paling Penting untuk Keamanan

Anthropic menyarankan rollout bertahap: satu repo dulu, satu agent dalam satu waktu, dan Claude Approvals dimulai dalam `mode: observe`. Di mode ini, check Claude Approvals menunjukkan keputusan yang akan diambil policy, tapi tidak memberi approval dan tidak memblokir apa pun.

Ini cara yang benar untuk mengadopsi fitur seperti ini. Jalankan observe selama beberapa minggu, lalu bandingkan keputusan Claude dengan keputusan reviewer manusia. Kalau Claude berkali-kali akan mengapprove PR yang ternyata ditolak manusia karena alasan bisnis, policy kamu belum siap di-enforce, seberapa pun bagusnya demo vendor.

Satu hal teknis yang sering disalahpahami: check Claude Approvals hanya memblokir merge bila kamu menjadikannya required check di branch protection GitHub. Tanpa itu, ia hanya laporan. Sebaliknya, bila branch protection kamu hanya mensyaratkan satu approval, approval dari Claude bisa menjadi satu-satunya approval itu. Kamu bisa memeriksa aturan yang sedang berlaku di repo sendiri dengan GitHub CLI:

```bash
gh api repos/{owner}/{repo}/branches/main/protection \
  --jq '.required_pull_request_reviews.required_approving_review_count'
```

Kalau hasilnya `1` dan policy kamu memakai `seats: 1`, sadari konsekuensinya: penulis PR bisa memenuhi syarat manusia sendirian, lalu Claude memberi approval, dan PR siap merge tanpa mata kedua dari manusia. Dokumentasi Anthropic sendiri mengakui skenario ini secara terbuka, pull request bisa merge ketika tidak ada orang selain penulisnya yang melihat.

## Risiko yang Sebenarnya

Risiko terbesar Claude Ship bukan modelnya yang tiba-tiba jahat. Risikonya adalah konfigurasi yang terlalu longgar bertemu fitur GitHub lain yang sudah aktif.

Kombinasi paling berbahaya adalah `seats: 0`, auto-merge atau merge queue aktif, dan CI yang lemah. Dengan kombinasi itu, perubahan bisa merge tanpa satu pun manusia bertindak. Policy condition juga tidak bisa membaca hasil CI, jadi test suite dan status check lain wajib tetap menjadi required check tersendiri, bukan digantikan oleh approval AI.

Risiko kedua adalah biaya. Claude Ship ditagih per token lewat usage credits organisasi, terpisah dari jatah plan Team atau Enterprise. TechRepublic pada November 2026 melaporkan estimasi dokumentasi Anthropic bahwa satu code review tipikal menelan sekitar 15 sampai 25 dolar. Untuk tim Indonesia yang membuka puluhan PR per minggu, angka itu cepat terasa. Atur spend limit per agent sejak hari pertama, dan mulai review dengan level dan jadwal paling hemat untuk pilot.

Risiko ketiga adalah ketersediaan. Claude Ship hanya untuk organisasi Claude Team dan Enterprise dengan repo di GitHub, dan tidak tersedia untuk organisasi dengan Zero Data Retention, konfigurasi HIPAA, atau customer-managed encryption keys. Developer individu tidak mendapat versi repo, tapi bisa mencoba alur serupa lewat perintah `/ship` di Claude Code, yang mendorong branch, membuka PR, me-review, lalu mengawasi feedback, sementara merge tetap di tangan kamu.

Di sisi lain, ada data internal yang dikutip Anthropic dan dilaporkan TechRepublic: di tim Claude Code mereka, pull request yang merge per bulan naik lebih dari dua kali lipat antara Juni dan September 2026, sementara porsi yang kemudian di-revert turun lebih dari 40 persen. Itu data vendor dari timnya sendiri, jadi baca dengan sehat. Tapi arahnya masuk akal: bottleneck review memang nyata, dan agent yang menangani perbaikan rutin bisa mengembalikan waktu reviewer manusia untuk perubahan yang benar-benar butuh penilaian.

## Kesalahan Umum Saat Mengadopsi AI Approval

Kesalahan pertama adalah langsung enforce. Policy yang belum pernah diamati keputusannya tidak boleh diberi kuasa approve. Mode observe ada untuk alasan ini, pakai.

Kesalahan kedua adalah menyamakan semua path. Dokumentasi, test fixture, dan perubahan teks adalah kandidat wajar untuk approval AI. Autentikasi, billing, migrasi database, dan kode infrastruktur tidak. Kalau policy kamu satu rule untuk semua file, kamu belum menulis policy, kamu menulis izin umum.

Kesalahan ketiga adalah lupa bahwa approval AI menggeser tanggung jawab, bukan menghapusnya. Bila kode yang diapprove Claude menyebabkan insiden, yang ditanya tetap tim kamu, bukan Anthropic. Anthropic sendiri menyatakan Claude Ship bisa melewatkan bug dan celah keamanan. Approval AI sebaiknya diperlakukan seperti reviewer junior yang cepat, bukan auditor.

Kesalahan keempat adalah mengaktifkan semua agent sekaligus di semua repo. Anthropic menyarankan urutan Code Review dulu, lalu PR Steward dalam mode manual, terakhir Approvals dalam mode observe. Urutan ini membosankan, dan memang itu tujuannya.

## Langkah Praktis Kalau Mau Mencoba

Mulai dari satu repo yang PR-nya ramai tapi risikonya rendah. Aktifkan Code Review dengan level hemat dan jadwal sekali setelah PR dibuat, lalu pasang spend limit bulanan sebelum agent pertama jalan. Tambahkan PR Steward dalam mode manual, sehingga ia hanya bekerja saat diminta lewat komentar. Terakhir, merge `.claude/approvals.yml` dengan `mode: observe` dan rule konservatif: dua manusia, Claude hanya komentar.

Setelah beberapa minggu, evaluasi tiga angka: berapa kali keputusan observe Claude sama dengan keputusan manusia, berapa biaya per PR, dan berapa lama waktu tunggu review turun. Bila ketiganya bagus, longgarkan policy hanya untuk path rutin seperti docs dan tests, dengan `seats` minimal satu manusia yang bukan penulis. Path sensitif tetap dua manusia, tanpa pengecualian.

Jadi, aman atau tidak? Claude Ship aman sejauh policy kamu aman, dan itu kalimat yang harus dibaca dua arah. Desainnya sudah benar dalam hal pemisahan tugas dan mode observe. Tapi approval adalah kuasa, dan kuasa yang diberikan lewat file YAML tetap kuasa. Tulis policy-nya seperti kamu menulis aturan merge untuk manusia, karena mulai sekarang, sebagian pembacanya bukan manusia.
