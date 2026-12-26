# Attack on Titan Recomp

*[Read in English](README.md)*

Game PS Vita *Attack on Titan* (2016, versi US, PCSE00812) yang berjalan langsung di Android.

Ini bukan emulator. Kode ARM gamenya diterjemahkan dulu ke C lalu dikompilasi untuk Android 64-bit, grafiknya dijalankan lewat Vulkan, dan
kontrolnya dibuat ulang untuk layar sentuh. Di banyak HP jalannya 60 FPS, sedangkan aslinya terkunci di 30.

**Status:** 0.7, masih tahap tes. Ceritanya sudah bisa dimainkan, tapi bug masih ada. Lihat [catatan versi](docs/CHANGELOG.md).

**Repo ini hanya berisi dokumentasi.** Port ini closed source, dan belum ada unduhan publik di sini.

## Isinya

- **60 FPS** dengan kecepatan game tetap normal, atau mode 30 FPS untuk HP yang lemah.
- **Layar penuh.** Layar HP lebih lebar dari Vita, jadi pandangan kiri dan kanan bertambah. Gambarnya tidak ditarik.
- **Kontrol sentuh khusus game ini.** Tidak ada D-pad: menu tinggal diketuk, kamera diputar dengan menggeser layar, dan tombol aksi
  menunjukkan fungsinya saat itu (naik kuda, isi ulang, selamatkan). Semua tombol dan HUD battle bisa dipindah dan diubah ukurannya.
- **Kamera orang pertama (FPP)**, yang tidak ada di versi asli.
- **Resolusi 40 % sampai 200 %**, FSR, tepi halus, bangunan jauh tetap detail, filter warna.
- **Mod**: ganti gambar dan model 3D karakter atau Titan langsung dari aplikasi, dengan pratinjau.
- **Save dari Vita**: bisa dimuat dari zip, semua region.
- **Teks Indonesia dan Inggris.**
- Gamepad, driver GPU custom untuk Adreno, dan cheat kalau mau.

## Yang dibutuhkan

| | |
|---|---|
| Android | 10 ke atas, 64-bit (arm64-v8a) |
| GPU | mendukung Vulkan. HP yang sudah diukur ada di [daftar kompatibilitas](docs/COMPATIBILITY.md) |
| Penyimpanan | sekitar 3 GB, ditambah ruang untuk file game saat dibongkar |
| Game | salinan PCSE00812 milikmu sendiri. **File game tidak disertakan, dan permintaan file game akan ditutup** |

## Dokumentasi

Panduan lengkapnya berbahasa Inggris:

- [Pasang dan pertama kali buka](docs/INSTALL.md)
- [Kontrol](docs/CONTROLS.md)
- [Pengaturan, dan apa yang diturunkan duluan](docs/SETTINGS.md)
- [Kompatibilitas dan FPS yang terukur](docs/COMPATIBILITY.md)
- [Kalau ada masalah](docs/TROUBLESHOOTING.md)
- [Bikin mod](docs/MODS.md) (ada bahasa Indonesianya)
- [Catatan porting](docs/PORTING-NOTES.md)
- [Catatan versi](docs/CHANGELOG.md)

## Lapor bug

Pakai tombol kumbang di dalam game. Log-nya ikut terkirim, dan itu jauh lebih membantu daripada cerita saja. Kalau gamenya tidak bisa dibuka
sama sekali, buat issue di sini: tulis tipe HP, versi aplikasi, dan apa yang kamu lihat.

## Kredit

Port oleh Yanpei.

Banyak pengetahuan tentang cara kerja Vita berasal dari proyek Vita3K dan VitaSDK.

*Attack on Titan* milik pemegang haknya: Hajime Isayama, Kodansha, Koei Tecmo, dan lainnya. PlayStation adalah merek dagang Sony. Ini proyek
penggemar, tidak resmi, dan tidak terhubung dengan mereka.

Tulisan di repo ini © penulisnya, semua hak dilindungi.
