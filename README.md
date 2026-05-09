# 📰 NusantaraNews – Website Berita

Portal berita modern berbasis HTML & CSS, siap deploy ke GitHub Pages.

---

## 📁 Struktur Project

```
website_berita/
├── index.html                  # Halaman utama (daftar berita)
├── detail.html                 # Halaman detail isi berita
├── about.html                  # Halaman tentang website
├── css/
│   └── style.css               # Semua styling (Google Fonts, animasi, responsive)
└── .github/
    └── workflows/
        └── deploy.yml          # GitHub Actions auto-deploy ke GitHub Pages
```

---

## 🚀 Cara Upload ke GitHub & Aktifkan GitHub Pages

### Langkah 1 – Buat Repository di GitHub

1. Buka [https://github.com](https://github.com) dan login
2. Klik tombol **"New"** (repository baru)
3. Isi nama repository, contoh: `website-berita`
4. Pilih **Public**
5. Klik **"Create repository"**

---

### Langkah 2 – Upload via Git (Direkomendasikan)

Buka **Terminal / Command Prompt**, lalu jalankan perintah berikut satu per satu:

```bash
# Masuk ke folder project
cd C:\xampp\htdocs\website_berita

# Inisialisasi Git
git init

# Tambahkan semua file
git add .

# Commit pertama
git commit -m "🎉 Initial commit: Website Berita NusantaraNews"

# Hubungkan ke repository GitHub (ganti USERNAME & REPO-NAME)
git remote add origin https://github.com/USERNAME/website-berita.git

# Push ke branch main
git branch -M main
git push -u origin main
```

> 💡 **Tips**: Ganti `USERNAME` dengan username GitHub Anda dan `website-berita` dengan nama repo yang Anda buat.

---

### Langkah 3 – Aktifkan GitHub Pages

1. Buka repository di GitHub
2. Klik tab **"Settings"**
3. Scroll ke bagian **"Pages"** (menu kiri)
4. Di bagian **"Source"**, pilih:
   - **Branch**: `gh-pages` *(akan otomatis dibuat oleh Actions)*
   - Atau pilih **"GitHub Actions"** jika tersedia
5. Klik **"Save"**

---

### Langkah 4 – Cek Status Deployment

1. Klik tab **"Actions"** di repository GitHub
2. Anda akan melihat workflow **"🚀 Deploy NusantaraNews ke GitHub Pages"** berjalan
3. Tunggu hingga muncul tanda ✅ hijau (biasanya 1–2 menit)
4. URL website Anda: `https://USERNAME.github.io/website-berita/`

---

## 🖥️ Cara Melihat di Lokal (XAMPP)

1. Pastikan **XAMPP** sudah terinstall
2. Buka **XAMPP Control Panel**, klik **Start** pada Apache
3. Buka browser dan akses: `http://localhost/website_berita/`

---

## ✨ Fitur Website

| Fitur | Keterangan |
|---|---|
| 3 Halaman | Home, Detail Berita, About |
| Navbar | Sticky, responsive, hamburger menu mobile |
| Breaking News Ticker | Animasi berjalan otomatis |
| Hero Section | Gradient background + animasi |
| News Grid | Layout card modern (featured + grid) |
| Hover Effects | Lift card, zoom gambar, underline nav |
| Animasi Scroll | Kartu muncul saat masuk viewport |
| Sidebar | Berita terkait + populer + tags |
| About Page | Tim, statistik, nilai-nilai, kontak |
| Footer | Multi-kolom, link navigasi & kategori |
| Responsive | Mobile-friendly dengan hamburger menu |
| Google Fonts | Inter + Playfair Display |
| GitHub Actions | Auto-deploy setiap push ke `main` |

---

## 🎨 Palet Warna

| Nama | Kode | Kegunaan |
|---|---|---|
| Primary | `#1a1a2e` | Navbar, footer, hero |
| Accent | `#e63946` | Tombol, kategori, highlight |
| Background | `#f8f9fa` | Latar halaman |
| Surface | `#ffffff` | Card, sidebar |
| Text | `#212529` | Teks utama |
| Muted | `#6c757d` | Teks sekunder, meta |

---

## 📝 Catatan Teknis

- **Gambar**: Menggunakan Unsplash CDN (tidak perlu download)
- **Font**: Google Fonts CDN (Inter + Playfair Display)
- **JavaScript**: Vanilla JS, hanya untuk hamburger menu & animasi scroll
- **CSS**: Satu file terpusat, menggunakan CSS Custom Properties (variables)
- **Tidak ada** framework/library eksternal — murni HTML, CSS, JS

---

*© 2026 NusantaraNews — Dibuat untuk tugas Web Development*
