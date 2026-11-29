---
title: Cara Setting SSH Key: Login VPS Tanpa Password
description: Bosan ketik password tiap login VPS? Pelajari cara setting SSH key di Ubuntu: buat key pair, kirim public key, dan matikan login password dengan aman.
cover: /assets/img/covers/cara-setting-ssh-key-login-vps-tanpa-password.jpg
date: 2026-11-29
tags: [ssh, ssh-key, vps, ubuntu, keamanan-server]
faq:
  - Apa itu SSH key dan kenapa lebih aman dari password?
  - SSH key adalah sepasang kunci kriptografi: private key disimpan di laptop kamu dan public key disimpan di server. Login hanya berhasil kalau keduanya cocok, dan private key tidak pernah dikirim ke server. Brute force password jadi tidak mungkin karena server tidak lagi menerima password.
  - Di mana file SSH key disimpan setelah dibuat dengan ssh-keygen?
  - Secara default di folder ~/.ssh di laptop kamu: id_ed25519 sebagai private key dan id_ed25519.pub sebagai public key. Jangan pernah membagikan isi file private key ke siapa pun, termasuk lewat chat atau email.
  - Kenapa login SSH key gagal dengan error Permission denied (publickey)?
  - Penyebab paling umum adalah permission folder dan file yang salah di server. Folder ~/.ssh harus 700, file authorized_keys harus 600, dan pemiliknya harus user yang login. Periksa juga isi authorized_keys, jangan sampai ada baris yang terpotong saat disalin.
  - Apakah aman mematikan login password di VPS setelah SSH key jalan?
  - Aman, asal kamu sudah membuktikan login SSH key berhasil dan punya cadangan private key di tempat lain. Jangan matikan password sebelum login key berhasil diuji dari terminal baru, karena kalau key hilang kamu terkunci di luar server.
---

Dulu setiap kali aku mau cek server, ritualnya selalu sama: ketik `ssh user@ip-vps`, lalu ketik password panjang yang susah diingat, lalu salah ketik, lalu ulang lagi. Sekali dua kali tidak masalah. Tapi kalau sehari login lima kali ke tiga server berbeda, password itu jadi beban yang bikin malas. Sampai akhirnya aku pindah ke SSH key, dan sejak itu login ke VPS cuma butuh satu perintah tanpa password sama sekali.

Artikel ini menjelaskan cara setting SSH key dari nol: membuat key pair di laptop, mengirim public key ke VPS Ubuntu, menguji login, lalu mematikan login password supaya server lebih aman. Semua langkah di sini kupakai sendiri di server yang menjalankan blog ini.

## Kenapa SSH key lebih aman dari password

Password punya dua kelemahan mendasar. Pertama, password bisa ditebak. Bot di internet memindai alamat IP publik dan mencoba ribuan kombinasi username dan password umum setiap hari. Kalau passwordmu lemah atau bocor di satu layanan lain, servermu bisa jebol tanpa kamu sadar. Kedua, password harus diketik dan dikirim setiap kali login, jadi ada saja celah untuk dicuri, misalnya lewat keylogger atau terminal yang kamu tinggalkan terbuka.

SSH key bekerja dengan cara yang berbeda. Kamu membuat sepasang kunci: private key yang disimpan rapat-rapat di laptop, dan public key yang ditaruh di server. Saat login, server mengirim tantangan acak yang hanya bisa dijawab oleh private key yang cocok. Private key tidak pernah dikirim ke server, jadi tidak ada yang bisa disadap di tengah jalan.

## Cara kerja SSH key secara singkat

Bayangkan public key seperti gembok yang kamu pasang di pintu server. Siapa pun boleh melihat gembok itu, tapi hanya private key di laptopmu yang bisa membukanya. Satu private key bisa membuka banyak gembok: kamu bisa menaruh public key yang sama di beberapa VPS sekaligus.

Di server, public key disimpan di file `~/.ssh/authorized_keys` milik user yang login. Di laptop, private key disimpan di `~/.ssh/id_ed25519` dan public key-nya di `~/.ssh/id_ed25519.pub`. Jangan pernah membagikan private key ke siapa pun. Kalau private key bocor, siapa pun yang memegangnya bisa login ke semua server yang memakai pasangan kunci itu.

## Langkah 1: buat key pair di laptop

Buka terminal di laptopmu, bukan di VPS. Jalankan perintah berikut:

```bash
ssh-keygen -t ed25519 -C "laptop-rama"
```

Opsi `-t ed25519` memilih algoritma Ed25519 yang cepat dan aman. Opsi `-C` menambahkan komentar supaya kamu bisa membedakan key ini dari key lain nanti, misalnya key laptop kantor dan key laptop pribadi.

Perintah ini akan bertanya tiga hal. Pertama, lokasi penyimpanan: tekan Enter saja untuk memakai lokasi default `~/.ssh/id_ed25519`. Kedua, passphrase: ini password pelindung untuk private key. Isi dengan passphrase yang kuat kalau laptopmu sering dibawa keluar rumah, atau kosongkan kalau kamu mau login benar-benar tanpa ketik apa pun. Aku pribadi memakai passphrase di laptop utama dan membiarkannya kosong di mesin yang hanya dipakai untuk deploy otomatis.

Kalau sudah ada key lama dengan nama yang sama, `ssh-keygen` akan bertanya apakah mau menimpa. Jangan tekan `y` sembarangan: cek dulu key lama itu masih dipakai untuk server lain atau tidak. Kalau ragu, buat key baru dengan nama berbeda:

```bash
ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519_vps -C "vps-ramadanadipa"
```

Setelah selesai, verifikasi dua file yang terbentuk:

```bash
ls -l ~/.ssh/
```

Kamu harus melihat `id_ed25519` (private key) dan `id_ed25519.pub` (public key). Periksa isi public key, formatnya satu baris panjang yang diawali `ssh-ed25519`:

```bash
cat ~/.ssh/id_ed25519.pub
```

## Langkah 2: kirim public key ke VPS

Cara paling mudah adalah `ssh-copy-id`. Perintah ini menyalin public key ke server dan menaruhnya di `authorized_keys` dengan permission yang benar:

```bash
ssh-copy-id -i ~/.ssh/id_ed25519.pub user@IP_VPS
```

Ganti `user` dengan username di VPS, misalnya `ubuntu` atau `root`, dan `IP_VPS` dengan alamat IP servermu. Perintah ini masih meminta password VPS untuk terakhir kalinya. Setelah itu, public key sudah terpasang.

Kalau `ssh-copy-id` tidak tersedia, misalnya di Windows tanpa OpenSSH lengkap, salin manual lewat terminal. Pertama tampilkan isi public key di laptop, salin satu baris penuh itu, lalu di VPS jalankan:

```bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh
nano ~/.ssh/authorized_keys
```

Tempel public key sebagai satu baris, simpan, lalu atur permission-nya:

```bash
chmod 600 ~/.ssh/authorized_keys
```

Perintah `chmod` di atas bukan hiasan. SSH server menolak key kalau permission folder atau file terlalu longgar, dan ini adalah sumber error paling umum yang dibahas di bagian bawah artikel ini.

## Langkah 3: uji login tanpa password

Jangan langsung menutup sesi lama. Buka terminal baru di laptop, lalu login seperti biasa:

```bash
ssh user@IP_VPS
```

Kalau semua benar, kamu langsung masuk tanpa diminta password. Kalau kamu mengisi passphrase saat membuat key, kamu akan diminta passphrase sekali. Itu normal, passphrase diminta oleh laptopmu sendiri, bukan oleh server.

Supaya passphrase tidak perlu diketik berulang kali dalam satu sesi kerja, aktifkan ssh-agent:

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
```

Setelah `ssh-add`, passphrase cukup diketik sekali sampai laptop dimatikan. Di macOS dan Linux desktop modern, ssh-agent biasanya sudah jalan otomatis.

Kalau login gagal dengan pesan `Permission denied (publickey)`, jangan panik dan jangan langsung mengulang dari nol. Jalankan SSH dengan mode verbose untuk melihat di mana prosesnya berhenti:

```bash
ssh -v user@IP_VPS
```

Cari baris yang menyebut `Offering public key` dan `Permission denied`. Biasanya masalahnya ada di permission atau isi `authorized_keys`, bukan di key-nya.

## Langkah 4: matikan login password di server

Setelah login dengan key terbukti berhasil dari terminal baru, barulah matikan login password. Ini langkah yang membuat server jauh lebih aman dari bot brute force. Buka konfigurasi SSH server di VPS:

```bash
sudo nano /etc/ssh/sshd_config
```

Cari dan ubah tiga baris ini:

```bash
PasswordAuthentication no
PubkeyAuthentication yes
PermitRootLogin prohibit-password
```

Baris `PasswordAuthentication no` mematikan login password untuk semua user. Baris `PubkeyAuthentication yes` memastikan login key tetap diizinkan. Baris `PermitRootLogin prohibit-password` melarang root login dengan password, tapi tetap mengizinkan root login dengan key kalau kamu memang membutuhkannya. Kalau kamu tidak pernah login sebagai root, ubah saja menjadi `PermitRootLogin no`.

Sebelum menyimpan, periksa dulu tidak ada baris duplikat yang bertentangan di bawah file. `sshd_config` memakai nilai pertama yang ditemukan untuk setiap pengaturan, jadi baris `PasswordAuthentication yes` yang terselip di bawah akan mengalahkan perubahanmu.

Setelah disimpan, uji dulu konfigurasi dan restart layanan SSH:

```bash
sudo sshd -t
sudo systemctl restart ssh
```

Perintah `sshd -t` memeriksa sintaks konfigurasi tanpa mengubah apa pun. Kalau tidak ada output, konfigurasinya valid. Jangan jalankan `systemctl restart ssh` sebelum `sshd -t` lolos, karena konfigurasi yang rusak bisa membuat layanan SSH gagal start.

Penting: jangan tutup terminal yang sedang login sebelum menguji login baru dari terminal lain. Kalau ada yang salah, kamu masih punya satu sesi aktif untuk memperbaikinya.

## Langkah 5: pakai SSH config supaya perintah lebih pendek

Mengetik `ssh user@192.0.2.10 -i ~/.ssh/id_ed25519_vps` setiap hari cepat membosankan. Buat file konfigurasi di laptop:

```bash
nano ~/.ssh/config
```

Isi dengan alias untuk setiap server:

```
Host blog
    HostName 192.0.2.10
    User ubuntu
    IdentityFile ~/.ssh/id_ed25519
    Port 22

Host toko
    HostName 203.0.113.45
    User ubuntu
    IdentityFile ~/.ssh/id_ed25519_vps
    Port 2222
```

Sekarang login cukup dengan `ssh blog` atau `ssh toko`. Perintah `scp` juga ikut memakai alias ini, misalnya `scp blog:~/backup.sql .` untuk mengunduh file dari server blog. Jaga permission file config ini tetap ketat:

```bash
chmod 600 ~/.ssh/config
```

## Kesalahan umum pemula dan cara menghindarinya

Kesalahan pertama: permission folder dan file di server salah. Aturannya baku, `~/.ssh` harus `700`, `authorized_keys` harus `600`, dan pemilik keduanya harus user yang login, bukan root. Kalau kamu menyalin key sebagai root ke folder user lain, pemilik file jadi root dan SSH menolak key itu diam-diam.

Kesalahan kedua: public key terpotong saat disalin manual. Public key harus satu baris penuh tanpa spasi yang hilang. Kalau kamu menyalin lewat terminal yang membungkus baris panjang, ujung key bisa terpotong. Selalu verifikasi dengan `ssh -v` dan bandingkan awal key di server dengan `cat ~/.ssh/id_ed25519.pub` di laptop.

Kesalahan ketiga: mematikan password sebelum login key teruji. Ini yang paling fatal karena kamu bisa terkunci di luar server sendiri. Aturannya sederhana, login key berhasil dari terminal baru dulu, baru ubah `sshd_config`. Kalau sudah telanjur terkunci, satu-satunya jalan adalah konsol darurat dari panel penyedia VPS.

Kesalahan keempat: private key disebar ke mana-mana. Private key bukan file yang boleh dikirim lewat chat, email, atau diunggah ke repo Git. Kalau kamu butuh akses dari laptop kedua, buat key pair baru di laptop itu dan tambahkan public key-nya ke server, jangan menyalin private key lama.

Kesalahan kelima: memakai key RSA 1024-bit yang sudah usang. Ed25519 sudah jadi standar yang direkomendasikan sekarang: key lebih pendek, lebih cepat, dan aman.

## Langkah praktis yang bisa langsung dicoba hari ini

Pertama, buat key Ed25519 di laptop dan kirim ke satu VPS dengan `ssh-copy-id`. Kedua, uji login dari terminal baru dan pastikan tidak diminta password. Ketiga, matikan `PasswordAuthentication` dan restart layanan SSH, lalu uji login sekali lagi. Keempat, buat alias di `~/.ssh/config` untuk server yang paling sering kamu buka. Kelima, simpan cadangan private key di tempat aman, misalnya password manager atau USB yang disimpan terpisah, supaya kamu tidak terkunci kalau laptop rusak.

Setelah selesai, bot brute force yang memindai servermu akan menemukan pintu yang tertutup rapat: tidak ada lagi password untuk ditebak. Loginmu lebih cepat, servermu lebih aman, dan ritual ketik password yang dulu membosankan itu akhirnya selesai.
