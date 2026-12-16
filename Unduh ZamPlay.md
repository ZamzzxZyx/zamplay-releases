**ZamPlay** [Fitur](#fitur) [Keamanan](#aman) [Izin](#izin) [Memasang](#pasang) [Riwayat](#riwayat)[FAQ](#faq)

APK · Android 7.0+

# Zam Play

Toko aplikasi Android untuk memasang APK di luar Play Store. Developer mengunggah aplikasinya sendiri, ZamPlay memeriksa berkasnya, dan kamu mengunduh serta memasangnya dari satu aplikasi.

[Unduh APK 1.2.0](https://www.mediafire.com/file/74dbqg5cfhps96v/ZamPlay-V1.2.0-releases.apk/file) Berkas dihosting di MediaFire. Setelah halaman terbuka, tekan tombol unduh di sana.

**ZamPlay** Toko aplikasi sideload

Versi unduhan

1.2.0 (rilis)

Nama paket

io.zamplay.app

Android minimum

7.0 Nougat (API 24)

Bahasa

Indonesia, English

Tema

Terang, gelap, ikut sistem

Masuk

Akun GitHub

Format dipasang

APK, XAPK, APKS

Dibuat dengan

Flutter

## *01* Apa itu ZamPlay

ZamPlay bekerja seperti Play Store, tetapi untuk aplikasi yang dibagikan sebagai berkas APK. Setiap developer menyimpan APK-nya di GitHub Releases miliknya sendiri. ZamPlay mendaftarkan versinya, memindai berkasnya, dan menampilkannya di katalog setelah admin menyetujui.

Di sisi pengguna, kamu bisa mencari aplikasi, membaca ulasan, melihat izin yang diminta, lalu mengunduh dan memasangnya tanpa membuka file manager. Aplikasi yang sudah terpasang dikenali, jadi tombolnya berubah menjadi Buka atau Perbarui.

## *02* Fitur

Daftar ini mengikuti isi versi 1.2.0.

### Menjelajah

- Beranda dengan Pilihan hari ini, Populer, Peringkat teratas, dan Terbaru
- Kategori, halaman kategori, dan rekomendasi Untuk Anda
- Pencarian dengan saran, riwayat, filter, dan urutan hasil; tampilan kisi atau daftar
- Detail aplikasi: statistik, tangkapan layar layar-penuh, Keamanan data, Izin, dan Persyaratan
- Ulasan dengan histogram bintang, urutan, dan filter
- Profil developer, aplikasi serupa, dan lencana terverifikasi
- Riwayat versi di setiap aplikasi

### Mengunduh dan memasang

- Unduhan bisa dijeda, dilanjutkan, atau dibatalkan, dengan dukungan Range
- Verifikasi SHA-256 sebelum berkas dipasang
- Memasang APK, XAPK, dan APKS
- Mendeteksi aplikasi terpasang: tombol Buka atau Perbarui
- Halaman Pembaruan dengan lencana jumlah aplikasi yang punya versi baru
- Notifikasi unduhan dan versi baru
- Aplikasi web dibuka lewat WebView
- Konfirmasi tambahan untuk unduhan besar

### Milikmu

- Daftar keinginan dan terakhir dilihat
- Riwayat unduhan dan Aplikasi saya
- Pengaturan: bahasa, ukuran teks, kurangi animasi, getar, tampilan ringkas, hapus cache
- Tombol terang/gelap; tekan lama untuk memilih Sistem
- Pengumuman dan banner pemeliharaan dari admin
- Kirim masukan dan Pusat bantuan
- Halaman Izin dan persyaratan ZamPlay, bisa dibuka sebelum masuk

### Developer dan admin

- Form unggah; nama, versi, dan izin dibaca otomatis dari APK
- Dasbor developer dan pengelolaan versi
- Admin: antrean moderasi, hasil pemindaian, setujui, tolak, atau blokir
- Laporan pengguna, moderasi ulasan, dan blokir akun
- Dasbor statistik, grafik unduhan 14 hari, log audit, dan ekspor CSV

## *03* Bagaimana aplikasi diperiksa

Satu aplikasi melewati beberapa tahap sebelum muncul di katalog, dan satu tahap lagi di perangkatmu sebelum dipasang.

1. **Developer mengunggah** APK disimpan sebagai asset di GitHub Release milik developer itu sendiri, bukan di server ZamPlay. Nama paket, versi, ukuran, tanda tangan, dan daftar izin dibaca dari APK-nya.
2. **Pemindaian VirusTotal** Hash berkas dicek ke VirusTotal. Jika belum pernah dipindai, berkas diunggah dan hasilnya dipantau sampai ada putusan: bersih, mencurigakan, atau gagal.
3. **Moderasi admin** Aplikasi masuk antrean. Admin melihat hasil pindai lalu menyetujui, menolak, atau memblokir. Pengguna juga bisa melaporkan aplikasi yang sudah tayang.
4. **Verifikasi di perangkat** Setelah selesai diunduh, ZamPlay mencocokkan SHA-256 berkas dengan yang terdaftar. Jika tidak cocok, berkas tidak dipasang.

Pemindaian dan moderasi mengurangi risiko, tetapi bukan jaminan. Baca izin dan ulasan sebelum memasang, dan pasang hanya aplikasi yang kamu perlukan.

## *04* Izin yang diminta ZamPlay

Hanya empat izin di manifest aplikasi. Status setiap izin juga bisa dilihat di dalam aplikasi, pada halaman Izin dan persyaratan.

| Izin | Status | Dipakai untuk |
| --- | --- | --- |
| `INTERNET` | WAJIB | Memuat katalog, mengunduh aplikasi, dan masuk dengan GitHub. |
| `REQUEST_INSTALL_PACKAGES` | SAAT MEMASANG | Memasang berkas APK yang sudah kamu unduh. Android meminta kamu mengizinkannya sekali. |
| `POST_NOTIFICATIONS` | OPSIONAL | Menampilkan progres unduhan dan kabar versi baru. |
| `QUERY_ALL_PACKAGES` | OTOMATIS | Mengetahui aplikasi mana yang sudah terpasang, supaya tombol berubah jadi Buka atau Perbarui. Daftar ini tidak dikirim ke mana pun. |

## *05* Cara memasang

1. **Unduh APK** Tekan tombol unduh di atas, lalu selesaikan unduhan di halaman MediaFire.
2. **Buka berkasnya** Ketuk notifikasi unduhan, atau cari `ZamPlay-V1.2.0-releases.apk` di folder Download.
3. **Izinkan pemasangan** Jika Android menolak, buka Pengaturan dari dialognya dan aktifkan izin memasang aplikasi dari sumber ini untuk browser atau file manager yang kamu pakai.
4. **Pasang dan masuk** Ketuk Pasang. Android mungkin menampilkan peringatan karena aplikasi tidak berasal dari Play Store; itu normal untuk berkas sideload. Buka ZamPlay dan masuk dengan GitHub.

## *06* Riwayat versi

### Desember 2026 TERBARU

- Tombol terang/gelap di beranda dan profil
- Halaman Pengaturan, daftar keinginan, terakhir dilihat, dan halaman pembaruan aplikasi
- Halaman Kategori dan Peringkat teratas, profil developer, serta aplikasi serupa
- Riwayat pencarian, saran, dan urutan hasil; histogram dan filter ulasan
- Pengumuman dan banner pemeliharaan, kirim masukan, dan Pusat bantuan
- Suite admin baru: dasbor, pengguna, katalog, ulasan, laporan, pengumuman, log audit, ekspor

### November 2026

- Detail aplikasi lebih lengkap: keamanan data, izin, dan persyaratan
- Navbar liquid glass dan tampilan Brutalism

### Oktober 2026

- Rilis awal: beranda, pencarian, detail, unduh dan pasang, unggah developer, panel admin

## *07* Yang perlu kamu tahu

### Unduhan

- Unduhan berhenti jika sistem mematikan aplikasi. Berkas sementara tetap ada, jadi bisa dilanjutkan.
- Bundel APKS dengan split ABI yang tidak cocok dapat ditolak Android.

### Distribusi

- ZamPlay adalah toko sideload dan tidak ditujukan untuk Google Play, karena memakai izin `QUERY_ALL_PACKAGES`.
- Halaman ini hanya untuk Android. Tidak ada versi iOS.

## *08* Tanya jawab

Kenapa Android meminta izin pasang dari sumber tidak dikenal?

Karena ZamPlay dipasang dari berkas APK, bukan dari Play Store. Aplikasi lain yang kamu pasang lewat ZamPlay juga memakai izin ini, dan Android memintanya sekali untuk setiap aplikasi pemasang.

Perlu akun GitHub?

Aplikasi memakai login GitHub. Developer juga memakai akun yang sama karena APK mereka disimpan di GitHub Releases milik mereka.

Bagaimana cara memperbarui ZamPlay?

ZamPlay memeriksa pembaruan dirinya sendiri. Kamu juga bisa mengunduh APK terbaru dari halaman ini dan memasangnya di atas versi lama; data aplikasi tidak hilang selama paketnya sama.

Apakah ZamPlay membaca daftar aplikasi di ponsel saya?

Ya, lewat izin `QUERY_ALL_PACKAGES`, hanya untuk mencocokkan aplikasi terpasang dengan katalog dan menampilkan tombol Buka atau Perbarui.

Kenapa unduhan berhenti saat aplikasi ditutup?

Unduhan berjalan di dalam aplikasi, bukan sebagai layanan latar. Buka lagi ZamPlay dan lanjutkan; bagian yang sudah terunduh tidak diulang.

Bahasa apa yang tersedia?

Indonesia dan English. Ganti lewat Pengaturan.

## Unduh ZamPlay 1.2.0

[Unduh APK](https://www.mediafire.com/file/74dbqg5cfhps96v/ZamPlay-V1.2.0-releases.apk/file)

ZamPlay · APK 1.2.0 · Android 7.0 ke atas