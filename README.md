# Rumah Belajar DH

Landing page untuk **Rumah Belajar DH** — les privat Matematika, Fisika, dan Kimia untuk siswa SMA kelas 10–12 di Sumber, Cirebon.

Situs ini menekankan pemahaman konsep, bukan sekadar menghafal rumus.

## Fitur

- Satu halaman (single page) dengan navigasi anchor: Beranda, Tentang, Pelajaran, Sistem Belajar, Lokasi, Kontak
- Desain responsif dengan menu hamburger untuk perangkat mobile
- Kartu mata pelajaran: Matematika Wajib, Matematika Terapan, Fisika, dan Kimia
- Informasi sistem belajar dan profil tutor
- Peta lokasi Google Maps tersemat
- Ajakan mendaftar melalui WhatsApp

## Teknologi

- React 19 + React DOM 19
- Vite 8
- TypeScript 5.7
- Tailwind CSS v4 (`@tailwindcss/vite`)
- Format: `oxfmt`

## Menjalankan proyek

Prasyarat: Node.js 22 dan pnpm 10 (lihat `.mise.toml`).

```bash
pnpm install
pnpm dev
```

Perintah lain:

```bash
pnpm build     # build produksi
pnpm preview   # pratinjau hasil build
pnpm format    # format kode
```

Dev server menggunakan port `8443` secara default; dapat diubah lewat environment variable `PORT`.

## Struktur proyek

```
index.html            # Shell HTML Vite
src/main.tsx          # Entry point React
src/App.tsx           # Seluruh komponen UI halaman
src/index.css         # Import Tailwind, font, dan tema global
vite.config.ts        # Konfigurasi Vite + plugin Figma Make
public/               # Aset statis (logo)
```

## Kontak

- WhatsApp: 0851-5535-6549
- Lokasi: Perumahan Puri Sartika, Sumber, Jawa Barat

## Catatan

Gambar PNG dilacak menggunakan **Git LFS** (lihat `.gitattributes`). Pastikan `git-lfs` terpasang sebelum clone agar gambar termuat dengan benar.
