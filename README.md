# Smart RFID Barrier Gate — Simulasi Tanpa Hardware

Website simulasi kontrol akses parkir RFID. Tidak membutuhkan ESP32, RFID reader, servo, atau perangkat fisik.

## Menjalankan
Buka `index.html` di browser.

## Deploy GitHub Pages
1. Buat repository publik bernama `smart-rfid-barrier-gate`.
2. Upload tiga file ini langsung ke root repository: `index.html`, `style.css`, `app.js`.
3. Buka Settings → Pages.
4. Pada Build and deployment pilih Deploy from a branch.
5. Pilih branch `main`, folder `/ (root)`, lalu Save.
6. Tunggu deployment selesai. URL publik berbentuk `https://USERNAME.github.io/smart-rfid-barrier-gate/`.

Ganti USERNAME dengan username GitHub kamu. URL baru aktif setelah repository dibuat dan GitHub Pages berhasil deploy.

## Uji coba
- Kartu Mahasiswa: `A1B2C3D4` (valid)
- Kartu Dosen: `11223344` (valid)
- Kartu tidak terdaftar: `DEADBEEF` (ditolak)
- Tombol buka manual, tutup palang, riwayat, dan ekspor CSV.
