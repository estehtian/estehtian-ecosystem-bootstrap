# ESTEHTIAN DIGITAL ECOSYSTEM 3000 — Portal Bootstrap

Portal statis awal untuk direktori aplikasi. Paket ini **tidak mengubah repository aplikasi yang sudah ada**.

## Status dan batasan

- Repository source links di `assets/apps.js` berasal dari inventaris GitHub yang dapat diakses saat penyusunan.
- Tautan saat ini menuju repository GitHub, bukan URL aplikasi production.
- AGUSCAD belum dimasukkan sebagai aplikasi aktif karena repository tidak terverifikasi dalam daftar koneksi GitHub pada audit awal.
- Belum ada SSO, API gateway, database, billing, atau deployment otomatis aplikasi. Fitur tersebut memerlukan audit dan konfigurasi backend terpisah.
- Tidak ada secret atau API key di frontend.

## Menjalankan lokal

Buka `index.html` langsung di browser atau jalankan static server:

```bash
python -m http.server 8000
```

Buka `http://localhost:8000`.

## Deploy GitHub Pages

1. Buat repository baru bernama `ESTEHTIAN-ECOSYSTEM` di akun GitHub.
2. Upload seluruh isi folder ini ke branch `main` repository baru.
3. Buka Settings → Pages.
4. Pilih GitHub Actions sebagai build and deployment source.
5. Workflow pada `.github/workflows/pages.yml` akan menerbitkan portal.
6. Tambahkan domain khusus hanya setelah DNS dan domain ownership diverifikasi.

## Perlindungan source

Jangan menyalin atau memindahkan source aplikasi ke portal ini. Integrasi lanjutan harus dilakukan melalui URL aplikasi yang sudah diverifikasi, adapter API, dan OIDC setelah audit keamanan.

## Struktur

- `index.html` — portal
- `assets/apps.js` — direktori repository
- `assets/styles.css` — desain responsif
- `assets/app.js` — render kartu aplikasi
- `docs/INTEGRATION-PLAN.md` — aturan integrasi
- `docs/AUDIT-REGISTER.md` — register audit awal
- `.github/workflows/pages.yml` — deployment portal GitHub Pages
