# Mission Control — Link Permanen (GitHub Pages)

Halaman pengarah statis ke dashboard Mission Control yang sedang hidup.

- **Link halaman ini tidak pernah berubah** (alamat `github.io`).
- Isi halaman menunjuk ke alamat bore.pub yang sedang aktif. Alamat itu berubah
  setiap terowongan bore restart, jadi halaman ini diperbarui otomatis oleh
  cron penjaga (`mission-control-ensure`, tiap 5 menit) lewat `git push`.
- Dashboardnya sendiri BUKAN di sini — halaman ini hanya pengarah. Dashboard
  berjalan di server Node lokal dan dipublikasikan lewat terowongan bore.pub.

## Cara kerja pengalihan

Buka halaman ini → otomatis loncat ke dashboard dalam 3 detik (meta refresh +
JavaScript). Kalau bore sedang mati saat itu, tekan Back: halaman ini tetap
menampilkan alamat aktif + tombol Buka Dashboard + Salin alamat.

## File

- `index.html` — satu-satunya file yang dibutuhkan GitHub Pages.
- Alamat aktif muncul di 4 tempat: meta refresh (dibuat JS), `var url`,
  teks url-box, dan href tombol Buka Dashboard. Saat memperbarui alamat,
  ganti keempatnya sekaligus (atau pakai skrip cron yang sudah ada).
