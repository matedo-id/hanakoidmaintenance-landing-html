# PT Hanna Integrasi Solusi (hanako.id) — Maintenance Landing Page

Landing page statis sederhana (HTML & CSS murni, tanpa build step) untuk menampilkan informasi dasar **PT Hanna Integrasi Solusi** beserta pemberitahuan bahwa aplikasi **hanako.id** sedang dalam pemeliharaan.

## Struktur File

- `index.html` — Halaman utama landing page maintenance & profil singkat perusahaan
- `styles.css` — Styling responsif mengikuti identitas visual `hanako.id`
- `404.html` — Halaman fallback GitHub Pages untuk path lain selama maintenance
- `.nojekyll` — Menonaktifkan pemrosesan Jekyll di GitHub Pages
- `assets/logo-hanakoid.webp` & `favicon*` — Aset logo dan ikon resmi

## Preview Lokal

Buka langsung `index.html` di browser, atau jalankan server lokal sederhana:

```bash
python3 -m http.server 8080
```

Lalu buka `http://localhost:8080`.

## Deploy ke GitHub Pages

1. Push seluruh isi folder ini ke repository GitHub (branch `main`).
2. Buka **Settings → Pages** pada repository GitHub.
3. Pada **Build and deployment → Source**, pilih **Deploy from a branch**.
4. Pilih branch `main` dan folder `/ (root)`, lalu klik **Save**.
5. *(Opsional)* Jika ingin menggunakan custom domain `hanako.id`, isi kolom **Custom domain** di halaman pengaturan Pages atau tambahkan file `CNAME` berisi `hanako.id`.
