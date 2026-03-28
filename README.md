# SMK Ma'arif NU 01 Limpung — Website Resmi

Website resmi SMK Ma'arif NU 01 Limpung. Dibangun dengan Astro + Tailwind CSS.

## Tech Stack

- [Astro](https://astro.build) v4
- [Tailwind CSS](https://tailwindcss.com) v3
- Google Fonts (Playfair Display + DM Sans)

## Memulai

### Prasyarat

- Node.js versi 18 atau lebih baru
- npm atau pnpm

### Instalasi

```bash
# Clone atau ekstrak project
cd smk-maarif-limpung

# Install dependensi
npm install

# Jalankan server development
npm run dev
```

Buka [http://localhost:4321](http://localhost:4321) di browser.

## Struktur Project

```
smk-maarif-limpung/
├── public/
│   ├── favicon.svg
│   └── robots.txt
├── src/
│   ├── components/
│   │   ├── Navbar.astro       # Navigasi + mobile menu
│   │   ├── Hero.astro         # Hero section dengan background
│   │   ├── About.astro        # Tentang sekolah, visi, misi
│   │   ├── Programs.astro     # Program keahlian (AKL, TKJ, BDP)
│   │   ├── News.astro         # Berita & kegiatan sekolah
│   │   ├── Location.astro     # Peta + info kontak
│   │   ├── Contact.astro      # Form kontak
│   │   └── Footer.astro       # Footer lengkap
│   ├── layouts/
│   │   └── Layout.astro       # Layout utama dengan SEO meta
│   ├── pages/
│   │   └── index.astro        # Halaman utama
│   └── styles/
│       └── global.css         # Styles global + animasi
├── astro.config.mjs
├── tailwind.config.mjs
├── tsconfig.json
├── vercel.json
└── package.json
```

## Build & Deploy

```bash
# Build untuk production
npm run build

# Preview build hasil
npm run preview
```

### Deploy ke Vercel

1. Push ke repository GitHub
2. Import project di [vercel.com](https://vercel.com)
3. Vercel otomatis mendeteksi Astro — klik Deploy

### Deploy ke Netlify

```bash
npm run build
# Upload folder `dist/` ke Netlify Drop
```

## Kustomisasi

### Warna

Edit `tailwind.config.mjs`:
```js
colors: {
  navy: { DEFAULT: '#1C2B4A', ... },
  gold: { DEFAULT: '#B8935A', ... },
  cream: { DEFAULT: '#F5F1EB', ... },
}
```

### Konten

- **Visi & Misi** → `src/components/About.astro`
- **Program Keahlian** → `src/components/Programs.astro`
- **Berita** → `src/components/News.astro`
- **Kontak & Alamat** → `src/components/Location.astro` dan `src/components/Contact.astro`

### Google Maps

Ganti `src` pada iframe di `src/components/Location.astro` dengan embed URL resmi dari Google Maps.

## Lisensi

Hak cipta dimiliki oleh SMK Ma'arif NU 01 Limpung.
