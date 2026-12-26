# Mini-Smaart v5.24 — Android Wrapper

Proyek Android berbasis Capacitor 6 dengan jembatan input audio native yang diadaptasi dari PhaseAF v0.16.1.

## Isi proyek
- `www/index.html` — Mini-Smaart v5.24 asli, fungsi analisis tidak ditulis ulang.
- `www/usb-stereo-shim.js` — jembatan `getUserMedia` ke input Android `AudioRecord` dan penyimpanan file ke Download.
- `ci/android/UsbStereoPlugin.java` — input audio native, daftar perangkat input, dan ekspor file.
- `ci/icon-res/` — ikon launcher Mini-Smaart (density dan adaptive icon).
- `.github/workflows/build-apk.yml` — build APK otomatis di GitHub Actions.

## Build APK lewat GitHub
1. Buat repository baru di GitHub.
2. Upload **isi folder proyek ini** ke root repository (jangan upload folder pembungkus luarnya saja).
3. Pastikan `.github/workflows/build-apk.yml` ikut ter-upload.
4. Buka tab **Actions** → **Build Mini-Smaart v5.24 Android APK** → **Run workflow**.
5. Jika build selesai hijau, buka hasil run → Artifacts → unduh `Mini-Smaart-v5.24-debug-apk`.
6. Ekstrak ZIP artifact lalu instal `app-debug.apk` pada HP Android.

## Cara uji pertama
1. Hubungkan mic/interface melalui OTG dan pastikan Android mengenali perangkat USB.
2. Buka Mini-Smaart, izinkan akses mikrofon.
3. Tekan **Mulai Mic**. Pilih input USB bila pilihan input tersedia.
4. Pastikan level MIC bergerak. Untuk uji awal, gunakan referensi **Digital** dan output generator melalui speaker dengan volume rendah.
5. Nyalakan Pink Noise, periksa level MIC dan kestabilan grafik. Lakukan kalibrasi **Nol Latensi** sesuai petunjuk di aplikasi sebelum memakai jarak relatif.
6. Uji mode loopback hanya bila interface menyediakan input stereo dan kabel loopback terpasang sesuai petunjuk Mini-Smaart.

## Catatan penting tentang audio dua arah
- Input ditangani oleh plugin native Android `AudioRecord`; output generator tetap memakai Web Audio `AudioContext.destination` seperti HTML aslinya. Jadi aplikasi dapat merekam sambil mengeluarkan pink noise/sweep (full-duplex), selama perangkat Android dan interface mengizinkan keduanya.
- **Pemilihan/routing output USB belum dikendalikan secara native oleh proyek dasar PhaseAF.** Android biasanya merutekan output ke perangkat audio aktif/default, tetapi tidak ada jaminan bahwa output akan menuju port USB tertentu. Pastikan output terdengar pada port yang benar sebelum mengukur.
- Jembatan input menggunakan buffer audio dan AudioWorklet untuk memasok stream ke Web Audio. Buffer ini dapat menambah latensi tetap. Untuk mode Digital, lakukan Nol Latensi setiap kali stream/perangkat audio dimulai ulang atau berubah. Untuk pengukuran delay absolut dan kestabilan terbaik, interface USB stereo dengan loopback fisik pada DAC/ADC yang sama lebih disarankan.
- Bila memakai mic eksternal melalui jack 3,5 mm/splitter HP, Android umumnya mengekspos input sebagai mono. Ini tetap cocok untuk pengukuran dengan referensi Digital; mode loopback stereo membutuhkan interface USB audio yang benar-benar menyediakan dua kanal input.
- Bila Android hanya membuka satu kanal input, mode loopback stereo tidak tersedia; gunakan referensi Digital.
- Hasil pengukuran belum dapat dijamin setara Smaart Live sebelum diuji langsung dengan HP, interface USB, mic, amplifier, speaker, dan kabel yang sama.

## Identitas aplikasi
- Nama: Mini-Smaart
- Application ID: `com.minismaart.audio`
- Versi web: 5.24
- Folder ekspor: `Download/Mini-Smaart`

## Jika build gagal
Kirim 30–50 baris log terakhir dari langkah GitHub Actions yang berwarna merah.
