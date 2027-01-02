---
title: Gemini Helium: Model Cepat Google Hemat Token Output
description: Gemini Helium menggantikan Hydrogen dengan harga sama dan klaim hemat 40 persen token output. Ini fakta di balik klaim itu dan cara mengujinya di proyekmu.
cover: /assets/img/covers/gemini-helium-model-cepat-google-hemat-token-output.jpg
date: 2027-01-02
tags: [AI Trends, Gemini Helium, Google, Coding Agent, API AI]
faq:
  - Apa itu Gemini Helium?
  - Gemini Helium adalah model cepat Google yang dirilis 18 Desember 2026 sebagai pengganti Gemini Hydrogen untuk pekerjaan volume tinggi, subagent paralel, dan tugas harian yang kompleks. Model ini tersedia di Gemini API, Google AI Studio, Antigravity, dan aplikasi Gemini.
  - Berapa harga Gemini Helium per token?
  - Harganya 1,50 dolar per 1 juta token input dan 7,50 dolar per 1 juta token output, sama persis dengan Hydrogen. Token thinking dihitung sebagai token output, jadi total biaya sangat dipengaruhi level thinking yang kamu pakai.
  - Apakah Gemini Helium benar hemat 40 persen token?
  - Klaim Google membandingkan Helium di level thinking default, yaitu high, dengan Hydrogen di level tertingginya, yaitu xhigh. Pada level yang sama, data Artificial Analysis menunjukkan penghematannya hanya sekitar 1 sampai 13 persen, walau skor kualitas Helium lebih tinggi.
  - Bagaimana cara migrasi dari Hydrogen ke Helium?
  - Ganti model ID menjadi gemini-helium, lalu uji ulang perilaku video dan PDF karena default pemrosesannya berubah. Setelah itu bandingkan token output, latensi, dan jawaban salah pada prompt nyata dari proyekmu sebelum pindah penuh.
---

Google merilis Gemini Helium pada 18 Desember 2026 sebagai model cepat untuk pekerjaan volume tinggi, subagent paralel, dan tugas harian yang kompleks, menurut pengumuman resmi Google bertanggal 18 Desember 2026. Helium menggantikan Gemini Hydrogen, tapi harga per tokennya tidak berubah: 1,50 dolar per 1 juta token input dan 7,50 dolar per 1 juta token output, dengan jendela konteks 1 juta token.

Yang membuat rilis ini ramai bukan harganya, melainkan satu kalimat promosi: di level thinking default, Helium menyamai skor inteligensi tertinggi Hydrogen dengan token output lebih dari 40 persen lebih sedikit. Kedengarannya seperti potongan tagihan 40 persen hanya dengan mengganti model ID. Sayangnya, kalau kamu membaca datanya pelan pelan, ceritanya lebih rumit dari itu, dan justru di situlah pelajaran berharganya buat developer.

## Klaim 40 Persen Itu Membandingkan Apa?

Kunci kalimat Google ada di dua frasa: "level thinking default" untuk Helium dan "skor tertinggi" untuk Hydrogen. Helium punya lima level thinking, yaitu minimal, low, medium, high, dan xhigh, dengan high sebagai default. Skor tertinggi Hydrogen dicapai di xhigh. Jadi perbandingannya bukan apel dengan apel. Ini Helium di high melawan Hydrogen di xhigh.

Analisis ThreatFrontier pada 31 Desember 2026 memeriksa angka Artificial Analysis yang dibaca pada 1 Januari 2027, dan hasilnya jelas. Pada level yang sama, token output per tugas Helium hanya lebih sedikit 12,8 persen di low, 3,1 persen di medium, 1,0 persen di high, dan 3,6 persen di xhigh. Angka 44 persen baru muncul saat Helium high dibandingkan dengan Hydrogen xhigh. Uji kecil dari Puter pada 22 Desember 2026 juga searah: di setting default, Helium justru memakai token output 40 persen lebih banyak dari Hydrogen pada prompt prompt pendek mereka, tapi 58 persen lebih sedikit saat lawannya Hydrogen xhigh.

Jadi klaimnya tidak bohong, tapi konteksnya menentukan apakah kamu ikut hemat. Kalau selama ini kamu menjalankan Hydrogen di xhigh karena butuh kualitas maksimal, pindah ke Helium high bisa memangkas token output secara besar dengan kualitas yang setara. Kalau kamu sudah di default high, mengganti model ID saja hampir tidak mengubah tagihan. Yang kamu dapat adalah kualitas lebih baik pada biaya yang kurang lebih sama. Itu tetap kabar bagus, hanya saja bukan kabar yang dijual di headline.

## Yang Benar Benar Naik: Skor pada Level yang Sama

Sisi positifnya nyata. Menurut Google, Helium mencetak skor 55 di Artificial Analysis Intelligence Index pada level xhigh, naik dari 50 milik Hydrogen. ThreatFrontier mencatat pola yang sama di semua level: Helium unggul beberapa poin dari Hydrogen pada level thinking yang setara. Google juga melaporkan lompatan besar di GraphWalks untuk konteks 256 ribu sampai 1 juta token, yaitu 86,8 persen berbanding 58,5 persen. Buat kamu yang menempelkan repo besar atau dokumen panjang ke dalam prompt, angka terakhir itu yang paling relevan, karena kelemahan klasik model cepat adalah kehilangan detail di tengah konteks panjang.

Google juga mengklaim Helium lebih disiplin saat mengedit kode: aksi yang tidak diminta turun lebih dari separuh, klaim karangan turun hampir separuh, dan developer membatalkan editnya 40 persen lebih jarang dalam uji internal mereka. Semua itu klaim vendor dari uji internal, jadi perlakukan sebagai sinyal, bukan vonis. Tapi arahnya konsisten dengan posisi produknya: Helium dibuat untuk edit terarah, perbaikan bug, investigasi codebase, dan pekerjaan subagent yang berjalan paralel sementara model yang lebih besar menyusun rencana.

Ada satu catatan yang tidak boleh dilewatkan. ThreatFrontier mengutip pengukuran Artificial Analysis bahwa tingkat halusinasi Helium di xhigh adalah 18 persen, naik dari 8 persen pada Hydrogen, dan jauh lebih tinggi di level thinking rendah. Akurasinya memang naik, tapi model yang lebih percaya diri juga bisa lebih sering mengarang dengan meyakinkan. Untuk tugas yang hasilnya langsung masuk production, verifikasi tetap wajib, apa pun modelnya.

## Cara Mengujinya di Proyekmu Sendiri

Jangan percaya benchmark siapa pun, termasuk artikel ini. Ambil 10 sampai 20 prompt nyata dari pekerjaanmu, jalankan ke dua model pada level yang sama, lalu catat tiga hal: token output termasuk thinking, waktu respons, dan jumlah jawaban yang salah atau perlu diulang. Skrip Python berikut memanggil Gemini API untuk dua model dan mencetak perbandingan biayanya. Kunci API dibaca dari environment variable, jangan pernah ditulis langsung di kode.

```python
import os
import time

import requests

API_KEY = os.environ["GEMINI_API_KEY"]
MODELS = ["gemini-4-hydrogen", "gemini-helium"]
PRICE_INPUT = 1.50   # dolar per 1 juta token, sama untuk dua model
PRICE_OUTPUT = 7.50  # token thinking dihitung sebagai output

PROMPTS = [
    "Jelaskan penyebab error N+1 query di Laravel dan cara memperbaikinya.",
    "Tulis query PostgreSQL untuk 5 produk terlaris bulan ini.",
    "Review fungsi PHP ini dan sebutkan bug-nya: function total($items) { return array_sum($items); }",
]


def call_model(model, prompt):
    url = f"https://generativelanguage.googleapis.com/v1beta/models/{model}:generateContent"
    start = time.time()
    response = requests.post(
        url,
        headers={"x-goog-api-key": API_KEY},
        json={"contents": [{"parts": [{"text": prompt}]}]},
        timeout=120,
    )
    response.raise_for_status()
    data = response.json()
    usage = data.get("usageMetadata", {})
    input_tokens = usage.get("promptTokenCount", 0)
    output_tokens = usage.get("candidatesTokenCount", 0) + usage.get("thoughtsTokenCount", 0)
    cost = input_tokens / 1_000_000 * PRICE_INPUT + output_tokens / 1_000_000 * PRICE_OUTPUT
    return output_tokens, time.time() - start, cost


for prompt in PROMPTS:
    print(f"\nPrompt: {prompt[:60]}...")
    for model in MODELS:
        tokens, seconds, cost = call_model(model, prompt)
        print(f"  {model:20s} output={tokens:6d} token  waktu={seconds:5.1f} dtk  biaya=${cost:.5f}")
```

Jalankan dengan `GEMINI_API_KEY=xxx python3 banding_helium.py` setelah memasang paket `requests`. Yang kamu cari bukan siapa yang menang di satu prompt, tapi polanya di semua prompt: apakah Helium konsisten lebih ringkas di jenis tugasmu, dan apakah jawabannya tetap benar. Tambahkan penilaian manual sederhana, misalnya skor 1 untuk jawaban yang bisa langsung dipakai dan 0 untuk yang harus diulang. Biaya per tugas yang selesai dengan benar jauh lebih penting daripada biaya per panggilan.

## Kesalahan Umum Saat Migrasi

Pertama, menganggarkan penghematan 40 persen untuk pergantian model ID di setting default. Seperti dibahas di atas, penghematan besar hanya muncul kalau kamu turun dari xhigh ke high. Anggaran yang dibangun di atas headline akan meleset.

Kedua, lupa bahwa token thinking dibayar sebagai output. Level thinking adalah tuas biaya terbesar di model ini. Untuk klasifikasi, routing, dan ekstraksi sederhana, level minimal atau low yang baru diperkenalkan kembali di Helium bisa jauh lebih murah daripada default high, asalkan kamu menguji akurasinya dulu.

Ketiga, mengabaikan perubahan default pemrosesan. Menurut catatan migrasi yang dirangkum ThreatFrontier, video tanpa pengaturan pemrosesan kini memakai mode otomatis, dan PDF tanpa opsi hanya mengirim gambar halaman hasil render, bukan teks hasil ekstraksi. Kalau pipeline kamu membaca isi PDF, perilaku ini bisa mengubah hasil tanpa error apa pun. Uji dokumen aslimu sebelum pindah.

Keempat, memindahkan semua beban ke model cepat karena skornya naik. Helium dirancang untuk pekerjaan volume tinggi dan subagent. Untuk perencanaan arsitektur, debugging berlapis, atau keputusan yang mahal kalau salah, model yang lebih besar tetap punya tempat, dan Google sendiri memposisikan Helium sebagai pelaksana di bawah model perencana seperti Gemini Neon.

## Kesimpulan Saya

Gemini Helium adalah pengganti Hydrogen yang masuk akal: harga sama, skor lebih tinggi di setiap level, konteks panjang jauh lebih akurat, dan ada level minimal untuk pekerjaan murah yang sensitif latensi. Yang perlu kamu buang hanya ekspektasi tagihan turun 40 persen secara otomatis. Penghematan itu nyata hanya untuk pengguna xhigh yang berani turun ke high, dan itu pun harus dibuktikan di prompt mereka sendiri.

Langkah praktis minggu ini sederhana. Ganti model ID di satu layanan nonkritis, jalankan skrip perbandingan di atas dengan prompt aslimu, periksa perilaku PDF dan video kalau kamu memakainya, lalu putuskan berdasarkan biaya per tugas yang benar. Model berganti tiap beberapa minggu. Kebiasaan mengukur sendiri adalah satu satunya yang tidak kedaluwarsa.
