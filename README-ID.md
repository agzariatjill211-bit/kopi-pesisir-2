# Kedai Kopi Pesisir — Android

Proyek Android ini membungkus `kopipesisir.html` menggunakan Android WebView.

## Cara menghasilkan APK dengan Android Studio
1. Ekstrak ZIP ini.
2. Buka folder `KedaiKopiPesisir-Android` di Android Studio.
3. Tunggu Gradle Sync selesai (gunakan JDK 17 dan Android SDK 35).
4. Pilih **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
5. APK debug tersedia di `app/build/outputs/apk/debug/app-debug.apk`.

## Build otomatis melalui GitHub Actions
1. Buat repository GitHub baru lalu unggah seluruh isi folder proyek ini.
2. Buka tab **Actions** dan jalankan workflow **Build Android APK**.
3. Setelah selesai, unduh artifact `KedaiKopiPesisir-debug-apk`.

## Catatan
- WebView mengaktifkan JavaScript dan DOM storage agar game serta penyimpanan progres berjalan.
- HTML memuat Tailwind CSS dan font Inter dari CDN, sehingga koneksi internet diperlukan untuk memuat aset tersebut.
- ID aplikasi: `id.kedaikopipesisir.app`.
