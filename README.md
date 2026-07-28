# TechVision - Company Profile Homepage

Sebuah template website modern untuk profil perusahaan dengan design responsif dan interaktif.

## Fitur

- ✨ **Modern Design** - Design yang clean dan profesional
- 📱 **Responsive** - Optimal di semua ukuran layar (desktop, tablet, mobile)
- ⚡ **Fast Loading** - Tidak ada dependencies eksternal, hanya HTML, CSS, dan JavaScript vanilla
- 🎨 **Customizable** - Warna dan konten mudah disesuaikan
- ♿ **Accessible** - Mengikuti standar web accessibility
- 🔍 **SEO Friendly** - Structure HTML yang proper untuk SEO

## Struktur Proyek

```
coba/
├── index.html          # Halaman utama
├── css/
│   └── style.css      # Styling lengkap
├── js/
│   └── script.js      # JavaScript untuk interaktivitas
├── package.json       # Project metadata
└── README.md          # Dokumentasi (file ini)
```

## Bagian-Bagian Website

### 1. **Navigation Bar**
- Header sticky dengan logo dan menu navigasi
- Mobile menu responsif dengan hamburger icon

### 2. **Hero Section**
- Banner utama dengan gradient background
- Call-to-action button
- Animated shapes untuk visual interest

### 3. **About Section**
- Visi, misi, dan nilai perusahaan
- Statistics boxes (klien, pengalaman, proyek, support)

### 4. **Services Section**
- 6 service cards dengan icons
- Hover effects dan smooth animations

### 5. **Contact Section**
- Informasi kontak lengkap
- Form kontak interaktif

### 6. **Footer**
- Links dan social media
- Copyright information

## Cara Menggunakan

### 1. **Buka Langsung di Browser**
Cukup buka file `index.html` di browser Anda.

### 2. **Menggunakan Local Server** (Recommended)

Dengan Node.js:
```bash
npx http-server
```

Atau dengan Python:
```bash
# Python 3
python -m http.server 8000

# Python 2
python -m SimpleHTTPServer 8000
```

Kemudian buka `http://localhost:8000` di browser Anda.

## Customization

### Mengubah Warna
Edit file `css/style.css`, bagian `:root`:

```css
:root {
    --primary-color: #007bff;      /* Warna utama */
    --secondary-color: #0056b3;    /* Warna sekunder */
    --accent-color: #28a745;       /* Warna aksen */
    --text-dark: #333;             /* Warna teks gelap */
    --text-light: #666;            /* Warna teks terang */
    --bg-light: #f8f9fa;          /* Background terang */
    --bg-white: #ffffff;           /* Background putih */
}
```

### Mengubah Konten
Edit file `index.html` untuk mengubah:
- Nama perusahaan (ganti "TechVision")
- Deskripsi dan layanan
- Informasi kontak
- Social media links

### Menambahkan Gambar
Buat folder `images/` dan tambahkan:
```html
<img src="images/your-image.jpg" alt="Deskripsi">
```

## Browser Support

- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Performance

- No external dependencies
- Lightweight CSS (minified)
- Vanilla JavaScript (no frameworks)
- Smooth animations dengan CSS transitions
- Lazy loading ready

## Responsive Breakpoints

- Desktop: 1200px+
- Tablet: 768px - 1199px
- Mobile: < 768px

## Tips untuk Pengembangan

1. **SEO Optimization**
   - Update `<title>` tag di head
   - Tambahkan `<meta name="description">`
   - Gunakan semantic HTML tags

2. **Performance**
   - Optimize images (gunakan tools seperti TinyPNG)
   - Minify CSS dan JavaScript untuk production
   - Enable gzip compression di server

3. **Analytics**
   - Tambahkan Google Analytics
   - Setup form tracking untuk contact form

4. **Maintenance**
   - Update informasi kontak secara berkala
   - Monitor contact form submissions
   - Keep links dan social media updated

## License

MIT License - Feel free to use untuk personal dan commercial projects.

## Support

Untuk pertanyaan atau bantuan, silakan hubungi:
- Email: info@techvision.id
- Website: www.techvision.id

---

**Created with ❤️ for businesses transforming digitally**
