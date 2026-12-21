# HtmlToApk — Project Android WebView (siap build via GitHub Actions)

Project ini membungkus HTML/CSS/JS kamu jadi aplikasi Android (APK) pakai WebView.
Sudah mendukung:
- **Tema gelap & terang** otomatis ikut pengaturan HP (lewat `Theme.MaterialComponents.DayNight` + CSS `prefers-color-scheme`).
- **Multi-bahasa**: nama aplikasi lewat `res/values-xx/strings.xml`, isi halaman lewat JS sederhana di `index.html` (deteksi `navigator.language`).
- Ringan: hanya WebView, tanpa framework berat (bukan Capacitor/Cordova), ukuran APK kecil.

## Langkah pakai

1. **Ganti konten web kamu**
   Taruh file HTML/CSS/JS/gambar kamu di folder:
   `app/src/main/assets/www/`
   Pastikan file utama bernama `index.html` (atau ubah baris `loadUrl` di `MainActivity.java`).

2. **Ganti nama & ID aplikasi (opsional tapi disarankan)**
   - Nama aplikasi: edit `app_name` di
     `app/src/main/res/values/strings.xml`,
     `values-in/strings.xml`, `values-en/strings.xml` (tambah folder `values-xx` lain untuk bahasa baru).
   - ID paket (applicationId & namespace): ganti `com.example.htmltoapk` di
     `app/build.gradle`, `AndroidManifest.xml`, dan path folder Java
     (`app/src/main/java/com/example/htmltoapk/MainActivity.java`).

3. **Upload ke GitHub**
   ```bash
   git init
   git add .
   git commit -m "Init HtmlToApk"
   git branch -M main
   git remote add origin https://github.com/USERNAME/NAMA-REPO.git
   git push -u origin main
   ```

4. **Build otomatis**
   Setiap push ke branch `main`, GitHub Actions (`.github/workflows/build-apk.yml`) membangun APK debug. APK tersedia sebagai artifact `app-debug-apk` di halaman run pada tab **Actions**.

5. **Buat GitHub Release dengan APK**
   Di repo GitHub, buka **Releases → Draft a new release**, buat tag (contoh `v1.0.0`), lalu tekan **Publish release**. Actions akan membangun APK dan melampirkan `app-debug.apk` ke Release tersebut. Unduh APK dari bagian **Assets** pada halaman Release.

APK debug ditandatangani dengan debug key bawaan, jadi bisa dipasang untuk uji coba (aktifkan izin "install dari sumber tidak dikenal" jika diminta).

## Catatan tentang rilis ke Play Store
APK yang dilampirkan workflow ini adalah **debug build** untuk pengujian, bukan APK produksi Play Store. Rilis produksi memerlukan keystore signing sendiri dan konfigurasi `assembleRelease`.

## Struktur penting
```
app/src/main/assets/www/index.html   <- konten web kamu
app/src/main/res/values*/strings.xml <- nama aplikasi per bahasa
app/src/main/res/values(-night)/themes.xml <- warna tema terang/gelap
app/src/main/java/.../MainActivity.java    <- WebView + auto dark mode
.github/workflows/build-apk.yml            <- otomatisasi build APK
```
