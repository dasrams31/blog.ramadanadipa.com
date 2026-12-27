---
title: Chat AI Streaming Laravel dengan Server-Sent Events
description: Buat fitur chat AI streaming di Laravel dengan Server-Sent Events: token tampil satu per satu, lengkap kode controller, fetch browser, dan jebakan buffering.
cover: /assets/img/covers/chat-ai-streaming-laravel-server-sent-events.jpg
date: 2026-12-27
tags: [Laravel, AI, Server-Sent Events, Streaming, Tutorial]
faq:
  - Apa bedanya Server-Sent Events dan WebSocket untuk chat AI?
  - Server-Sent Events atau SSE hanya mengalir satu arah dari server ke browser lewat HTTP biasa, dan itu sudah cukup untuk menampilkan token jawaban AI. WebSocket dua arah dan lebih cocok untuk chat antar pengguna, game, atau kolaborasi real time, tapi setupnya lebih rumit.
  - Kenapa jawaban AI muncul sekaligus di akhir, bukan streaming?
  - Hampir selalu karena buffering. Data tertahan di PHP, Nginx, atau proxy sebelum sampai ke browser. Panggil flush setelah setiap potongan data, kirim header X-Accel-Buffering no, dan matikan fastcgi_buffering di Nginx bila masih tertahan.
  - Bisakah memakai EventSource bawaan browser untuk chat AI?
  - Bisa, tapi EventSource hanya mendukung request GET dan tidak bisa mengirim body atau header custom. Untuk chat yang butuh POST, token CSRF, dan pesan panjang, lebih praktis memakai fetch dengan ReadableStream seperti contoh di artikel ini.
  - Apakah chat AI streaming lebih mahal daripada jawaban biasa?
  - Tidak. Biaya API AI dihitung dari jumlah token, bukan dari cara token itu dikirim ke browser. Streaming hanya mengubah pengalaman pengguna karena kata pertama muncul jauh lebih cepat.
---

Fitur chat AI yang menunggu jawaban selesai baru menampilkannya akan terasa lambat, walaupun modelnya sebenarnya sudah mulai menjawab sejak detik pertama. Pengguna menatap spinner lima sampai sepuluh detik, lalu seluruh paragraf muncul sekaligus. Bandingkan dengan ChatGPT: kata muncul satu per satu, dan menunggu terasa wajar karena ada kemajuan yang terlihat.

Teknik di baliknya namanya streaming, dan di Laravel cara paling sederhana membuatnya adalah Server-Sent Events, disingkat SSE. Tidak perlu WebSocket, tidak perlu server tambahan. Artikel ini menunjukkan endpoint Laravel yang meneruskan token dari API AI ke browser begitu token itu tiba, lengkap dengan kode frontend untuk membacanya.

## Cara Kerja SSE untuk Chat AI

SSE adalah koneksi HTTP biasa yang tidak langsung ditutup server. Server mengirim potongan data kecil berkali-kali dalam satu response, dengan format teks sederhana: setiap event diawali `data:` dan diakhiri baris kosong.

```text
data: {"delta":"Halo"}

data: {"delta":", apa kabar?"}

data: {"done":true}

```

Alurnya untuk chat AI ada tiga langkah. Browser mengirim pesan pengguna ke endpoint Laravel. Laravel memanggil API AI dengan mode streaming, sehingga jawaban datang sebagai potongan token, bukan satu response utuh. Setiap potongan langsung diteruskan Laravel ke browser sebagai event SSE, dan JavaScript menempelkannya ke gelembung chat.

Satu keputusan penting di awal: saya tidak memakai `EventSource`, API bawaan browser untuk SSE. Alasannya, `EventSource` hanya bisa GET dan tidak bisa mengirim body atau header. Chat butuh POST untuk pesan dan token CSRF, jadi frontend akan memakai `fetch` dengan `ReadableStream`, yang bisa membaca response sedikit demi sedikit. Format datanya tetap SSE, hanya cara membacanya yang manual.

## Langkah 1: Install Client API AI

Contoh ini memakai package `openai-php/client` karena API streamingnya rapi. Prinsipnya sama untuk penyedia lain yang mendukung streaming.

```bash
composer require openai-php/client
```

Simpan API key di `.env`, jangan pernah di kode frontend:

```dotenv
OPENAI_API_KEY=sk-isi-dengan-key-kamu
```

Lalu daftarkan di `config/services.php`:

```php
'openai' => [
    'key' => env('OPENAI_API_KEY'),
],
```

## Langkah 2: Buat Endpoint Streaming

Daftarkan route POST dengan middleware `auth` dan `throttle`. Dua hal ini bukan hiasan: endpoint ini membakar kuota API berbayar setiap kali dipanggil, jadi hanya pengguna login yang boleh memakainya, dan jumlah request per menit dibatasi.

```php
// routes/web.php
use App\Http\Controllers\ChatStreamController;

Route::post('/chat/stream', ChatStreamController::class)
    ->middleware(['auth', 'throttle:20,1']);
```

Controllernya memakai `response()->stream()` dari Laravel. Callback di dalamnya berjalan sambil response dikirim, dan setiap `echo` yang diikuti `flush()` langsung meluncur ke browser.

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;
use Illuminate\Support\Facades\Log;
use OpenAI;
use Symfony\Component\HttpFoundation\StreamedResponse;
use Throwable;

class ChatStreamController extends Controller
{
    public function __invoke(Request $request): StreamedResponse
    {
        $validated = $request->validate([
            'message' => ['required', 'string', 'max:2000'],
        ]);

        $message = $validated['message'];

        return response()->stream(function () use ($message) {
            $send = function (array $payload): void {
                echo 'data: ' . json_encode($payload, JSON_UNESCAPED_UNICODE) . "\n\n";

                if (ob_get_level() > 0) {
                    ob_flush();
                }

                flush();
            };

            try {
                $client = OpenAI::client(config('services.openai.key'));

                $stream = $client->chat()->createStreamed([
                    'model' => 'gpt-4o-mini',
                    'messages' => [
                        ['role' => 'system', 'content' => 'Jawab singkat dan jelas dalam Bahasa Indonesia.'],
                        ['role' => 'user', 'content' => $message],
                    ],
                ]);

                foreach ($stream as $chunk) {
                    if (connection_aborted()) {
                        break;
                    }

                    $delta = $chunk->choices[0]->delta->content ?? '';

                    if ($delta !== '') {
                        $send(['delta' => $delta]);
                    }
                }

                $send(['done' => true]);
            } catch (Throwable $e) {
                Log::error('Chat stream gagal', ['error' => $e->getMessage()]);

                $send(['error' => 'Maaf, layanan AI sedang bermasalah. Coba lagi sebentar.']);
            }
        }, 200, [
            'Content-Type' => 'text/event-stream',
            'Cache-Control' => 'no-cache',
            'Connection' => 'keep-alive',
            'X-Accel-Buffering' => 'no',
        ]);
    }
}
```

Ada beberapa detail yang menentukan berhasil atau tidaknya streaming ini. Header `Content-Type: text/event-stream` memberi tahu browser dan proxy bahwa ini aliran event, bukan halaman biasa. Header `X-Accel-Buffering: no` menyuruh Nginx meneruskan data seketika, bukan menahannya di buffer. Pasangan `ob_flush()` dan `flush()` mendorong data keluar dari PHP saat itu juga.

Perhatikan juga `connection_aborted()`. Kalau pengguna menutup tab di tengah jawaban, loop berhenti dan kamu tidak membayar token yang tidak akan pernah dibaca siapa pun. Terakhir, setiap potongan dikirim sebagai JSON, bukan teks mentah. Token AI sering mengandung baris baru, dan baris baru di tengah event akan merusak format SSE. `json_encode` mengurus pelarian karakter itu untukmu.

## Langkah 3: Baca Stream di Browser

Di sisi frontend, `fetch` mengembalikan `response.body` berupa `ReadableStream`. Kita baca potongan demi potongan dengan reader, lalu pisahkan event berdasarkan baris kosong ganda.

```javascript
async function kirimPesan(pesan, elemen) {
    const response = await fetch('/chat/stream', {
        method: 'POST',
        headers: {
            'Content-Type': 'application/json',
            'Accept': 'text/event-stream',
            'X-CSRF-TOKEN': document.querySelector('meta[name="csrf-token"]').content,
        },
        body: JSON.stringify({ message: pesan }),
    });

    if (!response.ok || !response.body) {
        throw new Error('Gagal menghubungi server.');
    }

    const reader = response.body.getReader();
    const decoder = new TextDecoder();
    let buffer = '';

    while (true) {
        const { value, done } = await reader.read();

        if (done) {
            break;
        }

        buffer += decoder.decode(value, { stream: true });

        const events = buffer.split('\n\n');
        buffer = events.pop() ?? '';

        for (const event of events) {
            const line = event.split('\n').find((l) => l.startsWith('data:'));

            if (!line) {
                continue;
            }

            const payload = JSON.parse(line.slice(5).trim());

            if (payload.delta) {
                elemen.textContent += payload.delta;
            }

            if (payload.error) {
                elemen.textContent = payload.error;
            }
        }
    }
}
```

Bagian yang paling sering bikin bingung adalah variabel `buffer`. Potongan data dari jaringan tidak sejajar dengan batas event: satu potongan bisa berisi setengah event, atau tiga event sekaligus. Karena itu teks yang masuk ditampung dulu, hanya event yang sudah lengkap (diakhiri baris kosong ganda) yang diproses, dan sisanya disimpan untuk putaran berikutnya. Melewatkan buffer ini adalah sumber bug klasik berupa error `JSON.parse` yang muncul acak.

Jangan lupa meta tag CSRF di layout Blade kamu, karena kode di atas membacanya:

```html
<meta name="csrf-token" content="{{ csrf_token() }}">
```

## Jebakan Buffering di Nginx dan PHP-FPM

Kalau kode sudah benar tapi jawaban tetap muncul sekaligus di akhir, tersangka utamanya buffering di lapisan server. Header `X-Accel-Buffering: no` biasanya cukup untuk Nginx. Kalau masih tertahan, matikan buffering FastCGI untuk lokasi PHP kamu:

```nginx
location ~ \.php$ {
    fastcgi_pass unix:/run/php/php8.3-fpm.sock;
    fastcgi_buffering off;
    fastcgi_read_timeout 300s;
    include fastcgi_params;
    fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
}
```

Sesuaikan path socket dengan versi PHP di server kamu. `fastcgi_read_timeout` yang lebih panjang juga penting, karena jawaban AI yang panjang bisa melewati batas bawaan 60 detik dan koneksi diputus di tengah kalimat.

Satu hal yang perlu disadari soal skala: selama streaming berjalan, satu worker PHP-FPM terpakai penuh untuk satu pengguna. Untuk aplikasi kecil sampai menengah ini tidak masalah. Tapi kalau ratusan pengguna chat bersamaan, worker akan habis dan halaman lain ikut antre. Di titik itu pertimbangkan Laravel Octane, atau pisahkan layanan streaming ke proses tersendiri. Untuk kebanyakan aplikasi, SSE di PHP-FPM biasa sudah lebih dari cukup.

## Kesalahan Umum Pemula

- **Lupa `flush()` setelah `echo`.** Tanpa itu, PHP menahan data di buffer dan browser menerima semuanya sekaligus di akhir. Streaming terlihat tidak bekerja padahal kodenya sudah benar.
- **Memakai `EventSource` lalu bingung cara mengirim pesan.** `EventSource` hanya GET tanpa body. Untuk chat, pakai `fetch` dan `ReadableStream` seperti contoh di atas.
- **Mengirim teks mentah sebagai event.** Token berisi baris baru akan memecah format SSE. Selalu bungkus potongan dalam JSON.
- **Tidak memeriksa `connection_aborted()`.** Pengguna menutup tab, server tetap memanggil API sampai selesai, dan kamu tetap membayar tokennya.
- **Endpoint tanpa auth dan rate limit.** Ini undangan terbuka untuk menghabiskan kuota API kamu. Pasang `auth`, `throttle`, dan batas panjang pesan sejak hari pertama.
- **Menyimpan riwayat chat ke database setiap token.** Itu puluhan query per jawaban. Tampung jawaban lengkap di memori, simpan sekali setelah event `done` diterima.
- **API key ditaruh di JavaScript.** Siapa pun bisa melihatnya lewat DevTools. Key selalu di server, browser hanya bicara dengan endpoint Laravel kamu.

## Langkah Praktis yang Bisa Langsung Dicoba

Urutan mencobanya begini. Install `openai-php/client`, isi `OPENAI_API_KEY` di `.env`, buat controller dan route seperti di atas, lalu tambahkan fungsi `kirimPesan` di halaman chat kamu dengan satu elemen kosong sebagai tempat jawaban menempel. Kirim pesan yang jawabannya agak panjang, misalnya minta penjelasan tiga paragraf, supaya efek streamingnya terlihat jelas.

Uji tiga hal sebelum menganggapnya selesai. Pertama, kata pertama harus muncul dalam waktu sekitar satu detik, bukan menunggu jawaban utuh. Kedua, tutup tab di tengah jawaban dan pastikan tidak ada error beruntun di log Laravel. Ketiga, coba di server production, bukan hanya di lokal, karena buffering Nginx dan proxy hanya muncul di sana. Kalau di lokal mulus tapi di production muncul sekaligus, kamu sudah tahu harus memeriksa header dan konfigurasi buffering, bukan mengutak-atik kode chatnya lagi.
