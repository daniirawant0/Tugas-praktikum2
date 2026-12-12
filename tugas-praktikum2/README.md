# Profil Program Studi Teknik Informatika

Mini website responsif bertema profil Program Studi Teknik Informatika.
Dibangun murni dengan **HTML dan CSS** — tanpa JavaScript, tanpa framework CSS, dan tanpa aset gambar eksternal.

## Analisis kondisi awal

Folder proyek awalnya berisi kerangka kosong:

```
tugas-praktikum2/
├── css/
│   └── style.css      (kosong)
├── images/            (kosong)
├── galeri.html        (hanya <head> + <body> kosong)
├── index.html         (hanya <head> + <body> kosong)
└── kontak.html        (hanya <head> + <body> kosong)
```

Ketiga halaman sudah memiliki `viewport` dan tautan ke `css/style.css`, sehingga
struktur tersebut dipertahankan dan dilengkapi menjadi website utuh.

## Struktur akhir

```
tugas-praktikum2/
├── css/
│   └── style.css      (seluruh styling, dikelompokkan per materi)
├── images/            (tetap kosong; visual dibuat dengan CSS)
├── galeri.html        (galeri momen dengan CSS Grid)
├── index.html         (beranda: hero, tentang, keunggulan, konsentrasi, CTA)
├── kontak.html        (informasi kontak, formulir, peta CSS, FAQ)
└── README.md
```

## Pemetaan materi modul

| Materi | Penerapan |
| --- | --- |
| **CSS dasar** | Variabel warna di `:root`, reset, tipografi, selector kelas, pseudo-class (`:hover`, `:focus-visible`, `:checked`, `[open]`), transisi, gradient, dan `@keyframes`. |
| **Box model** | `box-sizing: border-box`, padding, border, border-radius, margin, shadow, serta pengaturan lebar form dan kartu. |
| **Flexbox** | Header/navbar, aksi hero, daftar keunggulan, statistik, item kontak, kartu CTA, item FAQ, dan footer. |
| **Grid** | Hero dua kolom, layout tentang, kartu keunggulan, konsentrasi, galeri, layout kontak, formulir, dan footer. |
| **Media query** | Breakpoint `1020px`, `880px`, `720px`, `560px`, `400px`, serta `prefers-reduced-motion`. |

## Fitur

- Tiga halaman yang saling terhubung: Beranda, Galeri, dan Kontak.
- Menu hamburger mobile tanpa JavaScript (teknik checkbox + label CSS).
- Galeri responsif dengan kartu berspan (`grid-column: span 2`) di desktop.
- Formulir dengan validasi bawaan HTML (`required`, `type="email"`).
- FAQ menggunakan elemen `<details>` / `<summary>` yang ditata dengan CSS.
- Visual dekoratif (jendela kode, peta, kartu galeri) dibuat sepenuhnya dengan CSS.
- Semantic HTML, skip link, label formulir, dan dukungan `prefers-reduced-motion`.

## Menjalankan

Buka `index.html` langsung di browser, atau gunakan server lokal:

```bash
# contoh dengan Python
python -m http.server 8000
```

Lalu akses `http://localhost:8000`.

> Catatan: formulir bersifat demonstrasi antarmuka. Karena proyek tidak memakai
> JavaScript/back-end, data tidak benar-benar dikirim ke server.
