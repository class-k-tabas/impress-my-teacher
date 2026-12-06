# impress-my-teacher

Profil satu halaman yang tetap rapi di browser Cisco Packet Tracer.

Satu `index.html` tanpa aset eksternal: tidak ada file CSS, JavaScript, gambar, atau
font terpisah. Tidak ada build step dan tidak ada dependensi. Buka filenya, atau
sajikan lewat `Server-PT`, hasilnya sama.

- Preview: <https://class-k-tabas.github.io/impress-my-teacher/>
- Repo: <https://github.com/class-k-tabas/impress-my-teacher>

![Preview halaman](preview.png)

## Kenapa satu file

Browser bawaan Packet Tracer hanya mendukung sebagian HTML dan CSS. Flexbox, grid,
web font, dan JavaScript modern tidak bisa diandalkan. Karena itu halaman ini dibangun
dengan pola yang lebih tua tetapi stabil:

- layout memakai `<table>` dan atribut seperti `width`, `bgcolor`, dan `cellpadding`;
- tipografi memakai CSS inline dan font sistem (Georgia, Segoe UI, Courier New);
- blok `<style>` hanya untuk hover, focus, dan layar kecil, jadi aman kalau diabaikan;
- tidak ada emoji, ikon gambar, atau karakter yang butuh font khusus.

Kalau CSS-nya diabaikan sama sekali, halaman masih terbaca: garis seksi, panel gelap,
dan tombol tetap punya warna karena dibangun dari atribut tabel.

## Membuka di Packet Tracer

1. Letakkan satu `Server-PT` dan satu `PC-PT`, lalu sambungkan.
2. Di `Server-PT`: **Services > HTTP**, pastikan HTTP dan HTTPS **On**.
3. Klik **(edit)** pada `index.html` yang sudah ada, tempel seluruh isi `index.html`
   dari repo ini, lalu **Save**.
4. Dari `PC-PT`: **Desktop > Web Browser**, buka `http://<ip-server>/index.html`.

Kalau versi Packet Tracer-mu menolak membuat file baru, jangan buat file baru.
Cukup ganti isi `index.html` bawaan.

## Lihat tanpa Packet Tracer

```text
Buka index.html langsung di browser.
```

Atau jalankan server statis kecil:

```bash
npx serve .
```

## Isi halaman

| Seksi | Isi |
| --- | --- |
| Hero | Perkenalan, status, dan ringkasan satu paragraf |
| 01 Tentang | Latar sekolah, cara belajar, data singkat |
| 02 Perkakas | Bahasa, backend, desain, dan hosting yang dipakai |
| 03 Kerja | `impress-my-teacher` dan `class-k` |
| 04 Lab | Spesifikasi teknis dan langkah membukanya di Packet Tracer |
| 05 Kontak | Email dan tautan lain |

## Desain

Palet dan tipografi mengikuti portfolio pribadi, lalu disederhanakan supaya aman
dirender browser lama.

| Token | Nilai |
| --- | --- |
| Paper | `#f7f5f0` |
| Surface | `#fdfbf6` |
| Ink | `#171512` |
| Muted | `#6b675e` |
| Line | `#d4cec0` |
| Accent | `#a83413` |

Font: Georgia untuk judul, Segoe UI/Arial untuk teks, Courier New untuk label dan meta.

## Struktur repo

```text
.
├── index.html   # seluruh halaman
├── preview.png  # screenshot untuk README
├── README.md
└── LICENSE
```

## Lisensi

MIT. Lihat [LICENSE](LICENSE).
