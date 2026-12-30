---
title: Log Rotation dan journald: Cegah Disk VPS Penuh
description: Cara mengatur logrotate dan journald di VPS Ubuntu agar log Nginx, Laravel, dan systemd tidak memenuhi disk: cek pemakaian, batasi ukuran, dan uji rotasi.
cover: /assets/img/covers/log-rotation-journald-mencegah-disk-vps-penuh.jpg
date: 2026-12-30
tags: [VPS, Linux, logrotate, journald, DevOps]
faq:
  - Kenapa disk VPS tiba tiba penuh padahal aplikasi kecil?
  - Penyebab paling sering adalah file log yang tumbuh tanpa batas, misalnya log error Nginx, log Laravel, atau journal systemd. Cek dengan perintah du dan journalctl --disk-usage untuk menemukan file terbesarnya.
  - Apa bedanya logrotate dan journald?
  - logrotate mengelola file log biasa di folder seperti /var/log, dengan cara memutar, mengompres, dan menghapus file lama. journald adalah layanan pencatat log systemd, dan batas ukurannya diatur lewat file journald.conf.
  - Apakah aman menghapus file log yang besar di VPS?
  - Aman bila aplikasinya sudah berhenti menulis atau kamu memakai cara yang benar, misalnya mengosongkan file dengan truncate. Menghapus file yang masih dibuka proses bisa membuat ruang disk tidak kembali sampai proses itu direstart.
  - Berapa ukuran log yang wajar untuk VPS kecil?
  - Untuk VPS 20 sampai 40 GB, batasi journald di kisaran 200 sampai 500 MB dan simpan log aplikasi 7 sampai 14 hari dalam keadaan terkompres. Itu cukup untuk melacak error tanpa mengorbankan ruang aplikasi dan database.
---

Disk VPS penuh jarang datang dengan peringatan. Kemarin website masih normal, hari ini database menolak menulis, login gagal, dan perintah sederhana pun error karena tidak ada ruang tersisa. Setelah dicek, biang keladinya sering bukan database atau file upload, melainkan satu file log yang diam diam tumbuh sampai belasan gigabyte.

Saya pernah menemukan log error aplikasi yang ukurannya lebih besar dari aplikasinya sendiri. Penyebabnya sepele: satu error kecil yang berulang tiap detik, dicatat terus, dan tidak ada yang membatasi ukuran lognya. Artikel ini membahas dua penjaga yang seharusnya sudah aktif di VPS Ubuntu kamu, yaitu logrotate untuk file log biasa dan journald untuk log systemd, plus cara memastikan keduanya benar benar bekerja.

## Cek dulu siapa yang memakan disk

Jangan langsung menghapus apa pun. Lihat dulu pemakaian disk secara keseluruhan, lalu folder log secara khusus:

```bash
df -h
sudo du -sh /var/log/* | sort -h | tail -20
sudo journalctl --disk-usage
```

Perintah pertama menunjukkan partisi mana yang penuh. Perintah kedua mengurutkan isi `/var/log` dari yang terkecil sampai terbesar, jadi file paling rakus tampil di baris bawah. Perintah ketiga menampilkan total ukuran journal systemd, yang sering luput karena file datanya tidak terlihat seperti log teks biasa.

Kalau yang besar adalah folder aplikasi, misalnya `storage/logs` di Laravel, cek juga di sana:

```bash
du -sh /var/www/nama-aplikasi/storage/logs/*
ls -lh /var/log/nginx/
```

Dari sini kamu tahu persis log mana yang bermasalah, dan pengaturan mana yang perlu diperbaiki.

## Cara kerja logrotate

logrotate adalah program bawaan Ubuntu yang tugasnya memutar file log. Memutar artinya file log hari ini diganti nama menjadi file arsip, file kosong baru dibuat untuk catatan berikutnya, arsip lama dikompres, dan arsip yang sudah melewati batas umur dihapus. Semua itu berjalan otomatis lewat timer systemd atau cron harian, jadi kamu tidak perlu menjadwalkannya sendiri.

Konfigurasi globalnya ada di `/etc/logrotate.conf`, sedangkan aturan per aplikasi ada di folder `/etc/logrotate.d/`. Nginx, misalnya, sudah membawa file aturannya sendiri sejak terinstall. Isinya kurang lebih seperti ini:

```text
/var/log/nginx/*.log {
    daily
    missingok
    rotate 14
    compress
    delaycompress
    notifempty
    create 0640 www-data adm
    sharedscripts
    postrotate
        [ -f /var/run/nginx.pid ] && kill -USR1 `cat /var/run/nginx.pid`
    endscript
}
```

Artinya: putar log tiap hari, simpan 14 arsip, kompres arsipnya, dan setelah rotasi beri sinyal ke Nginx agar membuka file log baru. Baris `postrotate` itu penting. Tanpa sinyal tersebut, Nginx akan terus menulis ke file lama yang sudah diganti nama, dan file log barumu tetap kosong sementara disk tetap terisi.

## Buat aturan logrotate untuk log aplikasi

Log aplikasi seperti Laravel biasanya tidak punya aturan bawaan, jadi kamu perlu membuatnya sendiri. Buat file `/etc/logrotate.d/laravel` dengan isi berikut:

```text
/var/www/nama-aplikasi/storage/logs/*.log {
    daily
    missingok
    rotate 14
    compress
    notifempty
    copytruncate
    su www-data www-data
}
```

Ada dua baris yang layak dijelaskan. `copytruncate` berarti logrotate menyalin isi file menjadi arsip, lalu mengosongkan file aslinya di tempat. Cara ini cocok untuk aplikasi yang terus memegang file log yang sama dan tidak bisa diberi sinyal untuk membuka file baru, seperti kebanyakan aplikasi PHP. Baris `su` memberi tahu logrotate pemilik folder lognya, karena tanpa itu logrotate versi baru akan menolak memutar log di folder yang dimiliki user selain root, demi keamanan.

Setelah file aturan dibuat, jangan menunggu besok untuk tahu apakah aturannya benar. Uji dengan mode debug, yang hanya menampilkan rencana tanpa mengubah apa pun:

```bash
sudo logrotate -d /etc/logrotate.d/laravel
```

Baca outputnya, terutama bagian yang menyebut file log kamu akan diputar atau dilewati beserta alasannya. Kalau sudah yakin, paksa rotasi sekali untuk membuktikan hasilnya:

```bash
sudo logrotate -f /etc/logrotate.d/laravel
ls -lh /var/www/nama-aplikasi/storage/logs/
```

Kamu seharusnya melihat file arsip terkompres berekstensi `.gz` dan file log utama yang ukurannya kembali kecil.

## Batasi ukuran journald

Log dari layanan systemd, termasuk banyak pesan sistem dan output aplikasi yang jalan sebagai service, disimpan oleh journald. Secara bawaan, journald boleh memakai sampai 10 persen disk. Di VPS 40 GB, itu berarti 4 GB hanya untuk log sistem. Untuk VPS kecil, angka itu terlalu royal.

Batasnya diatur di `/etc/systemd/journald.conf`. Cara yang rapi adalah membuat file tambahan, supaya pengaturanmu tidak tertimpa saat paket diperbarui:

```bash
sudo mkdir -p /etc/systemd/journald.conf.d
sudo nano /etc/systemd/journald.conf.d/batas.conf
```

Isi file tersebut:

```ini
[Journal]
SystemMaxUse=300M
SystemKeepFree=1G
MaxRetentionSec=14day
```

`SystemMaxUse` membatasi total journal di 300 MB. `SystemKeepFree` memastikan journald selalu menyisakan ruang bebas minimal 1 GB untuk kebutuhan lain. `MaxRetentionSec` menghapus catatan yang lebih tua dari 14 hari, walaupun ukurannya belum menyentuh batas.

Terapkan dengan merestart layanan journald, lalu cek hasilnya:

```bash
sudo systemctl restart systemd-journald
sudo journalctl --disk-usage
```

Kalau journal yang lama sudah terlanjur besar dan kamu ingin membersihkannya sekarang juga, pakai perintah vacuum bawaan journalctl:

```bash
sudo journalctl --vacuum-size=200M
sudo journalctl --vacuum-time=7d
```

Perintah pertama memangkas journal sampai tersisa 200 MB, perintah kedua menghapus catatan yang lebih tua dari 7 hari. Keduanya aman dijalankan di server yang sedang melayani trafik.

## Kesalahan umum pemula

Kesalahan pertama adalah menghapus file log besar dengan `rm` saat aplikasinya masih berjalan. Di Linux, file yang dihapus tetapi masih dibuka oleh proses sebenarnya belum benar benar hilang. Ruang disknya tetap terpakai sampai proses itu berhenti atau direstart, jadi kamu merasa sudah menghapus belasan gigabyte, tetapi `df -h` tidak berubah. Kalau memang harus mengosongkan log yang sedang aktif, kosongkan isinya di tempat:

```bash
sudo truncate -s 0 /var/log/nginx/error.log
```

Cara itu membuat ukuran file menjadi nol tanpa memutus pegangan proses yang sedang menulis.

Kesalahan kedua adalah mengatur rotasi berdasarkan waktu saja, padahal lognya tumbuh sangat cepat. Aturan `daily` dengan `rotate 14` tidak menolong bila satu hari lognya saja sudah 5 GB. Untuk log yang ramai, tambahkan batas ukuran supaya rotasi terjadi lebih awal:

```text
/var/log/aplikasi/*.log {
    size 100M
    rotate 7
    compress
    missingok
    notifempty
    copytruncate
    su www-data www-data
}
```

Dengan aturan itu, log diputar setiap kali ukurannya mencapai 100 MB, dan hanya 7 arsip yang disimpan. Perlu dicatat, logrotate hanya memeriksa ukuran saat ia dijalankan, yang secara bawaan sekali sehari. Jadi batas ukuran ini efektif bila kamu juga menjalankan logrotate lebih sering, misalnya lewat cron tiap jam, atau bila pertumbuhan lognya tidak ekstrem.

Kesalahan ketiga adalah lupa mengompres. Log teks itu sangat mudah dikompres, sering menyusut sampai sepersepuluh ukuran aslinya. Tanpa baris `compress`, empat belas arsip harian bisa memakan ruang empat belas kali lipat dari seharusnya.

Kesalahan keempat adalah hanya memperbaiki gejalanya. Log yang membengkak biasanya menandakan error yang berulang, misalnya koneksi database yang gagal tiap menit atau peringatan PHP yang sama ribuan kali. Rotasi mencegah disk penuh, tetapi errornya tetap harus diperbaiki. Sesekali baca logmu, jangan hanya memutarnya:

```bash
sudo tail -50 /var/log/nginx/error.log
sudo journalctl -p err --since today --no-pager | tail -50
```

## Langkah praktis yang bisa langsung dicoba

Luangkan sepuluh menit hari ini untuk tiga hal. Pertama, jalankan `df -h`, `du` di `/var/log`, dan `journalctl --disk-usage` untuk tahu posisi disk kamu sekarang. Kedua, pasang batas journald 300 MB seperti contoh di atas dan vacuum journal lama bila perlu. Ketiga, buat aturan logrotate untuk folder log aplikasimu, uji dengan mode debug, lalu paksa satu kali rotasi dan lihat arsipnya terbentuk.

Terakhir, biasakan mengecek disk sebelum penuh, bukan sesudahnya. Perintah sederhana ini cukup sebagai pengingat berkala:

```bash
df -h / && sudo journalctl --disk-usage
```

Log yang rapi itu seperti catatan harian yang diarsipkan berkala. Kamu tetap punya bahan untuk melacak masalah kemarin, tanpa membiarkan catatan itu mengambil alih seluruh rumah.
