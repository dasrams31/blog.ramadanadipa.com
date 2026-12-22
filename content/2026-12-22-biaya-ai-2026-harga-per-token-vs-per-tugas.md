---
title: Biaya AI 2026: Harga per Token vs per Tugas Selesai
description: Model AI termurah per token bisa jadi yang termahal per tugas selesai. Ini data Desember 2026 dan cara menghitung biaya AI yang sebenarnya di aplikasi kamu.
cover: /assets/img/covers/biaya-ai-2026-harga-per-token-vs-per-tugas.jpg
date: 2026-12-22
tags: [Biaya AI, API AI, AI Agent, LLM, Developer Indonesia]
faq:
  - Apa bedanya harga per token dan biaya per tugas selesai?
  - Harga per token adalah tarif daftar provider per satu juta token input dan output. Biaya per tugas selesai adalah total yang benar benar kamu bayar sampai satu pekerjaan beres, termasuk semua panggilan agent, token reasoning, retry, dan percobaan yang gagal.
  - Model AI apa yang paling murah untuk coding di akhir 2026?
  - Tergantung tugasnya. Data Artificial Analysis yang dikutip techbite.me pada 19 Desember 2026 menunjukkan GPT-6.2 Sol sekitar 1,14 dolar per tugas benchmark dengan skor 54, jauh di bawah flagship yang bisa 8 sampai 32 dolar per tugas. Untuk tugas kamu sendiri, ukur dengan log pemakaian, bukan hanya tabel harga.
  - Bagaimana cara menghitung biaya AI per tugas di aplikasi sendiri?
  - Catat setiap panggilan API dengan task_id, model, token input, token cache, token output, dan status berhasil atau gagal. Biaya per tugas selesai sama dengan total biaya semua panggilan dibagi jumlah tugas yang berhasil, bukan dibagi jumlah panggilan.
  - Apakah Batch API dan prompt caching benar benar menghemat?
  - Ya. OpenAI, Anthropic, dan Google memberi diskon Batch sekitar 50 persen untuk pekerjaan asinkron, dan token input yang kena cache bisa didiskon 90 sampai 95 persen. Keduanya hanya terasa kalau pola pemakaian kamu memang cocok, misalnya konteks panjang yang berulang atau proses malam hari yang tidak butuh jawaban instan.
---

Dua model AI bisa punya harga per token yang persis sama, lalu tagihannya beda empat kali lipat. Itu bukan hipotesis. Data Artificial Analysis yang dikutip techbite.me pada 19 Desember 2026 menunjukkan Claude Fable 5.2 dan GPT-6.3 Astra sama sama dipatok 8 dolar per satu juta token input dan 40 dolar per satu juta token output, dengan skor Intelligence Index yang nyaris sama, 62 berbanding 61. Tapi biaya rata rata per tugas benchmark-nya 32,63 dolar untuk Fable dan 8,06 dolar untuk Astra. Selisihnya bukan di tarif. Selisihnya di berapa banyak token yang dipakai model untuk menyelesaikan pekerjaan yang sama.

Angka yang sama juga dibaca llmcostcheck.com pada 20 Desember 2026. Kesimpulannya sederhana: membandingkan model AI hanya dari harga per token sudah tidak cukup. Yang perlu dibandingkan adalah harga per tugas selesai, pada kualitas yang kamu butuhkan.

## Kenapa Harga per Token Menyesatkan

Harga per token memberi tahu satu hal: berapa harga satu unit. Ia tidak memberi tahu berapa unit yang dimakan satu pekerjaan sampai beres. Untuk chatbot satu kali tanya jawab, bedanya kecil. Untuk agent, bedanya bisa jadi seluruh tagihan.

Ada tiga pengali yang disembunyikan tabel harga. Pertama, jumlah panggilan per tugas. Agent merencanakan, memanggil tool, membaca hasil, lalu memanggil lagi. Analisis yang dirangkum dev.to pada 21 Desember 2026 mengutip data SWE-bench Verified di mana model berbeda memakai sekitar 15 sampai hampir 90 panggilan per tugas, dengan setup agent yang sama.

Kedua, token per panggilan. Setiap panggilan mengirim ulang instruksi sistem, definisi tool, riwayat, dan konteks repo. Studi agentic coding di SWE-bench Verified yang dirangkum artikel yang sama menemukan rata rata 4,17 juta token per tugas, biaya rata rata 1,857 dolar, dan rasio input berbanding output sekitar 154 berbanding 1. Konteks yang dikirim berulang jauh lebih menentukan tagihan daripada jawaban akhir.

Ketiga, kegagalan. Tugas yang gagal tetap ditagih penuh, dan biasanya lebih mahal karena agent berputar lebih lama. Masih dari rangkuman dev.to, run berhasil punya median 1,21 dolar dalam 12 langkah, run gagal rata rata 2,52 dolar dalam 21 langkah. Model murah yang sering gagal bisa kalah dari model mahal yang sekali jalan beres.

## Data Desember 2026: Tarif Sama, Tagihan Beda

Tabel berikut memakai data Artificial Analysis yang dikutip techbite.me pada 19 Desember 2026 dan llmcostcheck.com pada 20 Desember 2026. Harga adalah tarif daftar per satu juta token, biaya per tugas adalah rata rata di benchmark Artificial Analysis pada setting effort tertinggi.

| Model | Input / output per 1 juta token | Skor | Biaya per tugas |
| --- | --- | --- | --- |
| Claude Fable 5.2 | 8 / 40 dolar | 62 | 32,63 dolar |
| GPT-6.3 Astra | 8 / 40 dolar | 61 | 8,06 dolar |
| Gemini 4 Neon | 3 / 15 dolar | 59 | 7,52 dolar |
| Claude Opus 5.5 | 4 / 20 dolar | 55 | 12,22 dolar |
| GPT-6.2 Sol | 2 / 10 dolar | 54 | 1,14 dolar |
| Grok 4.7 | 2 / 6 dolar | 34 | 14,89 dolar |

Polanya melawan intuisi. Opus 5.5 tarifnya setengah Astra, tapi biaya per tugasnya sekitar 50 persen lebih tinggi dengan skor lebih rendah. Grok 4.7 terlihat murah, tapi per tugas 14,89 dolar dengan skor 34. Sebaliknya Sol kelas menengah hanya 1,14 dolar per tugas untuk skor 54. Kalau kualitas kelas Sol cukup, memakai flagship berarti membayar tujuh kali lipat untuk selisih yang mungkin tidak terasa.

Catatan jujurnya: ini tugas benchmark mereka pada setting effort tertinggi, bukan tugas kamu. Perlakukan sebagai bukti pola: peringkat harga per token dan peringkat biaya per tugas sering tidak sama.

Tarif daftar pun bergerak. Perbandingan llmcostlab.com yang diperbarui 21 Desember 2026 mencatat OpenAI dan Anthropic mematok tier atas, menengah, dan hemat hampir identik, yaitu 8/40, 2/10, dan 0,10/0,50 dolar, sementara Google menekan lewat Gemini 4 Carbon di 4/20 dolar. Tapi Carbon baru naik dua kali lipat dari 2/10 dolar pada 1 Desember 2026, dan promo Gemini 3.8 Flash 0,75/3,75 dolar berakhir 31 Desember lalu naik menjadi 1,50/7,50 dolar mulai 1 Januari 2027. Anggaran dari screenshot harga bulan lalu bisa basi sebelum kuartal berganti.

## Rumus yang Benar: Biaya per Tugas Berhasil

Rumusnya pendek:

```text
biaya per tugas selesai = total biaya semua panggilan / jumlah tugas yang berhasil
```

Penyebutnya tugas yang berhasil, bukan total tugas atau total panggilan. Semua retry dan run gagal masuk ke pembilang. Dengan rumus ini, model mahal yang jarang gagal bisa menang secara sah, dan model murah yang boros akan ketahuan.

Untuk menghitungnya di aplikasi sendiri, kamu butuh dua hal: tabel harga per model, dan log pemakaian per panggilan yang terikat ke satu task_id. Contoh Python berikut menghitung biaya satu panggilan, termasuk token cache yang tarifnya beda.

```python
from dataclasses import dataclass

# Tarif USD per 1 juta token, contoh dari tabel harga Desember 2026.
PRICES = {
    "gpt-6.2-sol": {"input": 2.00, "cached": 0.10, "output": 10.00},
    "claude-opus-5-5": {"input": 4.00, "cached": 0.20, "output": 20.00},
    "gemini-4-neon": {"input": 3.00, "cached": 0.15, "output": 15.00},
}

@dataclass
class Usage:
    model: str
    input_tokens: int       # token input yang tidak kena cache
    cached_tokens: int      # token input yang dibaca dari cache
    output_tokens: int      # termasuk token reasoning bila ditagih sebagai output

def call_cost(usage: Usage) -> float:
    price = PRICES[usage.model]
    total = (
        usage.input_tokens * price["input"]
        + usage.cached_tokens * price["cached"]
        + usage.output_tokens * price["output"]
    )
    return total / 1_000_000

def cost_per_solved_task(calls: list[Usage], solved: int) -> float:
    if solved == 0:
        return float("inf")  # tidak ada yang selesai, biaya per hasil tidak terdefinisi
    return sum(call_cost(c) for c in calls) / solved
```

Lalu simpan setiap panggilan ke database dengan kolom task_id, model, ketiga jenis token, biaya hasil hitungan, dan status akhir tugasnya. Sesudah seminggu, satu query SQL sudah cukup untuk melihat model mana yang benar benar murah di beban kerja kamu:

```sql
SELECT
    model,
    COUNT(DISTINCT task_id) AS total_tugas,
    SUM(CASE WHEN status = 'solved' THEN 1 ELSE 0 END) AS tugas_berhasil,
    SUM(cost_usd) AS total_biaya,
    SUM(cost_usd) / NULLIF(
        SUM(CASE WHEN status = 'solved' THEN 1 ELSE 0 END), 0
    ) AS biaya_per_tugas_selesai
FROM ai_calls
WHERE created_at >= CURRENT_DATE - INTERVAL '7 days'
GROUP BY model
ORDER BY biaya_per_tugas_selesai;
```

Satu detail: setiap panggilan dalam satu tugas harus membawa status akhir yang sama. Kalau status hanya dicatat di panggilan terakhir, hitungan tugas berhasil jadi lebih sedikit dari sebenarnya.

## Langkah Praktis Minggu Ini

Pertama, ambil 20 sampai 50 tugas nyata dari produk kamu, jalankan di dua atau tiga model kandidat dengan prompt dan tool yang sama, lalu hitung biaya per tugas selesai. Eksperimen satu sore ini mengalahkan seminggu membaca tabel tarif.

Kedua, routing berdasarkan kesulitan. Klasifikasi dan ekstraksi hampir tidak pernah butuh flagship. Pakai model hemat kelas 0,10/0,50 dolar, dan naik ke flagship hanya saat tugas berat atau model kecil gagal.

Ketiga, manfaatkan dua diskon struktural. Prompt caching memotong tarif input berulang sampai 90 hingga 95 persen, jadi taruh bagian prompt yang stabil di depan. Batch API memberi diskon sekitar 50 persen di OpenAI, Anthropic, dan Google untuk pekerjaan asinkron seperti audit massal dan evaluasi malam hari.

Keempat, beri batas keras per tugas. Tetapkan anggaran maksimum per task_id dan hentikan agent saat tercapai. Tanpa batas ini, satu tugas yang berputar bisa memakan biaya puluhan tugas normal.

Kelima, simpan tabel harga sebagai konfigurasi, bukan angka tertanam di kode. Tarif bisa berubah di tengah jalan, dan perubahan itu harus cukup diubah di satu tempat.

## Kesalahan Umum Pemula

Kesalahan pertama adalah membandingkan model hanya dari harga output, padahal di beban agent rasio input berbanding output bisa ratusan berbanding satu. Kesalahan kedua adalah menghitung biaya per panggilan lalu merasa hemat, padahal agent murah yang butuh 90 panggilan kalah dari agent mahal yang selesai dalam 15 panggilan. Kesalahan ketiga adalah membuang run gagal dari perhitungan, seolah retry itu gratis. Kesalahan keempat adalah memakai effort atau mode reasoning tertinggi untuk semua tugas, termasuk tugas sepele yang tidak butuh berpikir panjang. Kesalahan kelima adalah mengunci anggaran tahunan dari tarif promo, lalu kaget saat promo berakhir dan tarif naik dua kali lipat, seperti yang terjadi pada lini Gemini bulan ini.

## Penutup

Harga per token adalah harga bahan. Biaya per tugas selesai adalah harga makanan yang jadi. Selama ini kita menyusun anggaran dari daftar harga bahan, lalu heran kenapa tagihan restorannya mengejutkan. Data Desember 2026 membuat polanya sulit dibantah: tarif yang sama bisa menghasilkan tagihan empat kali lipat, dan model yang terlihat murah bisa jadi yang termahal per hasil. Mulai minggu ini, ukur yang benar. Catat biaya per tugas yang berhasil di aplikasi kamu sendiri, routing tugas mudah ke model hemat, dan biarkan angka itu, bukan tabel harga provider, yang memutuskan model mana yang kamu pakai.
