Gogo — Prototype (React + Vite + Tailwind + Leaflet)
==================================================

Isi paket ini adalah prototype website interaktif untuk ide aplikasi **Gogo**:
- Halaman: Home, Kategori, Edukasi, Dashboard, Tentang
- Simulasi pengumpulan sampah -> perolehan poin (disimpan di localStorage)
- Peta dummy (Leaflet + OpenStreetMap) di halaman Kategori
- Minimalis warna putih / hijau muda / biru muda

Langkah menjalankan (di komputer lokal):
1. Pasang Node.js (v18+).
2. Buka terminal di folder proyek ini.
3. Jalankan:
   ```
   npm install
   npm run dev
   ```
4. Buka http://localhost:5173

Untuk deploy ke GitHub Pages:
1. Buat repository GitHub (misal: username/gogo)
2. Ganti `homepage` di package.json: https://<USERNAME>.github.io/gogo
3. Push kode ke repo (main branch)
4. Jalankan:
   ```
   npm run deploy
   ```
5. Situs akan tersedia di https://<USERNAME>.github.io/gogo/

Catatan:
- Peta menggunakan OpenStreetMap (koneksi internet diperlukan).
- Jika muncul kesalahan ikon marker Leaflet, sudah diatasi menggunakan CDN path di App.jsx.
