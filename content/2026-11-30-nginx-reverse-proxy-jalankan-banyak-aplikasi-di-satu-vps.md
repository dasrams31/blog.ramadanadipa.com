---
title: Nginx Reverse Proxy: Banyak Aplikasi di Satu VPS
description: Satu VPS bisa menjalankan banyak aplikasi sekaligus. Pelajari cara setting Nginx reverse proxy di Ubuntu: subdomain, port, dan HTTPS dengan contoh config lengkap.
cover: /assets/img/covers/nginx-reverse-proxy-jalankan-banyak-aplikasi-di-satu-vps.jpg
date: 2026-11-30
tags: [nginx, reverse-proxy, vps, ubuntu, devops]
faq:
  - Apa itu reverse proxy di Nginx dan kenapa dibutuhkan?
  - Reverse proxy adalah lapisan Nginx yang menerima request dari internet lalu meneruskannya ke aplikasi yang berjalan di port lokal. Tanpa reverse proxy, setiap aplikasi butuh port sendiri yang dibuka ke publik. Dengan reverse proxy, satu VPS bisa melayani banyak aplikasi lewat domain dan subdomain yang berbeda di port 80 dan 443.
  - Bagaimana cara menjalankan Laravel dan Next.js di satu VPS yang sama?
  - Jalankan Laravel di port 8000 dan Next.js di port 3000, lalu buat dua server block Nginx: satu untuk domain Laravel dengan proxy_pass ke 127.0.0.1:8000, satu untuk domain Next.js dengan proxy_pass ke 127.0.0.1:3000. Kedua aplikasi tetap jalan bersamaan tanpa bentrok.
  - Kenapa Nginx reverse proxy menampilkan error 502 Bad Gateway?
  - Error 502 artinya Nginx tidak bisa terhubung ke aplikasi di belakangnya. Penyebab paling umum adalah aplikasi belum jalan, port di proxy_pass salah, atau aplikasi hanya listen di IPv6. Periksa status aplikasi dengan systemctl status dan pastikan port-nya merespons dengan curl dari dalam VPS.
  - Apakah reverse proxy membuat aplikasi lebih lambat?
  - Overhead-nya sangat kecil, biasanya di bawah satu milidetik untuk request lokal. Justru reverse proxy bisa mempercepat lewat caching dan kompresi gzip. Yang membuat lambat biasanya aplikasi di belakangnya atau koneksi internet, bukan Nginx.
---

Dulu aku pikir satu VPS cuma bisa menjalankan satu website. Blog di satu VPS, toko di VPS lain, setiap project baru berarti sewa server baru. Padahal satu VPS kecil sanggup menjalankan lima sampai sepuluh aplikasi sekaligus, asal tiap aplikasi punya pintu masuknya sendiri. Pintu masuk itu namanya reverse proxy, dan Nginx adalah alat paling umum untuk membuatnya.

Artikel ini menjelaskan cara kerja Nginx reverse proxy dari nol: konsepnya, contoh konfigurasi nyata untuk Laravel dan Next.js, HTTPS dengan Let's Encrypt, sampai kesalahan yang paling sering bikin pemula terjebak di error 502. Semua contoh di sini kupakai sendiri di server yang menjalankan blog ini.

## Apa itu reverse proxy

Reverse proxy adalah perantara yang berdiri di depan aplikasi. Internet tidak pernah berbicara langsung dengan Laravel atau Next.js kamu. Semua request masuk ke Nginx dulu di port 80 atau 443, lalu Nginx meneruskannya ke aplikasi yang berjalan di port lokal, misalnya 8000 atau 3000. Respons aplikasi dikembalikan lewat Nginx ke pengunjung.

Bayangkan sebuah gedung dengan satu pintu utama dan satu resepsionis. Tamu yang datang ke alamat blog.ramadanadipa.com diarahkan ke lantai blog, tamu yang datang ke toko.ramadanadipa.com diarahkan ke lantai toko. Tamu tidak perlu tahu nomor kamar di dalam gedung, mereka cukup tahu nama gedungnya. Nginx adalah resepsionis itu, nama domain adalah nama tamunya, dan port lokal adalah nomor kamarnya.

## Persiapan: aplikasi jalan dulu di port lokal

Sebelum menyentuh Nginx, pastikan setiap aplikasi sudah jalan di port-nya sendiri dan bisa diakses dari dalam VPS. Ini fondasi yang sering dilewati pemula. Kalau aplikasi belum merespons di localhost, tidak ada konfigurasi Nginx yang bisa memperbaikinya.

Contoh skenario yang kupakai di artikel ini: aplikasi Laravel berjalan di port 8000 dan aplikasi Next.js berjalan di port 3000 lewat PM2. Cek keduanya dari dalam VPS:

```bash
curl -I http://127.0.0.1:8000
curl -I http://127.0.0.1:3000
```

Kedua perintah itu harus mengembalikan status HTTP 200 atau 302. Kalau `curl` gagal dengan `Connection refused`, aplikasi belum jalan. Perbaiki dulu di sisi aplikasi sebelum lanjut ke Nginx.

Pastikan juga Nginx sudah terpasang. Kalau belum:

```bash
sudo apt update
sudo apt install nginx
sudo systemctl enable nginx
sudo systemctl start nginx
```

## Server block pertama: Laravel di domain utama

Konfigurasi Nginx disimpan di `/etc/nginx/sites-available/`, lalu diaktifkan dengan symlink ke `/etc/nginx/sites-enabled/`. Buat satu file untuk satu domain. Ini jauh lebih rapi daripada menumpuk semua domain dalam satu file besar.

Buat file untuk Laravel di domain `app.ramadanadipa.com`:

```bash
sudo nano /etc/nginx/sites-available/app.ramadanadipa.com
```

Isi dengan konfigurasi berikut:

```nginx
server {
    listen 80;
    server_name app.ramadanadipa.com;

    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

Empat baris `proxy_set_header` itu penting dan sering dihapus pemula karena terlihat tidak perlu. `Host` memberi tahu aplikasi nama domain yang diminta pengunjung, supaya Laravel bisa membuat URL yang benar. `X-Real-IP` dan `X-Forwarded-For` memberi tahu aplikasi alamat IP asli pengunjung, bukan IP Nginx. Tanpa dua header ini, log Laravel akan mencatat semua pengunjung sebagai `127.0.0.1`, dan fitur pembatasan percobaan login berdasarkan IP jadi tidak berguna.

Aktifkan konfigurasi dan uji sintaksnya:

```bash
sudo ln -s /etc/nginx/sites-available/app.ramadanadipa.com /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

Perintah `nginx -t` memeriksa sintaks tanpa mengubah apa pun. Kalau hasilnya `syntax is ok`, barulah reload. Jangan pernah reload Nginx tanpa tes sintaks dulu, karena satu kesalahan ketik bisa mematikan semua website di VPS.

## Server block kedua: Next.js di subdomain

Sekarang tambahkan aplikasi kedua. Next.js berjalan di port 3000 dan dilayani lewat subdomain `toko.ramadanadipa.com`:

```bash
sudo nano /etc/nginx/sites-available/toko.ramadanadipa.com
```

```nginx
server {
    listen 80;
    server_name toko.ramadanadipa.com;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

Tiga baris tambahan di atas, `proxy_http_version 1.1`, `Upgrade`, dan `Connection`, diperlukan untuk WebSocket. Next.js memakai WebSocket untuk hot reload di mode development dan untuk beberapa fitur realtime. Tanpa header ini, koneksi WebSocket akan gagal dan halaman Next.js bisa terasa aneh, misalnya data realtime tidak pernah diperbarui.

Aktifkan seperti sebelumnya:

```bash
sudo ln -s /etc/nginx/sites-available/toko.ramadanadipa.com /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

Sekarang dua aplikasi jalan berdampingan. Tambah aplikasi ketiga, keempat, dan kelima dengan pola yang sama: satu file server block, satu port lokal, satu nama domain. Polanya selalu sama, jadi menambah aplikasi baru cuma butuh lima menit.

## Satu domain, dua aplikasi: proxy berdasarkan path

Kadang kamu tidak punya banyak subdomain. Misalnya kamu mau `domain.com` melayani landing page statis, tapi `domain.com/api` melayani API Laravel. Ini bisa dilakukan dengan dua `location` dalam satu server block:

```nginx
server {
    listen 80;
    server_name domain.com;

    location /api/ {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

Perhatikan garis miring di akhir `location /api/` dan ketiadaannya di `proxy_pass`. Kombinasi ini meneruskan request `/api/users` ke `http://127.0.0.1:8000/api/users`, lengkap dengan prefix `/api/`. Kalau kamu menulis `proxy_pass http://127.0.0.1:8000/;` dengan garis miring di akhir, prefix `/api/` akan dipotong dan request sampai sebagai `/users`. Aturannya: garis miring di akhir `proxy_pass` berarti ganti prefix location dengan bagian path di `proxy_pass`, tanpa garis miring berarti teruskan path apa adanya.

## HTTPS gratis untuk semua domain

Reverse proxy di port 80 saja belum cukup untuk production. Semua domain harus HTTPS. Untungnya Certbot bisa mengurus ini otomatis untuk setiap server block yang kamu buat:

```bash
sudo apt install certbot python3-certbot-nginx
sudo certbot --nginx -d app.ramadanadipa.com -d toko.ramadanadipa.com
```

Certbot akan mengubah file server block kamu: menambahkan `listen 443 ssl`, sertifikat, dan redirect otomatis dari HTTP ke HTTPS. Setelah itu, semua request HTTP dialihkan ke HTTPS tanpa kamu menulis satu baris pun. Perpanjangan sertifikat juga otomatis lewat cron yang dipasang Certbot. Verifikasi dengan perintah berikut:

```bash
sudo certbot renew --dry-run
```

Kalau dry run berhasil, sertifikatmu akan diperpanjang sendiri sebelum kedaluwarsa. Satu hal yang perlu diingat: setiap kali menambah domain baru, jalankan Certbot lagi untuk domain itu. Sertifikat lama tidak otomatis mencakup domain baru.

## Kenapa error 502 Bad Gateway muncul

Error 502 adalah teman paling sering pemula Nginx. Artinya Nginx sehat, tapi aplikasi di belakangnya tidak bisa dihubungi. Jangan menyalahkan Nginx dulu, periksa aplikasi di belakangnya.

Penyebab pertama dan paling umum: aplikasi mati atau belum start. Cek dengan `curl` dari dalam VPS seperti di awal artikel. Kalau `curl` ke port lokal gagal, masalahnya di aplikasi, bukan di Nginx. Periksa log aplikasi, misalnya `pm2 logs` untuk Next.js atau `journalctl -u nama-service` untuk service systemd.

Penyebab kedua: port di `proxy_pass` salah. Aplikasi pindah port setelah restart, misalnya PM2 menjalankan Next.js di port 3001 karena port 3000 sudah dipakai proses lama yang belum mati. Samakan angka port di konfigurasi aplikasi dan di server block Nginx.

Penyebab ketiga: aplikasi hanya listen di IPv6. Beberapa framework secara default listen di `::1` bukan `127.0.0.1`. Kalau `curl http://127.0.0.1:3000` gagal tapi `curl http://[::1]:3000` berhasil, itulah masalahnya. Perbaiki dengan memaksa aplikasi listen di `0.0.0.0` atau `127.0.0.1` secara eksplisit di konfigurasi aplikasi.

Untuk melihat pesan error Nginx yang sebenarnya, baca error log:

```bash
sudo tail -f /var/log/nginx/error.log
```

Baris log akan menulis dengan jelas, misalnya `connect() failed (111: Connection refused) while connecting to upstream`, yang artinya aplikasi tidak jalan di port itu. Biasakan membaca log ini sebelum mengubah konfigurasi secara acak.

## Kesalahan umum pemula dan cara menghindarinya

Kesalahan pertama: menaruh semua domain dalam satu file server block raksasa. Saat satu domain bermasalah, kamu harus membaca ratusan baris untuk menemukan letaknya. Satu file per domain membuat debugging dan penghapusan domain jauh lebih mudah. Hapus domain berarti hapus symlink-nya dan reload, selesai.

Kesalahan kedua: lupa `proxy_set_header Host`. Tanpa header ini, aplikasi menerima `Host: 127.0.0.1:8000` dan membuat URL internal yang salah. Laravel akan membuat link yang mengarah ke `127.0.0.1:8000` dan pengguna akan melihat link rusak. Selalu sertakan keempat header standar di setiap location proxy.

Kesalahan ketiga: mengedit file di `sites-enabled` langsung. File di folder itu seharusnya symlink, bukan file asli. Edit selalu di `sites-available`, lalu reload.

Kesalahan keempat: reload tanpa `nginx -t`. Satu kurung kurawal yang hilang bisa membuat Nginx gagal reload dan semua website mati. Tes sintaks dulu, reload kemudian. Jadikan ini kebiasaan yang tidak bisa ditawar.

## Langkah praktis yang bisa langsung dicoba hari ini

Pertama, jalankan dua aplikasi sederhana di port berbeda, misalnya dua aplikasi Node kecil di port 3000 dan 3001, atau satu Laravel dan satu halaman statis. Kedua, buat dua server block dengan dua nama domain atau subdomain yang mengarah ke IP VPS yang sama. Ketiga, uji keduanya dari browser dan pastikan masing-masing menampilkan aplikasi yang benar. Keempat, pasang HTTPS dengan Certbot untuk kedua domain. Kelima, sengaja matikan satu aplikasi dan lihat error 502 muncul, lalu baca `/var/log/nginx/error.log` untuk melihat pesan sebenarnya. Latihan kecil ini akan membuatmu paham cara kerja reverse proxy lebih cepat daripada membaca sepuluh artikel teori.

Setelah pola ini dikuasai, satu VPS bisa menampung blog, toko, API, dan project eksperimen sekaligus. Biaya server tidak bertambah, tapi kapasitasmu bertambah. Itulah kenapa reverse proxy adalah salah satu keterampilan DevOps pertama yang wajib dikuasai developer yang mengelola server sendiri.
