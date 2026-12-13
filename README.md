# Cara Mengkompilasi Menjadi `Agendaku.apk`

Paket proyek ini sudah dikonfigurasi menggunakan **Capacitor** dengan App ID `com.agendaku.app` dan nama aplikasi **AgendaKu**.

## Opsi 1: Otomatis Tanpa Install Android Studio (Via GitHub Actions)
1. Buat repository baru di GitHub dan unggah seluruh isi folder ini (termasuk folder tersembunyi `.github/workflows/build-apk.yml`).
2. Buka tab **Actions** di repository GitHub Anda -> pilih **Build Agendaku.apk** -> klik **Run workflow**.
3. Setelah selesai (~2 menit), unduh file **`Agendaku.apk`** dari bagian **Artifacts** dan langsung install di ponsel Android Anda.

## Opsi 2: Build Lokal Menggunakan Android Studio
1. Pastikan **Node.js (v18+)** dan **Android Studio** sudah terpasang di komputer Anda.
2. Buka terminal di folder proyek ini, lalu jalankan perintah:
   ```bash
   npm install
   npx cap add android
   npx cap sync android
   npx cap open android
   ```
3. Setelah proyek terbuka di Android Studio, pilih menu:
   **Build > Build Bundle(s) / APK(s) > Build APK(s)**
4. File APK akan muncul di `android/app/build/outputs/apk/debug/app-debug.apk` — ubah namanya menjadi **`Agendaku.apk`**.
