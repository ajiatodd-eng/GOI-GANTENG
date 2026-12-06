BTQ SMART LEARNING KELAS 6 — PWA

Isi:
- index.html: aplikasi latihan BTQ
- manifest.webmanifest: identitas dan pengaturan instalasi PWA
- service-worker.js: cache aplikasi untuk penggunaan offline setelah kunjungan pertama
- icons/: ikon aplikasi

CARA MENJALANKAN / MEMASANG:
1. Ekstrak ZIP ini.
2. Upload seluruh isi folder (index.html, manifest.webmanifest, service-worker.js, folder icons) ke hosting statis yang mendukung HTTPS.
3. Buka URL HTTPS di Chrome Android.
4. Pilih menu browser > "Install app" / "Tambahkan ke layar utama".
5. Buka aplikasi sekali saat online agar file aplikasi tersimpan untuk akses offline.

PENTING:
- PWA dan Service Worker tidak dapat dipasang dengan benar hanya dengan membuka file:// dari file manager.
- Gunakan HTTPS atau localhost.
- Progres/riwayat soal disimpan di localStorage browser/perangkat yang digunakan.
- Versi ini berisi bank soal awal 40 pertanyaan; 30 soal dipilih tiap sesi. Bank soal perlu diperluas agar variasi tanpa pengulangan dapat berlangsung lebih banyak sesi.
