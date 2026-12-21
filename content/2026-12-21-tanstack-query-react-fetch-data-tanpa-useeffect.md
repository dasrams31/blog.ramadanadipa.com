---
title: TanStack Query React: Fetch Data Tanpa useEffect Ribet
description: Belajar TanStack Query di React: fetch data dengan useQuery, caching otomatis, mutation, dan invalidasi, tanpa useEffect dan state loading yang ribet.
cover: /assets/img/covers/tanstack-query-react-fetch-data-tanpa-useeffect.jpg
date: 2026-12-21
tags: [React, TanStack Query, JavaScript, Frontend, Tutorial]
faq:
  - Apa itu TanStack Query di React?
  - TanStack Query adalah library untuk mengambil, menyimpan cache, dan menyinkronkan data dari server di aplikasi React. Ia mengurus loading, error, caching, dan refetch otomatis, jadi kamu tidak perlu menulis useEffect dan useState berulang di setiap komponen.
  - TanStack Query sama dengan React Query?
  - Sama. Library ini dulu bernama React Query, lalu berganti nama menjadi TanStack Query karena sekarang mendukung framework lain juga. Di React, package yang diinstall adalah @tanstack/react-query.
  - Kapan sebaiknya pakai TanStack Query dibanding useEffect biasa?
  - Pakai TanStack Query kalau data berasal dari server dan dipakai di banyak tempat, misalnya daftar produk, profil user, atau dashboard. Untuk data lokal sederhana yang tidak pernah berubah dari server, useState biasa sudah cukup.
  - Kenapa data TanStack Query tidak langsung berubah setelah mutation?
  - Karena data lama masih tersimpan di cache. Setelah mutation berhasil, panggil queryClient.invalidateQueries dengan queryKey yang sama supaya TanStack Query mengambil data terbaru dari server.
---

Pola fetch data di React yang paling sering saya lihat di project pemula selalu sama: satu `useState` untuk data, satu untuk loading, satu untuk error, lalu `useEffect` yang memanggil API. Baru satu komponen saja sudah belasan baris. Begitu ada lima halaman, pola itu disalin lima kali, dan tidak ada satu pun yang punya caching. Pindah halaman lalu kembali, data diambil ulang dari nol, user melihat spinner lagi.

TanStack Query menyelesaikan masalah itu dengan satu ide sederhana: data dari server bukan state milik komponen, melainkan cache bersama. Komponen cukup bilang data apa yang dibutuhkan lewat sebuah key, library yang mengurus sisanya: kapan fetch, kapan pakai cache, kapan refetch di latar belakang.

Artikel ini membahas cara pakainya dari nol: install, setup provider, `useQuery` untuk membaca data, `useMutation` untuk mengubah data, plus kesalahan pemula yang paling sering bikin bingung.

## Kenapa useEffect untuk Fetch Data Itu Melelahkan

Coba bandingkan. Ini pola lama untuk menampilkan daftar produk:

```jsx
function DaftarProduk() {
  const [produk, setProduk] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    fetch("https://api.contoh.com/produk")
      .then((res) => {
        if (!res.ok) throw new Error("Gagal mengambil data");
        return res.json();
      })
      .then(setProduk)
      .catch((err) => setError(err.message))
      .finally(() => setLoading(false));
  }, []);

  if (loading) return <p>Memuat...</p>;
  if (error) return <p>Error: {error}</p>;
  return (
    <ul>
      {produk.map((p) => (
        <li key={p.id}>{p.nama}</li>
      ))}
    </ul>
  );
}
```

Kode itu bekerja, tapi ada masalah yang tidak terlihat. Kalau komponen yang sama muncul di dua tempat, API dipanggil dua kali. Kalau user pindah tab browser lalu kembali, data bisa sudah basi tanpa ada yang tahu. Kalau request gagal karena jaringan sesaat, tidak ada retry. Semua itu harus kamu tulis sendiri, di setiap komponen.

## Install dan Setup Provider

Install package-nya:

```bash
npm install @tanstack/react-query
```

Lalu bungkus aplikasi dengan `QueryClientProvider` di file entry, biasanya `main.jsx` atau `layout.jsx` kalau kamu pakai Next.js App Router dengan komponen client terpisah:

```jsx
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";

const queryClient = new QueryClient();

export default function App() {
  return (
    <QueryClientProvider client={queryClient}>
      <DaftarProduk />
    </QueryClientProvider>
  );
}
```

Satu hal penting: `queryClient` dibuat di luar komponen. Kalau dibuat di dalam komponen, setiap render akan membuat client baru dan cache kamu hilang terus. Ini kesalahan pertama yang sering saya temukan saat review kode orang.

## Membaca Data dengan useQuery

Sekarang komponen daftar produk tadi jadi jauh lebih pendek:

```jsx
import { useQuery } from "@tanstack/react-query";

async function ambilProduk() {
  const res = await fetch("https://api.contoh.com/produk");
  if (!res.ok) throw new Error("Gagal mengambil data produk");
  return res.json();
}

function DaftarProduk() {
  const { data, isPending, isError, error } = useQuery({
    queryKey: ["produk"],
    queryFn: ambilProduk,
  });

  if (isPending) return <p>Memuat...</p>;
  if (isError) return <p>Error: {error.message}</p>;

  return (
    <ul>
      {data.map((p) => (
        <li key={p.id}>{p.nama}</li>
      ))}
    </ul>
  );
}
```

Dua hal yang wajib ada di `useQuery`: `queryKey` dan `queryFn`. `queryKey` adalah identitas data di cache, berupa array. `queryFn` adalah fungsi yang mengembalikan Promise, isinya bebas: `fetch`, Axios, atau SDK apa pun.

Perhatikan juga fungsi `ambilProduk` melempar error saat status HTTP bukan 2xx. Ini penting karena `fetch` tidak menganggap status 404 atau 500 sebagai error. Tanpa `throw`, TanStack Query akan mengira request berhasil dan menyimpan body error sebagai data.

### queryKey untuk Data yang Bergantung pada Parameter

Kalau data bergantung pada id atau kata kunci pencarian, masukkan parameter itu ke dalam `queryKey`:

```jsx
function DetailProduk({ id }) {
  const { data, isPending } = useQuery({
    queryKey: ["produk", id],
    queryFn: () => ambilProdukById(id),
  });

  if (isPending) return <p>Memuat...</p>;
  return <h1>{data.nama}</h1>;
}
```

Dengan begitu, produk id 1 dan id 2 punya entri cache masing-masing. Saat `id` berubah, TanStack Query otomatis mengambil data yang sesuai. Tidak perlu lagi menambahkan `id` ke dependency array `useEffect` dan berharap tidak lupa.

## Caching dan staleTime: Bagian yang Paling Terasa

Secara bawaan, data dianggap basi atau stale begitu selesai diambil. Artinya, saat komponen dipasang lagi, TanStack Query menampilkan data cache dulu supaya layar tidak kosong, lalu diam-diam refetch di latar belakang. User tidak melihat spinner, tapi data tetap segar. Pola ini namanya stale-while-revalidate.

Kalau data kamu jarang berubah, misalnya daftar kategori, atur `staleTime` supaya tidak refetch terlalu sering:

```jsx
const { data } = useQuery({
  queryKey: ["kategori"],
  queryFn: ambilKategori,
  staleTime: 5 * 60 * 1000, // 5 menit dianggap masih segar
});
```

Selama lima menit itu, komponen lain yang meminta `["kategori"]` akan langsung memakai cache tanpa request baru sama sekali. Ini yang membuat aplikasi terasa cepat saat user berpindah halaman.

## Mengubah Data dengan useMutation

Untuk POST, PUT, dan DELETE, pakainya `useMutation`. Contoh form tambah produk:

```jsx
import { useMutation, useQueryClient } from "@tanstack/react-query";

function FormTambahProduk() {
  const queryClient = useQueryClient();

  const mutation = useMutation({
    mutationFn: async (produkBaru) => {
      const res = await fetch("https://api.contoh.com/produk", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify(produkBaru),
      });
      if (!res.ok) throw new Error("Gagal menyimpan produk");
      return res.json();
    },
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ["produk"] });
    },
  });

  return (
    <button
      onClick={() => mutation.mutate({ nama: "Kopi Arabika", harga: 85000 })}
      disabled={mutation.isPending}
    >
      {mutation.isPending ? "Menyimpan..." : "Tambah Produk"}
    </button>
  );
}
```

Bagian terpenting ada di `onSuccess`: `invalidateQueries` menandai cache `["produk"]` sebagai basi, sehingga daftar produk yang sedang tampil otomatis mengambil data terbaru. Tanpa baris ini, produk baru sudah tersimpan di server tapi tidak muncul di layar sampai halaman di-refresh. Ini kesalahan kedua yang paling sering bikin pemula mengira API-nya rusak, padahal cuma cache yang belum diberi tahu.

## Kesalahan Umum Pemula dan Cara Menghindarinya

Pertama, `queryKey` yang tidak konsisten. Di satu tempat menulis `["produk"]`, di tempat lain `["products"]`, lalu heran kenapa invalidasi tidak bekerja. Perlakukan queryKey seperti nama tabel: sepakati sejak awal, dan kalau project mulai besar, simpan sebagai konstanta atau fungsi pembuat key.

Kedua, menyimpan data server ke `useState` lagi setelah dapat dari `useQuery`. Misalnya menyalin `data` ke state lokal lewat `useEffect`. Itu membuat dua sumber kebenaran yang gampang tidak sinkron. Pakai `data` langsung dari `useQuery`, dan kalau perlu mengubah bentuknya, gunakan opsi `select`:

```jsx
const { data: namaProduk } = useQuery({
  queryKey: ["produk"],
  queryFn: ambilProduk,
  select: (data) => data.map((p) => p.nama),
});
```

Ketiga, mengabaikan status `isFetching`. `isPending` artinya belum ada data sama sekali, sedangkan `isFetching` artinya sedang ada request berjalan, termasuk refetch di latar belakang. Untuk indikator kecil seperti tulisan "memperbarui" di pojok halaman, `isFetching` yang tepat. Untuk spinner layar penuh, pakai `isPending`.

Keempat, memakai TanStack Query untuk semua state. State UI seperti modal terbuka, tab aktif, atau isi input form bukan data server. Itu tetap urusan `useState`. TanStack Query khusus untuk data yang sumbernya di server dan bisa berubah tanpa sepengetahuan aplikasi kamu.

## Langkah Praktis yang Bisa Langsung Dicoba

Ambil satu halaman di project kamu yang sekarang memakai `useEffect` untuk fetch. Install `@tanstack/react-query`, pasang provider, lalu ganti satu komponen itu saja menjadi `useQuery`. Setelah jalan, coba tiga hal ini: pindah halaman lalu kembali dan perhatikan tidak ada spinner, buka tab Network di DevTools dan lihat request yang berkurang, lalu matikan koneksi sebentar dan lihat bagaimana error ditangani.

Kalau tiga hal itu sudah terasa bedanya, lanjutkan ke `useMutation` untuk satu form, jangan lupa invalidasi setelah sukses. Dari pengalaman saya, migrasi bertahap seperti ini jauh lebih aman daripada mengganti semua fetch dalam satu hari.

TanStack Query tidak menghapus `useEffect` dari hidup kamu, dan memang tidak perlu. Ia hanya mengambil alih pekerjaan yang selama ini kamu tulis berulang: loading, error, cache, retry, dan sinkronisasi data server. Sisanya, logika tampilan tetap milik kamu.
