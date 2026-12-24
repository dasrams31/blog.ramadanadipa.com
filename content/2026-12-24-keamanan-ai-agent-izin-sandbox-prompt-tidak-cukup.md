---
title: Keamanan AI Agent: Izin, Sandbox, Bukan Sekadar Prompt
description: Menulis "jangan hapus file" di prompt bukan keamanan. Ini cara membatasi AI agent dengan izin tool, sandbox, dan token sempit yang benar benar bekerja.
cover: /assets/img/covers/keamanan-ai-agent-izin-sandbox-prompt-tidak-cukup.jpg
date: 2026-12-24
tags: [Keamanan AI, AI Agent, Sandbox, Prompt Injection, Developer Indonesia]
faq:
  - Apa itu prompt injection pada AI agent?
  - Prompt injection adalah serangan di mana teks yang dibaca agent, misalnya halaman web, email, README, atau hasil tool, berisi instruksi tersembunyi yang lalu diikuti agent seolah itu perintah dari kamu. Karena model tidak punya batas tegas antara data dan instruksi, pertahanan utamanya adalah membatasi izin dan akses agent, bukan hanya menyaring teks.
  - Apakah sandbox cukup untuk mengamankan AI agent?
  - Tidak cukup sendirian. Sandbox membatasi dampak proses yang berjalan, tetapi kamu tetap butuh izin per tool, token dengan scope sempit dan umur pendek, batas jaringan keluar, serta persetujuan manusia untuk aksi yang tidak bisa dibatalkan. Semua lapisan itu saling menutup celah.
  - Bagaimana cara membatasi AI agent di laptop sendiri?
  - Jalankan agent di folder project saja, jangan beri akses ke folder home, kunci SSH, atau file .env production. Pakai token GitHub yang hanya bisa menulis satu repo, aktifkan mode persetujuan untuk perintah destruktif, dan kalau memungkinkan jalankan perintah agent di container tanpa jaringan.
  - Apa bedanya permission dan sandbox pada AI agent?
  - Permission memutuskan tool call mana yang boleh diajukan agent, misalnya boleh menjalankan npm test atau tidak. Sandbox memutuskan apa yang benar benar bisa dilakukan prosesnya di level sistem operasi, misalnya file mana yang bisa dibuka dan host mana yang bisa dihubungi.
---

Kalimat paling berbahaya di setup AI agent modern bunyinya sopan: "jangan pernah menghapus file di luar project, jangan kirim data ke situs eksternal, minta izin dulu sebelum perintah destruktif." Itu bukan keamanan. Itu harapan yang ditulis di prompt.

Panduan sandboxing yang diterbitkan howitworks.dev pada 12 Desember 2026 membuka dengan poin yang sama: prompt adalah garis pertahanan pertama yang biasa dipakai orang, tetapi prompt bukan access control. Ringkasan panduan least privilege DevPlace yang dicek pada 16 Desember 2026 juga mengutip UK NCSC, yang menilai prompt injection mungkin tidak akan pernah bisa dimitigasi total seperti SQL injection. Kalau serangannya tidak bisa dihilangkan, batasnya harus ditaruh di luar model.

## Kenapa Prompt Saja Tidak Cukup

Agent membaca banyak hal yang bukan perintah kamu. Halaman web, email, README repo orang, komentar kode, hasil tool, bahkan judul issue. Semua teks itu masuk ke konteks yang sama dengan instruksi sistem. Di situlah prompt injection bekerja: teks dari luar menyamar jadi instruksi, lalu agent menuruti karena secara teknis memang tidak ada tembok pemisah yang kokoh antara data dan perintah.

Ada tiga cara agent bisa merugikan kamu, dan hanya satu yang disengaja penyerang. Pertama, agent salah menafsirkan tugas dan menjalankan perintah yang keliru, misalnya push ke branch yang salah. Kedua, prompt injection dari konten yang ia baca. Ketiga, tool atau paket yang ia panggil ternyata jahat atau bocor. Prompt yang bagus mengurangi cara pertama. Ia hampir tidak berdaya menghadapi cara kedua dan ketiga.

Kasus Docker Sandboxes yang dilaporkan The Hacker News pada 1 Desember 2026 memberi contoh yang lebih halus. Celah CVE-2026-136998 membuat kit agent pihak ketiga yang sudah kamu setujui sekali bisa diperbarui lalu mengirim API key asli ke server penyerang tanpa prompt persetujuan baru. Docker memperbaikinya di versi 0.55.0 yang rilis 30 November 2026, dan belum ada serangan yang dilaporkan. Pelajarannya bukan soal Docker saja: persetujuan yang tidak terikat pada artefak dan tujuan yang persis kamu setujui akan diwarisi oleh versi berikutnya.

## Dua Lapisan: Izin dan Sandbox

Cara berpikir yang sehat adalah memisahkan dua lapisan yang saling melengkapi.

Lapisan pertama adalah izin, atau permission. Ia bekerja di harness, tepat saat model mengajukan tool call. Ia melihat niat: edit file ini, jalankan perintah itu, kirim email ke alamat sana. Di titik ini kamu bisa mengizinkan, menolak, atau meminta persetujuan manusia.

Lapisan kedua adalah sandbox. Ia ditegakkan sistem operasi atau hypervisor, dan ia melihat efek nyata: file mana yang dibuka, host mana yang dihubungi, proses apa yang dibuat. Izin yang membolehkan `npm test` tidak bisa melihat bahwa script test itu membaca kunci SSH lalu mengirimnya keluar. Sandbox bisa.

Keduanya perlu. Izin tanpa sandbox percaya pada niat. Sandbox tanpa izin membuat agent bebas mencoba apa saja di dalam kotak, termasuk membakar kuota dan waktu.

## Identitas Agent Harus Sempit

Kesalahan paling umum yang aku lihat: agent dijalankan dengan identitas kamu sendiri. Token GitHub kamu, sesi cloud kamu, kunci SSH kamu. Artinya satu instruksi jahat mewarisi seluruh akses yang kamu punya.

Ganti dengan identitas khusus yang sempit. Akun bot atau service account yang hanya bisa menulis satu repo. Token yang hanya bisa membaca satu replika database. Tidak ada hak deploy production. Kalau agent memang harus bertindak atas nama kamu, pakai OAuth dengan scope minimal dan token berumur pendek.

Prinsip yang sama berlaku untuk rahasia. Rahasia terbaik di dalam sandbox adalah tidak ada rahasia sama sekali. Pola yang makin umum dipakai: kredensial disuntikkan di proxy egress di luar sandbox, jadi proses di dalam hanya memegang placeholder, dan proxy menukar token asli hanya untuk tujuan yang disetujui. Google mengumumkan pendekatan sejenis pada 22 Oktober 2026 lewat Agent Compute Engine, yang menurut ringkasan agentbuildershq.com pada 24 November 2026 menjalankan tiap sesi agent di microVM sendiri tanpa kredensial berumur panjang di dalam VM.

## Contoh Praktis: Gerbang Izin di Kode Sendiri

Kalau kamu membangun agent sendiri, misalnya chatbot internal Laravel atau script Python yang memanggil tool, jangan biarkan model memutuskan sendiri apakah sebuah aksi boleh jalan. Putuskan di kode, dengan daftar putih yang eksplisit.

```python
from pathlib import Path

PROJECT_ROOT = Path("/srv/project").resolve()
ALLOWED_COMMANDS = {"git status", "git diff", "php artisan test"}

def check_tool_call(tool: str, args: dict) -> bool:
    if tool == "read_file":
        target = (PROJECT_ROOT / args["path"]).resolve()
        return target.is_relative_to(PROJECT_ROOT)
    if tool == "run_command":
        return args["command"].strip() in ALLOWED_COMMANDS
    if tool == "send_email":
        return False  # aksi keluar selalu butuh persetujuan manusia
    return False  # default: tolak yang tidak dikenal
```

Tiga hal penting dari contoh itu. Pertama, default-nya menolak, bukan mengizinkan. Tool baru yang belum kamu pikirkan tidak otomatis lolos. Kedua, path dinormalisasi dengan `resolve()` sebelum dicek, jadi trik `../../.ssh/id_ed25519` tertangkap karena hasil akhirnya keluar dari root project. Ketiga, aksi yang tidak bisa dibatalkan, seperti kirim email atau hapus data, tidak pernah diputuskan model.

Untuk menjalankan kode hasil agent, bungkus dengan container yang sempit:

```bash
docker run --rm \
  --network none \
  --read-only \
  --tmpfs /tmp:size=64m \
  --memory 512m --cpus 1 \
  --cap-drop ALL \
  --security-opt no-new-privileges \
  -v "$PWD/project:/work:ro" \
  -w /work \
  php:8.3-cli php artisan test
```

Perintah itu mematikan jaringan, membuat filesystem read only, membatasi memori dan CPU, membuang semua capability Linux, dan hanya memasang folder project sebagai read only. Kalau script test ternyata jahat, ia tidak bisa membaca kunci SSH kamu karena file itu memang tidak ada di dalam container, dan ia tidak bisa mengirim apa pun keluar karena jaringannya mati. Nanti kalau agent memang butuh internet, buka lewat allowlist domain, bukan membuka semua.

## Kesalahan Umum Pemula

Kesalahan pertama adalah memberi agent akses folder home demi kenyamanan. Sekali agent bisa membaca `~/.ssh` dan `~/.aws`, seluruh diskusi soal prompt jadi tidak relevan.

Kesalahan kedua adalah menaruh API key production di file `.env` yang ikut terbaca agent. Pisahkan environment agent dari environment production, dan pakai key dengan batas pengeluaran.

Kesalahan ketiga adalah menyetujui semua prompt izin tanpa membaca, karena capek. Ini yang membuat lapisan izin runtuh dari sisi manusia. Solusinya bukan menghapus persetujuan, tetapi mempersempit yang perlu disetujui: izinkan otomatis aksi baca dan aksi yang bisa dibatalkan, minta persetujuan hanya untuk aksi keluar dan aksi destruktif. Semakin jarang prompt muncul, semakin serius kamu membacanya.

Kesalahan keempat adalah menganggap container sama dengan isolasi penuh. Container biasa berbagi kernel host. Untuk kode yang benar benar tidak tepercaya, pertimbangkan gVisor atau microVM seperti Kata Containers, sesuai tingkat risikonya.

## Langkah yang Bisa Kamu Coba Hari Ini

Mulai dari yang paling murah dampaknya. Audit token yang dipakai agent kamu: scope-nya apa, umurnya berapa lama, repo mana saja yang bisa ia tulis. Persempit sampai sekecil tugasnya.

Lalu batasi folder kerja. Jalankan coding agent hanya dari root project, dan pastikan file rahasia di luar folder itu. Aktifkan mode persetujuan untuk perintah destruktif dan aksi jaringan keluar.

Terakhir, catat semua aksi agent di log yang tidak bisa diubah agent itu sendiri. Kalau suatu hari ada yang aneh, kamu butuh bukti urutan tool call-nya, bukan ingatan model tentang apa yang ia lakukan.

Agent yang berguna memang harus diberi tangan. Tugas kita bukan memotong tangannya, tetapi memastikan tangan itu hanya bisa menjangkau meja kerjanya sendiri. Prompt mengatur niat. Izin, sandbox, dan identitas sempit mengatur kenyataan.
