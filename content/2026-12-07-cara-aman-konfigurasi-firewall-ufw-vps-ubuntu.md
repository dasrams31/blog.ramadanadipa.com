---
title: Firewall UFW di VPS Ubuntu: Konfigurasi Aman untuk Pemula
description: Panduan firewall UFW di VPS Ubuntu untuk pemula: cara aktifkan, buka port yang perlu saja, lindungi SSH, dan hindari kesalahan fatal yang bikin server terkunci.
cover: /assets/img/covers/cara-aman-konfigurasi-firewall-ufw-vps-ubuntu.jpg
date: 2026-12-07
tags: [UFW, Firewall, VPS, Ubuntu, Keamanan]
faq:
  - Apa itu UFW di Ubuntu?
  - UFW adalah singkatan dari Uncomplicated Firewall, yaitu antarmuka sederhana untuk mengatur firewall iptables di Ubuntu. UFW memudahkan pemula mengizinkan atau memblokir port tanpa menulis aturan iptables yang rumit.
  - Bagaimana cara mengaktifkan UFW tanpa terkunci dari VPS?
  - Izinkan dulu port SSH dengan perintah sudo ufw allow OpenSSH atau sudo ufw allow 22/tcp, lalu jalankan sudo ufw enable. Tanpa aturan SSH, kamu bisa kehilangan akses ke server begitu firewall aktif.
  - Port apa saja yang wajib dibuka di VPS web server?
  - Minimal SSH (22), HTTP (80), dan HTTPS (443). Port lain seperti database sebaiknya tetap tertutup dari internet dan hanya bisa diakses dari dalam server atau lewat SSH tunnel.
  - Bagaimana cara mengecek status firewall UFW?
  - Jalankan sudo ufw status verbose untuk melihat aturan aktif dan kebijakan default, atau sudo ufw status numbered untuk melihat aturan beserta nomornya supaya mudah dihapus.
---

VPS yang baru dibeli itu seperti rumah tanpa gembok. Semua port terbuka, siapa pun di internet bisa mengetuk, dan bot pemindai port akan menemukan server kamu dalam hitungan menit. Firewall adalah gemboknya, dan di Ubuntu alat paling sederhana untuk itu bernama UFW.

Aku selalu mengaktifkan UFW di setiap VPS baru sebelum menginstal apa pun. Artikel ini menjelaskan langkah yang benar dari nol, lengkap dengan jebakan yang pernah membuatku terkunci dari server sendiri.

## Apa Itu UFW dan Kenapa Harus Dipakai

UFW adalah singkatan dari Uncomplicated Firewall. Di balik layar ia mengatur iptables, firewall bawaan kernel Linux, tapi dengan perintah yang jauh lebih mudah dibaca manusia. Satu baris perintah cukup untuk membuka atau menutup satu port.

Tanpa firewall, layanan yang kamu instal tanpa sengaja bisa terekspos ke internet. Database MySQL di port 3306, Redis di port 6379, dan panel admin di port acak, semuanya bisa ditemukan pemindai otomatis. Dengan UFW, kebijakan defaultnya sederhana: tolak semua yang masuk, izinkan hanya yang kamu sebutkan.

Cek dulu apakah UFW sudah terinstal di server kamu:

```bash
sudo ufw --version
```

Di Ubuntu Server, UFW biasanya sudah terinstal tapi belum aktif. Cek statusnya:

```bash
sudo ufw status verbose
```

Kalau jawabannya `Status: inactive`, berarti firewall belum berjalan dan semua port masih terbuka lebar.

## Urutan yang Benar: SSH Dulu, Baru Aktifkan

Ini bagian paling penting di seluruh artikel. Kebijakan default UFW menolak semua koneksi masuk. Kalau kamu mengaktifkannya sebelum mengizinkan SSH, koneksi SSH kamu yang sekarang pun akan terputus dan kamu tidak bisa masuk lagi. Satu satunya jalan pulang adalah lewat konsol web penyedia VPS, kalau tersedia.

Jadi, langkah pertama adalah mengizinkan SSH:

```bash
sudo ufw allow OpenSSH
```

Perintah ini membuka port 22 TCP, port standar SSH. Kalau kamu sudah memindahkan SSH ke port lain, misalnya 2222, sesuaikan:

```bash
sudo ufw allow 2222/tcp
```

Untuk memastikan, lihat aturan yang sudah dibuat sebelum mengaktifkan firewall:

```bash
sudo ufw show added
```

Kalau SSH sudah ada di daftar, barulah aktifkan:

```bash
sudo ufw enable
```

UFW akan bertanya apakah kamu yakin, karena perintah ini bisa memutus sesi SSH yang sedang berjalan. Ketik `y` lalu Enter. Setelah itu cek statusnya:

```bash
sudo ufw status verbose
```

Outputnya kira kira seperti ini:

```
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing)
New profiles: skip

To                         Action      From
--                         ------      ----
22/tcp                     ALLOW IN    Anywhere
22/tcp (v6)                ALLOW IN    Anywhere (v6)
```

Kebijakan `deny (incoming)` berarti semua yang tidak diizinkan secara eksplisit akan ditolak. Kebijakan `allow (outgoing)` berarti server tetap bebas menghubungi internet, misalnya untuk update paket.

## Membuka Port untuk Web Server

VPS yang menjalankan website butuh port HTTP dan HTTPS. Buka keduanya:

```bash
sudo ufw allow http
sudo ufw allow https
```

Perintah `allow http` membuka port 80 TCP, dan `allow https` membuka port 443 TCP. Keduanya memakai profil bawaan yang sudah dikenal UFW. Kamu bisa menulis angka portnya langsung kalau lebih suka eksplisit:

```bash
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
```

Setelah aturan ditambahkan, tidak perlu restart apa pun. UFW langsung menerapkannya.

## Membuka Port dari Alamat Tertentu Saja

Ada layanan yang tidak boleh dibuka untuk semua orang, tapi harus bisa diakses dari satu tempat. Contoh paling umum adalah database. MySQL di port 3306 sebaiknya tidak terekspos ke internet sama sekali, tapi kalau kamu memang butuh akses remote dari kantor, batasi ke satu alamat IP:

```bash
sudo ufw allow from 203.0.113.50 to any port 3306 proto tcp
```

Aturan ini hanya mengizinkan alamat IP 203.0.113.50 mengakses port 3306. Alamat lain tetap ditolak.

Pola yang sama berlaku untuk panel admin atau layanan internal lain. Prinsipnya: buka seminimal mungkin, untuk sesedikit orang mungkin.

## Menolak Port yang Tidak Perlu

Kadang ada aturan yang terlanjur terbuka dan harus ditutup lagi. Untuk menolak koneksi ke satu port, gunakan `deny`:

```bash
sudo ufw deny 23/tcp
```

Port 23 adalah Telnet, protokol lama yang tidak terenkripsi dan tidak boleh dipakai lagi. Kalau ada layanan lama yang masih mendengarkan di port itu, perintah di atas menutup aksesnya dari luar.

Untuk menghapus aturan yang sudah tidak dibutuhkan, lihat dulu nomornya:

```bash
sudo ufw status numbered
```

Outputnya memberi nomor di tiap baris. Hapus berdasarkan nomor:

```bash
sudo ufw delete 3
```

Selalu cek lagi dengan `sudo ufw status` sesudah menghapus, karena nomor aturan bergeser setelah satu aturan dihapus.

## Membatasi Brute Force SSH dengan Rate Limit

Bot akan mencoba menebak password SSH kamu ribuan kali sehari. UFW punya fitur pembatasan kecepatan yang sederhana dan efektif:

```bash
sudo ufw limit OpenSSH
```

Aturan `limit` mengizinkan koneksi normal, tapi menolak alamat IP yang mencoba terhubung lebih dari enam kali dalam 30 detik. Ini bukan pengganti kunci SSH dan password yang kuat, tapi cukup untuk membuat serangan brute force otomatis jadi tidak efektif.

Kalau kamu sudah memakai kunci SSH dan menonaktifkan login password, aturan ini tetap layak dipasang sebagai lapisan tambahan.

## Membaca Log UFW

UFW mencatat koneksi yang diblokir. Log ini berguna saat ada layanan yang tiba tiba tidak bisa diakses dan kamu curiga firewall yang menahannya.

```bash
sudo tail -f /var/log/ufw.log
```

Baris log yang diblokir biasanya mengandung kata `[UFW BLOCK]`. Perhatikan kolom `DPT`, yaitu destination port. Kalau aplikasi kamu gagal terhubung dan log menunjukkan blokir di port yang sama, berarti kamu lupa membuka port itu.

Untuk melihat ringkasan jumlah blokir per port, perintah ini membantu:

```bash
sudo grep "UFW BLOCK" /var/log/ufw.log | grep -o "DPT=[0-9]*" | sort | uniq -c | sort -rn | head
```

Kamu akan langsung melihat port mana yang paling sering dipindai bot, dan biasanya port 22 selalu di posisi atas.

## Kesalahan Umum Pemula dan Cara Menghindarinya

**1. Mengaktifkan UFW sebelum mengizinkan SSH.** Ini kesalahan paling fatal dan paling sering. Server terkunci, kamu tidak bisa masuk, dan perbaikannya butuh akses konsol dari penyedia VPS. Aturan emasnya: SSH dulu, baru `ufw enable`.

**2. Membuka port database ke semua orang.** `sudo ufw allow 3306` membuka MySQL untuk seluruh internet. Bot pemindai akan menemukannya dalam hitungan jam dan mulai menebak password. Database sebaiknya tidak dibuka sama sekali, atau dibatasi ke satu IP seperti contoh di atas.

**3. Mengizinkan port berdasarkan nomor tanpa protokol.** `sudo ufw allow 8080` membuka port 8080 untuk TCP dan UDP sekaligus. Lebih aman menulis `8080/tcp` kalau memang hanya butuh TCP. Semakin sempit aturannya, semakin kecil permukaan serangannya.

**4. Lupa aturan IPv6.** UFW secara default juga membuat aturan IPv6. Kalau kamu menonaktifkan IPv6 di file konfigurasi tapi lupa menyelaraskan aturan, bisa ada celah atau justru layanan yang tidak bisa diakses lewat IPv6. Cek di `/etc/default/ufw`, pastikan baris `IPV6=yes` sesuai dengan kondisi server kamu.

**5. Tidak pernah mengecek status setelah mengubah aturan.** Aturan yang salah ketik tetap tersimpan diam diam. Biasakan menjalankan `sudo ufw status verbose` setelah setiap perubahan, dan pastikan hanya port yang memang dibutuhkan yang berstatus ALLOW.

**6. Mengandalkan firewall sebagai satu satunya keamanan.** Firewall menutup pintu, tapi tidak memperbaiki password lemah, software yang tidak diupdate, atau aplikasi yang rentan. UFW adalah lapisan pertama, bukan satu satunya. Kunci SSH, update rutin, dan backup tetap wajib.

## Langkah Praktis: Amankan VPS Kamu Hari Ini

Kalau VPS kamu masih tanpa firewall, ikuti urutan ini sekarang. Butuh waktu kurang dari sepuluh menit.

Pertama, pastikan kamu punya akses konsol web dari penyedia VPS sebagai jalan darurat, untuk berjaga jaga kalau terjadi kesalahan.

Kedua, izinkan SSH dan aktifkan UFW:

```bash
sudo ufw allow OpenSSH
sudo ufw enable
```

Ketiga, buka port web kalau server kamu menjalankan website:

```bash
sudo ufw allow http
sudo ufw allow https
```

Keempat, pasang pembatas brute force untuk SSH:

```bash
sudo ufw limit OpenSSH
```

Kelima, verifikasi semuanya:

```bash
sudo ufw status verbose
```

Pastikan hanya SSH, HTTP, dan HTTPS yang terbuka. Kalau ada port lain yang muncul dan kamu tidak mengenalnya, cari tahu layanan apa yang mendengarkannya sebelum memutuskan untuk menutupnya:

```bash
sudo ss -tulpn
```

Perintah ini menampilkan semua port yang sedang didengarkan server beserta nama prosesnya. Cocokkan dengan aturan UFW kamu, dan tutup yang tidak perlu.

Setelah firewall aktif, langkah berikutnya yang layak dikerjakan adalah menyiapkan kunci SSH dan menonaktifkan login password. Firewall menjaga pintunya tetap tertutup, kunci SSH memastikan hanya kamu yang pegang kuncinya.
