---
title: Gemini 4 Neon: Model Mid-Tier Google Konteks 1 Juta Token
description: Google merilis Gemini 4 Neon pada 18 November 2026: konteks 1 juta token, harga 3 dolar per juta token input. Ini spesifikasi, harga, dan contoh kodenya.
cover: /assets/img/covers/gemini-4-neon-model-mid-tier-google-konteks-1-juta-token.jpg
date: 2026-12-12
tags: [Gemini 4 Neon, Google DeepMind, AI Coding, API AI, Gemini API]
faq:
  - Apa itu Gemini 4 Neon?
  - Gemini 4 Neon adalah model mid-tier dari keluarga Gemini 4 yang dirilis Google DeepMind pada 18 November 2026. Model ini diposisikan sebagai pekerja harian untuk coding, penalaran, dan workflow agentic, dengan konteks 1 juta token dan harga yang jauh lebih murah dari varian flagship Gemini 4 Carbon.
  - Berapa harga API Gemini 4 Neon?
  - Harga resminya 3 dolar per satu juta token input, 0,15 dolar untuk cached input, dan 15 dolar per satu juta token output. Caching bersifat implisit dengan minimum 4.096 token, jadi diskon cache hanya terasa kalau prefix prompt kamu panjang dan stabil.
  - Berapa besar konteks Gemini 4 Neon?
  - Konteksnya 1.048.576 token yang dipakai bersama untuk input, thinking token, dan output. Output default maksimal 64 ribu token, tapi lewat long decode bisa sampai 1 juta token dikurangi jumlah token input.
  - Kapan sebaiknya pakai Gemini 4 Neon dibanding Gemini 4 Carbon?
  - Pakai Neon untuk tugas harian yang sering diulang seperti review PR, refactor, dan agent loop panjang. Pakai Carbon hanya saat tugasnya benar-benar butuh kemampuan puncak dan biaya kesalahan tinggi, misalnya refactor arsitektur atau migrasi database produksi.
---

Google DeepMind merilis Gemini 4 Neon pada 18 November 2026. Ini bukan model flagship. Neon adalah varian mid-tier dari keluarga Gemini 4 yang diadaptasi dari Gemini 4 Carbon, dan posisinya jelas: model pekerja harian untuk coding, penalaran analitis, dan workflow enterprise yang berjalan terus menerus.

Yang membuat rilis ini menarik bukan sekadar skor benchmark. Google menjual Neon dengan logika yang sama seperti rilis model lain akhir-akhir ini: bukan siapa yang paling pintar, tapi siapa yang menyelesaikan tugas dengan biaya paling kecil dan kecepatan paling tinggi. Buat developer Indonesia yang bayar API dalam dolar, logika itu langsung terasa di tagihan.

## Apa Itu Gemini 4 Neon

Neon adalah model reasoning multimodal input dan text output. Ia menerima teks, gambar, audio, dan video sebagai input, lalu menghasilkan teks. Konteksnya 1.048.576 token yang dipakai bersama untuk input, thinking token, dan output. Output default dibatasi 64 ribu token, tapi lewat long decode di API `GenerateContent` dan Interactions API, output bisa memanjang sampai 1 juta token dikurangi token input.

Satu hal yang wajib dipahami dari awal: konteks 1 juta token itu gabungan, bukan jatah input murni. Kalau kamu mengirim 800 ribu token dokumen lalu thinking levelnya tinggi, sisa ruang untuk output tinggal sedikit. Model card resmi Google menuliskan hal ini secara eksplisit, dan banyak developer yang kaget saat pertama kali kena batas ini.

Neon juga mendukung thinking levels: LOW, MEDIUM, HIGH sebagai default, dan XHIGH. Level ini mengatur seberapa dalam model berpikir sebelum menjawab. Semakin tinggi levelnya, semakin bagus hasilnya di tugas sulit, tapi semakin banyak token output yang terpakai, dan token thinking itu ditagih sebagai output. Jadi thinking level bukan pengaturan gratis, ia langsung masuk ke tagihan.

Model ini tersedia lewat Gemini API, Google AI Studio, Gemini for business, Google Antigravity untuk pelanggan Pro dan Ultra, serta aplikasi Gemini. Batas pengetahuan model sampai Maret 2026, jadi untuk pustaka atau API yang rilis setelah tanggal itu, tempel dokumentasi terbaru di prompt.

## Harga: 3 Dolar Input, 15 Dolar Output

Harga resmi per satu juta token adalah sebagai berikut.

| Komponen | Harga per 1 juta token |
| --- | --- |
| Input | 3 dolar |
| Cached input | 0,15 dolar |
| Output | 15 dolar |

Diskon cached input 95 persen terdengar besar, tapi ada syaratnya: caching di Neon bersifat implisit saja, tanpa kontrol eksplisit, dan minimumnya 4.096 token. Artinya kamu tidak bisa menandai sendiri blok mana yang boleh di-cache. Cache hanya terbentuk kalau prefix prompt kamu stabil dan cukup panjang. Prompt pendek yang berubah-ubah di setiap request tidak akan mendapat diskon ini sama sekali.

Google mengklaim biaya per tugas Neon 32 persen lebih rendah dibanding Carbon pada thinking level default HIGH. Klaim ini dibuat pada level HIGH, sedangkan skor kecerdasan terbaik Neon justru didapat pada level XHIGH, yang memakai lebih banyak token. Jadi jangan campur dua angka itu: harga murah dihitung pada HIGH, skor tertinggi dihitung pada XHIGH.

Untuk konteks, harga ini menempatkan Neon di kelas menengah. Ia jauh lebih murah dari varian flagship, tapi tidak semurah model kecil yang benar-benar hemat. Posisinya pas untuk pekerjaan yang butuh penalaran serius tapi dijalankan berkali-kali dalam sehari.

## Seberapa Bagus Buat Coding

Di Artificial Analysis Intelligence Index, Neon mencetak skor 61 pada thinking level XHIGH dan menempati peringkat 3 secara keseluruhan, tepat di belakang model yang lebih besar dan lebih lambat. Di Agent Arena Index yang baru, Neon menempati peringkat 2 untuk steerability, yaitu kemampuan mengikuti koreksi pengguna di tengah tugas. Buat workflow agent yang panjang, kemampuan menerima koreksi di tengah jalan itu sering lebih penting daripada skor mentah.

Google juga mengklaim Neon punya tingkat fabrikasi terendah sejauh ini dalam pengujian internal Antigravity mereka. Klaim internal seperti ini sebaiknya dibaca dengan sehat, vendor selalu memilih metrik yang menguntungkan mereka, tapi arahnya masuk akal: model mid-tier yang dipakai untuk tugas berulang harus bisa dipercaya, bukan cuma pintar.

Yang lebih praktis: Neon diposisikan sebagai orchestrator di Antigravity, yang memimpin beberapa sub-agent Hydrogen untuk menyelesaikan tugas besar. Kalau kamu membangun sistem multi-agent sendiri, pola yang sama bisa ditiru: Neon sebagai otak yang merencanakan dan mendelegasikan, model yang lebih murah untuk subtugas yang sederhana.

Satu catatan penting soal konteks besar: konteks 1 juta token bukan alasan untuk membuang seluruh repo ke dalam satu prompt. Model tetap bekerja lebih baik dengan konteks yang relevan dan terkurasi. Konteks besar itu berguna saat kamu memang butuh banyak dokumen sekaligus, misalnya menggabungkan spreadsheet, PDF, grafik, dan audio ke dalam satu laporan, bukan untuk menggantikan seleksi konteks yang baik.

## Contoh Kode: Memakai Gemini 4 Neon dari Python

Contoh paling langsung memakai SDK resmi Google Gen AI. Perhatikan pengaturan `thinking_level` dan cara menghitung token sebelum mengirim request besar.

```python
from google import genai

client = genai.Client(api_key="GEMINI_API_KEY_KAMU")

# Hitung token dulu, supaya tidak kaget dengan tagihan
count = client.models.count_tokens(
    model="gemini-4-neon",
    contents="Jelaskan perbedaan REST dan GraphQL dalam 3 paragraf.",
)
print("Token input:", count.total_tokens)

response = client.models.generate_content(
    model="gemini-4-neon",
    contents="Review file auth.py ini dan cari celah keamanan: ...",
    config={
        "thinking_config": {"thinking_level": "high"},
        "max_output_tokens": 8192,
    },
)
print(response.text)
```

Untuk tugas yang panjang dan butuh penalaran dalam, naikkan `thinking_level` ke `"xhigh"`. Untuk tugas rutin seperti ringkasan atau format ulang, turunkan ke `"low"` atau `"medium"` supaya tagihan tetap kecil. Aturan praktisnya: mulai dari LOW, naikkan satu level hanya kalau hasilnya kurang bagus.

Kalau kamu membangun agent loop yang memanggil model berkali-kali, hitung biaya per tugas, bukan per token. Estimasi kasarnya bisa ditulis seperti ini:

```python
def estimate_cost(input_tokens, output_tokens, cached_tokens=0):
    input_cost = (input_tokens - cached_tokens) * 3 / 1_000_000
    cache_cost = cached_tokens * 0.15 / 1_000_000
    output_cost = output_tokens * 15 / 1_000_000
    return input_cost + cache_cost + output_cost

# Contoh: 1 tugas review PR dengan 50 ribu token input (40 ribu ter-cache)
# dan 5 ribu token output
print(f"${estimate_cost(50_000, 5_000, 40_000):.4f} per tugas")
# Hasilnya sekitar 0,11 dolar per tugas
```

Angka 0,11 dolar per tugas itu kecil, tapi kalikan dengan ratusan tugas per hari di CI, dan kamu akan paham kenapa thinking level dan caching harus diatur sejak awal, bukan setelah tagihan datang.

## Kesalahan Umum Pemula

Kesalahan pertama adalah menganggap konteks 1 juta token berarti semua input gratis. Thinking token dan output token berbagi jatah yang sama dengan input. Request dengan input 900 ribu token dan thinking level XHIGH hampir pasti mentok sebelum jawabannya selesai. Selalu sisakan ruang output minimal 10 sampai 20 persen dari total konteks.

Kesalahan kedua adalah memakai thinking level XHIGH untuk semua request. XHIGH memberi skor terbaik, tapi token thinkingnya ditagih sebagai output yang harganya lima kali lipat dari input. Untuk tugas sederhana, selisih kualitas antara LOW dan XHIGH sering tidak terasa, tapi selisih tagihannya nyata.

Kesalahan ketiga adalah mengabaikan caching implisit. Karena tidak ada kontrol eksplisit, satu-satunya cara mendapat diskon cache adalah menjaga prefix prompt tetap sama antar request: system instruction yang sama, dokumen yang sama di awal prompt, dan pertanyaan yang berubah hanya di akhir. Kalau kamu menyusun ulang prompt dari nol setiap kali, cache tidak pernah terbentuk.

Kesalahan keempat adalah mengandalkan batas pengetahuan model. Batas pengetahuan Neon sampai Maret 2026. Kalau kamu bertanya soal library yang rilis setelah itu, model akan menjawab dengan percaya diri berdasarkan tebakan. Tempel dokumentasi resmi di prompt atau pakai grounding dengan Google Search yang memang didukung Neon.

Kesalahan kelima adalah tidak mengukur biaya per tugas. Harga per token terlihat murah, tapi agent loop yang memanggil model 20 kali untuk satu tugas bisa lebih mahal dari satu panggilan ke model flagship. Ukur total token per tugas di staging sebelum menaikkan ke production.

## Langkah Praktis yang Bisa Dicoba Hari Ini

Pertama, buat API key di Google AI Studio dan coba request pertama dengan thinking level LOW untuk tugas ringan, lalu bandingkan hasilnya dengan HIGH pada tugas yang sama. Catat selisih token dan kualitasnya, supaya kamu punya angka sendiri, bukan sekadar klaim vendor.

Kedua, uji caching implisit dengan mengirim prompt yang sama dua kali: sekali dengan dokumen panjang di awal prompt, sekali lagi dengan pertanyaan berbeda tapi dokumen yang sama. Lihat apakah token yang ditagih turun di request kedua.

Ketiga, bangun router sederhana: tugas ringan seperti format ulang dan ringkasan ke thinking level LOW, review PR dan refactor ke HIGH, dan tugas arsitektur yang panjang ke XHIGH atau ke model flagship. Router seperti ini adalah penghemat biaya paling efektif di production.

Keempat, kalau kamu sudah memakai Gemini 3 atau model Google lain, coba ganti satu workflow ke Neon dan bandingkan biaya per tugas selama seminggu. Jangan ganti semuanya sekaligus. Satu workflow dulu, ukur, baru putuskan.

## Sumber

Pengumuman resmi: "Introducing Gemini 4 Neon", blog Google DeepMind, 23 November 2026. Model card resmi: "Gemini 4 Neon Model Card", Google DeepMind, November 2026. Dokumentasi harga dan limit: Google Cloud, halaman model Gemini 4 Neon, diakses Desember 2026. Analisis biaya independen: "Gemini 4 Neon is $3/$15 per million tokens", Dev.to, 11 Desember 2026.
