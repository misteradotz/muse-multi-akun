# muse-multi-akun
Muse Multi Akun Android app and update manifest

## Versi Chromebook (HTML/PWA)

Dua aplikasi HTML ringan di folder `docs/`, diterbitkan lewat GitHub Pages
(Settings → Pages → Source: Deploy from a branch → branch `main`, folder `/docs`):

- **Muse Multi Akun Chromebook** — `docs/muse-multi/`
  Launcher multi akun Muse: daftar akun, panduan satu user ChromeOS per akun
  agar sesi login tidak tertukar, grup mention lokal, backup/restore JSON.
  HTML/PWA tidak bisa memisahkan sesi dalam satu user ChromeOS yang sama dan
  tidak menyimpan password/cookie.
- **Flow Helper Chromebook** — `docs/flow-helper/`
  Antrean prompt Flow/Gemini: salin prompt, buka Flow/Gemini, tandai selesai,
  catat kredit habis + tanggal reset per akun, backup/restore JSON.
  Halaman web tidak bisa auto-paste/auto-generate/auto-download ke situs
  Flow/Gemini (beda domain) dan backup sesi `.mmabak` tidak diimpor ke sini.

Struktur tiap aplikasi: `index.html` (aplikasi utama), `manifest.webmanifest`,
`sw.js` (service worker; naikkan versi `CACHE` tiap rilis), `icon.svg`.
Data tersimpan otomatis di `localStorage` perangkat pengguna.

created by [clayfit](https://facebook.com/clayfit)
