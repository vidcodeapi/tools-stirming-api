# tools-stirming-api
🇬🇧This is a script for a free streaming website; it comes with integrated APIs and includes ad slots—specifically pop-unders—along with the corresponding ad providers.  | 🇮🇩 ini adalah sciprt website striming gratis dan sudah terintegrasi api, dan ada slot iklan berbentuk popunder serta proveder iklan nya


# 🎬 VidcodeAPI — Streaming Video Platform

> ✨ **Website Streaming Video Lengkap dengan Monetisasi Iklan & Statistik Real-Time**

---

## 📌 Follow Us

🔗 **Telegram Channel:** https://t.me/vidcodeapi

---

## 📝 Deskripsi | Description

### 🇮🇩 Bahasa Indonesia
Platform streaming video mandiri yang ringan dan mudah dipasang. Dilengkapi dengan panel admin untuk mengelola iklan popunder, melihat statistik pengunjung secara real-time, serta sistem monetisasi yang terintegrasi dengan PopAds. Tidak memerlukan database SQL — semua data disimpan dalam file JSON, sehingga lebih sederhana dan hemat sumber daya.

### 🇬🇧 English
A lightweight and easy-to-deploy self-hosted video streaming platform. Features an admin panel to manage popunder ads, view real-time visitor statistics, and a monetization system integrated with PopAds. No SQL database required — all data is stored in JSON files, making it simple and resource-efficient.

---

## ✨ Fitur Utama | Key Features

### 🇮🇩 Bahasa Indonesia
- ✅ Halaman daftar video & halaman pemutar video
- ✅ Dashboard admin untuk mengaktifkan/menonaktifkan iklan popunder
- ✅ Statistik real-time: pengunjung online & jumlah penayangan video
- ✅ Tanpa database — data disimpan di file JSON
- ✅ Sistem cache bawaan untuk performa lebih cepat
- ✅ Kategori video otomatis dari API
- ✅ Panel debug untuk memeriksa status iklan

### 🇬🇧 English
- ✅ Video listing page & video player page
- ✅ Admin dashboard to toggle popunder ads on/off
- ✅ Real-time statistics: online visitors & video views
- ✅ No database required — data stored in JSON files
- ✅ Built-in caching for faster performance
- ✅ Automatic video categories from API
- ✅ Debug panel to check ad status

---

## 📋 Persyaratan | Requirements

### 🇮🇩 Bahasa Indonesia
- Hosting dengan **PHP 7.4+** (cPanel biasa sudah cukup)
- Apache / LiteSpeed (untuk dukungan `.htaccess`)
- Domain dengan HTTPS disarankan

### 🇬🇧 English
- Hosting with **PHP 7.4+** (standard cPanel is sufficient)
- Apache / LiteSpeed (for `.htaccess` support)
- HTTPS-enabled domain recommended

---

## 📂 Struktur File | File Structure

| File | Fungsi (ID) | Description (EN) |
|---|---|---|
| `index.html` | Halaman utama: video, pencarian, kategori | Homepage: videos, search, categories |
| `watch.html` | Halaman nonton: player & embed code | Watch page: player & embed code |
| `admin.php` | Dashboard admin (iklan & statistik) | Admin dashboard (ads & stats) |
| `config.php` | Pengaturan: sandi, API, zona waktu | Settings: password, API, timezone |
| `proxy.php` | Proxy API (anti-CORS + cache) | API proxy (anti-CORS + cache) |
| `ads.php` / `ads.js` | Pengelolaan & pemasangan iklan | Ad management & injection |
| `ads.json` | Penyimpanan data iklan | Ad data storage |
| `track.php` / `track.js` | Pencatat pengunjung & penayangan | Visitor & view tracking |
| `stats.php` / `stats.json` | Data statistik | Statistics data |
| `.htaccess` | Keamanan: blokir akses file sensitif | Security: block sensitive file access |

---

## 🚀 Cara Pemasangan | Installation Guide

### 🇮🇩 Bahasa Indonesia
1. **Ubah sandi admin** — buka `config.php`, ganti `ganti_password_ini` dengan sandi Anda
2. **Verifikasi domain** — kirimkan domain Anda ke https://t.me/vidcodeapi untuk diverifikasi secara gratis
3. **Atur referer** — di `config.php`, isi `const UPSTREAM_REFERER = 'https://domainanda.com';` dengan domain Anda
4. **Upload semua file** ke folder publik hosting Anda
5. **Atur izin file** — ubah `ads.json` dan `stats.json` ke mode **664**
6. **Akses panel admin:** `https://domainanda.com/admin.php`

### 🇬🇧 English
1. **Change admin password** — open `config.php`, replace `ganti_password_ini` with your own password
2. **Verify your domain** — send your domain to https://t.me/vidcodeapi for free verification
3. **Set referer** — in `config.php`, update `const UPSTREAM_REFERER = 'https://yourdomain.com';` with your domain
4. **Upload all files** to your hosting public folder
5. **Set file permissions** — set `ads.json` and `stats.json` to **664**
6. **Access admin panel:** `https://yourdomain.com/admin.php`

---

## 💰 Cara Mendapatkan Penghasilan | How to Earn Money

### 🇮🇩 Bahasa Indonesia
1. Daftar sebagai **Publisher** di 👉 https://www.popads.net/users/refer/3664876
2. Tambahkan website Anda dan tunggu disetujui
3. Buat kode iklan **Popunder** di dashboard PopAds
4. Login ke `admin.php`, tempel kode iklan ke kolom Popunder, aktifkan, lalu klik **Simpan**
5. Iklan otomatis muncul di situs Anda — Anda dibayar tiap iklan terlihat!

> 💡 **Tips:** Gunakan mode incognito untuk mengetes iklan. Buka `?adsdebug=1` untuk melihat status iklan secara langsung.

### 🇬🇧 English
1. Sign up as a **Publisher** at 👉 https://www.popads.net/users/refer/3664876
2. Add your website and wait for approval
3. Create a **Popunder** ad code in your PopAds dashboard
4. Login to `admin.php`, paste the code into the Popunder box, enable it, then click **Save**
5. Ads appear automatically — you get paid every time an ad is shown!

> 💡 **Tip:** Use incognito mode to test ads. Open `?adsdebug=1` to view real-time ad status.

---

## 🔧 Pemecahan Masalah | Troubleshooting

| Pesan Debug | Penyebab & Solusi | Cause & Solution |
|---|---|---|
| `ads.php GAGAL` | File belum terupload/error PHP | File missing or PHP error |
| `popunder: KOSONG` | Iklan belum diatur / izin file kurang | Ads not set / file permission issue |
| `popunder: terpasang` | Kode aktif — cek akun PopAds/AdBlock | Code active — check PopAds account/AdBlock |
| `GAGAL dimuat` | Diblokir oleh browser/DNS/AdBlock | Blocked by browser/DNS/AdBlock |

---

## 🔒 Keamanan | Security

- ⚠️ **Ganti sandi default** segera setelah instalasi
- ⚠️ Jangan pernah membagikan file `config.php`
- ✅ `.htaccess` melindungi file sensitif dari akses publik
- ✅ API key dikirim lewat server — tidak terlihat di halaman

---

## 📞 Dukungan | Support

- 💬 **Telegram:** https://t.me/vidcodeapi

---

> ⚠️ **Catatan / Note:** Semua konten video diambil dari API eksternal. Pastikan penggunaan situs Anda mematuhi hukum yang berlaku di wilayah Anda. Semua integrasi iklan tunduk pada syarat dan ketentuan masing-masing penyedia layanan.
> *All video content is fetched from an external API. Ensure your usage complies with applicable local laws. All ad integrations are subject to each service provider's terms and conditions.*
