---
title: Dark Mode Next.js dengan Tailwind CSS: Panduan Lengkap
description: Panduan dark mode Next.js dengan Tailwind CSS dan next-themes: toggle tema, ikut sistem, simpan pilihan user, dan bebas kedip putih saat halaman dimuat.
cover: /assets/img/covers/dark-mode-nextjs-tailwind-css.jpg
date: 2026-12-23
tags: [Next.js, Tailwind CSS, React, Dark Mode, Tutorial]
faq:
  - Kenapa class dark: di Tailwind tidak bekerja di Next.js?
  - Biasanya karena strategi dark mode Tailwind masih mengikuti media query sistem, bukan class. Di Tailwind CSS v4 tambahkan @custom-variant dark di globals.css, sedangkan di Tailwind v3 atur darkMode menjadi class di tailwind.config.js.
  - Apa fungsi suppressHydrationWarning di dark mode Next.js?
  - Atribut itu memberi tahu React agar tidak protes ketika class tema di tag html berubah sebelum hydration, misalnya dari terang ke gelap. Tanpa atribut ini, console akan menampilkan peringatan hydration mismatch.
  - Bagaimana cara dark mode mengikuti pengaturan sistem user?
  - Pakai opsi defaultTheme system dan enableSystem di ThemeProvider dari next-themes. Tema awal akan mengikuti prefers-color-scheme dari perangkat user, dan user tetap bisa menggantinya manual lewat toggle.
  - Apakah pilihan dark mode tersimpan setelah halaman ditutup?
  - Ya, kalau memakai next-themes. Pilihan tema disimpan di localStorage browser, jadi saat user kembali, tema terakhir langsung dipakai tanpa perlu memilih ulang.
---

Dark mode kelihatannya fitur kecil: satu tombol, dua palet warna. Tapi di Next.js, fitur ini punya tiga jebakan yang tidak terlihat dari luar. Pertama, halaman bisa berkedip putih sepersekian detik sebelum berubah gelap. Kedua, React bisa protes soal hydration mismatch. Ketiga, class `dark:` dari Tailwind bisa diam saja tidak bekerja walaupun kodenya terlihat benar.

Artikel ini membahas cara membuat dark mode di Next.js App Router dengan Tailwind CSS yang benar dari awal: toggle yang bekerja, pilihan user tersimpan, tema awal mengikuti sistem, dan tidak ada kedip putih. Saya pakai library `next-themes` karena ia menyelesaikan bagian yang paling rawan salah, yaitu membaca tema sebelum halaman digambar browser.

## Cara Kerja Dark Mode Berbasis Class

Ada dua strategi dark mode di Tailwind. Strategi pertama mengikuti media query `prefers-color-scheme`, artinya tema ditentukan sistem operasi user dan tidak bisa diganti lewat tombol. Strategi kedua berbasis class: Tailwind menerapkan gaya `dark:` hanya kalau ada class `dark` di elemen induk, biasanya di tag `html`.

Untuk tombol toggle, kamu butuh strategi class. Tugas kita cuma tiga: menambahkan atau menghapus class `dark` di `html`, mengingat pilihan user, dan menentukan tema awal sebelum halaman tampil. `next-themes` mengurus ketiganya, termasuk menyisipkan script kecil yang berjalan sebelum render pertama supaya tidak ada kedip.

## Langkah 1: Install next-themes

Di project Next.js yang sudah punya Tailwind, jalankan:

```bash
npm install next-themes
```

Tidak ada konfigurasi lain untuk library ini. Lanjut ke langkah berikutnya, dan ini langkah yang paling sering dilewatkan orang.

## Langkah 2: Aktifkan Strategi Class di Tailwind

Bagian ini beda tergantung versi Tailwind yang kamu pakai, dan salah di sini adalah penyebab nomor satu keluhan "dark mode saya tidak jalan".

Kalau kamu memakai Tailwind CSS v4, yang jadi bawaan `create-next-app` sekarang, tidak ada lagi file `tailwind.config.js`. Strategi class diaktifkan lewat CSS di `app/globals.css`:

```css
@import "tailwindcss";

@custom-variant dark (&:where(.dark, .dark *));
```

Baris `@custom-variant` itu mengubah arti varian `dark:` dari "ikuti media query sistem" menjadi "ikuti class `dark` di elemen induk". Tanpa baris ini, tombol toggle akan mengubah class di `html`, tapi tidak ada gaya yang berubah. Ini persis jebakan yang saya sebut di awal.

Kalau project kamu masih Tailwind v3, pengaturannya ada di `tailwind.config.js`:

```js
/** @type {import('tailwindcss').Config} */
module.exports = {
  darkMode: "class",
  content: [
    "./app/**/*.{js,ts,jsx,tsx,mdx}",
    "./components/**/*.{js,ts,jsx,tsx,mdx}",
  ],
  theme: {
    extend: {},
  },
  plugins: [],
};
```

Pilih salah satu sesuai versi kamu, jangan dua-duanya.

## Langkah 3: Buat ThemeProvider

`next-themes` menyediakan komponen `ThemeProvider`, tapi ia harus berjalan di client. Di App Router, pola standarnya adalah membuat file wrapper kecil dengan `"use client"`:

```tsx
// app/providers.tsx
"use client";

import { ThemeProvider } from "next-themes";
import type { ReactNode } from "react";

export default function Providers({ children }: { children: ReactNode }) {
  return (
    <ThemeProvider attribute="class" defaultTheme="system" enableSystem>
      {children}
    </ThemeProvider>
  );
}
```

Tiga prop itu masing-masing punya tugas. `attribute="class"` menyuruh library menaruh tema sebagai class di tag `html`, yang memang dibutuhkan Tailwind. `defaultTheme="system"` membuat kunjungan pertama mengikuti pengaturan perangkat user. `enableSystem` mengaktifkan deteksi `prefers-color-scheme` itu sendiri.

Lalu pasang provider ini di root layout, dan jangan lupa `suppressHydrationWarning` di tag `html`:

```tsx
// app/layout.tsx
import type { ReactNode } from "react";
import Providers from "./providers";
import "./globals.css";

export default function RootLayout({ children }: { children: ReactNode }) {
  return (
    <html lang="id" suppressHydrationWarning>
      <body className="bg-white text-zinc-900 dark:bg-zinc-950 dark:text-zinc-100">
        <Providers>{children}</Providers>
      </body>
    </html>
  );
}
```

Kenapa `suppressHydrationWarning` wajib? Karena script dari `next-themes` mengubah class di `html` sebelum React melakukan hydration. HTML dari server tidak punya class `dark`, tapi di browser class itu sudah ada. React melihat perbedaan dan menganggapnya error. Atribut ini memberi tahu React bahwa perbedaan di elemen `html` itu disengaja. Perhatikan, atribut ini hanya menekan peringatan satu tingkat di elemen itu saja, bukan menyembunyikan semua error hydration di aplikasi kamu.

## Langkah 4: Buat Tombol Toggle

Tombol toggle membaca tema aktif lewat hook `useTheme`, lalu menggantinya saat diklik:

```tsx
// components/theme-toggle.tsx
"use client";

import { useEffect, useState } from "react";
import { useTheme } from "next-themes";

export default function ThemeToggle() {
  const { resolvedTheme, setTheme } = useTheme();
  const [mounted, setMounted] = useState(false);

  useEffect(() => {
    setMounted(true);
  }, []);

  if (!mounted) {
    return (
      <button aria-label="Ganti tema" className="h-9 w-9 rounded-full border" />
    );
  }

  const isDark = resolvedTheme === "dark";

  return (
    <button
      onClick={() => setTheme(isDark ? "light" : "dark")}
      aria-label={isDark ? "Aktifkan mode terang" : "Aktifkan mode gelap"}
      className="h-9 w-9 rounded-full border border-zinc-300 text-lg dark:border-zinc-700"
    >
      {isDark ? "☀" : "☾"}
    </button>
  );
}
```

Ada dua detail penting di kode ini. Pertama, saya pakai `resolvedTheme`, bukan `theme`. Nilai `theme` bisa berisi `"system"`, sedangkan `resolvedTheme` selalu `"light"` atau `"dark"` setelah sistem dibaca. Kalau kamu membandingkan `theme === "dark"` saat tema masih `"system"`, tombolmu akan salah membaca keadaan.

Kedua, pola `mounted`. Di render pertama di server, komponen belum tahu tema user, jadi menampilkan ikon matahari atau bulan sama-sama tebakan. Kalau tebakan server beda dengan keadaan di browser, React lagi-lagi protes hydration mismatch. Solusinya: render tombol kosong dengan ukuran yang sama sampai komponen terpasang di browser, baru tampilkan ikon yang benar. Ukuran yang sama penting supaya layout tidak bergeser.

Taruh tombol ini di navbar atau header kamu, dan dark mode sebenarnya sudah jadi. Sisanya tinggal memberi pasangan warna `dark:` di komponen lain.

## Langkah 5: Beri Pasangan Warna di Komponen

Pola penulisannya sederhana: tulis gaya mode terang seperti biasa, lalu tambahkan varian `dark:` untuk mode gelap.

```tsx
export default function KartuArtikel() {
  return (
    <article className="rounded-xl border border-zinc-200 bg-white p-6 shadow-sm dark:border-zinc-800 dark:bg-zinc-900">
      <h2 className="text-xl font-semibold text-zinc-900 dark:text-zinc-50">
        Judul Artikel
      </h2>
      <p className="mt-2 text-zinc-600 dark:text-zinc-400">
        Ringkasan singkat artikel yang tetap terbaca di dua tema.
      </p>
      <a
        href="#"
        className="mt-4 inline-block text-blue-600 hover:underline dark:text-blue-400"
      >
        Baca selengkapnya
      </a>
    </article>
  );
}
```

Perhatikan pilihan warnanya. Di mode gelap saya tidak memakai hitam pekat untuk kartu, melainkan `zinc-900` di atas latar `zinc-950`. Selisih satu tingkat ini yang memberi kesan kartu terangkat dari latar, sama seperti bayangan bekerja di mode terang. Teks sekunder juga jangan pakai abu yang terlalu gelap di mode gelap, `zinc-400` masih nyaman dibaca, `zinc-600` di atas latar gelap akan tenggelam.

Satu hal lagi yang sering dilupakan: elemen bawaan browser seperti scrollbar dan input form. Tambahkan `color-scheme` supaya browser ikut menggambar mereka dengan tema yang benar:

```css
/* app/globals.css */
:root {
  color-scheme: light;
}

.dark {
  color-scheme: dark;
}
```

Tanpa ini, input dan scrollbar bisa tetap terang mencolok di tengah halaman gelap.

## Kesalahan Umum Pemula

Beberapa kesalahan yang paling sering saya temui saat orang memasang dark mode di Next.js:

- **Lupa `@custom-variant` di Tailwind v4 atau `darkMode: "class"` di v3.** Gejalanya khas: class `dark` berubah di `html` saat tombol diklik, tapi tampilan tidak berubah sama sekali, atau sebaliknya tema hanya mengikuti sistem dan tombol tidak berpengaruh.
- **Tidak memasang `suppressHydrationWarning`.** Aplikasi tetap jalan, tapi console penuh peringatan hydration dan kamu jadi sulit membedakan peringatan yang penting.
- **Menampilkan ikon toggle tanpa pola `mounted`.** Ini sumber hydration mismatch kedua yang paling umum, dan biasanya muncul hanya untuk user yang temanya gelap, jadi tidak ketahuan saat pengujian sendiri.
- **Memakai `theme` untuk membandingkan, bukan `resolvedTheme`.** Tombol terasa rusak di kunjungan pertama karena tema masih `"system"`.
- **Menaruh `ThemeProvider` langsung di layout tanpa wrapper client.** Layout adalah server component, sedangkan provider butuh client. Hasilnya error saat build. Wrapper `providers.tsx` seperti di atas adalah pola resminya.
- **Warna hardcoded di komponen lama.** Satu `bg-white` tanpa pasangan `dark:` cukup membuat satu kartu menyala putih di halaman gelap. Biasakan memeriksa komponen dengan mengganti tema, bukan hanya membaca kodenya.

## Langkah Praktis yang Bisa Langsung Dicoba

Kalau mau mencoba sekarang, urutannya begini. Install `next-themes`, tambahkan `@custom-variant` atau `darkMode: "class"` sesuai versi Tailwind kamu, buat `providers.tsx`, pasang di layout lengkap dengan `suppressHydrationWarning`, lalu buat tombol toggle dengan pola `mounted`. Setelah itu beri pasangan `dark:` mulai dari `body`, navbar, dan kartu yang paling sering terlihat.

Terakhir, uji tiga hal ini sebelum menganggapnya selesai. Pertama, ganti tema lalu refresh halaman: tema harus langsung benar tanpa kedip putih. Kedua, tutup tab dan buka lagi: pilihan terakhir harus tetap dipakai. Ketiga, hapus pilihan tema dari localStorage lewat DevTools, lalu atur sistem operasi ke mode gelap: kunjungan pertama harus mengikuti sistem. Kalau tiga-tiganya lolos, dark mode kamu sudah sekelas yang dipakai situs produksi, bukan sekadar tombol yang kebetulan bekerja.
