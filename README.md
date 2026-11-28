# Kamera Timestamp

Kamera web (PWA) dengan timestamp di foto: tanggal, jam, koordinat GPS, akurasi, alamat otomatis, catatan, dan nomor foto. Jalan di Chrome/Edge komputer dan Android.

## Cara publish di GitHub Pages
1. Buat repo baru di GitHub (public), misalnya `kamera-timestamp`.
2. Upload semua isi folder ini (index.html, manifest.webmanifest, sw.js, folder icons, README.md) lewat **Add file → Upload files**.
3. Buka **Settings → Pages**. Di *Build and deployment*, pilih **Deploy from a branch**, branch `main`, folder `/ (root)`, lalu **Save**.
4. Tunggu 1-2 menit. Link aplikasi: `https://USERNAME.github.io/kamera-timestamp/`

## Cara instal
- **Android (Chrome):** buka link, tap tombol **Instal Aplikasi** (atau menu ⋮ → *Instal aplikasi / Tambahkan ke layar utama*).
- **Komputer (Chrome/Edge):** klik tombol **Instal Aplikasi** atau ikon instal di address bar.
- **iPhone (Safari):** tombol Bagikan → *Tambah ke Layar Utama*.

## Catatan
- Wajib HTTPS (GitHub Pages sudah HTTPS) supaya kamera dan GPS bisa dipakai.
- Alamat otomatis memakai OpenStreetMap Nominatim, butuh internet. Data alamat OSM di Indonesia kadang kurang lengkap.
- Update aplikasi: ganti file `index.html` di repo, lalu buka ulang aplikasi (dua kali jika belum berubah).

## Mode offline
- Setelah dibuka sekali dengan internet, seluruh aplikasi tersimpan di perangkat dan bisa dipakai tanpa internet.
- Foto otomatis tersimpan di **Galeri aplikasi** (IndexedDB browser), tidak perlu diunduh. Buka foto lalu pilih Unduh/Bagikan kalau perlu salinan di perangkat.
- Foto di galeri aplikasi hilang jika data situs dihapus atau aplikasi di-uninstall. Unduh dulu foto penting.
- Offline: jam, tanggal, dan koordinat GPS tetap jalan. Alamat otomatis butuh internet.
- Update: perubahan baru muncul pada pembukaan kedua setelah file di GitHub diganti.
