# Portal AlumniGabungan SMK Negeri 7 Kendari

Website statis sederhana yang siap di-deploy ke platform hosting seperti GitHub Pages, Netlify, atau Vercel.

## Struktur utama
- `index.html` sebagai halaman utama
- `style.css` untuk styling
- `script.js` untuk interaktivitas
- folder `assets/` dan `music/` berisi file pendukung

## Cara deploy
### GitHub Pages
1. Upload project ke GitHub.
2. Buka Settings > Pages.
3. Pilih Source: GitHub Actions.
4. Push perubahan ke branch `main`.

### Netlify / Vercel
1. Import repository ke Netlify atau Vercel.
2. Pastikan build command dikosongkan dan publish directory adalah root project.
3. Deploy.

Website ini tidak membutuhkan build step karena merupakan situs statis.
