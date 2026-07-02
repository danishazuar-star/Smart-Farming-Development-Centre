# SFDC — Tentang Kami

## Struktur fail
```
sfdc-tentang-kami/
├── index.html
├── style.css
└── README.md
```

## Cara buka dalam VS Code
1. Extract/salin folder `sfdc-tentang-kami` ke mana-mana lokasi di komputer.
2. Buka VS Code → `File > Open Folder` → pilih folder tersebut.
3. Pasang extension **Live Server** (oleh Ritwick Dey) dari VS Code Marketplace kalau belum ada.
4. Klik kanan pada `index.html` → **Open with Live Server** untuk preview terus di browser (auto-refresh bila edit).

## Cara gabung ke website sedia ada
- Salin kandungan dalam `<section class="hero">` dan `<section class="about">` (dari `index.html`) ke fail HTML utama website baru awak.
- Salin semua kandungan `style.css` masuk ke fail CSS sedia ada, ATAU import terus:
  ```html
  <link rel="stylesheet" href="style.css">
  ```
- Pastikan link Google Fonts (Fraunces, Work Sans, IBM Plex Mono) di dalam `<head>` turut disalin, jika tidak font akan gagal papar.

## Nota
- Semua warna guna CSS variables (`:root`) di bahagian atas `style.css` — senang tukar warna keseluruhan tema hanya dengan edit di situ.
- Reka bentuk responsive (mobile-friendly) sudah termasuk.
