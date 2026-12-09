---
title: Monitoring VPS: Cek Aplikasi Down dengan Uptime Script
description: Aplikasi down tapi ketahuan dari komplain user? Buat uptime script sendiri di VPS: cek HTTP tiap menit, kirim notifikasi Telegram, dan pulihkan otomatis.
cover: /assets/img/covers/monitoring-sederhana-cek-aplikasi-down-dengan-uptime-script.jpg
date: 2026-12-09
tags: [Monitoring, VPS, Bash, Uptime, DevOps]
faq:
  - Apa itu uptime monitoring?
  - Uptime monitoring adalah pengecekan berkala apakah aplikasi atau website masih bisa diakses. Kalau server tidak merespons atau mengembalikan error, sistem langsung memberi tahu pemiliknya lewat notifikasi.
  - Berapa sering sebaiknya cek uptime aplikasi?
  - Untuk aplikasi kecil, cek setiap 1 sampai 5 menit sudah cukup. Cek tiap detik justru membebani server dan membuat log penuh tanpa manfaat tambahan.
  - Apakah uptime script bisa menggantikan layanan seperti UptimeRobot?
  - Untuk kebutuhan dasar, bisa. Script sendiri gratis dan datanya milik kamu. Layanan berbayar tetap lebih unggul untuk cek dari banyak lokasi dan riwayat uptime jangka panjang.
  - Bagaimana cara tahu aplikasi down padahal server hidup?
  - Cek HTTP status code dan isi respons, bukan cuma ping. Aplikasi bisa merespons ping padahal proses webnya sudah mati, jadi curl ke endpoint dan validasi status 200 adalah cara yang benar.
---

Aplikasi yang down itu hampir tidak pernah memberi kabar. Yang memberi kabar biasanya user, lewat DM yang isinya "bang, webnya error". Saat itu terjadi, aplikasi mungkin sudah mati berjam-jam dan kamu tidak tahu. Aku pernah mengalaminya dengan satu layanan kecil yang ternyata mati sejak tengah malam, dan aku baru sadar jam sembilan pagi.

Sejak hari itu aku selalu memasang monitoring di setiap VPS, sekecil apa pun aplikasinya. Bukan alat mahal, bukan dashboard rumit. Cukup satu script Bash, satu cron, dan notifikasi Telegram. Artikel ini menjelaskan cara membuatnya dari nol.

## Kenapa Ping Saja Tidak Cukup

Kesalahan pertama yang sering dilakukan pemula adalah mengira server yang merespons ping berarti aplikasi sehat. Ping hanya membuktikan kernel Linux masih hidup dan jaringan masih tersambung. Ia tidak tahu apa-apa soal Nginx, PHP-FPM, database, atau aplikasi kamu.

Aplikasi bisa mati dengan banyak cara sementara ping tetap jalan. Nginx hidup tapi PHP-FPM mati, dan pengunjung cuma dapat halaman 502. Database penuh, dan semua request gagal dengan error 500. Aplikasi kehabisan memori dan prosesnya di-kill sistem, tapi port SSH tetap menjawab.

Karena itu monitoring yang benar harus meniru apa yang dilakukan user: membuka URL dan melihat responsnya. Kalau curl mendapat HTTP 200 dalam waktu wajar, aplikasi kemungkinan besar sehat. Kalau tidak, ada masalah.

## Script Pengecekan Pertama

Buat file di home directory VPS kamu:

```bash
nano ~/uptime-check.sh
```

Isi script paling sederhana begini:

```bash
#!/bin/bash
# uptime-check.sh: cek satu URL, catat hasilnya ke log

URL="https://blog.ramadanadipa.com"
LOG="$HOME/uptime.log"

STATUS=$(curl -s -o /dev/null -w "%{http_code}" --max-time 10 "$URL")

echo "$(date '+%Y-%m-%d %H:%M:%S') $URL -> $STATUS" >> "$LOG"

if [ "$STATUS" != "200" ]; then
  echo "$(date '+%Y-%m-%d %H:%M:%S') ALERT: $URL down (HTTP $STATUS)" >> "$LOG"
fi
```

Penjelasan singkat tiap bagian. Flag `-s` membuat curl diam, `-o /dev/null` membuang isi halaman karena kita cuma butuh status, dan `-w "%{http_code}"` mencetak kode statusnya. Opsi `--max-time 10` penting: tanpa batas waktu, curl bisa menggantung lama kalau server setengah mati dan cron kamu menumpuk.

Jadikan script bisa dieksekusi, lalu uji sekali:

```bash
chmod +x ~/uptime-check.sh
~/uptime-check.sh
cat ~/uptime.log
```

Kalau log menulis `200`, script sudah jalan. Sekarang ubah URL ke alamat lain yang sedang down, misalnya `https://domain-yang-tidak-ada.example`, jalankan lagi, dan pastikan baris ALERT muncul. Menguji jalur gagal sama pentingnya dengan menguji jalur sukses, karena notifikasi yang tidak pernah diuji biasanya tidak jalan saat dibutuhkan.

## Jadwalkan dengan Cron

Script yang tidak dijadwalkan sama saja dengan tidak ada. Jalankan `crontab -e`, lalu tambahkan baris ini:

```bash
* * * * * /home/ramadanadipa/uptime-check.sh
```

Baris itu menjalankan script tiap menit. Ganti `/home/ramadanadipa` dengan home directory kamu sendiri. Kalau tiap menit terasa terlalu sering, pakai `*/5 * * * *` untuk tiap lima menit.

Cek apakah cron sudah berjalan dengan melihat log setelah beberapa menit:

```bash
tail -f ~/uptime.log
```

Satu jebakan klasik di sini: cron berjalan dengan environment yang hampir kosong. PATH-nya minimal dan tidak ada variabel dari `.bashrc`. Karena itu selalu tulis path absolut di dalam script, baik untuk perintah maupun file. Pakai `/usr/bin/curl`, bukan `curl`, dan `$HOME` sudah cukup aman karena cron menyetelnya. Kalau script jalan saat dieksekusi manual tapi diam saat lewat cron, hampir pasti ini penyebabnya.

## Kirim Notifikasi ke Telegram

Log di server tidak ada gunanya kalau kamu tidak membukanya. Notifikasi harus datang ke tempat yang kamu lihat tiap hari. Telegram adalah pilihan paling gampang karena bot API-nya gratis dan tidak butuh server tambahan.

Buat bot lewat BotFather di Telegram, catat tokennya, lalu cari chat ID kamu dengan mengirim pesan ke bot dan membuka `https://api.telegram.org/bot<TOKEN>/getUpdates`. Simpan keduanya sebagai variabel di awal script:

```bash
TELEGRAM_TOKEN="123456:ABC-DEF1234ghIkl-zyx57W2v1u123ew11"
TELEGRAM_CHAT_ID="123456789"
```

Tambahkan fungsi kirim pesan ke script:

```bash
send_alert() {
  local message="$1"
  curl -s -o /dev/null --max-time 10 \
    -X POST "https://api.telegram.org/bot${TELEGRAM_TOKEN}/sendMessage" \
    -d "chat_id=${TELEGRAM_CHAT_ID}" \
    -d "text=${message}"
}
```

Lalu panggil fungsi itu saat status bukan 200:

```bash
if [ "$STATUS" != "200" ]; then
  send_alert "ALERT: $URL down (HTTP $STATUS) pada $(date '+%H:%M:%S')"
fi
```

Jangan menaruh token bot di dalam script yang ikut ter-commit ke repo Git. Simpan token di file terpisah dengan izin ketat, misalnya `~/.telegram-env` dengan `chmod 600`, lalu muat di awal script dengan `source "$HOME/.telegram-env"`.

## Jangan Spam Diri Sendiri

Versi di atas punya satu cacat serius: kalau aplikasi down selama satu jam, kamu dapat 60 pesan yang sama. Setelah pesan kelima, kamu berhenti membacanya, dan notifikasi yang paling penting justru terlewat.

Solusinya adalah state file, file kecil yang mengingat status terakhir:

```bash
#!/bin/bash
URL="https://blog.ramadanadipa.com"
LOG="$HOME/uptime.log"
STATE_FILE="$HOME/.uptime-state"
TELEGRAM_TOKEN="123456:ABC-DEF1234ghIkl-zyx57W2v1u123ew11"
TELEGRAM_CHAT_ID="123456789"

send_alert() {
  local message="$1"
  curl -s -o /dev/null --max-time 10 \
    -X POST "https://api.telegram.org/bot${TELEGRAM_TOKEN}/sendMessage" \
    -d "chat_id=${TELEGRAM_CHAT_ID}" \
    -d "text=${message}"
}

STATUS=$(curl -s -o /dev/null -w "%{http_code}" --max-time 10 "$URL")
NOW=$(date '+%Y-%m-%d %H:%M:%S')
PREV=$(cat "$STATE_FILE" 2>/dev/null || echo "unknown")

echo "$NOW $URL -> $STATUS" >> "$LOG"

if [ "$STATUS" != "200" ] && [ "$PREV" != "down" ]; then
  send_alert "ALERT: $URL down (HTTP $STATUS) pada $NOW"
  echo "down" > "$STATE_FILE"
elif [ "$STATUS" = "200" ] && [ "$PREV" = "down" ]; then
  send_alert "RECOVERED: $URL kembali normal pada $NOW"
  echo "up" > "$STATE_FILE"
fi
```

Logikanya sederhana. Pesan ALERT cuma dikirim saat status berubah dari up ke down. Pesan RECOVERED dikirim saat status berubah dari down ke up. Di antara dua perubahan itu, script diam. Kamu dapat maksimal dua pesan per insiden, apa pun lamanya.

Pesan RECOVERED sama pentingnya dengan ALERT. Tanpa itu, kamu tidak tahu apakah aplikasi pulih sendiri atau masih mati dan butuh kamu perbaiki manual.

## Cek Lebih dari Satu Aplikasi

Satu VPS sering menjalankan beberapa aplikasi sekaligus: web utama, API, dan mungkin satu layanan kecil lain. Jangan menulis satu script per aplikasi. Pakai loop dan daftar URL:

```bash
URLS=(
  "https://blog.ramadanadipa.com"
  "https://ramadanadipa.com"
  "https://api.ramadanadipa.com/health"
)
```

Untuk tiap URL, gunakan state file yang berbeda. Cara gampangnya, ubah URL jadi nama file yang aman:

```bash
for URL in "${URLS[@]}"; do
  SAFE=$(echo "$URL" | tr -c 'a-zA-Z0-9' '_')
  STATE_FILE="$HOME/.uptime-state-$SAFE"
  # ... cek seperti sebelumnya, pakai $STATE_FILE ini ...
done
```

Endpoint `/health` di contoh ketiga layak ditiru. Endpoint khusus kesehatan yang memeriksa koneksi database dan menulis respons JSON sederhana jauh lebih jujur daripada halaman depan. Halaman depan bisa tampil normal dari cache sementara database sudah mati. Kalau kamu memakai Laravel, buat route `/health` yang menjalankan `DB::select('SELECT 1')` dan mengembalikan status 200 hanya kalau query itu sukses.

## Pulihkan Otomatis untuk Kasus yang Aman

Notifikasi memberitahu kamu ada masalah, tapi untuk kasus tertentu kamu bisa membiarkan server memperbaiki dirinya sendiri. Contoh paling umum: PHP-FPM mati tapi Nginx hidup, atau satu service berhenti karena kehabisan memori sesaat.

Tambahkan langkah pemulihan di dalam script, tepat setelah ALERT dikirim:

```bash
if [ "$STATUS" != "200" ] && [ "$PREV" != "down" ]; then
  send_alert "ALERT: $URL down (HTTP $STATUS) pada $NOW, mencoba restart php8.3-fpm"
  sudo systemctl restart php8.3-fpm
  sleep 5
  RETRY=$(curl -s -o /dev/null -w "%{http_code}" --max-time 10 "$URL")
  if [ "$RETRY" = "200" ]; then
    send_alert "RECOVERED: $URL pulih setelah restart php8.3-fpm"
    echo "up" > "$STATE_FILE"
  else
    echo "down" > "$STATE_FILE"
  fi
fi
```

Hati-hati dengan satu hal: perintah `sudo` di cron butuh aturan NOPASSWD di `/etc/sudoers` untuk perintah spesifik itu, kalau tidak script akan diam-diam gagal. Jalankan `sudo visudo` dan tambahkan baris seperti ini, sesuaikan nama user:

```text
ramadanadipa ALL=(ALL) NOPASSWD: /usr/bin/systemctl restart php8.3-fpm
```

Berikan izin sesempit mungkin, hanya untuk satu perintah restart itu. Jangan pernah memberi NOPASSWD untuk semua perintah, karena itu menghapus seluruh perlindungan sudo.

Perlu dicatat, restart otomatis hanya cocok untuk kegagalan yang kamu pahami polanya. Kalau aplikasi down karena disk penuh atau database rusak, restart tidak membantu dan justru menyembunyikan masalah. Aturan praktisnya: otomatiskan pemulihan untuk service yang memang sesekali mati sendiri, dan biarkan notifikasi yang menangani sisanya.

## Kesalahan Umum Pemula

Pertama, cek tanpa timeout. Tanpa `--max-time`, satu request yang menggantung bisa membuat cron berikutnya menumpuk dan memenuhi proses server. Selalu batasi waktu request.

Kedua, menganggap status 301 atau 302 sebagai down. Redirect itu respons yang sehat. Kalau aplikasi kamu selalu redirect HTTP ke HTTPS atau menambahkan slash di akhir URL, terima kode 3xx sebagai sehat, atau cek langsung URL final setelah redirect dengan flag `-L` di curl.

Ketiga, notifikasi tanpa pesan pulih. Kamu dapat ALERT jam dua pagi, lalu tidak tahu apakah masalahnya selesai sendiri atau masih berlangsung sampai kamu buka laptop. Selalu kirim RECOVERED.

Keempat, menyimpan token bot di repo Git. Token yang bocor ke repo publik berarti siapa pun bisa mengirim pesan atas nama bot kamu. Simpan di file terpisah dengan izin 600, dan tambahkan ke `.gitignore` kalau script ikut masuk repo.

Kelima, monitoring yang berjalan di server yang sama dengan aplikasi. Kalau VPS-nya mati total, script monitoring ikut mati dan tidak ada yang memberi tahu kamu. Untuk aplikasi yang penting, pasang satu checker kedua di tempat lain, misalnya VPS murah lain atau layanan gratis seperti UptimeRobot, supaya ada mata dari luar. Script di artikel ini tetap berguna untuk detail dan pemulihan otomatis, tapi jangan jadikan ia satu-satunya penjaga.

## Langkah Praktis Hari Ini

Mulai dari yang paling kecil dan langsung terasa manfaatnya. Pertama, tulis script versi dasar dan uji manual sampai log mencatat 200. Kedua, tambahkan notifikasi Telegram dan sengaja buat URL gagal sekali untuk memastikan pesan sampai. Ketiga, pasang state file supaya tidak kena spam. Keempat, jadwalkan lewat cron dan biarkan jalan seminggu.

Setelah seminggu, buka log dan hitung berapa kali aplikasi kamu sempat tidak merespons. Angka itu sering mengejutkan. Banyak aplikasi kecil ternyata sempat down beberapa menit di tengah malam tanpa ada yang tahu, dan pemiliknya baru sadar setelah monitoring dipasang.

Monitoring bukan soal alat mahal atau dashboard yang indah. Monitoring adalah soal tahu lebih dulu daripada user kamu. Satu script Bash sepanjang 30 baris sudah cukup untuk itu, dan setelah ia jalan, kamu tidak akan mau kembali ke masa ketika kabar down datang dari DM orang lain.
