# Hidden One Language Patcher

Patch bahasa Indonesia untuk game **异人之下** (Yi Ren Zhi Xia) di Android.

Aplikasi ini menerjemahkan teks game — menu, tombol, quest, tutorial, dan dialog — dari
Bahasa Mandarin ke Bahasa Indonesia, tanpa mengubah akun atau data permainan.

### Unduh

| File | Keterangan |
|------|-----------|
| [Hidden-One-Language-Patcher.apk](https://github.com/harissucipto/hidden-one-language-patcher/releases/latest/download/Hidden-One-Language-Patcher.apk) | Aplikasi patcher |
| [Yi-Ren-Zhi-Xia-Shared.apk](https://github.com/harissucipto/hidden-one-language-patcher/releases/download/game-apk/Yi-Ren-Zhi-Xia-Shared.apk) | APK game khusus (hanya untuk mode Langsung) |

## Baca dulu: risiko akun

Mengubah data game melanggar ketentuan layanan game, dan akun bisa dikenai sanksi. Perubahannya
tetap bisa dideteksi; tidak ada yang disembunyikan. Pakai **akun uji**, bukan akun utama. Risikonya
Anda tanggung sendiri.

## Cara Pakai

Cukup 2 langkah: pilih metode akses, lalu tekan Pasang Terjemahan.

1. Instal [patcher](https://github.com/harissucipto/hidden-one-language-patcher/releases/latest/download/Hidden-One-Language-Patcher.apk)
2. Pilih metode akses (lihat di bawah)
3. Pastikan game tertutup
4. Tekan **Pasang Terjemahan**
5. Buka game — teks sudah dalam Bahasa Indonesia

## Metode Akses

Aplikasi menyediakan tiga metode untuk mengakses data game. Pilih yang paling sesuai
dengan perangkat kamu.

### Shizuku

Cocok untuk semua perangkat Android, **tanpa root**.

- Butuh aplikasi [Shizuku](https://shizuku.rikka.app/) terinstal dan aktif
- Aktifkan Shizuku lewat Wireless Debugging (tersedia di Pengaturan > Opsi Pengembang)
- Shizuku perlu diaktifkan ulang setiap kali HP di-restart
- Metode yang paling umum dipakai

### Root

Cocok untuk perangkat yang sudah di-root (Magisk, KernelSU, dsb).

- Tidak butuh Shizuku
- Cukup izinkan akses root saat diminta
- Paling simpel kalau HP sudah di-root

### Langsung

Cocok untuk yang tidak mau repot dengan Shizuku atau root.

- Tidak butuh Shizuku dan tidak butuh root
- Perlu menginstal [APK game khusus](https://github.com/harissucipto/hidden-one-language-patcher/releases/download/game-apk/Yi-Ren-Zhi-Xia-Shared.apk) (game yang sudah terinstal harus dihapus dulu)
- Setelah itu, patcher bisa langsung memasang terjemahan tanpa aplikasi tambahan

#### Cara login di mode Langsung

**Jangan tekan tombol Login WeChat.** Di APK game khusus ini tombol itu bisa gagal.
Pakai **ikon pindai** di sisi kanan atas layar login, lalu pindai kode QR-nya dari HP lain
yang sudah ada WeChat. Login QQ tidak terpengaruh.

Panduan yang sama muncul di patcher saat kamu menekan tautan unduh APK game.

**1. Di layar login game, ketuk ikon pindai di sisi kanan atas.**

![Ketuk ikon pindai, jangan tombol Login WeChat](images/login-1.png)

**2. Kode QR muncul di layar game. Biarkan layar ini terbuka.**

![Kode QR muncul di layar game](images/login-2.png)

**3. Di HP lain yang WeChat-nya sudah login, buka WeChat, ketuk tombol + di kanan atas, lalu pilih Scan (扫一扫).**

![Buka WeChat, ketuk +, pilih Scan](images/login-3.png)

**4. Arahkan kamera HP itu ke kode QR di layar game, lalu setujui login di HP itu.**

![Arahkan kamera ke kode QR lalu setujui login](images/login-4.png)

#### Cuma punya satu HP?

Pakai cermin datar:

1. Buka game sampai kode QR muncul (langkah 1 dan 2 di atas).
2. Aktifkan layar terbagi (split screen), game di atas.
3. Buka WeChat di bagian bawah, ketuk **+**, pilih **Scan**.
4. Di layar Scan, ganti ke **kamera depan**.
5. Hadapkan layar HP ke cermin, kira-kira 15 cm, di tempat yang cukup terang.
6. Setelah kode terbaca, setujui login di WeChat.

![Login dengan satu HP memakai cermin](images/login-5.png)

## Setelah Game Update

Saat game update, teks akan kembali ke Bahasa Mandarin. Tutup game, buka patcher,
lalu tekan **Pasang Terjemahan** lagi. Proses ini hanya butuh beberapa detik.

Tombol **Cek Update** memberi tahu bila ada versi patcher baru. Pasang APK baru di atas yang lama
tanpa uninstall.

Sebelum menghapus aplikasi, tekan **Kembalikan Asli** dulu supaya game kembali ke bahasa aslinya.

## Cakupan Terjemahan

- Menu, tombol, dan antarmuka
- Quest utama dan sampingan
- Tutorial dan panduan pemula
- Dialog dan subtitle
- Nama skill dan item
- Sebagian teks yang datang dari server (pengumuman, event) tetap dalam Bahasa Mandarin

## Kalau ada masalah

- **Game masih terbuka**: tutup game dari daftar aplikasi terbaru, tunggu sebentar, coba lagi.
- **Unduhan game belum selesai**: buka game sampai layar login tanpa bar unduhan, tutup, coba lagi.
- **Shizuku belum berjalan**: Shizuku mati setiap HP di-restart. Buka Shizuku, nyalakan lagi, lalu
  kembali ke aplikasi.
- **Teks masih Cina setelah dipasang**: kalau game baru update, tekan Pasang lagi. Pengumuman dan
  event memang dari server dan tidak bisa diterjemahkan oleh aplikasi ini.
- Pertanyaan lain: lewat **Issues** di halaman ini, sebutkan versi aplikasi dan versi Android Anda,
  tanpa data akun.

异人之下 adalah merek dagang Tencent. Proyek ini tidak berafiliasi dengan Tencent.
