# Blurt — Android WebView Ilovasi

Ushbu loyiha **ApkStudio** yordamida yaratilgan tayyor Android Kotlin Gradle loyihasidir.

- **Ilova nomi:** Blurt
- **Sayt manzili:** https://blurt-production-ff8971c8.up.railway.app/
- **Package ID:** `app.railway.blurt`
- **Versiya:** 1.0.0 (code 1)

## 1-usul: Android Studio orqali APK yig‘ish (Kompyuterda)
1. Arxivni (.zip) papkaga chiqaring.
2. **Android Studio** dasturini oching va **Open** tugmasi orqali ushbu papkani tanlang.
3. Gradle sinxronizatsiyasi tugashini kuting (internet yoqilgan bo‘lishi kerak).
4. Yuqori menyudan **Build → Build Bundle(s) / APK(s) → Build APK(s)** ni bosing.
5. Tayyor fayl: `app/build/outputs/apk/debug/app-debug.apk`.

## 2-usul: GitHub Actions orqali APK yig‘ish (Android Studio o‘rnatmasdan)
1. GitHub.com saytida yangi repository oching.
2. Arxiv ichidagi barcha fayllarni (jumladan `.github/workflows/build-apk.yml` papkasini ham) yuklang.
3. GitHub’da **Actions** bo‘limiga kiring va **Build Android APK** ishga tushishini kuting (~2-3 daqiqa).
4. Jarayon tugagach, pastdagi **Artifacts** qismidan tayyor `app-debug.apk` faylini yuklab oling.
