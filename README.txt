DELIVERY ORGANIZER — PROTOTIPE V2

Isi:
- index.html: aplikasi web responsif.
- manifest.webmanifest: konfigurasi PWA dan deklarasi Share Target.
- sw.js: service worker untuk cache dasar.

Fitur:
- Pengelompokan lokasi berdasarkan tanggal.
- Nama pelanggan, link Google Maps, status lunas/belum lunas, foto, catatan.
- Penyimpanan lokal pada browser/perangkat.
- Ekspor dan impor cadangan JSON.
- Pengaturan titik awal tetap (nama, koordinat, link).
- Peta OpenStreetMap dengan marker tujuan yang memiliki koordinat.
- Optimasi urutan nearest-neighbor berdasarkan jarak garis lurus (bukan jarak jalan).
- Membuka urutan tujuan di Google Maps sebagai rute multi-stop.
- Deklarasi Web Share Target untuk menerima link ketika PWA sudah dipasang dari situs HTTPS yang mendukungnya.

PENTING:
1. Peta dan tiles memerlukan koneksi internet.
2. Koordinat pelanggan perlu diisi untuk marker dan optimasi. Link pendek maps.app.goo.gl tidak selalu bisa dibaca menjadi koordinat oleh aplikasi secara offline.
3. Optimasi ini hanya heuristik jarak garis lurus. Tidak memperhitungkan jalan satu arah, kemacetan, atau waktu tempuh.
4. Data disimpan lokal di browser. Hapus data browser dapat menghapus data aplikasi. Gunakan Ekspor data.
5. Untuk menerima Share dari Android, aplikasi harus di-host melalui HTTPS lalu dipasang sebagai PWA. Share Target tidak otomatis aktif hanya dengan membuka file HTML.
6. Ini belum APK native. Untuk APK Android perlu dibungkus/di-build dengan toolchain Android (misalnya Capacitor + Android SDK) dan diuji pada perangkat.

Cara uji:
- Host folder ini pada layanan HTTPS.
- Buka di Chrome Android, pilih Install app / Add to Home Screen.
- Isi titik awal tetap dan koordinat tujuan.
- Dari Google Maps tekan Bagikan, pilih Delivery Organizer jika muncul.
