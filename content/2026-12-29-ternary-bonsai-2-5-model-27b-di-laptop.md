---
title: Ternary Bonsai 2.5: Model 27B Jalan di Laptop Biasa
description: Model AI 27B biasanya butuh 54 GB memori. Ternary Bonsai 2.5 memampatkannya jadi 5,9 GB dengan skor SWE-bench 75,6. Begini cara kerja dan cara menjalankannya.
cover: /assets/img/covers/ternary-bonsai-2-5-model-27b-di-laptop.jpg
date: 2026-12-29
tags: [AI Trends, Model Lokal, Ternary Bonsai, llama.cpp, Coding Agent]
faq:
  - Apa itu Ternary Bonsai 2.5 27B?
  - Ternary Bonsai 2.5 adalah versi kompres dari Qwen3.8-27B buatan PrismML yang dirilis 24 November 2026. Semua bobotnya dipangkas jadi tiga nilai saja, yaitu minus 1, 0, dan plus 1, sehingga ukurannya turun dari sekitar 54 GB menjadi 5,93 GB dan lisensinya Apache 2.0.
  - Berapa RAM minimal untuk menjalankan Ternary Bonsai 2.5?
  - File bobotnya 5,93 GB, tapi itu belum termasuk KV cache untuk konteks. Praktisnya, 8 GB VRAM atau RAM unified cukup untuk konteks pendek, sedangkan 16 GB jauh lebih aman untuk kerja repo yang serius.
  - Apakah skor SWE-bench 75,6 itu terverifikasi independen?
  - Belum. Angka 75,6 di SWE-bench Verified dan benchmark lain adalah angka yang diterbitkan PrismML sendiri lewat pengumuman dan whitepaper mereka. Ulasan pihak ketiga seperti Tested Intelligence pada November 2026 juga menekankan hal yang sama, jadi anggap ini klaim vendor sampai ada reproduksi independen.
  - Bagaimana cara menjalankan Ternary Bonsai 2.5 di laptop?
  - Unduh file GGUF dari Hugging Face, lalu jalankan dengan llama.cpp. Varian Q2_0 yang ukurannya sekitar 7,6 GB jalan di llama.cpp standar mulai rilis b11556, sedangkan varian PTQ1_0 yang paling kecil butuh fork llama.cpp milik PrismML.
---

Model 27 miliar parameter biasanya bukan urusan laptop. Di presisi FP16, bobotnya saja sekitar 54 GB, jadi kamu butuh GPU kelas workstation atau server. Ternary Bonsai 2.5 dari PrismML mengubah hitungan itu: model 27B yang sama dimampatkan jadi 5,93 GB dan diklaim masih mencetak 75,6 di SWE-bench Verified, benchmark yang menguji kemampuan model memperbaiki bug di repo sungguhan.

PrismML merilis Ternary Bonsai 2.5 27B pada 24 November 2026 sebagai penerus Ternary Bonsai 2, menurut ulasan Tested Intelligence dan halaman modelnya di Hugging Face. Artikel ini membedah cara kompresnya bekerja, seberapa jujur klaim benchmarknya, dan cara kamu mencobanya sendiri di laptop.

## Kenapa Model 27B Biasanya Tidak Muat di Laptop

Ukuran model itu perkalian sederhana: jumlah parameter dikali bit per parameter. Model 27B di FP16 memakai 16 bit per bobot, hasilnya sekitar 54 GB hanya untuk bobot, belum termasuk KV cache saat model membaca konteks panjang. Kuantisasi biasa seperti Q4 memangkasnya jadi sekitar 4 bit per bobot, ukurannya turun ke kisaran 16 GB, tapi kualitasnya ikut turun terasa, apalagi di tugas agent yang butuh ketelitian memanggil tool berkali kali.

Di sinilah pendekatan Bonsai berbeda. Alih alih memangkas model jadi yang sudah ada secara kasar, PrismML melatih ulang representasi bobotnya supaya tiap bobot hanya boleh bernilai minus 1, 0, atau plus 1. Tiga nilai itu asal kata ternary. Dengan satu faktor skala FP16 untuk tiap grup 128 bobot, biaya penyimpanannya sekitar 1,76 bit per bobot menurut kartu model di Hugging Face. Hasilnya file 5,93 GB untuk model yang secara arsitektur tetap 27B.

Basisnya adalah Qwen3.8-27B dari Alibaba, model hybrid attention dengan konteks 262 ribu token. Sekitar 75 persen layernya memakai linear attention, dan itu penting: KV cache hanya tumbuh penuh di sebagian kecil layer, jadi konteks panjang di perangkat lokal tidak langsung meledakkan memori seperti model attention penuh.

## Klaim Benchmark: 75,6 di SWE-bench, Tapi Baca Catatan Kakinya

Angka yang paling banyak dikutip adalah SWE-bench Verified. Menurut data yang diterbitkan PrismML dan dirangkum Tested Intelligence pada November 2026, perbandingannya seperti ini:

| Benchmark | Qwen3.8-27B FP16 | Bonsai 2 | Bonsai 2.5 |
|---|---|---|---|
| SWE-bench Verified | 80,6 | 60,8 | 75,6 |
| Terminal-Bench 2.1 | 70,8 | 52,8 | 60,1 |
| AppWorld | 93,2 | 51,2 | 90,5 |
| DeepSWE v1.1 | 30,1 | 0 | 27,0 |

Dua hal yang perlu digarisbawahi. Pertama, lompatan dari Bonsai 2 ke 2.5 itu besar, terutama di tugas agent seperti AppWorld yang naik dari 51,2 ke 90,5, nyaris menyentuh model aslinya. Rilis 2.5 memang secara eksplisit ditargetkan untuk kerja agent jangka panjang: memanggil tool, mengedit file, menjalankan test, lalu mengulanginya puluhan giliran tanpa berputar putar. Kedua, tidak semuanya naik. LiveCodeBench v6 justru turun tipis dari 83,8 ke 83,0 menurut rangkuman yang sama. Kompresi tetap ada harganya.

Catatan terpentingnya: semua angka di atas adalah angka vendor. Belum ada verifikasi independen saat artikel ini ditulis. Itu bukan berarti angkanya bohong, whitepaper dan bobotnya terbuka untuk dicek siapa pun, tapi perlakukan 75,6 sebagai klaim yang menunggu reproduksi, bukan fakta final. Selisih 5 poin dari 80,6 juga terasa di dunia nyata: kasarnya satu dari dua puluh tugas tambahan akan gagal dibanding model penuhnya.

Soal kecepatan, PrismML melaporkan 204 token per detik di RTX 4090 dan 291 token per detik di H100 dengan bantuan multi-token prediction. Di laptop Apple, panduan komunitas CodeRefer yang terbit akhir November 2026 menyebut sekitar 26 token per detik di M5 Pro dan 44 token per detik di M5 Max. Angka laptop itu yang relevan buat kebanyakan kita: cukup cepat untuk coding agent lokal, tidak secepat API cloud.

## Cara Menjalankannya di Laptop Kamu

Ada tiga varian file dan ini sumber kebingungan paling umum, jadi perhatikan baik baik:

1. **PTQ1_0, 5,93 GB.** Paling kecil dan paling cepat, tapi butuh fork llama.cpp milik PrismML karena memakai tipe tensor khusus.
2. **Q2_0, sekitar 7,6 GB.** Jalan di llama.cpp standar, asal versinya b11556 atau lebih baru.
3. **MLX 2-bit, 8,60 GB.** Untuk Mac, iPhone, dan iPad lewat runtime MLX Apple.

Untuk kebanyakan orang, jalur paling tidak menyakitkan adalah Q2_0 di llama.cpp standar. Langkahnya:

```bash
# 1. Pastikan llama.cpp kamu cukup baru (b11556 atau lebih baru)
llama-cli --version

# 2. Unduh varian Q2_0 dari Hugging Face
hf download prism-ml/Ternary-Bonsai-2.5-27B-GGUF \
  --include "*Q2_0*.gguf" --local-dir ./bonsai

# 3. Jalankan server lokal dengan konteks 16 ribu token dulu
llama-server -m ./bonsai/Ternary-Bonsai-2.5-27B-Q2_0.gguf \
  --ctx-size 16384 --port 8080
```

Nama file persisnya bisa berbeda antar rilis, jadi cek daftar file di halaman modelnya sebelum mengunduh. Setelah server jalan, endpointnya kompatibel dengan format OpenAI, jadi kamu bisa mengarahkannya ke tool yang sudah kamu pakai:

```bash
curl http://localhost:8080/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "bonsai-2.5",
    "messages": [
      {"role": "user", "content": "Jelaskan beda INNER JOIN dan LEFT JOIN dengan satu contoh SQL."}
    ]
  }'
```

Kalau mau input gambar, ada file vision projector terpisah sekitar 0,63 GB yang hanya dimuat saat kamu mengirim gambar. Untuk coding murni, abaikan saja.

## Kesalahan Umum yang Bikin Orang Menyerah di Hari Pertama

**Memuat file PTQ1_0 di llama.cpp standar.** Ini jebakan paling jahat karena tidak ada pesan error. Modelnya termuat, lalu keluarannya sampah, karena loader standar tidak tahu transformasi aktivasi yang diterapkan fork PrismML. Kalau keluaran modelmu ngawur total, ini tersangka pertama. Solusinya pakai fork mereka untuk PTQ1_0, atau sekalian pakai Q2_0.

**Mengira 5,9 GB berarti cukup RAM 8 GB untuk semua hal.** Angka 5,93 GB itu bobot saja. KV cache tumbuh mengikuti panjang konteks. Panduan CodeRefer memperkirakan total pemakaian sekitar 8,4 GB di konteks 4 ribu token dan naik ke sekitar 12,8 GB di konteks penuh 262 ribu, itu pun dengan KV cache 4-bit. Mulai dari konteks 8 ribu sampai 16 ribu token, naikkan pelan pelan sambil memantau memori.

**Menilai model dari satu prompt chat.** Rilis 2.5 dioptimalkan untuk tugas agent beruntun, bukan tanya jawab sekali tembak. Uji yang adil adalah memberinya tugas repo kecil: cari penyebab bug, tulis patch, jalankan test. Di situlah keunggulan AppWorld dan SWE-benchnya seharusnya terasa.

**Mengabaikan versi llama.cpp.** Build lama bisa memuat file Q2_0 lalu menghasilkan keluaran rusak tanpa peringatan. Selalu cek `llama-cli --version` dulu sebelum menyalahkan modelnya.

## Layak Dicoba atau Tunggu Dulu

Menurutku ini salah satu rilis lokal paling menarik di akhir 2026, dengan catatan yang jelas. Kalau kamu punya laptop 16 GB atau GPU 12 GB VRAM dan ingin coding agent yang kodenya tidak pernah meninggalkan mesinmu, entah karena privasi, klien yang sensitif, atau sekadar tidak mau bayar per token, Bonsai 2.5 adalah kandidat terkuat di kelas di bawah 10 GB saat ini. Lisensi Apache 2.0 juga membuatnya aman dipakai untuk kerja komersial.

Kalau mesinmu sudah sanggup menjalankan Qwen3.8-27B versi kuantisasi Q4 dengan nyaman, tidak ada alasan turun kelas hanya demi menghemat disk. Dan kalau kamu butuh kepastian kualitas untuk produksi, tunggu reproduksi benchmark independen dulu, atau uji sendiri di repo kamu sebelum percaya angka vendor.

Langkah praktis hari ini: unduh varian Q2_0, jalankan dengan konteks 16 ribu, lalu beri dia satu tugas perbaikan bug kecil di repo yang testnya sudah hijau. Tiga puluh menit pengujian seperti itu memberi tahu lebih banyak daripada semua tabel benchmark di internet.
