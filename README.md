# Portofolio Iqbal Habibi

Portfolio web interaktif dan responsif yang menampilkan proyek-proyek Web Developer dari Universitas Muhammadiyah Purwokerto.

![Portfolio Preview](https://placehold.co/1200x630/0f172a/6366f1?text=Portfolio+-+Iqbal+Habibi)

---

## 🚀 Fitur Utama

- **Desain Modern & Futuristik** — Dark mode dengan aksen neon indigo/cyan/violet, efek glassmorphism, dan animasi space background yang smooth
- **100% Responsive** — Tampilan optimal dari HP kecil hingga monitor ultrawide
- **Auto Metadata Fetching** — Preview proyek otomatis dari URL menggunakan Microlink API
- **Live Demo dalam Iframe** — Preview proyek langsung di modal tanpa keluar halaman
- **Filter & Search Real-time** — Cari proyek berdasarkan nama, kategori, atau teknologi
- **Tech Stack Otomatis** — Skill bars dan tech icons dihitung otomatis dari tags proyek
- **Animasi Luar Angkasa** — Bintang twinkling, nebula melayang, dan meteor yang melesat (CSS-only, no canvas)
- **Animasi Kursor Interaktif** — Follower dot & ring yang bergerak dinamis mengikuti arah cursor, efek peregangan aerodinamis (stretch/squash), serta partikel stardust trail kosmik
- **Single File** — Hanya 1 file `index.html`, langsung jalan di browser tanpa instalasi

---

## 🛠️ Tech Stack

- **HTML5** — Struktur markup
- **Tailwind CSS** (via CDN) — Styling utility-first
- **Vanilla JavaScript** — Interaktivitas tanpa framework
- **AOS Animation** — Scroll reveal effects
- **Microlink API** — Auto-fetch metadata dari URL proyek

---

## 📂 Struktur Proyek

```text
Portofolio-iqbal-habibi/
├── index.html          # Portfolio lengkap dalam 1 file
├── README.md           # Dokumentasi ini
└── .vscode/            # VS Code settings (opsional)
```

---

## 💼 Proyek yang Ditampilkan

| No | Nama Proyek | Kategori | Demo | Repository |
|----|-------------|----------|------|------------|
| 1 | PixelForge Ultra — Studio Image Processor | Web App | [Live Demo](https://pixelforce-image.netlify.app) | [GitHub](https://github.com/Balhaa/pixelforce-image) |
| 2 | VidPress — Kompresor Video Local | Web App | [Live Demo](https://kompresi-video-local.netlify.app/) | [GitHub](https://github.com/Balhaa/kompres-video) |
| 3 | Kopi Kita Asmara — Specialty Coffee | Landing Page | [Live Demo](https://landing-page-kopi.netlify.app) | [GitHub](https://github.com/Balhaa/landing-page-Kopi-Kita-) |
| 4 | Dashboard Okupansi Tempat Tidur | Web App | [Live Demo](https://balhaa.github.io/Dashboard-Okupansi-Tempat-Tidur/) | [GitHub](https://github.com/Balhaa/Dashboard-Okupansi-Tempat-Tidur) |
| 5 | POS Kasir | Web App | [Live Demo](https://penjualan-sgp.site.je/login.php) | [GitHub](https://github.com/Balhaa/pos-kasir) |
| 6 | To-Do List App | Web App | [Live Demo](https://to-do-list-amber-phi-46.vercel.app/) | [GitHub](https://github.com/Balhaa/CodingCamp-27Oct2025-Iqbal-Habibi) |
| 7 | Game Edukasi Kelas 5-6 | Web App | [Live Demo](https://game-edukasi-kelas-5-6.vercel.app/) | [GitHub](https://github.com/Balhaa/game-edukasi-kelas-5-6) |
| 8 | Web Pembelajaran SD | Web App | [Live Demo](https://web-pembelajaran-sd.vercel.app/) | [GitHub](https://github.com/Balhaa/web_pembelajaran_sd) |
| 9 | Edukasi Pembelajaran | Web App | [Live Demo](https://edukasi-pembelajaran.vercel.app/) | [GitHub](https://github.com/Balhaa/edukasi-pembelajaran) |
| 10 | UMKM Gunungsari | Landing Page | [Live Demo](https://umkm-gunungsari-pml.vercel.app/) | [GitHub](https://github.com/Balhaa/umkm-gunungsari) |
| 11 | Detektor Link Phishing & Pelacak URL | Web App | [Live Demo](https://balhaa.github.io/deteksi-link-phising/detektor_link_phishing_pelacak_url.html) | [GitHub](https://github.com/Balhaa/deteksi-link-phising) |
| 12 | Tailweb | Landing Page | [Live Demo](https://tailweb-sepia.vercel.app/) | [GitHub](https://github.com/Balhaa/web_pembelajaran_sd) |

---

## 🎨 Cara Menambahkan Proyek Baru

Tambahkan objek baru ke array `projects` di dalam `index.html`:

```javascript
{
  title: "Nama Proyek Baru",
  category: "Web App", // atau "Landing Page", "UI/UX", dll
  demoUrl: "https://url-demo-proyekmu.vercel.app/",
  description: "Deskripsi proyek...", // atau "auto" untuk fetch otomatis
  image: "auto", // atau URL gambar spesifik
  tags: ["React", "Vercel", "Web"],
  githubUrl: "https://github.com/username/repo"
}
```

Semua akan otomatis:
- Muncul di grid proyek
- Di-include dalam filter kategori
- Masuk ke Tech Stack & Skills

---

## 📱 Cara Pasang Foto Profil

1. Simpan foto kamu di folder yang sama (mis: `foto.jpg`)
2. Edit bagian avatar di `index.html`, cari:
```html
<img id="avatar-photo" src="" alt="Iqbal Habibi" class="hidden w-full h-full object-cover object-center" />
```
3. Ganti `src=""` → `src="foto.jpg"`
4. Hapus class `hidden` dari tag `<img>`
5. Tambah class `hidden` pada `<div id="avatar-placeholder">`

---

 

## 📧 Kontak

- **Email:** iqbalhabibi064@email.com
- **GitHub:** [@Balhaa](https://github.com/Balhaa)
- **LinkedIn:** [Iqbal Habibi](https://linkedin.com)
- **Instagram:** @iqbal_habibi

---

## 📝 Lisensi

MIT License — Bebas digunakan dan dimodifikasi dengan menyertakan kredit.

---

Dibuat oleh **Iqbal Habibi**  
Mahasiswa Universitas Muhammadiyah Purwokerto