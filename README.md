# 📒 Catatan Belanja

Aplikasi web pencatat kebutuhan belanja harian, mata uang Rupiah. Satu file HTML, tanpa server, tanpa instalasi — persis seperti `OrderPwi`.

## 🚀 Cara publish ke GitHub Pages (agar link bisa langsung dibuka)

1. Buat repository baru di GitHub, contoh: `buku-kas-belanja`.
2. Upload file **`index.html`** ke root repository (langsung di root, bukan di dalam folder).
3. Buka menu **Settings → Pages** di repository.
4. Pada **Source**, pilih branch `main` dan folder `/ (root)`, lalu **Save**.
5. Tunggu 1–2 menit, link aplikasi akan aktif di:
   `https://<username-kamu>.github.io/<nama-repo>/`
   (contoh persis seperti `https://pedagangwirp.github.io/OrderPwi/`)

Tidak perlu build, tidak perlu backend — halaman ini langsung jalan di browser.

## 🔒 Tentang keamanan data

- Semua data belanja disimpan **hanya di browser perangkat kamu** (localStorage), **tidak** dikirim ke server mana pun.
- Karena ini situs statis di GitHub Pages, tidak ada database luar yang bisa bocor — datamu tidak pernah meninggalkan perangkatmu kecuali kamu ekspor sendiri (menu Pengaturan → Cadangkan Data).
- **Konsekuensi:** data hanya tersimpan di browser + perangkat yang kamu pakai. Jika kamu buka di HP lain, datanya tidak otomatis sinkron. Gunakan fitur **Ekspor/Impor JSON** di tab Pengaturan untuk memindahkan data antar perangkat.

## 🔔 Tentang Webhook Discord

- Isi **Discord Webhook URL** kamu sendiri di tab **Pengaturan** (Server Discord → Edit Channel → Integrations → Webhooks → Copy URL).
- URL ini **hanya disimpan di browser kamu**, tidak pernah ditulis ke dalam kode/repository — jadi aman meski repository-nya publik.
- **Notifikasi data baru**: setiap kali kamu menyimpan data belanja baru, aplikasi otomatis mengirim ringkasan ke Discord (jika toggle diaktifkan).
- **Ringkasan bulanan**: dikirim otomatis saat kamu membuka aplikasi di bulan yang baru (jika toggle diaktifkan).
  ⚠️ **Catatan penting:** karena ini situs statis tanpa server yang selalu menyala, pengiriman bulanan hanya terpicu **saat kamu membuka halaman** di bulan tersebut — bukan berjalan otomatis di latar belakang saat browser/HP dalam keadaan tertutup. Kamu juga bisa klik tombol **"Kirim Ringkasan Bulan Ini Sekarang"** kapan saja secara manual.

## 🛡️ Setting GitHub agar aman (langkah demi langkah)

Perlu dipahami dulu: **repository ini hanya berisi kode aplikasi, bukan data belanjamu** — datamu tersimpan di browser masing-masing perangkat (localStorage), bukan di GitHub. Jadi "mengamankan repo" di sini fokusnya adalah: (1) memastikan repo tetap rapi & bukan target orang iseng, dan (2) mencegah data pribadi tidak sengaja ter-upload ke GitHub.

**1. Upload file `.gitignore` dan `SECURITY.md` ini juga ke repository**
Keduanya sudah disiapkan satu paket dengan `index.html` — upload semuanya ke root repo. `.gitignore` akan mencegah file cadangan (`backup-belanja-*.json`) atau laporan CSV yang kamu simpan di komputer ikut ter-upload jika suatu saat kamu push dari command line.

**2. Repository harus Public agar GitHub Pages gratis bisa aktif**
Ini syarat dari GitHub (bukan pilihan) untuk akun gratis — Pages di repo private hanya tersedia di paket GitHub Pro/Team/Enterprise. Tapi karena tidak ada data pribadi di dalam kode, ini aman. Yang publik hanya *kode aplikasi kosong*, bukan isi belanjamu.

**3. Matikan fitur yang tidak perlu di Settings repo**
- **Settings → General → Features**: matikan **Issues**, **Wikis**, **Discussions** kalau tidak kamu pakai, supaya orang lain tidak bisa menulis apa pun di repository-mu.
- **Settings → General → Pull Requests**: jika suatu saat ada yang fork & kirim PR, jangan pernah merge tanpa membaca isinya — lihat bagian "kontribusi" di `SECURITY.md`.

**4. Aktifkan pemindai rahasia otomatis (gratis untuk repo publik)**
**Settings → Code security → Secret scanning** → aktifkan. Ini otomatis memperingatkanmu kalau suatu saat ada API key/URL rahasia (misalnya webhook) yang ke-commit tanpa sengaja.

**5. Jangan tambahkan collaborator sembarangan**
**Settings → Collaborators** — hanya tambahkan orang yang benar-benar kamu percaya untuk push kode. Orang lain tetap bisa *membuka website-nya* (karena publik), tapi tidak bisa mengubah kode di repo tanpa akses ini.

**6. Kalau suatu saat mau ekspor/backup data (JSON dari tombol "Cadangkan Data")**
Simpan file itu di komputer/Google Drive pribadi — **jangan pernah** upload file backup itu ke repository GitHub, karena file itu berisi data belanja asli. `.gitignore` sudah membantu mencegah ini, tapi tetap berhati-hati kalau upload manual lewat web GitHub.

**7. (Opsional, lebih ketat) Kalau repo ingin benar-benar private**
Kode sumbernya bisa disembunyikan dengan upgrade ke **GitHub Pro** (repo private + Pages tetap bisa dipublikasi), tapi perlu dicatat: link website-nya sendiri tetap bisa dibuka siapa saja yang tahu URL-nya (kecuali pakai GitHub Enterprise dengan private Pages). Karena datamu memang tidak pernah ada di kode, opsi ini sifatnya hanya menyembunyikan *cara kerja kode*, bukan melindungi data tambahan.

## ✨ Fitur

- Catat pembelian: nama barang, kategori, harga, jumlah, satuan, tanggal, tempat beli, catatan
- **Dua cara input harga**: "Harga per Satuan" (misal minyak 1 botol Rp18.000) atau
  "Total Harga Beli" (misal beras 10 kg dibeli Rp156.000 sekaligus — aplikasi otomatis
  menghitung harga per kg-nya untuk keperluan riwayat harga)
- Edit & hapus data yang sudah tersimpan
- Target anggaran bulanan dengan progress bar & peringatan jika melebihi target
- Perbandingan pengeluaran bulan ini vs bulan lalu
- Riwayat harga per barang dengan indikator naik/turun (badge "stempel")
- Ringkasan pengeluaran harian/mingguan/bulanan/tahunan
- Grafik tren pengeluaran & distribusi kategori
- Pencarian & filter riwayat transaksi
- Laporan per periode + ekspor CSV
- Kelola kategori sendiri
- Backup/restore data (JSON)
- Notifikasi Discord (data baru + ringkasan bulanan)
- Tampilan premium bernuansa hijau tua & emas dengan aksen "buku kas" klasik
