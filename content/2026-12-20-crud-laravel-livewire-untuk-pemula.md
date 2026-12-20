---
title: CRUD Laravel Livewire: Panduan Lengkap untuk Pemula
description: Belajar CRUD Laravel dengan Livewire dari nol: buat komponen, validasi form, edit dan hapus data tanpa reload, plus kesalahan pemula yang sering terjadi.
cover: /assets/img/covers/crud-laravel-livewire-untuk-pemula.jpg
date: 2026-12-20
tags: [Laravel, Livewire, CRUD, PHP, Tutorial]
faq:
  - Apa itu Livewire di Laravel?
  - Livewire adalah framework full stack untuk Laravel yang membuat halaman terasa interaktif seperti aplikasi JavaScript, padahal logikanya ditulis dengan PHP. Setiap aksi user mengirim request ke server, lalu Livewire memperbarui bagian halaman yang berubah tanpa reload penuh.
  - Livewire atau React, mana yang lebih cocok untuk CRUD Laravel?
  - Untuk CRUD internal seperti admin panel dan dashboard, Livewire biasanya lebih cepat selesai karena tidak perlu membuat API terpisah. React lebih cocok kalau frontend memang harus terpisah, misalnya aplikasi mobile dan web memakai API yang sama.
  - Kenapa tombol Livewire saya tidak bereaksi saat diklik?
  - Penyebab paling umum adalah direktif @livewireStyles dan @livewireScripts belum dipasang di layout, atau nama method di wire:click tidak sama dengan nama method di komponen. Cek juga console browser, biasanya error JavaScript terlihat di sana.
  - Bagaimana cara validasi form di Livewire?
  - Pakai atribut #[Validate] di properti komponen, atau panggil $this->validate() di dalam method simpan. Pesan error otomatis tersedia di Blade lewat direktif @error, sama seperti validasi form Laravel biasa.
---

CRUD adalah fitur pertama yang hampir selalu diminta klien: tambah data, tampilkan daftar, edit, lalu hapus. Di Laravel cara klasiknya memakai controller, route, dan form yang me-reload halaman setiap kali tombol ditekan. Itu sah dan tetap saya pakai di banyak tempat. Tapi untuk halaman admin yang terasa hidup, misalnya pencarian langsung saat mengetik dan form yang tidak pindah halaman, Livewire jauh lebih enak.

Artikel ini membuat CRUD lengkap untuk data produk dengan Laravel dan Livewire 3: daftar dengan pencarian dan pagination, tambah data, edit, hapus dengan konfirmasi, plus validasi form. Semua logika ditulis dengan PHP, tanpa menulis JavaScript sendiri.

## Kenapa Livewire Enak untuk CRUD

Livewire bekerja dengan cara sederhana. Komponen PHP menyimpan state, misalnya isi form dan kata kunci pencarian. Saat user mengetik atau mengklik tombol, Livewire mengirim request kecil ke server, menjalankan method PHP yang sesuai, lalu memperbarui tampilan yang berubah. Dari sisi user rasanya seperti aplikasi React, dari sisi developer kamu tetap menulis Blade dan PHP.

Keuntungan praktisnya untuk CRUD ada tiga. Pertama, tidak perlu membuat endpoint API dan mengatur token hanya untuk halaman admin sendiri. Kedua, validasi memakai aturan Laravel yang sudah kamu kenal. Ketiga, satu file komponen memegang logika dan tampilan satu fitur, jadi gampang dilacak saat ada bug.

Batasannya juga perlu jujur: setiap interaksi adalah request ke server, jadi Livewire bukan pilihan untuk animasi berat atau aplikasi yang harus jalan offline. Untuk admin panel, dashboard, dan form bertahap, dia pas.

## Persiapan: Install Livewire dan Buat Model

Anggap kamu sudah punya project Laravel yang jalan. Install Livewire lewat Composer:

```bash
composer require livewire/livewire
```

Livewire 3 otomatis menyuntikkan aset JavaScript dan CSS-nya ke halaman yang memakai komponen, jadi untuk pemakaian dasar kamu tidak perlu mengedit layout. Kalau nanti kamu butuh kontrol penuh, ada direktif `@livewireStyles` dan `@livewireScripts` yang bisa dipasang manual.

Sekarang buat model, migration, dan factory untuk produk:

```bash
php artisan make:model Product -mf
```

Isi migration dengan kolom sederhana:

```php
Schema::create('products', function (Blueprint $table) {
    $table->id();
    $table->string('name');
    $table->unsignedInteger('price');
    $table->unsignedInteger('stock')->default(0);
    $table->timestamps();
});
```

Jangan lupa daftarkan kolom yang boleh diisi massal di model:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;

class Product extends Model
{
    use HasFactory;

    protected $fillable = ['name', 'price', 'stock'];
}
```

Jalankan `php artisan migrate`, lalu buat komponen Livewire-nya:

```bash
php artisan make:livewire ProductManager
```

Perintah ini membuat dua file: `app/Livewire/ProductManager.php` untuk logika dan `resources/views/livewire/product-manager.blade.php` untuk tampilan.

## Menulis Komponen: State, Simpan, Edit, Hapus

Ini bagian intinya. Komponen menyimpan isi form sebagai properti publik, dan satu properti `$editingId` untuk membedakan mode tambah dan mode edit:

```php
<?php

namespace App\Livewire;

use App\Models\Product;
use Livewire\Attributes\Validate;
use Livewire\Component;
use Livewire\WithPagination;

class ProductManager extends Component
{
    use WithPagination;

    #[Validate('required|min:3|max:100')]
    public string $name = '';

    #[Validate('required|integer|min:0')]
    public int $price = 0;

    #[Validate('required|integer|min:0')]
    public int $stock = 0;

    public string $search = '';

    public ?int $editingId = null;

    public function updatedSearch(): void
    {
        $this->resetPage();
    }

    public function save(): void
    {
        $data = $this->validate();

        if ($this->editingId) {
            Product::findOrFail($this->editingId)->update($data);
            session()->flash('message', 'Produk berhasil diperbarui.');
        } else {
            Product::create($data);
            session()->flash('message', 'Produk berhasil ditambahkan.');
        }

        $this->resetForm();
    }

    public function edit(int $id): void
    {
        $product = Product::findOrFail($id);

        $this->editingId = $product->id;
        $this->name = $product->name;
        $this->price = $product->price;
        $this->stock = $product->stock;
    }

    public function delete(int $id): void
    {
        Product::findOrFail($id)->delete();

        session()->flash('message', 'Produk berhasil dihapus.');
    }

    public function cancelEdit(): void
    {
        $this->resetForm();
    }

    private function resetForm(): void
    {
        $this->reset(['name', 'price', 'stock', 'editingId']);
        $this->resetValidation();
    }

    public function render()
    {
        $products = Product::query()
            ->when($this->search, function ($query) {
                $query->where('name', 'like', '%' . $this->search . '%');
            })
            ->latest()
            ->paginate(10);

        return view('livewire.product-manager', [
            'products' => $products,
        ]);
    }
}
```

Beberapa hal yang patut diperhatikan. Atribut `#[Validate]` membuat aturan validasi menempel langsung di properti, dan `$this->validate()` mengembalikan data yang sudah bersih untuk disimpan. Method `updatedSearch()` otomatis dipanggil Livewire setiap kali properti `$search` berubah, dan di sana kita mereset pagination supaya user tidak terjebak di halaman kosong saat hasil pencarian menyusut. Trait `WithPagination` memberi method `resetPage()` dan membuat pagination bekerja tanpa reload.

## Tampilan Blade: Form dan Tabel

Sekarang isi file Blade-nya. Kuncinya ada di tiga direktif: `wire:model.live` untuk input yang langsung sinkron, `wire:submit` untuk form, dan `wire:click` untuk tombol:

```blade
<div>
    @if (session('message'))
        <div class="alert alert-success">{{ session('message') }}</div>
    @endif

    <form wire:submit="save">
        <div>
            <label>Nama Produk</label>
            <input type="text" wire:model="name">
            @error('name') <span>{{ $message }}</span> @enderror
        </div>

        <div>
            <label>Harga</label>
            <input type="number" wire:model="price">
            @error('price') <span>{{ $message }}</span> @enderror
        </div>

        <div>
            <label>Stok</label>
            <input type="number" wire:model="stock">
            @error('stock') <span>{{ $message }}</span> @enderror
        </div>

        <button type="submit">
            {{ $editingId ? 'Simpan Perubahan' : 'Tambah Produk' }}
        </button>

        @if ($editingId)
            <button type="button" wire:click="cancelEdit">Batal</button>
        @endif
    </form>

    <input type="text" wire:model.live.debounce.300ms="search"
           placeholder="Cari produk...">

    <table>
        <thead>
            <tr>
                <th>Nama</th>
                <th>Harga</th>
                <th>Stok</th>
                <th>Aksi</th>
            </tr>
        </thead>
        <tbody>
            @forelse ($products as $product)
                <tr wire:key="product-{{ $product->id }}">
                    <td>{{ $product->name }}</td>
                    <td>Rp{{ number_format($product->price, 0, ',', '.') }}</td>
                    <td>{{ $product->stock }}</td>
                    <td>
                        <button wire:click="edit({{ $product->id }})">Edit</button>
                        <button wire:click="delete({{ $product->id }})"
                                wire:confirm="Hapus produk ini?">
                            Hapus
                        </button>
                    </td>
                </tr>
            @empty
                <tr>
                    <td colspan="4">Belum ada produk.</td>
                </tr>
            @endforelse
        </tbody>
    </table>

    {{ $products->links() }}
</div>
```

Perhatikan `wire:model.live.debounce.300ms` pada kolom pencarian. Modifier `.live` membuat nilai terkirim ke server saat user mengetik, dan `.debounce.300ms` menunggu 300 milidetik setelah ketikan terakhir supaya server tidak dibanjiri request per huruf. Input form biasa cukup memakai `wire:model` tanpa `.live`, karena nilainya baru dibutuhkan saat tombol simpan ditekan.

Direktif `wire:confirm` pada tombol hapus menampilkan dialog konfirmasi bawaan browser sebelum method dijalankan. Sederhana, tapi menyelamatkan banyak data dari klik tidak sengaja. Terakhir, `wire:key` pada setiap baris tabel membantu Livewire melacak elemen mana yang berubah saat daftar diperbarui, jadi tampilan tidak tertukar.

## Memasang Komponen ke Route

Komponen Livewire bisa langsung dijadikan halaman penuh lewat route:

```php
<?php

use App\Livewire\ProductManager;
use Illuminate\Support\Facades\Route;

Route::get('/products', ProductManager::class)
    ->middleware('auth')
    ->name('products.index');
```

Dengan cara ini Livewire membungkus komponen memakai layout default `resources/views/components/layouts/app.blade.php`. Pastikan file layout itu ada dan memuat `{{ $slot }}` di dalam body. Kalau layout kamu berada di tempat lain, tambahkan atribut `#[Layout('layouts.app')]` di atas class komponen.

Satu catatan keamanan yang tidak boleh dilewatkan: route di atas saya beri middleware `auth` karena CRUD produk adalah halaman admin. Method publik di komponen Livewire bisa dipanggil dari browser, jadi jangan pernah percaya begitu saja pada ID yang dikirim. Untuk data milik user tertentu, selalu batasi query dengan kepemilikan, misalnya `auth()->user()->products()->findOrFail($id)`, dan pakai policy untuk otorisasi yang lebih serius.

## Kesalahan Umum Pemula

Pertama, lupa `wire:key` di dalam loop. Akibatnya setelah menghapus satu baris, baris lain bisa menampilkan data yang tertukar atau input kehilangan fokus. Solusinya selalu beri kunci unik per item seperti contoh di atas.

Kedua, memakai `wire:model.live` di semua input form. Setiap ketikan menjadi request ke server, halaman terasa berat, dan validasi bisa muncul sebelum user selesai mengetik. Pakai `.live` hanya untuk input yang memang harus bereaksi seketika, seperti pencarian dan filter.

Ketiga, menyimpan data besar di properti publik. Properti publik dikirim bolak-balik antara browser dan server di setiap request, jadi jangan taruh koleksi ribuan baris di sana. Ambil data di method `render()` seperti contoh, dan biarkan properti publik hanya berisi state kecil seperti isi form.

Keempat, mengandalkan validasi saja tanpa otorisasi. Validasi memastikan data berbentuk benar, tapi tidak memastikan user berhak mengubah data itu. Selalu cek kepemilikan atau policy di method `edit`, `save`, dan `delete` untuk aplikasi nyata.

Kelima, bingung kenapa perubahan tidak muncul. Biasanya karena view belum disimpan, cache Blade belum bersih, atau ada error JavaScript di console browser. Urutan cek saya: console browser dulu, lalu `php artisan view:clear`, terakhir baca log Laravel.

## Langkah Praktis untuk Mencoba Sendiri

Supaya tidak berhenti jadi bacaan, coba urutan ini di project latihanmu. Pertama, ikuti contoh di atas persis sampai CRUD produk jalan, termasuk pencarian dan pagination. Kedua, tambahkan kolom kategori dengan relasi `belongsTo` dan dropdown di form, ini latihan relasi yang paling sering dipakai di dunia nyata. Ketiga, tambahkan indikator loading dengan `wire:loading` pada tombol simpan supaya user tahu proses sedang berjalan. Keempat, pisahkan form menjadi komponen anak dan kirim event ke komponen induk memakai atribut `#[On]` saat data tersimpan, supaya kamu merasakan cara komponen Livewire berkomunikasi.

Kalau empat langkah itu beres, kamu sudah memegang pola yang dipakai mayoritas admin panel Laravel modern. Dari sana, naik kelasnya tinggal soal kerapian: pisahkan query ke service class, tambahkan policy, dan tulis test untuk method komponen memakai helper `Livewire::test()`.

CRUD dengan Livewire terasa seperti jalan pintas, tapi sebenarnya dia hanya menghilangkan pekerjaan berulang yang memang tidak perlu kamu tulis ulang: route untuk setiap aksi, JavaScript untuk memperbarui tabel, dan sinkronisasi state form. Logika bisnisnya tetap PHP yang kamu kenal. Itu kombinasi yang membuat saya terus memakainya untuk halaman admin sampai sekarang.
