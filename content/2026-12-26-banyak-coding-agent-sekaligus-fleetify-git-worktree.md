---
title: Banyak Coding Agent Sekaligus: Fleetify + Git Worktree
description: Menjalankan banyak coding agent sekaligus tanpa saling menimpa file: cara kerja Fleetify, git worktree per agent, dan batas yang tidak diisolasi worktree.
cover: /assets/img/covers/banyak-coding-agent-sekaligus-fleetify-git-worktree.jpg
date: 2026-12-26
tags: [AI Agent, Git Worktree, Fleetify, Claude Code, Developer Indonesia]
faq:
  - Apa itu git worktree dan bedanya dengan git clone?
  - Git worktree adalah folder kerja tambahan dari repo yang sama, masing masing checkout ke branch berbeda tetapi berbagi satu folder .git dan riwayat commit yang sama. Clone membuat salinan repo terpisah lengkap dengan .git sendiri, jadi lebih boros disk dan riwayatnya harus disinkronkan manual.
  - Apakah aman menjalankan banyak coding agent sekaligus?
  - Aman selama tiap agent punya worktree dan branch sendiri, tugasnya tidak tumpang tindih, dan kamu tetap mereview diff sebelum merge. Worktree hanya mengisolasi file, bukan port, database, kredensial, atau jaringan, jadi agent tetap berjalan sebagai user kamu.
  - Berapa coding agent yang ideal dijalankan paralel?
  - Mulai dari dua. Tiga agent menghasilkan tiga diff yang tetap harus kamu baca satu per satu, jadi bottlenecknya pindah ke review. Naikkan jumlahnya hanya kalau tugasnya benar benar terpisah dan test otomatisnya kuat.
  - Apa itu Fleetify dan apakah gratis?
  - Fleetify adalah aplikasi desktop untuk menjalankan dan memantau banyak coding agent seperti Claude Code, Codex, dan OpenCode dari satu jendela, dengan worktree per sesi. Menurut ulasan ainanza.com yang dicek 28 November 2026, Fleetify gratis diunduh dan source code-nya berlisensi Apache 2.0 di GitHub.
---

Dua coding agent di folder yang sama itu resep kekacauan yang pelan. Agent pertama sedang mengubah file, agent kedua menjalankan test di tengah edit itu, test gagal karena sebab yang bukan ulahnya, lalu ia "memperbaiki" kegagalan tersebut. Hasilnya dua perubahan saling menimpa dan kamu tidak tahu mana yang benar.

Solusi yang sekarang jadi pola standar di akhir 2026 sederhana: satu agent, satu git worktree, satu branch. Panduan Vincent Schmalbach yang dicek 16 Desember 2026 merumuskannya persis begitu, dan aplikasi seperti Fleetify membangun seluruh pengalaman produknya di atas pola ini. Artikel ini membahas cara kerjanya, cara melakukannya manual dengan git biasa, dan batas yang sering disalahpahami orang.

## Apa Itu Git Worktree

Git worktree adalah fitur git sejak versi 2.5 yang memungkinkan satu repo punya beberapa folder kerja sekaligus. Tiap folder checkout ke branch berbeda, tetapi semuanya berbagi satu folder .git, jadi riwayat commit, remote, dan daftar branch tetap satu. Ini beda dari clone berkali kali: disk lebih hemat dan commit dari satu worktree langsung terlihat dari worktree lain.

Dua aturan penting: satu branch tidak bisa di-checkout di dua worktree sekaligus, dan worktree baru hanya berisi file yang ter-track git. File .env, folder node_modules, dan database lokal tidak ikut. Detail kedua ini sumber sebagian besar kejutan pemula, nanti kita bahas.

## Fleetify: Command Center untuk Armada Agent

Fleetify adalah contoh paling jelas arah tren ini. Menurut ulasan ainanza.com yang dicek 28 November 2026, Fleetify adalah aplikasi desktop gratis dengan source code Apache 2.0 di GitHub, berjalan di macOS, Windows, dan Linux. Ia tidak membawa agent sendiri. Ia menjalankan CLI agent yang sudah kamu punya sebagai proses lokal, misalnya Claude Code, Codex, OpenCode, Cursor CLI, dan GitHub Copilot CLI, lalu menyatukannya dalam satu jendela.

Tiga hal yang membuatnya relevan untuk topik ini. Pertama, tiap sesi agent secara default mendapat git worktree dan branch sendiri, dan mengarsipkan sesi akan meng-commit pekerjaannya. Kedua, ada panel armada yang menampilkan status, token, dan biaya berjalan tiap sesi, lengkap dengan batas pengeluaran yang menghentikan agent dan tombol Stop all. Ketiga, agent berhenti meminta persetujuan sebelum perintah sensitif, dengan pilihan izinkan sekali, tolak, atau selalu izinkan, plus audit log.

Catatan jujurnya: proyek ini masih muda. Dokumentasinya menyebut status private beta dan format plugin bisa berubah sebelum versi 0.2.0. Jadi perlakukan sebagai alat yang menjanjikan, bukan fondasi yang sudah stabil bertahun tahun. Kabar baiknya, pola di bawahnya, yaitu worktree per agent, tidak bergantung pada Fleetify sama sekali. Kamu bisa melakukannya hari ini dengan git dan terminal biasa.

## Cara Manual: Satu Worktree per Agent

Misalkan repo kamu bernama `toko` dan branch utamanya `main`. Dari folder utama, buat satu worktree per tugas:

```bash
cd ~/code/toko
git status --short
git switch main
git pull --ff-only

git worktree add -b agent/pencarian ../toko-pencarian main
git worktree add -b agent/pajak ../toko-pajak main
git worktree list
```

Perintah `git worktree add -b agent/pencarian ../toko-pencarian main` membuat branch baru `agent/pencarian` dari `main` dan folder `../toko-pencarian` yang checkout ke branch itu. Setelah itu jalankan satu agent di tiap folder, satu terminal per agent:

```bash
cd ../toko-pencarian
claude
```

```bash
cd ../toko-pajak
codex
```

Agent membaca dan menulis hanya di foldernya. Edit mereka tidak pernah menyentuh checkout yang sama, dan branch utama kamu tidak pernah kotor oleh pekerjaan setengah jadi.

Beberapa CLI agent sekarang membuatkan worktree untukmu. Claude Code punya `claude --worktree nama-tugas` yang membuat folder di `.claude/worktrees/nama-tugas/` pada branch `worktree-nama-tugas`, dan file yang diabaikan git bisa disalin bila kamu daftarkan di file `.worktreeinclude`. Codex CLI juga punya opsi worktree sendiri. Otomatis atau manual, prinsipnya sama.

## Membagi Tugas Supaya Merge Tetap Membosankan

Paralel hanya menghemat waktu kalau tugasnya tidak saling menunggu. Panduan Wanodev tentang menjalankan beberapa agent sekaligus, diperbarui Desember 2026, memberi aturan praktis: tugas yang menyentuh folder berbeda dan bisa dijelaskan terpisah cocok diparalelkan. Tugas yang sama sama mengubah tipe bersama, skema database, atau config harus berurutan, bagian bersamanya dikerjakan dulu.

Beri tiap agent brief yang menyebut batas wilayahnya secara eksplisit:

```text
Tugas: tambahkan pajak ke ringkasan pesanan.
Kamu pemilik: src/pajak/, tests/pajak/
Hanya baca: src/keranjang/ (ada perubahan lain berjalan di sana)
Jangan ubah: package.json, skema database, tipe bersama
Selesai bila: npm test lolos dan perubahan ter-commit di branch ini.
```

Brief seperti ini kelihatan sepele, tetapi inilah yang mencegah konflik yang tidak terlihat git. Contoh klasiknya: branch pertama mengganti nama sebuah fungsi, branch kedua menambah pemanggilan fungsi lama itu di file lain. Kedua branch menyentuh file berbeda, merge bersih tanpa konflik, dan aplikasi rusak. Git tidak akan memperingatkanmu. Batas wilayah dan test yang dijalankan setelah merge yang menangkapnya.

## Yang Tidak Diisolasi Worktree

Ini bagian terpenting artikel ini. Worktree mengisolasi file. Ia tidak mengisolasi tiga hal lain yang justru sumber masalah terbanyak.

Pertama, port. Dua dev server sama sama mau port 3000: yang kedua gagal dengan EADDRINUSE, atau diam diam pindah port dan agent menguji aplikasi yang salah. Tetapkan port per worktree dan beri tahu agent mana port miliknya, misalnya lewat variabel lingkungan di file .env tiap worktree.

Kedua, database. Satu agent menjalankan migrasi skema, test agent lain gagal tanpa sebab yang terlihat. Beri tiap worktree database sendiri, atau minimal skema sendiri. Untuk project Laravel misalnya, bedakan `DB_DATABASE` di .env tiap worktree:

```bash
# di ../toko-pencarian/.env
APP_PORT=8001
DB_DATABASE=toko_pencarian

# di ../toko-pajak/.env
APP_PORT=8002
DB_DATABASE=toko_pajak
```

Ketiga, kredensial dan jaringan. Ulasan ainanza.com menekankan ini dengan tepat: worktree bukan sandbox. Agent di worktree A tetap proses biasa yang berjalan sebagai user kamu. Ia bisa membaca file di luar worktreenya, memakai kunci SSH dan kredensial cloud kamu, melihat variabel lingkungan, dan mengakses jaringan. Kata "isolasi" di halaman produk mana pun hampir selalu berarti isolasi file, bukan batas keamanan. Kalau kamu butuh batas keamanan sungguhan, itu pekerjaan container atau VM, bukan worktree.

## Review dan Merge Satu per Satu

Agent selesai bukan berarti pekerjaan selesai. Review tiap branch seperti pull request dari rekan tim:

```bash
git -C ../toko-pencarian status --short
git log --oneline main..agent/pencarian
git diff main...agent/pencarian
```

Lalu merge satu branch, jalankan test lengkap di `main`, baru urus branch berikutnya. Di worktree kedua, tarik `main` yang baru masuk dan jalankan test di sana sebelum merge:

```bash
git switch main
git merge agent/pencarian
npm test

cd ../toko-pajak
git merge main
npm test
```

Urutan ini memaksa konflik semantik muncul di worktree agent, bukan di branch utama kamu. Setelah merge, bersihkan:

```bash
git worktree remove ../toko-pajak
git branch -d agent/pajak
```

Git menolak menghapus worktree yang masih punya file belum ter-commit kecuali kamu pakai `--force`. Penolakan itu fitur, bukan gangguan: ia melindungi pekerjaan yang lupa di-commit agent.

## Kesalahan Umum Pemula

Kesalahan pertama adalah memparalelkan tugas yang sebenarnya berurutan, misalnya refactor auth dan perbaikan redirect login di saat bersamaan. Keduanya menyentuh file yang sama dan waktu yang kamu hemat habis untuk mengurai konflik. Kalau ragu, kerjakan berurutan.

Kesalahan kedua adalah lupa setup worktree baru. Karena hanya file ter-track yang ikut, agent pertama kali jalan akan gagal menemukan .env atau node_modules, lalu menghabiskan token menebak nebak. Buat skrip setup kecil yang menyalin .env, memasang dependensi, dan menetapkan port, lalu jalankan tiap membuat worktree.

Kesalahan ketiga adalah menjalankan terlalu banyak agent sekaligus. Tiga agent menghasilkan tiga diff, dan kamu tetap harus membaca ketiganya. Dua adalah awal yang masuk akal. Bottlenecknya bukan lagi kecepatan menulis kode, melainkan kecepatan review kamu.

Kesalahan keempat adalah menganggap worktree sebagai sandbox keamanan, sudah dibahas di atas tetapi layak diulang: jangan beri agent tugas berisiko hanya karena ia di worktree terpisah.

## Langkah Praktis Mencoba Hari Ini

Ambil satu repo yang sedang kamu kerjakan. Pilih dua tugas kecil yang menyentuh folder berbeda, misalnya menambah test untuk satu modul dan memperbaiki dokumentasi atau validasi form. Buat dua worktree dari `main` dengan perintah di atas, salin .env dan pasang dependensi di masing masing, tetapkan port berbeda, lalu jalankan agent favoritmu di tiap folder dengan brief yang menyebut wilayah dan larangannya. Review diff-nya satu per satu, merge berurutan sambil menjalankan test, lalu hapus worktreenya.

Kalau alur manual ini terasa cocok, barulah alat seperti Fleetify masuk akal: ia mengotomatiskan pembuatan worktree, pemantauan biaya, dan persetujuan perintah dalam satu jendela. Tetapi urutannya penting. Pahami dulu pola worktree per agent dengan git biasa, karena pola itulah yang akan tetap kamu pakai, apa pun alat yang membungkusnya tahun depan.
