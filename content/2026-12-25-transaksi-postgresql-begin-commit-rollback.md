---
title: Transaksi PostgreSQL: BEGIN, COMMIT, dan ROLLBACK
description: Pelajari transaksi PostgreSQL dengan BEGIN, COMMIT, dan ROLLBACK lewat contoh transfer saldo, savepoint, locking, dan kesalahan pemula yang sering terjadi.
cover: /assets/img/covers/transaksi-postgresql-begin-commit-rollback.jpg
date: 2026-12-25
tags: [PostgreSQL, Database, SQL, Laravel, Tutorial]
faq:
  - Apa fungsi BEGIN, COMMIT, dan ROLLBACK di PostgreSQL?
  - BEGIN memulai transaksi, COMMIT menyimpan semua perubahan di dalam transaksi secara permanen, dan ROLLBACK membatalkan semua perubahan sejak BEGIN. Ketiganya dipakai agar rangkaian query berhasil semua atau gagal semua.
  - Apa yang terjadi kalau query error di tengah transaksi PostgreSQL?
  - Transaksi masuk keadaan aborted dan query berikutnya ditolak sampai kamu menjalankan ROLLBACK. Di PostgreSQL, satu error membuat seluruh transaksi tidak bisa dilanjutkan kecuali kamu memakai savepoint sebelum error terjadi.
  - Kapan harus memakai transaksi database?
  - Pakai transaksi saat beberapa perubahan harus dianggap satu kesatuan, misalnya transfer saldo, checkout, potong stok, dan pembuatan invoice. Kalau hanya satu query UPDATE sederhana, transaksi eksplisit biasanya tidak diperlukan.
  - Apa bedanya ROLLBACK dan ROLLBACK TO SAVEPOINT?
  - ROLLBACK membatalkan seluruh transaksi. ROLLBACK TO SAVEPOINT hanya membatalkan perubahan setelah titik savepoint tertentu, lalu transaksi masih bisa dilanjutkan dan diakhiri dengan COMMIT.
---

Bayangkan aplikasi dompet digital memindahkan saldo Rp100.000 dari akun A ke akun B. Query pertama mengurangi saldo A dan berhasil. Query kedua menambah saldo B, tetapi server mati sebelum query itu selesai. Hasilnya uang hilang dari A dan tidak pernah sampai ke B.

Masalah seperti ini bukan diselesaikan dengan berharap server tidak mati. Solusinya adalah transaksi database. Di PostgreSQL, transaksi membuat beberapa query diperlakukan sebagai satu kesatuan: semuanya tersimpan, atau semuanya dibatalkan. Tiga perintah yang wajib kamu kuasai adalah `BEGIN`, `COMMIT`, dan `ROLLBACK`.

## Apa Itu Transaksi di PostgreSQL

Transaksi adalah rangkaian operasi database yang dianggap satu pekerjaan utuh. PostgreSQL menjamin sifat ACID, yaitu atomicity, consistency, isolation, dan durability. Untuk pemula, yang paling terasa adalah atomicity: tidak ada hasil setengah jadi.

Tanpa transaksi eksplisit, setiap query yang kamu jalankan sebenarnya dibungkus transaksi sendiri oleh PostgreSQL. Begitu satu `UPDATE` selesai, perubahan langsung permanen. Itu cukup untuk query tunggal, tetapi berbahaya untuk proses yang terdiri dari beberapa langkah yang saling bergantung.

Contoh proses yang seharusnya memakai transaksi:

- Transfer saldo antar akun.
- Checkout yang mengurangi stok, membuat order, dan mencatat pembayaran.
- Registrasi yang membuat user, profil, dan pengaturan awal.
- Impor data yang harus masuk semua atau tidak sama sekali.

## Menyiapkan Tabel Contoh

Kita pakai contoh transfer saldo. Buat tabel akun sederhana, lalu isi dua baris data.

```sql
CREATE TABLE accounts (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name TEXT NOT NULL,
    balance BIGINT NOT NULL CHECK (balance >= 0)
);

INSERT INTO accounts (name, balance) VALUES
    ('Rama', 500000),
    ('Sari', 200000);
```

Saldo saya simpan sebagai `BIGINT` dalam satuan rupiah penuh, bukan `FLOAT`. Untuk uang, hindari tipe floating point karena bisa menimbulkan selisih pembulatan. Kalau aplikasi kamu menangani sen atau mata uang asing, gunakan `NUMERIC(19, 2)` atau simpan nilai terkecil sebagai integer.

## BEGIN, COMMIT, dan ROLLBACK Dasar

Sekarang pindahkan Rp100.000 dari Rama ke Sari di dalam satu transaksi.

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 100000
WHERE name = 'Rama';

UPDATE accounts
SET balance = balance + 100000
WHERE name = 'Sari';

COMMIT;
```

`BEGIN` membuka transaksi. Dua `UPDATE` di tengah belum menjadi perubahan final bagi sesi lain. `COMMIT` menutup transaksi dan menyimpan keduanya sekaligus. Setelah commit, saldo Rama menjadi 400.000 dan saldo Sari menjadi 300.000.

Kalau di tengah jalan kamu berubah pikiran atau menemukan data tidak valid, batalkan semuanya dengan `ROLLBACK`.

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 100000
WHERE name = 'Rama';

-- Ternyata akun tujuan salah, batalkan semua perubahan.
ROLLBACK;

SELECT name, balance FROM accounts ORDER BY id;
```

Saldo Rama kembali seperti sebelum transaksi dimulai. Inilah inti transaksi: perubahan di dalam blok belum final sampai kamu sendiri yang memutuskannya lewat `COMMIT`.

Satu hal penting, transaksi yang dibuka terlalu lama itu buruk. Selama transaksi belum selesai, PostgreSQL harus menyimpan versi baris lama dan lock bisa menahan sesi lain. Jadi jangan membuka transaksi lalu menunggu user mengisi form, memanggil API eksternal yang lambat, atau tidur dengan `pg_sleep`. Transaksi harus pendek: buka, kerjakan query, tutup.

## Apa yang Terjadi Saat Query Error

Di PostgreSQL, satu query yang error membuat seluruh transaksi masuk keadaan aborted. Query berikutnya akan ditolak dengan pesan `current transaction is aborted, commands ignored until end of transaction block`. Kamu wajib mengakhiri transaksi dengan `ROLLBACK`.

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 999999999
WHERE name = 'Rama';
-- ERROR: new row violates check constraint karena saldo jadi negatif

UPDATE accounts
SET balance = balance + 100000
WHERE name = 'Sari';
-- ERROR: current transaction is aborted

ROLLBACK;
```

Perilaku ini sering mengejutkan pemula yang terbiasa dengan database lain. Di PostgreSQL tidak ada cerita query pertama gagal lalu query kedua tetap jalan di transaksi yang sama. Semuanya berhenti, dan itu sebenarnya bagus: keadaan data tidak pernah setengah benar.

Di aplikasi, pola ini berarti blok `try catch` kamu harus melakukan rollback saat ada exception. Framework biasanya sudah menangani ini, seperti contoh Laravel di bawah.

## Savepoint: Rollback Sebagian

Kadang kamu hanya ingin membatalkan sebagian langkah, bukan seluruh transaksi. Untuk itu ada `SAVEPOINT`. Kamu menandai titik di tengah transaksi, dan kalau langkah setelahnya gagal, kamu bisa mundur ke titik itu lalu melanjutkan transaksi.

```sql
BEGIN;

INSERT INTO accounts (name, balance) VALUES ('Budi', 75000);

SAVEPOINT sebelum_bonus;

UPDATE accounts
SET balance = balance - 999999999
WHERE name = 'Budi';
-- ERROR: saldo tidak boleh negatif

ROLLBACK TO SAVEPOINT sebelum_bonus;

-- Transaksi hidup lagi, Budi tetap terdaftar.
COMMIT;
```

Setelah `ROLLBACK TO SAVEPOINT`, error tadi dibersihkan dan transaksi bisa dilanjutkan. Akun Budi tetap tersimpan karena insert terjadi sebelum savepoint. Savepoint berguna untuk proses panjang seperti impor data per baris: satu baris rusak tidak harus menggagalkan ribuan baris lain.

## Transaksi Saja Tidak Cukup: Tambahkan Locking

Ada jebakan yang lebih halus. Misalkan dua request transfer berjalan bersamaan dan keduanya membaca saldo Rama sebesar 500.000. Keduanya merasa saldo cukup, lalu keduanya mengurangi 400.000. Transaksi saja tidak otomatis mencegah ini, karena secara bawaan PostgreSQL memakai level isolasi Read Committed: setiap query melihat data terbaru yang sudah commit, tetapi bacaanmu bisa basi begitu query selesai.

Pola yang benar untuk transfer adalah mengunci baris akun dengan `SELECT ... FOR UPDATE`, lalu memeriksa saldo setelah lock didapat.

```sql
BEGIN;

SELECT id, balance
FROM accounts
WHERE name IN ('Rama', 'Sari')
ORDER BY id
FOR UPDATE;

-- Di aplikasi, periksa saldo Rama di sini.
-- Kalau kurang dari 100000, jalankan ROLLBACK.

UPDATE accounts SET balance = balance - 100000 WHERE name = 'Rama';
UPDATE accounts SET balance = balance + 100000 WHERE name = 'Sari';

COMMIT;
```

`FOR UPDATE` membuat transaksi lain yang ingin mengubah atau mengunci baris yang sama harus menunggu sampai transaksi ini selesai. Perhatikan juga `ORDER BY id`: selalu kunci baris dalam urutan yang konsisten. Kalau satu transaksi mengunci Rama lalu Sari, sedangkan transaksi lain mengunci Sari lalu Rama, keduanya bisa saling menunggu selamanya. Itu namanya deadlock, dan PostgreSQL akan membatalkan salah satunya dengan error. Urutan lock yang konsisten adalah cara paling sederhana menghindarinya.

## Contoh di Laravel dengan DB::transaction

Di aplikasi nyata kamu jarang menulis `BEGIN` manual. Di Laravel, gunakan `DB::transaction` dengan closure. Kalau closure selesai tanpa exception, Laravel melakukan commit. Kalau ada exception, Laravel melakukan rollback lalu melempar ulang exception itu.

```php
use Illuminate\Support\Facades\DB;
use RuntimeException;

public function transfer(int $fromId, int $toId, int $amount): void
{
    DB::transaction(function () use ($fromId, $toId, $amount) {
        $accounts = DB::table('accounts')
            ->whereIn('id', [$fromId, $toId])
            ->orderBy('id')
            ->lockForUpdate()
            ->get()
            ->keyBy('id');

        if ($accounts[$fromId]->balance < $amount) {
            throw new RuntimeException('Saldo tidak cukup.');
        }

        DB::table('accounts')
            ->where('id', $fromId)
            ->decrement('balance', $amount);

        DB::table('accounts')
            ->where('id', $toId)
            ->increment('balance', $amount);
    }, attempts: 3);
}
```

Beberapa detail di kode ini penting. `lockForUpdate` adalah padanan `FOR UPDATE`. Urutan `orderBy('id')` menjaga konsistensi lock seperti dibahas sebelumnya. Parameter `attempts: 3` menyuruh Laravel mengulang transaksi sampai tiga kali kalau terjadi deadlock, karena deadlock memang bisa selesai hanya dengan mencoba lagi. Dan karena pengecekan saldo dilakukan setelah lock, tidak ada celah dua request membaca saldo yang sama.

Satu peringatan: jangan memanggil API eksternal atau mengirim email di dalam closure transaksi. Proses luar yang lambat menahan lock, dan kalau transaksi kemudian rollback, email bisa terkirim untuk order yang tidak pernah ada. Kerjakan hal di luar database setelah commit, misalnya lewat `DB::afterCommit` atau queue job.

## Kesalahan Umum Pemula

Ini kesalahan yang paling sering saya lihat soal transaksi:

- **Lupa commit atau rollback.** Transaksi menggantung menahan lock dan membuat query orang lain menunggu tanpa pesan error yang jelas. Di psql, prompt berubah menjadi `=*#` sebagai tanda kamu sedang di dalam transaksi.
- **Membuka transaksi terlalu lama.** Menunggu input user atau memanggil API di dalam transaksi membuat lock tertahan dan database cepat sesak saat traffic naik.
- **Mengira transaksi otomatis mencegah race condition.** Tanpa `FOR UPDATE` atau constraint yang tepat, dua transaksi tetap bisa membaca saldo yang sama. Transaksi dan locking adalah dua hal berbeda yang sering harus dipakai bersamaan.
- **Menelan exception di dalam transaksi.** Kalau kamu menangkap error lalu tetap commit, data setengah jadi bisa tersimpan. Biarkan exception naik supaya framework melakukan rollback, atau rollback secara eksplisit.
- **Memakai transaksi untuk satu query sederhana.** Satu `UPDATE` sudah atomik dengan sendirinya. Transaksi manual hanya menambah kompleksitas tanpa manfaat.
- **Tidak punya constraint di database.** Pengecekan di aplikasi saja tidak cukup. `CHECK (balance >= 0)` adalah pagar terakhir yang tetap bekerja walaupun ada bug di kode.

## Langkah Praktis yang Bisa Langsung Dicoba

Buka psql di database latihan, lalu jalankan urutan ini. Pertama buat tabel `accounts` dan data contoh seperti di atas. Kedua, jalankan transfer dengan `BEGIN` dan `COMMIT`, lalu periksa saldo berubah. Ketiga, ulangi transfer yang sama tetapi akhiri dengan `ROLLBACK`, dan buktikan saldo tidak berubah. Keempat, sengaja buat error dengan mengurangi saldo melebihi isi, lihat pesan transaksi aborted, lalu pulihkan dengan `ROLLBACK`. Terakhir, coba contoh savepoint dan perhatikan insert sebelum savepoint tetap tersimpan.

Kalau lima percobaan itu sudah kamu jalankan sendiri, kamu sudah memegang fondasi transaksi PostgreSQL yang dipakai aplikasi produksi setiap hari. Setelah ini, topik lanjutan yang layak dipelajari adalah level isolasi seperti Repeatable Read dan Serializable, terutama untuk kasus yang tidak bisa diselesaikan hanya dengan lock baris.
