---
title: Microsoft MAI Code 2: Model Coding Copilot Sendiri
description: Microsoft MAI Code 2 kini ada di GitHub Copilot dengan harga promo sampai Mei 2027. Ini bedanya dengan Flash, benchmarknya, dan kapan layak kamu pakai.
cover: /assets/img/covers/microsoft-mai-code-2-model-coding-copilot.jpg
date: 2026-12-31
tags: [AI Trends, Microsoft, GitHub Copilot, Coding Agent, MAI Code 2]
faq:
  - Apa itu Microsoft MAI Code 2?
  - MAI Code 2 adalah model coding buatan Microsoft sendiri yang dirilis 17 November 2026 di acara Ignite dan langsung tersedia di GitHub Copilot. Ada dua varian, yaitu MAI Code 2 untuk tugas berat dan MAI Code 2 Flash yang lebih kecil dan murah untuk pekerjaan harian.
  - Berapa harga MAI Code 2 di GitHub Copilot?
  - Selama masa promo sampai 17 Mei 2027, MAI Code 2 berharga 0,50 dolar per 1 juta token input dan 2,50 dolar per 1 juta token output. Setelah itu harganya naik dua kali lipat menjadi 1 dolar input dan 5 dolar output, menurut dokumentasi harga GitHub.
  - Apa bedanya MAI Code 2 dan MAI Code 2 Flash?
  - MAI Code 2 ditujukan untuk debugging dalam, perubahan banyak file, dan penalaran lintas repo, dan hanya ada di paket Copilot Pro ke atas. Flash untuk penjelasan kode, edit kecil, dan perbaikan rutin, tersedia juga di Copilot Free dan Student, dengan harga token sepersepuluh dari versi besarnya.
  - Apakah MAI Code 2 lebih bagus dari Claude Opus dan GPT?
  - Di benchmark Microsoft sendiri, rata rata MAI Code 2 adalah 63,2 persen, sedikit di bawah GPT-6.1 Sol di 64,1 persen dan Claude Opus 5.5 di 65,3 persen. Keunggulannya ada di biaya per tugas yang jauh lebih murah selama harga promo berlaku, bukan di skor mentahnya.
---

Selama bertahun tahun, GitHub Copilot pada dasarnya adalah etalase model milik orang lain. Kamu memilih model OpenAI atau Anthropic di dalam picker, lalu Microsoft dan GitHub mengurus sisanya. MAI Code 2 mengubah posisi itu. Ini model coding buatan Microsoft sendiri, dilatih dari nol oleh Microsoft, dan sekarang duduk di picker yang sama bersaing langsung dengan model yang selama ini jadi andalan Copilot.

Microsoft merilis MAI Code 2 dan MAI Code 2 Flash pada 17 November 2026 di acara Ignite, menurut kartu model resmi Microsoft bertanggal 17 November 2026 dan liputan InfoWorld pada November 2026. Di hari yang sama, GitHub menambahkan kedua model itu ke GitHub Copilot. Jadi ini bukan pengumuman roadmap. Modelnya sudah bisa kamu pilih hari ini, dengan catatan soal paket dan harga promo yang perlu kamu baca sebelum terlanjur jatuh cinta.

## Dua Model, Dua Kelas Pekerjaan

Microsoft membagi keluarganya dengan cukup jelas. MAI Code 2 adalah model frontier yang lebih besar, dibuat untuk software engineering kompleks di repo sungguhan: debugging dalam, implementasi banyak file, refactoring, dan penalaran lintas repo. MAI Code 2 Flash adalah versi kecilnya yang cepat dan murah, untuk penjelasan kode, edit terarah, perbaikan rutin, dan iterasi cepat.

Kartu model Microsoft menyebut keduanya sebagai transformer decoder-only dengan layer Mixture of Experts yang sparse dan vision encoder terintegrasi, jadi keduanya menerima input teks dan gambar. Batas inputnya 922.000 token, dengan jendela konteks yang disebut sampai 1 juta token. Detail yang menurut saya paling menarik bukan ukurannya, tapi cara latihnya: reinforcement learning dijalankan langsung di harness GitHub Copilot CLI dan VS Code agent yang dipakai di production. Artinya model ini dilatih di lingkungan tool yang sama persis dengan tempat kamu memakainya. Itu keuntungan yang hanya dimiliki pemilik harness sekaligus pemilik model.

Microsoft juga jujur soal batasnya. Menurut pernyataan perusahaan yang dikutip InfoWorld, kedua model dibuat untuk coding enterprise sehari hari dan secara eksplisit belum dituning untuk masalah yang lebih berat, seperti riset sains fundamental dan pekerjaan agentic berdurasi sangat panjang. Kalimat itu penting. Ini model pekerja kantoran, bukan model untuk tugas otonom berjam jam.

## Benchmark: Kalah Tipis, Menang di Tagihan

Angka yang diterbitkan Microsoft membandingkan MAI Code 2 dengan GPT-6.1 Sol dari OpenAI dan Claude Opus 5.5 dari Anthropic di empat benchmark di dalam GitHub Copilot: DeepSWE 1.1, Terminal-Bench 2.1, SWE-Atlas, dan FrontierCode v1.1. Rata rata pass rate MAI Code 2 adalah 63,2 persen, dibanding 64,1 persen untuk GPT-6.1 Sol dan 65,3 persen untuk Claude Opus 5.5, menurut InfoWorld. Per benchmark, MAI Code 2 mencetak 73,2 persen di DeepSWE 1.1, 84,6 persen di Terminal-Bench 2.1, 43,1 persen di SWE-Atlas, dan 52 persen di FrontierCode v1.1.

Jadi secara kualitas mentah, posisinya nomor tiga, tapi jaraknya tipis. Cerita sebenarnya ada di biaya. Microsoft mengklaim biaya rata rata per tugas MAI Code 2 hanya 0,309 dolar, dibanding 0,761 dolar untuk GPT-6.1 Sol dan 6,306 dolar untuk Claude Opus 5.5. Untuk Flash, klaimnya 0,052 dolar per tugas, dan rata rata benchmarknya 61 persen, di atas GPT-6 Luna di 55,1 persen dan Claude Haiku 5.5 di 53,9 persen.

Di sini kamu harus membaca catatan kakinya. Biaya MAI Code 2 dan Flash dalam perbandingan itu memakai harga promo 50 persen. Harga promo di dokumentasi GitHub berlaku sampai 17 Mei 2027: MAI Code 2 sebesar 0,50 dolar per 1 juta token input, 0,025 dolar cached input, dan 2,50 dolar output. Mulai 17 Mei 2027, harganya menjadi 1 dolar input, 0,05 dolar cached, dan 5 dolar output. Flash promonya 0,05 dolar input dan 0,25 dolar output, lalu naik jadi 0,10 dan 0,50 dolar. Kesimpulan jujurnya: selama promo, ini penawaran yang sangat agresif. Setelah promo berakhir, keunggulan biayanya menyusut banyak, walau masih kompetitif.

Soal akses, MAI Code 2 tersedia di Copilot Pro, Pro+, Max, Business, dan Enterprise, sedangkan Flash juga masuk ke Copilot Free dan Student. Keduanya untuk pelanggan paket tahunan yang memenuhi syarat, dan admin Business atau Enterprise bisa mengatur aksesnya lewat model policy di pengaturan Copilot. Microsoft juga menyebut Flash ada di preview terbatas Microsoft Foundry, dan model model ini direncanakan hadir di platform lain seperti OpenRouter dan Vercel, tapi tanpa tanggal pasti.

## Cara Mencobanya Tanpa Membakar Kredit

Kesalahan pemula yang paling umum adalah memakai model terbesar untuk semua hal, lalu kaget melihat kredit habis. Dengan dua kelas model seperti ini, pola yang masuk akal adalah routing berdasarkan jenis tugas. Flash untuk bertanya dan edit kecil. Code 2 untuk tugas yang menyentuh banyak file atau butuh debugging. Model frontier pihak lain disimpan untuk masalah yang benar benar mentok.

Sebelum percaya klaim biaya per tugas dari vendor mana pun, ukur di repo kamu sendiri. Skrip Python kecil ini menghitung biaya satu sesi dari jumlah token yang kamu catat, memakai tarif promo dan tarif standar sekaligus, supaya kamu melihat dua skenario dalam sekali jalan.

```python
# cost_check.py
# Hitung biaya sesi Copilot dari token yang tercatat di dashboard usage.

RATES = {
    "mai-code-2-promo": {"input": 0.50, "cached": 0.025, "output": 2.50},
    "mai-code-2-standar": {"input": 1.00, "cached": 0.05, "output": 5.00},
    "mai-code-2-flash-promo": {"input": 0.05, "cached": 0.005, "output": 0.25},
    "mai-code-2-flash-standar": {"input": 0.10, "cached": 0.01, "output": 0.50},
}

def session_cost(model, input_tokens, cached_tokens, output_tokens):
    rate = RATES[model]
    fresh_input = max(input_tokens - cached_tokens, 0)
    return (
        fresh_input / 1_000_000 * rate["input"]
        + cached_tokens / 1_000_000 * rate["cached"]
        + output_tokens / 1_000_000 * rate["output"]
    )

if __name__ == "__main__":
    # Contoh: satu tugas refactoring, 180 ribu token input,
    # 120 ribu di antaranya dari cache, 9 ribu token output.
    for model in RATES:
        cost = session_cost(model, 180_000, 120_000, 9_000)
        print(f"{model:28s} ${cost:.4f} per tugas")
```

Jalankan dengan `python3 cost_check.py`, lalu ganti angka tokennya dengan data usage kamu sendiri selama seminggu. Yang kamu cari bukan angka absolutnya, tapi rasionya: berapa persen tugasmu yang sebenarnya cukup dikerjakan Flash. Di kebanyakan repo Laravel atau Next.js yang saya pegang, mayoritas permintaan harian itu penjelasan, rename, dan perbaikan kecil. Tugas seperti itu tidak butuh model frontier.

Langkah praktisnya begini. Pertama, buka model picker di Copilot dan pastikan MAI Code 2 Flash muncul di akunmu, karena Flash yang paling mudah diakses termasuk di paket Free dan Student. Kedua, pakai Flash sebagai default selama beberapa hari untuk pertanyaan dan edit kecil, catat di mana dia mulai gagal. Ketiga, untuk satu tugas banyak file yang nyata, misalnya memindah logika dari controller ke service class, coba MAI Code 2 dan bandingkan hasil serta kredit yang terpakai dengan model yang biasa kamu pakai. Keempat, putuskan berdasarkan data itu, bukan berdasarkan benchmark vendor.

Satu hal lagi yang sering dilupakan: instruksi repo tetap berlaku apa pun modelnya. File instruksi seperti `.github/muse-instructions.md` membantu model mana pun memahami konvensi tim kamu, dan itu jauh lebih berpengaruh ke kualitas hasil daripada selisih dua persen di benchmark.

```markdown
# Instruksi untuk Copilot di repo ini

- Backend Laravel 12, frontend React dengan Inertia.
- Logika bisnis masuk ke app/Services, controller hanya orkestrasi.
- Semua query baru wajib lewat Eloquent, jangan raw SQL tanpa alasan tertulis.
- Setelah mengubah kode, jalankan: php artisan test --filter=terkait
- Jangan ubah file di database/migrations yang sudah terlanjur jalan di production.
```

## Kesalahan Umum yang Perlu Dihindari

Pertama, menganggap harga promo sebagai harga permanen. Anggaran tim yang dibangun di atas tarif promo akan kaget di Mei 2027 saat tarifnya naik dua kali lipat. Kalau kamu menyusun estimasi biaya untuk kantor, pakai tarif standar sebagai patokan dan anggap promo sebagai bonus.

Kedua, membaca benchmark vendor sebagai vonis akhir. Semua angka di atas berasal dari evaluasi Microsoft di harness Microsoft. Itu bukan berarti angkanya bohong, tapi itu pertandingan kandang. Model yang dilatih di harness Copilot memang wajar tampil bagus di harness Copilot.

Ketiga, memindahkan semua pekerjaan ke satu model karena murah. Microsoft sendiri bilang model ini belum dituning untuk pekerjaan agentic sangat panjang. Untuk migrasi besar atau debugging yang butuh penalaran berlapis, model frontier lain mungkin masih lebih hemat secara total karena lebih jarang mengulang pekerjaan, walau harga tokennya lebih mahal.

Keempat, lupa bahwa aksesnya terikat paket tahunan yang memenuhi syarat. Kalau picker kamu tidak menampilkan modelnya, kemungkinan besar masalahnya di jenis paket atau model policy admin, bukan di VS Code kamu.

## Kesimpulan Saya

MAI Code 2 bukan model terbaik di Copilot, dan Microsoft tidak mengklaim begitu. Klaimnya lebih spesifik: kualitas yang mendekati frontier untuk pekerjaan enterprise sehari hari, dengan biaya per tugas yang jauh lebih rendah, setidaknya selama masa promo. Untuk developer Indonesia yang membayar Copilot dari kantong sendiri atau tim kecil yang sensitif anggaran, Flash di paket Free dan Student saja sudah layak dicoba, dan Code 2 layak jadi pilihan default untuk tugas berat selama tarif promonya masih jalan.

Yang lebih besar dari satu rilis ini adalah arahnya. Microsoft sekarang punya model coding sendiri yang dilatih di harness-nya sendiri, dan itu mengubah negosiasi mereka dengan OpenAI dan Anthropic sekaligus mengubah pilihan kamu di picker. Coba sendiri di repo kamu minggu ini, ukur biayanya dengan skrip di atas, dan biarkan data usage kamu yang memutuskan.
