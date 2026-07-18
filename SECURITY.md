# Kebijakan Keamanan & Privasi Data

## Prinsip utama
Repository ini **hanya berisi kode aplikasi** (`index.html`), bukan data belanja siapa pun.
Data belanja pengguna disimpan sepenuhnya di `localStorage` browser masing-masing
perangkat dan **tidak pernah** dikirim, di-upload, atau tersimpan di repository ini
atau di server mana pun.

Artinya: meskipun repository ini publik (disyaratkan oleh GitHub Pages di paket gratis),
tidak ada data pribadi/transaksi yang ikut terekspos — karena memang tidak pernah ada di sana.

## Yang TIDAK BOLEH pernah di-commit ke repository ini
- File cadangan data (`backup-belanja-*.json`)
- File laporan hasil ekspor (`laporan-belanja-*.csv`)
- Discord Webhook URL dalam bentuk apa pun (jangan tempel di kode, README, issue, atau commit message)
- File `.env` atau kredensial lainnya

File `.gitignore` di repository ini sudah dikonfigurasi untuk mencegah file-file
di atas ter-commit tanpa sengaja.

## Cara webhook tetap aman
Discord Webhook URL diisi lewat tab **Pengaturan** di aplikasi dan hanya tersimpan
di `localStorage` browser pengguna. URL tersebut tidak pernah ditulis ke dalam kode
sumber, jadi tetap aman walau repository bersifat publik.

## Jika menerima kontribusi/PR dari orang lain
- Aktifkan **"Require approval for first-time contributors"** pada GitHub Actions (jika memakai Actions).
- Selalu review isi PR sebelum merge — pastikan tidak ada penyisipan script mencurigakan
  yang bisa mengirim data pengguna ke server pihak ketiga tanpa sepengetahuan mereka.
- Jangan pernah menambahkan endpoint pengiriman data otomatis ke server selain
  yang secara eksplisit dikonfigurasi pengguna sendiri (Discord webhook milik mereka).

## Melaporkan masalah keamanan
Jika menemukan celah (misalnya kode yang diam-diam mengirim data ke luar), buka
**Issue** baru di repository ini dengan label `security`.
