# Tebak Kata V1.2

Nama aplikasi telah diganti menjadi **Tebak Kata**. Prototipe ini berisi 100 soal, 10 soal per level, skor, koin virtual, petunjuk, dan penyimpanan progres lokal di browser.

## Uji coba di HP Android
1. Unduh dan ekstrak ZIP.
2. Buka `index.html` untuk pengujian dasar.
3. Untuk memasang sebagai PWA, unggah semua file ke hosting HTTPS (misalnya GitHub Pages), buka alamatnya di Chrome Android, lalu pilih menu > Tambahkan ke layar utama/Install app.

## Batasan
Belum ada login, sinkronisasi cloud, leaderboard online, AdMob, atau APK native. Skor/koin disimpan di localStorage perangkat/browser. Koin tidak dapat diuangkan. Jangan gunakan skor lokal untuk kompetisi berhadiah.

## Pengembangan online berikutnya
Integrasikan Firebase Authentication dan Firestore dengan aturan keamanan per pengguna. Validasi skor di backend tepercaya sebelum digunakan pada leaderboard. Paket ini adalah kode sumber prototipe, bukan APK siap instalasi atau aplikasi siap rilis.
