---
title: Laravel Sanctum: Autentikasi API Token untuk SPA
description: Panduan Laravel Sanctum untuk autentikasi API token SPA dan mobile: install, login, abilities, logout, plus kesalahan pemula yang wajib dihindari.
cover: /assets/img/covers/laravel-sanctum-autentikasi-api-token-spa-mobile.jpg
date: 2026-12-18
tags: [Laravel, Laravel Sanctum, REST API, Autentikasi, PHP]
faq:
  - Apa bedanya Laravel Sanctum dan Laravel Passport?
  - Sanctum cocok untuk SPA, aplikasi mobile, dan API token sederhana milik aplikasi sendiri. Passport adalah server OAuth2 penuh, dipakai kalau kamu perlu login pihak ketiga seperti "Login dengan aplikasi kami" untuk aplikasi lain. Untuk kebanyakan project, Sanctum sudah cukup dan jauh lebih ringan.
  - Di mana token Sanctum disimpan di database?
  - Di tabel personal_access_tokens. Yang disimpan adalah hash SHA-256 dari token, bukan token aslinya. Token asli hanya ditampilkan sekali saat dibuat, jadi kalau hilang, user harus login ulang untuk membuat token baru.
  - Kenapa request API saya selalu 401 Unauthorized padahal sudah login?
  - Penyebab paling umum ada tiga: header Authorization tidak terkirim atau formatnya salah, route belum memakai middleware auth:sanctum, atau untuk mode SPA cookie, domain frontend belum masuk SANCTUM_STATEFUL_DOMAINS. Cek ketiganya berurutan, biasanya salah satu adalah biangnya.
  - Bagaimana cara membuat token Sanctum kedaluwarsa otomatis?
  - Atur nilai expiration di config/sanctum.php dalam satuan menit, misalnya 43200 untuk 30 hari. Kamu juga bisa memberi tanggal kedaluwarsa per token saat memanggil createToken dengan parameter ketiga.
---

Hampir semua project Laravel yang saya kerjakan belakangan ini punya pola yang sama: backend Laravel, frontend React atau aplikasi mobile, dan pertanyaan pertama yang selalu muncul adalah "loginnya pakai apa?". Jawaban default saya sekarang hampir selalu Laravel Sanctum. Ringan, resmi dari tim Laravel, dan tidak memaksa kamu memahami OAuth2 hanya untuk membuat tombol login.

Artikel ini membahas Sanctum dari sisi praktis: cara install di Laravel 11 dan 12, membuat endpoint login yang mengeluarkan token, melindungi route, membatasi hak token dengan abilities, sampai logout yang benar. Di akhir ada daftar kesalahan pemula yang paling sering saya temui saat code review.

## Sanctum Itu Apa, dan Kapan Dipakai

Sanctum adalah paket autentikasi resmi Laravel untuk dua kebutuhan. Pertama, autentikasi API berbasis token untuk aplikasi mobile dan client pihak ketiga yang kamu kendalikan sendiri. Kedua, autentikasi SPA berbasis cookie session untuk frontend yang satu domain atau subdomain dengan backend, misalnya React di app.domainkamu.com dan API di api.domainkamu.com.

Yang membuat Sanctum enak adalah kesederhanaannya. Token yang dikeluarkan berbentuk string acak, di database hanya disimpan hash-nya, dan kamu bisa mencabut token kapan saja dengan menghapus barisnya. Tidak ada refresh token, tidak ada grant type, tidak ada konfigurasi client secret yang bikin pusing.

Kapan Sanctum tidak cukup? Kalau kamu membangun platform yang mengizinkan aplikasi pihak ketiga login atas nama user kamu, seperti "Login dengan GitHub", itu wilayah OAuth2 dan Laravel Passport. Di luar skenario itu, Sanctum hampir selalu pilihan yang benar.

## Install Sanctum di Laravel 11 dan 12

Di Laravel versi baru, Sanctum tidak lagi terpasang otomatis. Cara resminya sekarang satu perintah:

```bash
php artisan install:api
```

Perintah ini memasang paket Sanctum, menerbitkan file routes/api.php, dan menjalankan migrasi tabel personal_access_tokens. Setelah selesai, pastikan model User memakai trait HasApiTokens:

```php
<?php

namespace App\Models;

use Illuminate\Foundation\Auth\User as Authenticatable;
use Laravel\Sanctum\HasApiTokens;

class User extends Authenticatable
{
    use HasApiTokens;

    protected $fillable = [
        'name',
        'email',
        'password',
    ];

    protected $hidden = [
        'password',
        'remember_token',
    ];
}
```

Trait ini memberi method createToken() dan relasi tokens() pada model User. Tanpa trait ini, semua contoh di bawah akan error.

## Membuat Endpoint Login yang Mengeluarkan Token

Alur login berbasis token itu sederhana. Client mengirim email dan password, server memverifikasi, lalu mengembalikan token. Token inilah yang dikirim client pada request berikutnya.

```php
<?php

namespace App\Http\Controllers\Api;

use App\Http\Controllers\Controller;
use App\Models\User;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Hash;
use Illuminate\Validation\ValidationException;

class AuthController extends Controller
{
    public function login(Request $request)
    {
        $request->validate([
            'email' => ['required', 'email'],
            'password' => ['required'],
            'device_name' => ['required', 'string'],
        ]);

        $user = User::where('email', $request->email)->first();

        if (! $user || ! Hash::check($request->password, $user->password)) {
            throw ValidationException::withMessages([
                'email' => ['Email atau password salah.'],
            ]);
        }

        $token = $user->createToken($request->device_name)->plainTextToken;

        return response()->json([
            'token' => $token,
            'user' => $user,
        ]);
    }
}
```

Ada dua detail penting di sini. Pertama, field device_name. Ini nama bebas dari client, misalnya "iPhone Rama" atau "Chrome Windows". Nama ini sangat membantu saat user ingin melihat daftar perangkat yang login dan mencabut salah satunya. Kedua, plainTextToken hanya bisa diakses sekali saat token dibuat. Setelah response ini terkirim, server tidak bisa menampilkan token yang sama lagi karena yang disimpan hanya hash-nya.

Daftarkan route-nya di routes/api.php:

```php
<?php

use App\Http\Controllers\Api\AuthController;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Route;

Route::post('/login', [AuthController::class, 'login']);

Route::middleware('auth:sanctum')->group(function () {
    Route::get('/user', function (Request $request) {
        return $request->user();
    });

    Route::post('/logout', [AuthController::class, 'logout']);
});
```

Semua route di dalam grup auth:sanctum sekarang wajib membawa token. Client mengirimnya lewat header Authorization dengan format Bearer:

```bash
curl -H "Authorization: Bearer 1|abc123tokenkamu" \
     -H "Accept: application/json" \
     https://api.domainkamu.com/api/user
```

Header Accept: application/json jangan sampai lupa. Tanpa header itu, Laravel menganggap request datang dari browser dan akan mencoba redirect ke halaman login saat token tidak valid, bukan mengembalikan JSON 401. Ini sumber kebingungan klasik saat testing pakai Postman.

## Abilities: Batasi Hak Setiap Token

Token yang dibuat tanpa batasan bisa melakukan apa pun atas nama user. Untuk aplikasi mobile milik sendiri mungkin tidak masalah, tapi begitu kamu mengeluarkan token untuk keperluan khusus, misalnya token read only untuk integrasi laporan, abilities jadi wajib.

```php
// Token hanya boleh membaca data
$token = $user->createToken('laporan', ['data:read'])->plainTextToken;

// Di controller, cek sebelum melakukan aksi sensitif
public function destroy(Request $request, $id)
{
    if (! $request->user()->tokenCan('data:delete')) {
        return response()->json(['message' => 'Token tidak punya izin ini.'], 403);
    }

    // lanjutkan proses hapus
}
```

Kamu juga bisa memasang middleware abilities langsung di route, misalnya abilities:data:read, supaya pengecekan tidak berserakan di controller. Prinsipnya sama seperti izin di dunia nyata: beri hak seminimal mungkin yang dibutuhkan.

## Logout dan Mencabut Token

Logout pada autentikasi token artinya menghapus token yang sedang dipakai, bukan menghapus semua token user. Kalau user login di HP dan laptop, logout di HP tidak boleh mengeluarkan laptopnya.

```php
public function logout(Request $request)
{
    $request->user()->currentAccessToken()->delete();

    return response()->json(['message' => 'Berhasil logout.']);
}
```

Untuk fitur "logout dari semua perangkat", misalnya setelah ganti password, hapus semua token sekaligus dengan $user->tokens()->delete(). Dua-duanya sah, yang penting kamu sadar sedang memakai yang mana.

## Mode SPA: Cookie, Bukan Token di localStorage

Kalau frontend kamu adalah SPA yang satu domain dengan backend, Sanctum punya mode yang lebih aman daripada menyimpan token di localStorage: autentikasi berbasis cookie session, persis seperti login web biasa, lengkap dengan perlindungan CSRF.

Aktifkan di bootstrap/app.php:

```php
->withMiddleware(function (Middleware $middleware) {
    $middleware->statefulApi();
})
```

Lalu daftarkan domain frontend di file .env:

```bash
SANCTUM_STATEFUL_DOMAINS=app.domainkamu.com
SESSION_DOMAIN=.domainkamu.com
```

Di sisi frontend, sebelum login, panggil dulu endpoint CSRF cookie, baru kirim request login dengan kredensial cookie aktif:

```js
import axios from 'axios';

axios.defaults.withCredentials = true;
axios.defaults.withXSRFToken = true;

await axios.get('https://api.domainkamu.com/sanctum/csrf-cookie');
await axios.post('https://api.domainkamu.com/login', {
    email: 'rama@contoh.com',
    password: 'passwordkamu',
});

const { data } = await axios.get('https://api.domainkamu.com/api/user');
```

Dengan mode ini tidak ada token yang bisa dicuri lewat JavaScript, karena cookie session ditandai httpOnly. Untuk SPA, ini pilihan yang saya rekomendasikan. Token Bearer simpan untuk aplikasi mobile dan integrasi server ke server.

## Kesalahan Umum Pemula

Pertama, menyimpan token di localStorage untuk SPA. Token di localStorage bisa dibaca script apa pun yang jalan di halaman, jadi satu celah XSS berarti akun user diambil alih. Pakai mode cookie untuk SPA, dan untuk mobile simpan token di secure storage bawaan platform, bukan SharedPreferences polos.

Kedua, token tidak pernah kedaluwarsa. Secara default Sanctum memang tidak memberi batas waktu. Untuk aplikasi publik, atur expiration di config/sanctum.php, misalnya 43200 menit untuk 30 hari, supaya token yang bocor tidak berlaku selamanya.

Ketiga, membuat token baru setiap login tanpa menghapus yang lama. Tabel personal_access_tokens akan membengkak dan user punya puluhan token aktif yang tidak dia sadari. Biasakan menghapus token dengan device_name yang sama sebelum membuat yang baru, atau beri masa kedaluwarsa yang wajar.

Keempat, lupa rate limiting pada endpoint login. Endpoint login tanpa batas percobaan adalah undangan untuk brute force. Pasang middleware throttle, misalnya throttle:5,1, pada route login.

Kelima, mengembalikan seluruh model User tanpa menyembunyikan field sensitif. Pastikan password dan remember_token ada di properti $hidden, atau lebih baik lagi, bungkus response dengan API Resource supaya kamu mengendalikan persis field apa saja yang keluar.

## Langkah Praktis yang Bisa Langsung Dicoba

Buat project Laravel baru atau pakai project latihan yang sudah ada, lalu jalankan urutan ini. Satu, php artisan install:api dan tambahkan trait HasApiTokens. Dua, buat AuthController dengan method login dan logout seperti contoh di atas. Tiga, daftarkan route dan uji pakai curl: login untuk dapat token, panggil /api/user dengan token, lalu panggil lagi tanpa token dan pastikan dapat 401. Empat, coba logout lalu pakai token yang sama, harusnya sekarang ditolak. Lima, tambahkan abilities data:read pada token dan buktikan tokenCan mengembalikan false untuk aksi lain.

Kalau kelima langkah itu sudah kamu jalankan sendiri, kamu sudah memahami 90 persen Sanctum yang dipakai di production. Sisanya tinggal detail konfigurasi sesuai kebutuhan project.
