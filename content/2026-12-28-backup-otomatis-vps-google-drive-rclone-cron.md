---
title: Backup Otomatis VPS ke Google Drive dengan rclone
description: Cara backup otomatis VPS ke Google Drive memakai rclone dan cron: dump database, arsip file, retensi 7 hari, dan uji restore agar backup bisa dipakai.
cover: /assets/img/covers/backup-otomatis-vps-google-drive-rclone-cron.jpg
date: 2026-12-28
tags: [VPS, rclone, Google Drive, Backup, DevOps]
faq:
  - Apakah rclone gratis untuk backup VPS ke Google Drive?
  - Ya, rclone gratis dan open source. Yang membatasi hanya kuota Google Drive kamu, 15 GB untuk akun gratis, dan batas upload harian dari Google. Untuk satu VPS kecil, kuota gratis biasanya cukup bila retensi backup diatur.
  - Apa bedanya rclone copy dan rclone sync?
  - rclone copy hanya menambah dan memperbarui file di tujuan, file lama di tujuan tidak dihapus. rclone sync membuat tujuan persis sama dengan sumber, termasuk menghapus file di tujuan yang sudah tidak ada di sumber. Untuk backup, copy hampir selalu lebih aman.
  - Bisakah rclone jalan di VPS tanpa tampilan grafis?
  - Bisa. Proses login Google memang butuh browser, tapi itu dilakukan sekali di laptop kamu dengan perintah rclone authorize, lalu tokennya ditempel ke VPS. Setelah itu rclone di VPS jalan sendiri tanpa browser.
  - Berapa lama backup VPS sebaiknya disimpan?
  - Untuk kebanyakan project kecil, simpan backup harian 7 hari terakhir dan satu backup mingguan sebulan. Itu cukup untuk memulihkan kesalahan yang baru ketahuan beberapa hari kemudian, tanpa menghabiskan kuota Drive.
---

VPS yang tidak punya backup di luar server itu sendiri sebenarnya belum punya backup. Kalau disk VPS rusak, akun penyedia bermasalah, atau kamu salah menjalankan perintah hapus, salinan yang masih di disk yang sama ikut hilang. Saya pernah melihat orang rajin membuat file backup tiap malam, lalu kehilangan semuanya sekaligus karena file itu tidak pernah keluar dari servernya.

Solusi paling murah dan praktis untuk project kecil adalah rclone. Tool ini bisa menyalin file dari VPS ke Google Drive, Dropbox, S3, dan puluhan layanan lain, dengan satu perintah yang sama. Artikel ini menunjukkan setup lengkapnya: install rclone, hubungkan ke Google Drive dari VPS tanpa tampilan grafis, buat skrip backup database dan file, lalu jadwalkan dengan cron.

## Install rclone di VPS

Di Ubuntu atau Debian, cara paling gampang adalah skrip install resmi:

```bash
curl https://rclone.org/install.sh | sudo bash
rclone version
```

Kalau kamu tidak suka menjalankan skrip dari internet, paket dari apt juga ada, hanya saja versinya sering tertinggal:

```bash
sudo apt update
sudo apt install rclone
```

Versi lama biasanya tetap bisa untuk Google Drive, tapi bila nanti muncul error aneh soal token, curigai dulu versinya dan pakai cara pertama.

## Hubungkan rclone ke Google Drive

VPS tidak punya browser, jadi proses login Google dilakukan di laptop kamu, lalu hasilnya dipindah ke VPS. Di laptop yang sudah terinstall rclone, jalankan:

```bash
rclone authorize "drive"
```

Browser akan terbuka, kamu login dan memberi izin, lalu terminal menampilkan token dalam format JSON. Salin token itu. Kemudian di VPS jalankan `rclone config` dan jawab pertanyaannya:

```text
n) New remote
name> gdrive
Storage> drive
client_id> (kosongkan, tekan Enter)
client_secret> (kosongkan, tekan Enter)
scope> 1
service_account_file> (kosongkan, tekan Enter)
Edit advanced config? n
Use auto config? n
```

Karena auto config dimatikan, rclone akan meminta token yang tadi kamu salin dari laptop. Tempel tokennya, jawab `y` untuk menyimpan, lalu selesai. Nama remote-nya `gdrive`, dan nama inilah yang dipakai di semua perintah berikutnya.

Uji koneksinya sebelum lanjut:

```bash
rclone lsd gdrive:
rclone mkdir gdrive:backup-vps
```

Perintah pertama menampilkan folder di Drive kamu. Kalau muncul daftar folder, koneksi beres. Perintah kedua membuat folder khusus backup supaya tidak tercampur dengan file pribadi.

Satu catatan penting: token rclone tersimpan di file `~/.config/rclone/rclone.conf` di VPS. File itu setara kunci akses ke Drive kamu. Jangan pernah memasukkannya ke repo Git, dan batasi izinnya:

```bash
chmod 600 ~/.config/rclone/rclone.conf
```

## Buat skrip backup

Backup yang berguna itu berisi dua hal: dump database dan file aplikasi, misalnya folder upload dan file `.env`. Berikut skrip yang saya pakai sebagai pola dasar. Simpan sebagai `/usr/local/bin/backup-vps.sh`:

```bash
#!/bin/bash
set -euo pipefail

TANGGAL=$(date +%F)
DIR_BACKUP=/var/backups/vps
REMOTE="gdrive:backup-vps"
mkdir -p "$DIR_BACKUP"

# 1. Dump database PostgreSQL
PGPASSWORD='password-database' pg_dump -h 127.0.0.1 -U nama_user nama_database \
  | gzip > "$DIR_BACKUP/db-$TANGGAL.sql.gz"

# 2. Arsip file aplikasi
tar -czf "$DIR_BACKUP/files-$TANGGAL.tar.gz" \
  -C /var/www nama-aplikasi/storage/app/public \
  -C /var/www nama-aplikasi/.env

# 3. Upload ke Google Drive
rclone copy "$DIR_BACKUP" "$REMOTE" \
  --include "*-$TANGGAL.*" \
  --transfers 2 \
  --bwlimit 5M

# 4. Hapus backup lokal dan di Drive yang lebih tua dari 7 hari
find "$DIR_BACKUP" -type f -mtime +7 -delete
rclone delete "$REMOTE" --min-age 7d

echo "Backup $TANGGAL selesai: $(date)"
```

Beberapa hal yang perlu diperhatikan dari skrip itu. Pertama, `set -euo pipefail` membuat skrip berhenti begitu ada perintah yang gagal. Tanpa itu, dump database yang gagal bisa tetap lanjut upload file kosong, dan kamu baru tahu saat butuh restore. Kedua, database di-dump dulu menjadi file, baru diupload. Jangan pernah menyalin file database mentah yang sedang dipakai aplikasi, hasilnya bisa korup. Ketiga, `--bwlimit 5M` membatasi kecepatan upload supaya backup tidak menghabiskan bandwidth dan membuat website ikut lambat. Sesuaikan angkanya dengan kecepatan VPS kamu.

Kalau database kamu MySQL, baris dump-nya diganti:

```bash
mysqldump -u nama_user -p'password-database' nama_database \
  | gzip > "$DIR_BACKUP/db-$TANGGAL.sql.gz"
```

Beri izin eksekusi, lalu jalankan sekali secara manual untuk memastikan tidak ada error:

```bash
sudo chmod +x /usr/local/bin/backup-vps.sh
sudo /usr/local/bin/backup-vps.sh
rclone ls gdrive:backup-vps
```

## Jadwalkan dengan cron

Setelah skrip terbukti jalan manual, jadwalkan tiap jam 2 pagi, saat trafik biasanya paling sepi. Buka crontab:

```bash
sudo crontab -e
```

Tambahkan baris ini:

```cron
0 2 * * * /usr/local/bin/backup-vps.sh >> /var/log/backup-vps.log 2>&1
```

Bagian `>> /var/log/backup-vps.log 2>&1` penting. Cron tidak menampilkan output ke layar, jadi tanpa log, kegagalan backup akan diam saja dan kamu mengira semuanya baik baik saja. Sesekali cek lognya:

```bash
tail -20 /var/log/backup-vps.log
```

## Kesalahan umum pemula

Kesalahan pertama adalah memakai `rclone sync` untuk backup. Sync membuat folder tujuan persis sama dengan sumber. Kalau file di VPS terhapus atau terenkripsi ransomware, sync berikutnya akan menghapus salinan baiknya di Drive juga. Untuk backup, pakai `copy`, dan hapus file lama secara eksplisit berdasarkan umur seperti di skrip di atas.

Kesalahan kedua adalah tidak pernah mencoba restore. Backup yang belum pernah diuji itu hanya harapan. Minimal sebulan sekali, unduh satu file backup dan coba pulihkan ke database sementara:

```bash
rclone copy gdrive:backup-vps/db-2026-12-28.sql.gz /tmp/
gunzip -c /tmp/db-2026-12-28.sql.gz | psql -h 127.0.0.1 -U nama_user database_uji
```

Kalau perintah itu selesai tanpa error dan tabelnya berisi data, backup kamu nyata. Kalau gagal, kamu mengetahuinya sekarang, bukan saat server benar benar tumbang.

Kesalahan ketiga adalah membackup semuanya tanpa pikir panjang. Folder `vendor` Laravel atau `node_modules` bisa ratusan megabyte dan bisa diinstall ulang kapan saja. Backup cukup database, file upload pengguna, dan konfigurasi. Ukuran kecil membuat upload cepat dan kuota Drive awet.

Kesalahan keempat adalah lupa bahwa file `.env` berisi password dan kunci API, lalu backupnya tersimpan apa adanya di Drive pribadi. Untuk project serius, aktifkan enkripsi bawaan rclone dengan remote `crypt`, sehingga file terenkripsi sebelum meninggalkan VPS. Untuk project kecil, minimal pastikan akun Google kamu memakai verifikasi dua langkah.

Terakhir, jangan simpan password database langsung di skrip bila skrip itu dibagikan ke tim. Pakai file `.pgpass` untuk PostgreSQL atau file konfigurasi MySQL dengan izin 600, lalu skrip tinggal memanggil perintah dump tanpa password tertulis.

## Langkah praktis yang bisa langsung dicoba

Mulai dari yang paling kecil hari ini juga. Install rclone, hubungkan ke Drive, lalu upload satu file uji dengan `rclone copy`. Kalau itu berhasil, buat skrip backup versi sederhana yang hanya membackup database, jalankan manual, dan cek hasilnya di Drive. Terakhir pasang cron dan lakukan satu kali uji restore. Empat langkah itu bisa selesai dalam waktu kurang dari satu jam, dan setelahnya kamu punya jaring pengaman yang bekerja sendiri tiap malam.

Backup bukan fitur mewah untuk perusahaan besar. Satu VPS kecil pun menyimpan data yang tidak bisa dibuat ulang: akun pengguna, transaksi, file upload. rclone dan Google Drive membuat biaya jaring pengaman itu nol rupiah, jadi tidak ada alasan menundanya sampai kejadian pertama.
