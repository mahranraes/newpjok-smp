# PJOK Guru SMP – proyek APK

Isi: folder `www` (aplikasi), konfigurasi Capacitor, ikon logo PJOK SMP, dan workflow GitHub Actions.

## Cara membuat APK lewat GitHub (tanpa Android Studio)
1. Buat repositori baru di GitHub (boleh privat).
2. Unggah **seluruh isi** folder ini (termasuk folder `.github`, `www`, `assets`) ke cabang `main`.
3. Buka tab **Actions** → pilih **Build APK PJOK Guru SMP** → **Run workflow**. (Workflow juga jalan otomatis setiap ada push.)
4. Tunggu sekitar 5–10 menit. Setelah hijau, buka run tersebut dan unduh artefak **PJOK-Guru-SMP-apk** (berisi `app-debug.apk`).
5. Pasang `app-debug.apk` di HP (izinkan "pasang dari sumber tidak dikenal").

## Catatan
- `appId` ada di `capacitor.config.json` (`id.mhrnki.pjoksmp`); sengaja berbeda dari aplikasi SMA/SMK dan SD.
- APK bertanda tangan debug, cukup untuk dipasang langsung. Untuk Play Store diperlukan APK/AAB rilis bertanda tangan sendiri.
- Memperbarui isi aplikasi: ganti file di `www`, push ulang, jalankan workflow lagi.

## Fitur pengingat
Menu "Jadwal & Pengingat": input kelas, hari, dan jam ke-; beranda menampilkan jadwal hari ini dan pengingat sebelum mengajar. Notifikasi HP memakai plugin @capacitor/local-notifications (aktifkan lewat tombol di menu tersebut pada APK).

## Isi v1.0
- Bahan: *MASTER ENSIKLOPEDIA PJOK SMP VII–IX (revisi audit 81 modul)*: panduan, CP Fase D, katalog materi, ATP, template modul, bank asesmen dan rubrik, bank soal, administrasi guru, 14 ensiklopedia materi (III-A s.d. III-N), atlas visual, dan 81 modul ajar operasional.
- Kelas VII, VIII, dan IX (Fase D): masing-masing 27 topik materi yang terhubung ke modul ajar master, dengan TP, ATP, Prota, dan Promes mingguan.
- Generator modul ajar (otomatis atau manual), LKPD rinci dengan galeri gambar, jurnal dengan referensi isian; skenario pembelajaran alternatif; presensi; nilai; KKG/MGMP; peran tambahan; pustaka olahraga; ekspor PDF/Word/Excel.
- Prota/Promes memakai asumsi 18 minggu efektif per semester dan JP per minggu yang dapat diubah di halaman Prota & Prosem (1 JP = 40 menit).
