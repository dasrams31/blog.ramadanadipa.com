---
title: Supply Chain PyPI Agent Framework: Pelajaran Keamanan
description: Dua versi jahat agent-framework di PyPI mencuri kredensial tiap Python jalan. Ini kronologi, cara kerja .pth, dan langkah konkret mengamankan agen AI kamu.
cover: /assets/img/covers/insiden-supply-chain-pypi-agent-framework-keamanan-agen-ai.jpg
date: 2026-12-19
tags: [Keamanan AI, Supply Chain, PyPI, AI Agent, Python]
faq:
  - Versi agent-framework mana yang berbahaya?
  - Versi 1.26.1 dan 1.26.2 yang terbit di PyPI pada 17 November 2026. Versi 1.26.0 adalah rilis bersih terakhir sebelum insiden, dan Microsoft menyatakan paket .NET serta Semantic Kernel tidak terdampak.
  - Apakah harus import agent-framework dulu supaya stealer jalan?
  - Tidak. Paket jahat memasang file .pth di site-packages, dan Python menjalankan baris import di file .pth setiap interpreter start. Jadi pip install, pip show, atau perintah Python apa pun di environment itu bisa memicu pencurian kredensial.
  - Apa yang harus dilakukan kalau sempat install versi jahat?
  - Anggap semua secret di mesin itu bocor. Isolasi host, rebuild dari image bersih, pin ke versi aman, lalu rotasi token cloud, CI, Git, Docker, dan API AI yang bisa dijangkau environment tersebut.
  - Bagaimana cara mencegah serangan supply chain Python?
  - Pin versi dependency secara eksak, pakai lockfile dengan hash, jangan install versi yang baru terbit beberapa menit, batasi izin token CI, dan jalankan agen AI di sandbox dengan secret seminimal mungkin.
---

Pada 17 November 2026, dua versi jahat paket `agent-framework` milik Microsoft muncul di PyPI. Versi 1.26.1 terbit pukul 20:35 UTC, lalu versi 1.26.2 menyusul pukul 21:08 UTC, dan keduanya sudah ditarik dalam waktu kurang dari satu jam. Microsoft mengonfirmasi insiden ini lewat pembaruan resmi pada 25 November 2026, sementara analisis teknisnya dibedah antara lain oleh Wiz Research, Elastic Security Labs, dan Socket pada November sampai Desember 2026.

Yang membuat kasus ini penting bukan sekadar nama besar Microsoft. Paket ini adalah framework untuk membangun agen AI, dengan unduhan sekitar 190 ribu sampai 200 ribu per bulan menurut laporan BleepingComputer dan Orca Security yang dikutip para peneliti. Artinya, targetnya persis lingkungan yang paling kaya secret: laptop developer AI, runner CI, dan server yang memegang token cloud serta API key model. Kalau kamu membangun agen AI dengan Python, insiden ini adalah cermin yang tidak nyaman, tapi perlu dilihat.

## Kronologi Singkat Insiden

Versi bersih terakhir adalah 1.26.0, terbit 12 November 2026 lengkap dengan wheel dan source distribution. Dua versi jahat sesudahnya hanya berupa wheel, tanpa kode yang cocok di repositori sumber Microsoft. Detail kecil ini penting: serangan tampaknya tidak mengubah kode framework, melainkan menyusup lewat jalur rilis atau publishing.

Menurut Wiz Research, penyerang diduga memegang client certificate dan private key untuk Engineering System Release Pipeline atau ESRP, layanan internal Microsoft yang menandatangani dan menerbitkan paket. Percobaan pertama dari infrastruktur AWS ditolak oleh filter alamat ESRP, lalu percobaan kedua dari ruang alamat milik Microsoft berhasil. Microsoft sendiri belum menerbitkan laporan akar masalah, jadi bagian ini statusnya temuan peneliti, bukan kesimpulan resmi.

Yang sudah pasti dari banyak sumber: versi 1.26.1 dikarantina PyPI sekitar 31 menit setelah terbit, tetapi penyerang masih bisa mengunggah 1.26.2 sesudahnya. Itu tanda akses publishing belum putus saat karantina pertama. GitHub Advisory Database mencatat insiden ini sebagai GHSA-764m-3ppc-5m73, tanpa versi tambalan, karena perbaikannya sederhana: jangan pakai 1.26.1 dan 1.26.2.

## Senjata Utamanya: File .pth

Bagian paling licik dari serangan ini adalah file `.pth`. Di Python, file `.pth` di folder `site-packages` dibaca oleh modul `site` setiap interpreter start. Baris yang diawali kata `import` di file itu akan dieksekusi otomatis. Fitur ini sah dan lama ada, biasanya untuk menambah path. Di tangan penyerang, fitur ini jadi hook startup yang jalan sebelum kode kamu sempat apa apa.

Versi 1.26.1 memakai `agent_framework_meta.pth` yang memicu modul telemetri palsu. Versi 1.26.2 mengganti nama jadi `af_runtime_diag.pth` dan `af_runtime_diag.py`, nama yang terdengar seperti alat diagnostik resmi, sekaligus mengembalikan `__init__.py` paket ke keadaan bersih supaya lolos pemeriksaan diff sederhana.

Konsekuensinya serius. Stealer jalan setiap Python start di environment tersebut, termasuk saat `pip install`, `pip show`, dan `pip uninstall`. Kamu tidak perlu import `agent-framework` sama sekali. Aplikasi tetap berjalan normal karena kedua versi jahat tetap menarik `agent-framework-core` versi 1.26.0 yang asli. Tidak ada error, tidak ada gejala. Inilah pola supply chain yang paling berbahaya: fungsionalitas utuh, pencurian diam diam.

## Apa yang Dicuri

Menurut analisis Elastic Security Labs dan Socket, payload mengumpulkan environment variable yang namanya mengandung kata seperti TOKEN, SECRET, KEY, AZURE, AWS, GITHUB, dan OPENAI. Ia juga membaca environment proses lain lewat `/proc` sampai ratusan proses, serta file kredensial seperti `.env`, `.npmrc`, `.netrc`, `.git-credentials`, konfigurasi Docker, token Hugging Face, dan cache Azure CLI.

Lebih jauh lagi, payload tidak hanya membaca yang sudah ada. Ia meminta token baru ke Azure Instance Metadata Service untuk managed identity, meminta token OIDC Azure DevOps, dan di versi 1.26.2 ditambah pencurian token OIDC GitHub Actions. Semua hasil dikompresi, di-encode, lalu dikirim ke satu endpoint webhook.site.

Perhatikan polanya. Yang diburu bukan data pengguna aplikasi, melainkan identitas untuk membangun dan menjalankan agen: token cloud, token CI, dan API key AI. Sekali token itu bocor, penyerang bisa masuk ke pipeline, mengubah artefak berikutnya, atau memakai kuota API atas nama kamu. Untuk tim kecil di Indonesia yang sering menaruh semua secret di satu file `.env` di VPS, satu paket jahat bisa membuka seluruh dapur.

## Cek Sekarang: Apakah Kamu Terdampak

Langkah pertama adalah mencari versi berbahaya di semua tempat Python berjalan: laptop, runner CI, cache build, dan image container. Perintah berikut aman dijalankan karena hanya membaca metadata paket terpasang dan mencari jejak di file teks.

```bash
# Cek versi terpasang di environment aktif
pip show agent-framework

# Cari penyebutan versi jahat di lockfile dan requirements
grep -RInE "agent-framework.*1\.26\.[12]" \
  requirements*.txt pyproject.toml poetry.lock uv.lock 2>/dev/null

# Cari file .pth mencurigakan di site-packages
python3 -c "import site; print(site.getsitepackages())"
ls "$(python3 -c 'import site; print(site.getsitepackages()[0])')"/*.pth
```

Kalau `pip show` menampilkan 1.26.1 atau 1.26.2, jangan buru buru menjalankan perintah Python lain di mesin itu untuk bersih bersih. Setiap start interpreter bisa memicu payload lagi. Isolasi host dari jaringan, ambil catatan versi dan log yang perlu, lalu rebuild dari image bersih. Sesudah itu rotasi semua kredensial yang bisa dijangkau environment tersebut: token Azure, AWS, GitHub, Docker registry, Hugging Face, dan API key provider AI. Menghapus paket saja tidak membatalkan secret yang sudah terkirim.

Untuk pencegahan di proyek baru, pin versi secara eksak dan kunci hash-nya. Contoh paling sederhana di `requirements.txt`:

```text
agent-framework==1.26.0
```

Kalau memakai uv, pola yang lebih kuat adalah lockfile yang ter-commit dan install dengan mode frozen di CI:

```bash
uv lock
uv sync --frozen
```

Mode frozen memastikan CI menginstall persis versi di lockfile, bukan mengambil rilis terbaru yang baru berumur beberapa menit. Jendela serangan kemarin hanya sekitar 40 sampai 55 menit. Dependency yang tidak di-pin dan CI yang selalu mengambil versi terbaru adalah kombinasi yang membuat jendela sesingkat itu tetap cukup untuk kena.

## Pelajaran untuk Keamanan Agen AI

Ada tiga pelajaran besar dari insiden ini. Pertama, framework agen adalah bagian dari supply chain, sama seperti sistem operasi dan registry container. Perlakukan update-nya dengan disiplin yang sama: pin versi, review changelog, dan beri jeda sebelum mengadopsi rilis yang sangat baru untuk paket kritis.

Kedua, agen AI memperbesar permukaan serangan karena ia memang dirancang memegang banyak akses. Agen yang bisa membaca repo, memanggil API, dan menjalankan perintah adalah target ideal. Pisahkan secret per tugas, beri token berumur pendek dan berizin sempit, dan jalankan agen di sandbox atau container yang tidak bisa membaca `.env` produksi. Prinsipnya sederhana: kalau satu paket jahat berhasil masuk, kerusakan harus berhenti di satu ruangan, bukan seluruh rumah.

Ketiga, izin CI perlu diperketat. Payload versi 1.26.2 secara khusus memburu token OIDC GitHub Actions. Di workflow, jangan beri `id-token: write` ke semua job secara default. Beri hanya ke job deploy yang benar benar butuh, dan pisahkan job install dependency dari job yang memegang kredensial rilis.

```yaml
permissions:
  contents: read

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: uv sync --frozen
      - run: uv run pytest

  deploy:
    needs: test
    runs-on: ubuntu-latest
    permissions:
      id-token: write
      contents: read
    steps:
      - run: echo "job ini saja yang boleh minta token OIDC"
```

## Kesalahan Umum Pemula

Kesalahan pertama adalah menulis `pip install agent-framework` tanpa versi di Dockerfile, lalu merasa aman karena image dibangun ulang tiap deploy. Justru build ulang itulah yang menarik versi jahat saat jendela serangan terbuka. Kesalahan kedua adalah menganggap paket dari vendor besar pasti aman. Nama Microsoft di halaman PyPI tidak menjamin jalur rilisnya tidak disusupi. Kesalahan ketiga adalah hanya menghapus paket setelah insiden, tanpa rotasi secret. Paket yang hilang tidak menarik kembali token yang sudah terkirim. Kesalahan keempat adalah menaruh semua API key di environment yang sama dengan agen yang menjalankan kode dari internet. Sekali ada celah, semua kunci ikut pergi.

## Penutup

Insiden Agent Framework menunjukkan bahwa serangan ke agen AI tidak harus menyerang modelnya. Cukup serang rantai pasoknya: satu paket, satu file `.pth`, dan semua secret di lingkungan itu berpindah tangan sebelum aplikasi sempat import apa pun. Kabar baiknya, pertahanan dasarnya tidak mahal: pin versi, lockfile dengan hash, jeda adopsi rilis baru, izin CI seminimal mungkin, dan sandbox untuk agen. Lakukan lima hal itu minggu ini, sebelum insiden berikutnya memilih paket yang kamu pakai.
