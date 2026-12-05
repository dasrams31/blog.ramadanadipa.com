---
title: AI Reviewer Monorepo: Konteks Penuh atau Diff Saja?
description: Reviewer AI yang cuma baca diff tidak akan menangkap bug monorepo. Pelajari arsitektur reviewer, bukti angkanya, dan setup praktis dengan Nx dan Turborepo.
cover: /assets/img/covers/ai-reviewer-monorepo-konteks-penuh-vs-diff-saja.jpg
date: 2026-12-05
tags: [ai-code-review, monorepo, github-copilot, nx, turborepo]
faq:
  - Apa bedanya AI reviewer diff-only dengan full context?
  - Diff-only hanya membaca baris yang berubah di pull request. Full context juga membaca pemanggil fungsi itu, test yang menutupinya, service lain yang bergantung, dan riwayat PR lama.
  - Apakah AI reviewer bisa dipakai untuk monorepo besar?
  - Bisa, tapi pilih arsitektur yang tepat. Reviewer diff-only akan melewatkan bug lintas package. Pakai tool dengan index repository atau retrieval agen, lalu batasi review ke package yang terdampak dengan Nx affected atau Turborepo filter.
  - Tool AI code review apa yang cocok untuk monorepo?
  - Greptile dan Qodo mendokumentasikan index repository penuh, Augment dibangun khusus untuk monorepo sampai 400 ribu file, sedangkan Copilot mengambil konteks secara agen sejak Maret 2026. Cursor Bugbot terdokumentasi diff-only.
  - Kenapa PR monorepo lebih lama direview daripada polyrepo?
  - Analisis Faros AI atas 320 tim Scrum selama setahun mencatat median waktu siklus PR 19 jam di monorepo versus 2 jam di polyrepo. Bottleneck-nya ada di review, bukan di build.
---

Bulan lalu aku membuka pull request yang mengubah satu baris di package `types` monorepo kami. Diff-nya bersih, test hijau, dan reviewer AI memberi jempol. Dua jam kemudian CI merah di tiga aplikasi lain, dan semuanya gagal karena satu enum yang kuhapus. Reviewer itu tidak salah membaca diff. Ia salah karena diff bukan tempat bug itu tinggal.

Di monorepo, bug jarang duduk di baris yang kamu ubah. Ia duduk di package lain yang memanggil kode itu, di service yang mengimpor tipenya, atau di kontrak API yang diam-diam berubah.

## Kenapa diff saja tidak cukup di monorepo

Diff hanya bercerita apa yang berubah. Ia tidak bercerita siapa yang memakai kode itu. Di monorepo, satu perubahan kecil di package bersama bisa menjalar ke banyak aplikasi, dan tidak satu pun jejak itu muncul di diff.

Analisis Faros AI atas 320 tim Scrum selama satu tahun penuh memberi gambaran biayanya. Median waktu siklus pull request mencapai 19 jam di monorepo, versus 2 jam di polyrepo. Bottleneck-nya ada di review, bukan di build.

## Empat arsitektur reviewer AI

Tidak semua reviewer AI bekerja dengan cara yang sama. Yang membedakan kualitas review di codebase besar bukan nama modelnya, melainkan bagaimana ia mendapatkan konteks.

| Arsitektur | Cara kerja | Contoh tool |
| --- | --- | --- |
| Diff-only | Hanya membaca baris yang berubah, plus sedikit konteks sekitar | Cursor Bugbot |
| Diff plus ekspansi lokal | Membaca diff, lalu file sekitar dan file yang diimpor langsung | Sebagian besar wrapper GitHub Action |
| Index repository penuh | Repository diparse dan diindeks sebelum review, lengkap dengan graph dependensi | Greptile, Qodo, Augment |
| Retrieval agen | Agen menjelajah repository saat review berjalan, membaca file yang relevan | GitHub Copilot sejak Maret 2026, Claude Code Review |

Cursor Bugbot terdokumentasi sebagai diff-only secara desain: konteksnya berhenti di repository tempat pull request dibuka. GitHub Copilot berubah sejak perombakan arsitektur agen pada Maret 2026, dari analisis diff baris demi baris menjadi tool calling yang menjelajah repository dan menelusuri dependensi lintas file, meski tetap dibatasi context window dan budget waktu per review.

Augment dibangun khusus untuk monorepo, dengan klaim index sampai 400 ribu file. Asetnya diakuisisi Harness pada 8 Oktober 2026. Satu catatan penting: dalam uji monorepo 450 ribu file, hanya tiga dari sepuluh tool yang dinilai layak production, dan ketiganya adalah scanner berbasis aturan, yaitu SonarQube, Semgrep, dan CodeQL. Reviewer AI sebaiknya dipasangkan dengan scanner deterministik, bukan menggantikannya.

Semua klaim arsitektur ini berasal dari dokumentasi vendor, tanpa audit pihak ketiga. Pilih tool dari bukti yang bisa kamu uji sendiri, bukan dari brosur.

## Bukti angka: apa yang ditangkap konteks penuh

Penelitian dari Microsoft, GitHub, dan Monash University yang dipublikasikan 25 November 2026 menguji apakah reviewer AI menangkap lebih banyak masalah kalau ia membaca trajectory agen coding, bukan hanya diff akhir.

Hasilnya jujur dan tidak bombastis. Reviewer yang hanya memakai diff dan repository menangkap 23,03 persen dari komentar referensi. Akses ke trajectory penuh menaikkan angka itu ke 25,87 persen, tetapi recall justru turun pada dua dari enam kombinasi. Cara penyajian yang lebih pintar bekerja lebih baik: versi Messages yang hanya menyimpan permintaan dan teks agen mencapai 29,03 persen, dan peta berbasis bukti yang mengubah trajectory menjadi daftar pertanyaan singkat lalu memeriksa tiap pertanyaan dengan maksimal sepuluh test yang fokus mencapai 30,35 persen. Untuk komentar yang menjelaskan kenapa implementasi gagal dalam pengujian benchmark, peta itu menaikkan recall dari 22,90 persen menjadi 40,40 persen.

Harganya nyata: peta itu memakai token input 2,81 sampai 6,18 kali lipat dari review diff-only, memakan waktu 3,22 sampai 7,12 menit versus 1,85 sampai 2,42 menit, dan biaya median per review naik dari 0,36 sampai 0,56 dolar menjadi 1,13 sampai 2,06 dolar.

Pelajaran yang kupetik: konteks tambahan membantu, tetapi cara konteks itu disajikan lebih penting daripada jumlahnya. Konteks yang bagus diambil dengan sengaja, bukan dituang begitu saja.

## Yang dicari konteks penuh, yang dilewatkan diff saja

Berikut cacat yang secara struktural tidak bisa dilihat diff-only. Test bisa hijau, linter bisa bersih, dan bug tetap terkirim, karena diff-nya tidak pernah salah, sistemnya yang salah.

- **Pemanggil yang rusak.** Kamu mengganti nama method, diff menunjukkan rename yang valid, tetapi tiga service masih memanggil nama lama dan gagal saat runtime.
- **Logika yang terduplikasi.** Kode baru ditulis dengan rapi dan lolos test, tetapi aturan yang sama sekarang tinggal di dua tempat, dan hanya satu yang mendapat perbaikan bug berikutnya.
- **Kontrak yang berubah.** Kamu menambah nilai enum baru, diff terlihat bersih, tetapi tiga service lain mengimpor enum itu dan tidak menangani nilai baru.
- **Test yang hilang.** Perubahan menyentuh jalur tanpa test, dan diff tidak pernah menunjukkan test yang seharusnya ada tetapi tidak ada.

## Praktik: batasi review ke package yang terdampak

Solusi paling praktis bukan memberi reviewer seluruh monorepo, melainkan memberi ia package yang tepat. Nx dan Turborepo bisa menghitung package mana yang terdampak oleh perubahan di branch kamu, lalu kamu menjalankan review hanya pada package itu.

Turborepo dan Nx bukan pemain kecil lagi. Menurut data npm registry, Turborepo diunduh sekitar 15,4 juta kali per minggu, berbanding Nx sekitar 9,1 juta kali per minggu.

```bash
# Nx: daftar project yang terdampak oleh perubahan vs main
npx nx show projects --affected --base=origin/main --head=HEAD

# Jalankan test hanya untuk project yang terdampak
npx nx affected --target=test --base=origin/main --head=HEAD

# Turborepo: jalankan task hanya untuk package yang berubah
npx turbo run build test lint --filter=[origin/main]

# pnpm workspace: daftar package yang berubah beserta dependensinya
pnpm --filter "...[origin/main]" list --depth -1
```

Setelah daftar package terdampak diketahui, jalankan review per package di CI. Contoh ringkas dengan GitHub Actions:

```yaml
jobs:
  affected:
    runs-on: ubuntu-latest
    outputs:
      projects: ${{ steps.list.outputs.projects }}
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - name: List affected projects
        id: list
        run: |
          PROJECTS=$(npx nx show projects --affected \
            --base=origin/main --head=HEAD --json)
          echo "projects=$PROJECTS" >> "$GITHUB_OUTPUT"
  review:
    needs: affected
    runs-on: ubuntu-latest
    strategy:
      matrix:
        project: ${{ fromJson(needs.affected.outputs.projects) }}
    steps:
      - name: Review affected project
        run: echo "Review ${{ matrix.project }} dengan konteks dependensinya"
```

Pola ini punya dua keuntungan. Pertama, reviewer mendapat konteks yang relevan, bukan tumpukan file acak. Kedua, biaya review terkendali, karena kamu tidak membayar model untuk membaca 400 ribu file setiap kali ada PR kecil.

## Contoh nyata: satu baris yang merusak tiga aplikasi

Berikut perubahan tipe bersama yang sering jadi sumber masalah di monorepo TypeScript:

```typescript
// packages/types/src/user.ts
// SEBELUM: field bernama name
export interface User {
  id: string;
  name: string;
  email: string;
}

// SESUDAH: field diganti menjadi displayName
export interface User {
  id: string;
  displayName: string;
  email: string;
}
```

Diff-nya satu baris, tetapi dampaknya adalah setiap file yang mengimpor tipe `User`:

```bash
# Cari semua pemakai tipe User di seluruh monorepo
npx nx graph --file=graph.json
grep -r "from '@repo/types'" apps packages --include="*.ts" -l

# Atau dengan TypeScript compiler langsung, tanpa build
npx tsc --noEmit -p tsconfig.base.json
```

`tsc --noEmit` adalah pemeriksaan paling murah untuk kasus ini. Ia gagal sebelum CI, sebelum review AI, dan sebelum reviewer manusia sempat membuka PR. Kalau compiler lolos, barulah reviewer AI dengan konteks penuh mengambil alih.

Urutan yang kupakai di projectku: compiler dan linter dulu, scanner deterministik seperti Semgrep atau CodeQL sesudahnya, reviewer AI terakhir sebagai lapisan penalaran. Meminta AI menilai kode yang bahkan belum lolos `tsc` hanya membuang token untuk masalah yang bisa ditangkap gratis.

## Kesalahan umum pemula

**Pertama, mengaktifkan review otomatis untuk semua PR tanpa scope.** PR berisi file generated atau update dependensi ikut direview, token habis, dan komentar yang berguna tenggelam. Batasi review otomatis ke PR yang mengubah kode sumber, dan minta re-review manual setelah perubahan besar.

**Kedua, percaya penuh pada komentar AI tanpa menjalankan test yang terdampak.** Komentar AI adalah dugaan, bukan bukti. Perintah `nx affected --target=test` jauh lebih bisa dipercaya daripada kalimat "sepertinya aman" dari model mana pun.

**Ketiga, memberi konteks terlalu banyak.** Menuangkan seluruh repository ke prompt membuat model kehilangan fokus. Ambil konteks dengan sengaja: definisi fungsi yang diubah, semua pemanggilnya, dan test yang menutupinya.

**Keempat, memakai reviewer diff-only lalu heran kenapa bug lintas package lolos.** Kalau monorepo kamu punya package bersama yang dipakai banyak aplikasi, diff-only memang bukan arsitektur yang tepat. Uji sendiri: buat PR yang sengaja merusak pemanggil di package lain, lalu lihat apakah reviewer pilihanmu menangkapnya.

## Langkah praktis yang bisa dicoba hari ini

Coba langkah ini di monorepo kamu, urut dari yang paling murah:

1. Tambahkan `npx tsc --noEmit` dan `nx affected --target=test` ke CI, kalau belum ada. Ini menangkap sebagian besar breaking change lintas package tanpa biaya AI sama sekali.
2. Buat satu PR uji yang mengubah tipe bersama, lalu lihat apa yang dikatakan reviewer AI kamu sekarang. Kalau ia tidak menyebut pemanggil yang rusak, kamu tahu arsitekturnya diff-only.
3. Tulis file instruksi review, misalnya `AGENTS.md`, yang menjelaskan struktur monorepo dan package mana yang menjadi kontrak bersama. Reviewer agen membaca file ini saat menjelajah repository.
4. Pasang scanner deterministik seperti Semgrep di CI sebagai jaring pengaman. Reviewer AI menalar, scanner memastikan.
5. Baru sesudah itu, evaluasi apakah kamu perlu pindah ke tool dengan index repository penuh seperti Greptile atau Qodo, atau cukup dengan retrieval agen yang sudah ada di Copilot.

## Penutup

Diff adalah titik awal review yang bagus, tetapi titik akhir yang buruk untuk monorepo. Bug yang paling mahal tidak tinggal di baris yang berubah, melainkan di package yang memanggilnya dan di kontrak yang diam-diam bergeser.

Pilih reviewer berdasarkan arsitektur konteksnya, bukan berdasarkan nama modelnya. Batasi scope ke package yang terdampak, ambil konteks dengan sengaja, dan biarkan compiler serta scanner deterministik bekerja sebelum AI bicara. Review yang bagus bukan yang membaca paling banyak file, melainkan yang membaca file yang tepat.

## Sumber

- aicodereview.cc, "Best AI Code Review Tools for a Large Codebase (2026)", diverifikasi 18 Oktober 2026.
- Qodo, "What Is Full Codebase Context vs. Diff-only Review?", glosari Qodo.
- Git AutoReview, "Monorepo AI Code Review 2026: How AI Handles Large Diffs and Cross-Package Changes".
- VibeLeaderboard, "Diffs Are Cheap, Show Me the Trajectory", 25 November 2026, merangkum penelitian Microsoft, GitHub, dan Monash University.
- Analisis Faros AI atas 320 tim Scrum, dikutip dalam artikel Git AutoReview di atas.
