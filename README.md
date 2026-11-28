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

## Sinkronisasi otomatis

- Deploy key repo (read/write): **Mission Control VM** (SSH, dipasang 28 Nov
  2026). Kunci privatnya di VM (`~/.ssh/id_ed25519`); jangan bagikan.
- Skrip: `~/workspace/mission-control/bin/sync-github-pages.sh` — bandingkan
  URL di `index.html` dengan `PUBLIC_URL.txt`; kalau beda, perbarui halaman
  (URL + stempel waktu + daftar alamat mati), commit, lalu `git push`.
- SSH ke github.com:22 jalan lewat egress proxy (`bin/git-proxy.py`,
  HTTP CONNECT) — `GIT_SSH_COMMAND` diset di skrip, bukan di `.git/config`
  (git wrapper menghapus `core.sshCommand` dari repo hasil clone).
- Dijalankan cron `mission-control-ensure` tiap 5 menit, diam kalau URL sama.
- Catatan commit terakhir ada di
  `~/workspace/mission-control/github-pages.muse-github-snapshot-sync.json`.
