# 13 | CI/CD Automation

---

## Konfigurasi project

Praktikum ini menerapkan Continuous Integration (CI) dan Continuous Delivery (CD) pada project Flutter menggunakan GitHub Actions. Workflow digunakan untuk memeriksa format kode, menjalankan analisis statis, menjalankan test dengan code coverage, membangun aplikasi Android dalam format APK dan AAB, serta menyimpan hasil build sebagai artifacts.

| Komponen | Keterangan |
|---|---|
| Repository | `bavucadoz/244107020162-mobile-course` |
| Nama aplikasi | `campus_notify` |
| Folder project | `13-week-13-ci-cd-automation` |
| Versi aplikasi | `1.0.0+1` |
| Minimum Dart SDK | `^3.13.1` |
| Branch yang diuji | `develop` |
| Flutter | `3.47.6` |
| Dart | `3.13.5` |
| CI/CD | GitHub Actions |
| Workflow aktif | `.github/workflows/flutter-ci-week13.yml` |

Workflow aktif diletakkan pada folder `.github/workflows/` di root repository karena GitHub Actions mendeteksi workflow dari lokasi tersebut. Salinan konfigurasi juga tersedia di `13-week-13-ci-cd-automation/.github/workflows/flutter-ci.yml` sebagai bagian dari struktur folder Week 13.

---

## Tahapan workflow

Workflow dijalankan ketika terdapat push atau pull request pada branch `develop` atau `main` yang mengubah folder Week 13 atau file workflow terkait. Workflow juga dapat dijalankan secara manual melalui `workflow_dispatch`.

| No. | Tahapan | Tujuan |
|---|---|---|
| 1 | Checkout Repository | Mengambil source code dari repository GitHub. |
| 2 | Setup Flutter | Menyiapkan Flutter versi `3.47.6` pada runner. |
| 3 | Check Flutter Version | Memeriksa versi Flutter yang digunakan. |
| 4 | Install Dependencies | Mengunduh dependency project melalui `flutter pub get`. |
| 5 | Verify Flutter and Android Configuration | Memeriksa versi Flutter dan file konfigurasi Android, termasuk `android/app/build.gradle.kts`. |
| 6 | Check Dart Formatting | Memeriksa konsistensi format kode menggunakan Dart formatter. |
| 7 | Flutter Analyze | Menjalankan analisis statis dengan `flutter analyze --fatal-infos`. |
| 8 | Run Tests with Coverage | Menjalankan test dan menghasilkan laporan coverage. |
| 9 | Build APK Release | Membuat APK Android release. |
| 10 | Build App Bundle Release | Membuat Android App Bundle (AAB) release. |
| 11 | Upload Android Builds | Mengunggah file APK dan AAB sebagai GitHub Actions artifacts. |
| 12 | Upload Coverage Report | Mengunggah file laporan coverage `lcov.info`. |

Perintah utama yang dijalankan dalam workflow:

```bash
flutter pub get
dart format --output=none --set-exit-if-changed .
flutter analyze --fatal-infos
flutter test --coverage
flutter build apk --release
flutter build appbundle --release
```

---

## Hasil menjalankan workflow

Workflow GitHub Actions berhasil dijalankan pada branch `develop`. Seluruh tahapan pada job **Test and Build Android** menunjukkan status berhasil.

| Pemeriksaan | Hasil |
|---|---|
| Checkout Repository | PASS |
| Setup Flutter | PASS |
| Check Flutter Version | PASS |
| Install Dependencies | PASS |
| Verify Flutter and Android Configuration | PASS |
| Check Dart Formatting | PASS |
| Flutter Analyze | PASS |
| Run Tests with Coverage | PASS |
| Build APK Release | PASS |
| Build App Bundle Release | PASS |
| Upload Android Builds | PASS |
| Upload Coverage Report | PASS |

- Status workflow: **SUCCESS**.
- Branch: `develop`.
- Flutter: `3.47.6`.
- Dart: `3.13.5`.
- Durasi run yang berhasil: sekitar **5 menit 29 detik**.
- Workflow Run ID: `46292266678`.
- Commit: isi dengan hash commit yang terhubung ke run tersebut.

Tautan hasil workflow:

[GitHub Actions – Workflow Run 46292266678](https://github.com/bavucadoz/244107020162-mobile-course/actions/runs/46292266678)

Output pengujian yang terlihat pada proses pengerjaan menunjukkan **31 test passed**. Pada run terakhir, tahapan `Run Tests with Coverage` juga berstatus berhasil.

### Bukti hasil eksekusi

Simpan screenshot dari GitHub Actions ke folder `screenshots/` di dalam project Week 13, kemudian gunakan nama file berikut atau sesuaikan tautannya:

- Hasil seluruh tahapan workflow:
  ![GitHub Actions berhasil](screenshots/github-actions-success.png)
- Daftar artifacts yang berhasil diunggah:
  ![GitHub Actions artifacts](screenshots/github-actions-artifacts.png)
- Commit yang menjalankan workflow:
  ![Commit workflow](screenshots/ci-commit.png)

---

## Hasil build dan artifacts

Setelah seluruh pemeriksaan berhasil, workflow menghasilkan dua file build Android dan satu file laporan coverage.

| Artifact | File | Kegunaan |
|---|---|---|
| APK | `app-release.apk` | Paket aplikasi untuk instalasi dan pengujian pada perangkat Android. |
| AAB | `app-release.aab` | Format Android App Bundle untuk alur distribusi aplikasi, misalnya melalui Google Play. |
| Coverage | `lcov.info` | Data cakupan kode yang dieksekusi selama test. |

Lokasi output build di dalam project:

```text
build/app/outputs/flutter-apk/app-release.apk
build/app/outputs/bundle/release/app-release.aab
coverage/lcov.info
```

Nama artifacts pada halaman GitHub Actions:

| Nama artifact | Isi | Retensi |
|---|---|---|
| `android-builds-week13` | APK dan AAB | 7 hari |
| `coverage-week13` | `lcov.info` | 7 hari |

Artifacts dapat diunduh melalui bagian **Artifacts** pada halaman workflow run GitHub Actions. File artifacts disimpan selama tujuh hari sesuai konfigurasi workflow.

---

## Versioning

Versi aplikasi dikelola melalui field `version` pada `pubspec.yaml` dengan format:

```yaml
version: MAJOR.MINOR.PATCH+BUILD
```

Keterangan:

- **MAJOR**: perubahan besar yang tidak kompatibel dengan versi sebelumnya.
- **MINOR**: penambahan fitur yang tetap kompatibel.
- **PATCH**: perbaikan bug atau perubahan kecil.
- **BUILD**: nomor build yang dinaikkan untuk kebutuhan build atau unggahan berikutnya.

Berdasarkan `pubspec.yaml`, versi aplikasi yang digunakan pada praktikum ini adalah `1.0.0+1`. Artinya, versi aplikasi (`build-name`) adalah `1.0.0` dan nomor build (`build-number`) adalah `1`.

- Nama package: `campus_notify`.
- Versi saat ini: `1.0.0+1`.
- Versi minimum Dart SDK yang dideklarasikan: `^3.13.1`.
- Rencana versi berikutnya: ditentukan ketika terdapat perubahan fitur atau perbaikan yang akan dirilis. Nomor build perlu dinaikkan untuk build/unggahan berikutnya sesuai kebutuhan distribusi.

Versi Flutter yang digunakan pada proses CI adalah `3.47.6` dengan Dart `3.13.5`. Versi toolchain ini ditetapkan pada workflow agar proses CI menggunakan versi yang konsisten dengan pengujian lokal.

---

## Keamanan dan Risiko

Beberapa hal yang perlu diperhatikan dalam penggunaan CI/CD:

1. **API key dan credential** – API key, token, password, dan credential privat tidak boleh ditulis langsung di source code atau di-commit ke repository. Simpan credential yang diperlukan oleh workflow melalui GitHub Actions Secrets.
2. **Signing aplikasi** – Keystore dan password signing produksi harus disimpan secara rahasia. Workflow build untuk pemeriksaan biasa tidak perlu membuka material signing produksi.
3. **Konfigurasi aplikasi klien** – Nilai yang diteruskan melalui `--dart-define` tetap dapat diekstrak dari aplikasi klien sehingga tidak boleh digunakan sebagai tempat menyimpan secret.
4. **Dependency** – Dependency Flutter dan Android perlu ditinjau serta diperbarui secara berkala. Perubahan versi dependency perlu diikuti pemeriksaan dan test ulang.
5. **Pemeriksaan sebelum rilis** – Keberhasilan pipeline belum menggantikan pengujian pada perangkat fisik, pemeriksaan konfigurasi produksi, dan persetujuan rilis.
6. **Retensi artifacts** – Artifacts pada workflow ini disimpan selama tujuh hari. Unduh dan arsipkan hasil build secara terpisah apabila diperlukan untuk dokumentasi jangka panjang.

---

## Refleksi

- **Masalah apa yang ditemukan otomatis sebelum perubahan di-merge?**

  = GitHub Actions membantu menemukan masalah kualitas kode dan konfigurasi sebelum perubahan dinyatakan siap. Pada proses pengerjaan, `flutter analyze --fatal-infos` mendeteksi penggunaan import Material yang sudah deprecated. Proses build awal juga gagal karena runner tidak menemukan file Gradle dengan nama `android/app/build.gradle`, sementara project menggunakan Kotlin DSL melalui `android/app/build.gradle.kts`. Pemeriksaan konfigurasi Android dan penyesuaian workflow kemudian dilakukan sampai tahapan analyze, test, APK, dan AAB berhasil.

- **Informasi apa yang dibutuhkan untuk menyelidiki build yang gagal?**

  = Informasi yang dibutuhkan meliputi nama tahapan yang gagal, log lengkap dan pesan error, versi Flutter dan Dart pada runner, branch serta commit yang sedang diuji, struktur file project, konfigurasi Gradle, dan dependency yang digunakan. Informasi tersebut membantu membedakan masalah pada source code, konfigurasi Android, dependency, atau environment CI.

- **Bagian mana yang masih perlu persetujuan atau pemeriksaan manual sebelum rilis?**

  = Pengujian aplikasi pada perangkat Android fisik, pemeriksaan UI/UX, pengujian fitur yang bergantung pada jaringan atau layanan eksternal, pemeriksaan keamanan credential, konfigurasi signing produksi, serta persetujuan distribusi aplikasi masih perlu dilakukan secara manual. Status CI yang berhasil menunjukkan pemeriksaan otomatis telah lulus, tetapi tidak otomatis menjamin aplikasi siap dipublikasikan.

---

## Kesimpulan

Penerapan GitHub Actions pada project Week 13 berhasil dilakukan. Workflow dapat menjalankan pemeriksaan format kode, analisis statis, test beserta code coverage, membangun APK dan AAB, serta mengunggah hasil build dan laporan coverage sebagai artifacts.

Dengan adanya pipeline CI/CD, pemeriksaan kualitas dan proses build menjadi lebih konsisten serta dapat dijalankan secara otomatis setiap kali terdapat perubahan pada project Week 13. Hasil workflow juga dapat ditinjau kembali melalui log dan artifacts pada GitHub Actions.
