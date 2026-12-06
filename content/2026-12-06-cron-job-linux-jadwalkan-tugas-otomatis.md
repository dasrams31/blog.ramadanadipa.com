---
title: Cron Job di Linux: Jadwalkan Tugas Otomatis Tiap Hari
description: Panduan cron job di Linux untuk pemula: format crontab, contoh backup database dan Laravel scheduler, plus kesalahan umum yang bikin cron tidak jalan.
cover: /assets/img/covers/cron-job-linux-jadwalkan-tugas-otomatis.jpg
date: 2026-12-06
tags: [Linux, Cron Job, VPS, DevOps]
faq:
  - Apa itu cron job di Linux?
  - Cron job adalah tugas yang dijadwalkan dan dijalankan otomatis oleh daemon cron pada waktu tertentu, misalnya backup database tiap jam 2 pagi.
  - Bagaimana cara melihat daftar cron job yang aktif?
  - Jalankan perintah crontab -l untuk user saat ini, atau sudo crontab -l untuk user root. Perintah ini menampilkan semua jadwal yang terdaftar.
  - Kenapa cron job saya tidak jalan?
  - Penyebab paling umum adalah path relatif, variabel environment yang tidak terbawa, dan karakter persen yang tidak di-escape. Selalu pakai path absolut dan arahkan output ke file log.
  - Apakah cron job tetap jalan setelah server restart?
  - Ya, selama daemon cron aktif dan jadwal tersimpan di crontab. Cron tidak butuh sesi login, jadi tugas tetap jalan walau tidak ada yang login ke server.
---

Backup database jam 2 pagi, hapus file log lama tiap Minggu, kirim laporan penjualan tiap jam 7. Semua itu bisa jalan sendiri tanpa kamu buka laptop. Di Linux, alatnya bernama cron, dan setelah kamu paham polanya, kamu akan heran kenapa dulu semua dikerjakan manual.

Aku pakai cron setiap hari di VPS untuk backup database, menjalankan Laravel scheduler, dan membersihkan file sementara. Artikel ini menjelaskan cara kerjanya dari nol, lengkap dengan contoh yang bisa langsung kamu salin.

## Apa Itu Cron Job

Cron adalah daemon, yaitu program yang berjalan di latar belakang dan mengecek jadwal setiap menit. Kalau ada tugas yang waktunya tiba, cron menjalankannya. Satu baris jadwal disebut cron job, dan kumpulan jadwal milik satu user disebut crontab.

Yang penting dipahami: cron menjalankan perintah sebagai user pemilik crontab, tanpa sesi login. Artinya tidak ada terminal interaktif, tidak ada environment seperti saat kamu SSH, dan tidak ada yang menjawab prompt. Perintah yang butuh interaksi manusia akan gagal diam diam. Ini sumber sebagian besar masalah pemula, dan akan kita bahas di bawah.

Cek dulu apakah cron sudah aktif di server kamu:

```bash
systemctl status cron
```

Di Ubuntu dan Debian, nama servicenya `cron`. Di beberapa distro lain namanya `crond`. Kalau belum aktif, nyalakan dengan:

```bash
sudo systemctl enable --now cron
```

## Membaca Format Crontab

Satu baris cron job punya lima kolom waktu, lalu perintah yang dijalankan:

```
* * * * * perintah yang dijalankan
│ │ │ │ │
│ │ │ │ └── hari dalam minggu (0-7, 0 dan 7 sama sama Minggu)
│ │ │ └──── bulan (1-12)
│ │ └────── hari dalam bulan (1-31)
│ └──────── jam (0-23)
└────────── menit (0-59)
```

Bintang berarti semua nilai. Beberapa contoh supaya polanya langsung terasa:

```bash
0 2 * * * /usr/local/bin/backup-database.sh
30 7 * * 1-5 /usr/bin/php /var/www/app/artisan queue:work --stop-when-empty
*/15 * * * * /usr/bin/curl -fsS https://contoh.com/health-check
0 0 1 * * /usr/bin/apt-get update && /usr/bin/apt-get upgrade -y
```

Baris pertama jalan tiap hari jam 02.00. Baris kedua jalan Senin sampai Jumat jam 07.30. Baris ketiga jalan tiap 15 menit. Baris keempat jalan tanggal 1 tiap bulan jam 00.00.

Untuk mengedit jadwal milikmu, jalankan `crontab -e`. Editor pertama kali biasanya nano. Untuk melihat jadwal yang aktif, `crontab -l`. Untuk menghapus semua jadwal, `crontab -r`, hati hati dengan perintah ini karena tidak ada konfirmasi dan tidak ada tempat sampah.

## Contoh Nyata 1: Backup Database PostgreSQL Otomatis

Ini cron job pertama yang sebaiknya ada di setiap VPS. Buat dulu script backupnya, lalu jadwalkan scriptnya, bukan perintah panjang langsung di crontab. Script lebih mudah dites dan lebih mudah dibaca.

```bash
#!/bin/bash
# /usr/local/bin/backup-database.sh
set -e

BACKUP_DIR="/var/backups/postgres"
DATE=$(date +%F)
mkdir -p "$BACKUP_DIR"

pg_dump -U app_user -d app_production \
  | gzip > "$BACKUP_DIR/app-$DATE.sql.gz"

find "$BACKUP_DIR" -name "app-*.sql.gz" -mtime +14 -delete
```

Jadikan executable, lalu jadwalkan:

```bash
chmod +x /usr/local/bin/backup-database.sh
```

```bash
0 2 * * * /usr/local/bin/backup-database.sh >> /var/log/backup-database.log 2>&1
```

Script ini membackup database tiap jam 2 pagi, mengompres hasilnya, dan menghapus backup yang lebih tua dari 14 hari. Baris `>> /var/log/backup-database.log 2>&1` mengarahkan semua output dan error ke file log, jadi kalau ada yang gagal kamu bisa melacaknya.

Satu jebakan di sini: karakter persen di crontab punya arti khusus, yaitu newline. Kalau kamu menulis `$(date +%F)` langsung di baris crontab, persennya harus di-escape jadi `\%F`. Inilah alasan kenapa perintah panjang lebih aman ditaruh di dalam script.

## Contoh Nyata 2: Laravel Scheduler

Laravel punya penjadwal tugas sendiri yang ditulis di kode, tapi tetap butuh satu cron job untuk memicunya tiap menit. Di Laravel 11 ke atas, daftarkan tugas di `routes/console.php`:

```php
<?php

use Illuminate\Support\Facades\Schedule;

Schedule::command('backup:run')->dailyAt('02:00');
Schedule::command('emails:send-digest')->weekdays()->at('07:30');
Schedule::command('cache:prune-stale-tags')->hourly();
```

Lalu tambahkan satu baris ini ke crontab server:

```bash
* * * * * /usr/bin/php /var/www/app/artisan schedule:run >> /var/log/laravel-scheduler.log 2>&1
```

Cron memanggil Artisan tiap menit, dan Artisan yang memutuskan tugas mana yang waktunya tiba. Pola ini jauh lebih rapi daripada menulis puluhan baris cron untuk tiap tugas aplikasi.

## Contoh Nyata 3: Membersihkan File Sementara

Server yang dibiarkan menumpuk file log dan cache akan kehabisan disk di saat yang paling tidak tepat. Cron job sederhana ini mencegahnya:

```bash
0 4 * * 0 find /var/www/app/storage/logs -name "*.log" -mtime +30 -delete
0 4 * * 0 find /tmp -type f -atime +7 -delete
```

Jalan tiap Minggu jam 4 pagi. Selalu uji perintah `find` tanpa `-delete` dulu untuk melihat file apa saja yang akan terhapus. Sekali terhapus, tidak ada undo.

## Kesalahan Umum Pemula dan Cara Menghindarinya

**1. Pakai path relatif.** Cron berjalan dengan working directory home user, bukan folder project kamu. `php artisan` akan gagal, `/usr/bin/php /var/www/app/artisan` akan jalan. Selalu pakai path absolut untuk binary dan file.

**2. Mengandalkan environment dan alias.** Variabel seperti `PATH`, `NODE_ENV`, atau alias yang kamu definisikan di `.bashrc` tidak terbawa ke cron. Kalau script butuh variabel, definisikan di awal script atau di atas baris crontab:

```bash
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
APP_ENV=production
0 2 * * * /usr/local/bin/backup-database.sh
```

**3. Tidak mencatat output.** Cron yang gagal tanpa log itu seperti lampu yang mati tanpa suara. Selalu arahkan output ke file log dengan `>> /var/log/nama-tugas.log 2>&1`, dan cek log itu secara berkala.

**4. Lupa soal persen.** Seperti dijelaskan di atas, `%` di crontab berarti newline dan harus ditulis `\%` kalau memang mau karakter persen. Cara paling aman tetap menaruh perintah di dalam script.

**5. Menjadwalkan tugas berat di jam sibuk.** Backup database dan update paket jangan dijadwalkan jam 9 pagi saat traffic sedang tinggi. Pilih jam sepi, biasanya antara jam 2 sampai 4 pagi, dan beri jeda antar tugas berat supaya tidak saling berebut CPU dan disk.

**6. Tidak menguji perintah sebelum dijadwalkan.** Jalankan dulu perintahnya manual di terminal, dengan user yang sama dengan pemilik crontab. Kalau manual saja gagal, cron juga akan gagal, hanya saja diam diam.

## Cron vs Systemd Timer

Di distro modern, systemd timer adalah alternatif cron. Timer memberi logging yang lebih rapi lewat `journalctl` dan bisa diatur supaya tugas yang terlewat saat server mati tetap dijalankan begitu server hidup lagi. Untuk tugas sederhana, cron tetap menang karena sintaksnya satu baris dan hampir semua tutorial menggunakannya.

Aturan praktis yang kupakai: cron untuk tugas yang harus jalan pada jam tertentu dan tidak masalah kalau sesekali terlewat, systemd timer untuk tugas yang wajib jalan walau server sempat mati. Kamu tidak perlu memilih satu untuk selamanya, keduanya bisa hidup berdampingan.

## Langkah Praktis: Cron Job Pertamamu Hari Ini

Kalau kamu belum pernah membuat cron job, ikuti langkah ini sekarang. Butuh waktu kurang dari sepuluh menit.

Pertama, buat script sederhana yang menulis waktu ke file log, supaya kamu bisa membuktikan cronnya jalan:

```bash
cat > /usr/local/bin/hello-cron.sh << 'EOF'
#!/bin/bash
echo "Cron jalan pada $(date '+%Y-%m-%d %H:%M:%S')" >> /tmp/hello-cron.log
EOF
chmod +x /usr/local/bin/hello-cron.sh
```

Kedua, jadwalkan tiap menit untuk pengujian:

```bash
crontab -e
```

Tambahkan baris ini, simpan, lalu tunggu dua menit:

```bash
* * * * * /usr/local/bin/hello-cron.sh
```

Ketiga, cek lognya:

```bash
cat /tmp/hello-cron.log
```

Kalau ada dua baris waktu yang bertambah tiap menit, cron kamu berfungsi. Hapus baris percobaan itu, ganti dengan jadwal yang benar, dan kamu baru saja mengotomasi tugas pertamamu.

Setelah ini, tugas berikutnya yang layak diotomasi adalah backup database seperti contoh di atas. Tugas yang berulang, membosankan, dan penting adalah kandidat terbaik untuk cron. Tugas yang jarang dan berisiko, seperti deploy ke production, sebaiknya tetap manual sampai kamu punya pipeline yang proper.
