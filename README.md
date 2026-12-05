# Absensi dan Gaji Karyawan — APK Android

Aplikasi jadwal shift, absensi, gaji, dan slip pegawai (kode SOP/SOS untuk stock opname),
dibungkus sebagai aplikasi Android memakai Capacitor. APK dibuat otomatis oleh GitHub Actions.

## Cara membuat APK (tanpa Android Studio)
1. Buat repositori baru di GitHub, lalu unggah **seluruh isi folder ini**
   (termasuk folder `.github`, `www`, dan `assets`).
2. Buka tab **Actions** → workflow **Build APK** → tunggu sekitar 5–8 menit sampai hijau.
   (Kalau tidak jalan otomatis: pilih **Run workflow**.)
3. Klik hasil run tersebut → bagian **Artifacts** → unduh **absensi-gaji-apk** → ekstrak ZIP → `absensi-gaji.apk`.
4. Kirim APK ke HP, buka, izinkan "Instal dari sumber tidak dikenal", lalu pasang.

### Rilis dengan link unduh langsung
Beri tag versi, misalnya `v1.1.0`:
`git tag v1.1.0 && git push origin v1.1.0` — APK akan muncul di halaman **Releases**.

## Mengubah aplikasi
Semua tampilan dan logika ada di `www/index.html`. Edit, commit, dan APK baru terbuat otomatis.
Ikon ada di `assets/` (`icon-only.png`, `icon-foreground.png`, `icon-background.png`, `splash*.png`).
Nama aplikasi dan ID paket ada di `capacitor.config.json`.

## Catatan
- Data tersimpan di HP (penyimpanan aplikasi). Menghapus data aplikasi atau mencopot pemasangan akan menghapus data.
- Tombol Print/PDF disembunyikan di APK. Gunakan **JPEG** atau **Export Excel** lalu bagikan lewat WhatsApp.
- APK ini bertanda tangan *debug* sehingga bisa langsung dipasang. Untuk Google Play diperlukan APK/AAB bertanda tangan rilis.
- Kunci lisensi dibuat dari generator lisensi (kunci publik sudah tertanam di `www/index.html`).
