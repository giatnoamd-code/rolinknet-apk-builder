# ROLINKNET APK BUILDER — FASE 1

Template GitHub Actions untuk membangun APK dari repository Android di GitHub.
Proses kompilasi berjalan di runner GitHub Actions, bukan di HP.

## Persyaratan repository sumber Android

- Repository GitHub dapat diakses oleh workflow.
- Berisi proyek Android Gradle yang valid.
- Memiliki Gradle Wrapper (`gradlew`) di direktori root.
- Memiliki Android module, biasanya `app`.
- Proyek kompatibel dengan Java 17. Versi Java/Gradle dapat disesuaikan jika proyek lama memerlukannya.

## Cara memasang

1. Buat repository GitHub baru, misalnya `rolinknet-apk-builder`.
2. Upload seluruh isi folder template ini ke root repository.
3. Pastikan file workflow berada di `.github/workflows/build-apk.yml`.
4. Buka tab **Actions** dan aktifkan Actions jika diminta.

## Cara menjalankan build

1. Buka **Actions**.
2. Pilih **ROLINKNET APK Builder**.
3. Tekan **Run workflow**.
4. Isi:
   - `repository_url`: URL repository Android, misalnya `https://github.com/pemilik/proyek-android`
   - `branch`: nama branch, biasanya `main`
   - `gradle_task`: biasanya `:app:assembleDebug`
5. Tekan **Run workflow**.
6. Tunggu proses selesai.
7. Buka hasil workflow dan unduh APK pada bagian **Artifacts**.

## Catatan penting

- FASE 1 hanya membangun APK Debug dari repository Android yang sudah ada.
- Template ini tidak mengubah website menjadi aplikasi dan tidak mengambil source code dari URL website.
- `https://muse.ai` adalah alamat website, bukan URL repository source code Android. Untuk membuat APK Muse, perlu proyek Android pembungkus WebView tersendiri atau source code Android resmi yang memang tersedia.
- Repository privat memerlukan rancangan autentikasi tambahan. Template awal ini membatasi input ke URL GitHub HTTPS dan ditujukan untuk repository publik.
- APK Debug bukan rilis produksi. Penandatanganan Release dengan keystore aman akan ditambahkan pada fase berikutnya.
- Jangan memasukkan password, token, atau keystore ke dalam source code.
