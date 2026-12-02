# Generator Laporan Keuangan (APK)

Aplikasi Android (WebView, berjalan offline) untuk membuat laporan laba rugi & neraca simulasi yang selalu seimbang, beserta simulasi kredit maksimal (RPC, WCTO, NTA, Cash Flow) dan proyeksi triwulan/semester/tahunan.

Semua hasil bercap **SIMULASI**: untuk latihan, pengajaran, dan data uji, bukan laporan keuangan resmi.

## Mendapatkan APK
Setiap push ke `main` menjalankan GitHub Actions (`.github/workflows/build-apk.yml`) dan menerbitkan `GeneratorLaporanKeuangan.apk` di halaman **Releases**.

## Fitur khusus versi aplikasi
- **Salin Excel**: menyalin tabel ke clipboard HP.
- **.xls**: menyimpan file ke folder Download (Android 10+) dan membuka menu bagikan.
- **Cetak**: membuka dialog cetak Android / Simpan sebagai PDF (A4 lanskap).

Kode tampilan ada di `app/src/main/assets/index.html`.
