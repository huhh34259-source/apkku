# CustomTabShell

App native kecil: MainActivity membuka `http://192.168.0.1/index.html` di Chrome Custom Tab, lalu menutup dirinya.
Tidak ada WebView, jadi login Google, sesi, dan sandi tersimpan memakai Chrome asli.

Ubah URL: `app/src/main/res/values/strings.xml` (`target_url`).

## Build
- Android Studio: buka folder ini, Build > Build APK(s).
- CLI: `gradle assembleDebug` (Gradle 8.7, JDK 17, Android SDK 34) -> `app/build/outputs/apk/debug/app-debug.apk`
- GitHub: push ke repo, jalankan workflow "Build APK", unduh artifact.

APK debug sudah otomatis ditandatangani (debug key) dan bisa langsung di-install.
Catatan: HP harus satu jaringan dengan 192.168.0.1.
