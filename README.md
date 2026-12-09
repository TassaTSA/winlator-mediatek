# Winlator MediaTek

Winlator (fork dari [brunodev85/winlator](https://github.com/brunodev85/winlator) 11.2) yang dioptimasi untuk HP MediaTek/Mali — contohnya POCO X7 Pro. Tujuannya: ringan, adem, dan smooth.

> Ini fork komunitas, bukan Winlator resmi. Winlator resmi ada di https://github.com/brunodev85/winlator.

## Yang diubah dari Winlator resmi

### 1. Perbaikan force close saat copy-paste

Winlator bisa force close saat kamu menyalin teks/gambar di Android lalu kembali ke Winlator. Saat jendela kembali fokus, Winlator membaca clipboard — kalau isinya data non-teks (misalnya gambar), pembacaan teksnya bernilai kosong dan aplikasi crash.

Perbaikan di `XServerDisplayActivity.onWindowFocusChanged()`: isi clipboard dicek dulu (kalau bukan teks, dilewati saja) dan seluruh proses sinkronisasi clipboard dibungkus try-catch, supaya copy-paste tidak pernah lagi membuat aplikasi force close.

### 2. Default ramah MediaTek (Mali)

Saat membuat Container baru, defaultnya sudah diatur untuk HP MediaTek:

- **Resolusi: 800x600** — lebih ringan dari 1280x720, lebih adem dan lebih mulus.
- **DX Wrapper: WineD3D** — bukan DXVK (DXVK berat dan kurang cocok untuk GPU Mali).
- **Graphics driver: Vortek + Gladio** — Turnip hanya untuk Snapdragon/Adreno, jadi tidak dipakai di sini.
- **Box64 preset: Conservative** — lebih stabil dan adem daripada Performance.

Semua default ini masih bisa diubah di pengaturan Container kalau kamu mau.

## Cara install APK

1. Download APK dari tab [Actions](../../actions) (artifact `winlator-mediatek-apk`).
2. Di HP, izinkan "Install dari sumber tidak dikenal" untuk browser/file manager kamu.
3. Install APK-nya, lalu buka Winlator dan tunggu proses instalasi pertama selesai.
4. Buat Container baru (defaultnya sudah 800x600 + WineD3D + Vortek/Gladio), lalu jalankan.

Catatan: kalau Winlator resmi sudah terpasang, hapus dulu — APK ini memakai tanda tangan debug yang berbeda, jadi tidak bisa ditimpa langsung. Update APK fork ini ke depannya memakai tanda tangan yang sama, jadi bisa langsung ditimpa.

## Cara install browser terbaru (Chrome / Firefox) DI DALAM Winlator

Browser Windows **tidak bisa** dibundel di dalam APK — browser di-install sendiri di dalam container Winlator, caranya:

1. Di HP Android (di luar Winlator), download installer browser Windows:
   - **Google Chrome**: buka https://www.google.com/chrome/ di browser HP, download `ChromeStandaloneSetup64.exe`
   - **Mozilla Firefox**: buka https://www.mozilla.org/firefox/download/, download `Firefox Setup.exe`
   - Simpan di folder **Download** HP.
2. Buka Winlator MediaTek, lalu jalankan Container.
3. Di dalam container, buka File Manager dan cari drive **D:** (folder Download HP), lalu klik 2x file installer tadi.
4. Ikuti proses install seperti di Windows biasa.
5. Setelah selesai, Chrome/Firefox bisa dibuka dari dalam container.

Catatan: browser Windows di dalam Winlator berjalan lewat Wine + Box64, jadi lebih berat daripada browser Android biasa. Pakai seperlunya (misalnya situs yang butuh Chrome desktop). Untuk browsing biasa, tetap lebih ringan pakai Chrome/Firefox Android.

## Catatan performa

Performa dan suhu tergantung HP, aplikasi/game yang dijalankan, dan pengaturan container. Tidak ada jaminan "pasti tidak panas" — default di atas dibuat seringan mungkin supaya HP MediaTek tetap adem dan mulus untuk pemakaian wajar.

## Struktur repo

- Repo ini (induk) berisi submodul dan workflow build.
- `app` -> [TassaTSA/winlator-app-mediatek](https://github.com/TassaTSA/winlator-app-mediatek): kode aplikasi Android + semua patch MediaTek.
- `vortek`, `gladio`: source driver grafis (upstream).

## Build sendiri

Build berjalan otomatis lewat GitHub Actions (`.github/workflows/build-apk.yml`): Ubuntu + JDK 17 + Android SDK bawaan runner, `./gradlew assembleDebug` di dalam submodul `app`. Hasilnya berupa artifact `winlator-mediatek-apk`.
