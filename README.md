# sk-jinsbrepo

Sumber tweak untuk [jinsb](https://github.com/34306/jinsb). Di jinsb, buka tab **Sources** lalu tambahkan alamat ini:

```
https://sk-sep.github.io/sk-jinsbrepo/stable.json
```

## Daftar tweak

| Tweak | Versi | Aplikasi | Versi aplikasi | iOS / iPadOS | Perangkat |
|---|---|---|---|---|---|
| **WeA Lite By eskaseptian** | 1.11 | WhatsApp | 26.49.75 | 27.0 - 27.2.1 | iPad: sudah dicoba (27.0.1)<br>iPhone: belum dicoba |
| **Spotipi** | 1.8 | Spotify | 9.2.10 | 27.0 - 27.2.1 | iPad: sudah dicoba<br>iPhone: belum dicoba |
| **NotifTint** | 1.2.1 | Sistem (SpringBoard) | - | 27.0 - 27.2.1 | iPad: sudah dicoba (27.0.1)<br>iPhone: sudah dicoba (27.0.1) |
| **RealCeCe Lite** | 1.0 | Sistem (Control Center) | - | 27.0 - 27.2.1 | iPad: sudah dicoba<br>iPhone: belum dicoba |
| **Axon Reborn Lite** | 1.3.3 | Sistem (layar kunci) | - | 27.0 - 27.2.1 | iPad: sudah dicoba (27.0.1)<br>iPhone: sudah dicoba (27.0.1) |
| **IG-Downloader** | 1.1 | Instagram | 460.0.0 | 27.0 - 27.2.1 | iPad: sudah dicoba (27.0.1)<br>iPhone: belum dicoba |
| **JosJis Theme** | 1.2.2 | Sistem (Home Screen) | - | 27.0 - 27.2.1 | iPad: sudah dicoba (27.0.1)<br>iPhone: sudah dicoba (27.0.1) |
| **SKyislandGlow** | 1.2 | Sistem (layar mati) | - | 27.0 - 27.2.1 | iPad: tidak didukung (tanpa Dynamic Island)<br>iPhone: sudah dicoba (14 Pro Max, 27.0.1) |
| **SKFolderPlus** | 1.1 | Sistem (Home Screen) | - | 27.0 - 27.2.1 | iPad: sudah dicoba (27.0.1)<br>iPhone: sudah dicoba (27.0.1) |

- Rentang iOS mengikuti jinsb. Yang sudah dicoba: iPad Air 11 inci (M3), iPadOS 27.0.1, serta iPhone 14 Pro Max, iOS 27.0.1 (hanya tweak yang ditandai di tabel).
- Versi aplikasi lain mungkin jalan, tetapi belum dicoba.
- WeA Lite: di versi 1.10, tanda "Deleted" tidak muncul untuk pesan baru pada jinsb 2.4.0 ke atas. Diperbaiki di 1.11.

## Fitur WeA Lite

| Kelompok | Fitur |
|---|---|
| Privasi | Sembunyikan online dan mengetik, tanpa centang biru, tanpa tanda voice note diputar, lihat status tanpa terlihat |
| Status | Tombol unduh di bagian atas status: foto dan video disimpan ke Photos dengan tanggal saat disimpan |
| Pesan | Simpan pesan yang dihapus dan beri tanda "Deleted", tampilkan detik di jam pesan |
| Tampilan | Blur pesan terakhir di daftar chat, tanpa tombol Meta AI, tanpa emoji besar, tanpa foto di atas chat |
| Lainnya | Voice note berikutnya tidak otomatis diputar, tanpa suara di aplikasi, tidak berputar ke landscape |

Pesan yang dihapus hanya tersimpan kalau dihapus selagi tweak aktif.

## Fitur Spotipi

| Kelompok | Fitur |
|---|---|
| Podcast | Lewati bagian sponsor otomatis (SponsorBlock). Bisa juga promosi diri, ajakan follow, intro, penutup, cuplikan, sapaan, dan obrolan melantur |
| Privasi | Blokir telemetri (Google Analytics, Firebase, Scorecard Research, dan lainnya) |
| Lainnya | Tanpa permintaan rating, pesan saat Spotify dibuka |

## Fitur NotifTint

Setiap notifikasi diberi warna paling mencolok dari ikon aplikasinya (juga saat ikon memakai mode gelap), di layar kunci, Notification Center, dan banner. Kekuatan warnanya bisa diatur. NotifTint berjalan di SpringBoard, jadi dinyalakan dari tab **Tweaks**, bukan **Apps**. Mulai jinsb 2.4.0, NotifTint tetap berjalan setelah jinsb ditutup, sampai respring.

## Fitur RealCeCe Lite

Tombol Wi-Fi dan Bluetooth di Control Center benar-benar mematikan Wi-Fi dan Bluetooth, seperti sakelar di Settings, bukan hanya memutus koneksi sampai besok. Tekan lagi untuk menyalakannya. Wi-Fi dan Bluetooth bisa diatur sendiri-sendiri. Seperti NotifTint, tweak ini dinyalakan dari tab **Tweaks**.

Kalau Bluetooth mati, keyboard, mouse, Apple Pencil, dan headphone Bluetooth ikut terputus. AirDrop butuh Wi-Fi dan Bluetooth.

## Fitur Axon Reborn Lite

Notifikasi dikelompokkan per aplikasi. Di atas notifikasi ada baris ikon aplikasi dengan jumlahnya; tekan satu ikon untuk melihat notifikasi aplikasi itu saja, tekan lagi untuk menutupnya. Berlaku di layar kunci dan Notification Center, dan dinyalakan dari tab **Tweaks**.

- Notifikasi baru otomatis membuka aplikasinya. Alarm dan timer selalu tampil.
- Ukuran ikon, jumlah notifikasi, dan ikon redup bisa diatur.
- Tidak ada notifikasi yang dihapus.
- Mulai jinsb 2.4.0, tweak ini tetap berjalan setelah jinsb ditutup, sampai respring. Di versi jinsb yang lebih lama, matikan tweak ini **sebelum** menutup jinsb. Kalau tidak, notifikasi aplikasi lain tetap tersembunyi sampai tweak berjalan lagi atau respring.

## Fitur IG-Downloader

Tombol unduh di Instagram: di bawah postingan (beranda dan profil), di Reels dan hasil pencarian, dan di story. Foto dan video masuk ke Photos dengan waktu saat disimpan.

- **Resolusi tertinggi yang dimiliki Instagram.** Untuk banyak video, tautan biasa hanya 720p, sedangkan versi 1080p terpisah antara gambar dan suara. Tweak ini mengambil keduanya lalu menggabungkannya.
- Versi 1080p itu sering memakai format yang ditolak Photos (AV1 atau VP9), jadi diubah ke HEVC dengan resolusi yang sama. Itu butuh beberapa detik.
- Postingan berisi beberapa foto atau video: tekan untuk menyimpan yang sedang tampil, tahan untuk menyimpan semuanya.
- Saat pertama kali menyimpan, iOS meminta izin menambah foto. Pilih **Allow**.
- Tombol di tiap tempat dan pesan saat Instagram dibuka bisa dimatikan.
- Sejak 1.1: Instagram tidak lagi kosong saat dibuka lagi setelah kartunya di-swipe di app switcher. jinsb menahan aplikasinya tetap berjalan, dan tweak ini membangun layarnya kembali.
- Butuh jinsb 2.6.0 atau lebih baru.

Simpan hanya konten milik sendiri atau yang Anda punya izinnya.

## Fitur JosJis Theme

Tema ikon: gradasi cerah dengan simbol putih, untuk 169 aplikasi (bawaan Apple, aplikasi populer, dan aplikasi yang banyak dipakai di Indonesia).

![Semua ikon JosJis Theme](themes/preview.png)

- Tampil di Home Screen, Dock, App Library, dan (sejak 1.1) ikon kecil di dalam folder. Semua ikon ada di dalam tweak, tidak ada yang diunduh.
- Sejak 1.2: juga di notifikasi dan di baris ikon Axon Reborn Lite (perlu Axon Reborn Lite 1.3.3 dan jinsb 2.6.0). Ikon di Search (Spotlight) tidak berganti, karena jinsb tidak bisa memasukkan tweak ke aplikasi bawaan iOS.
- Kalau ikon di baris Axon berbayang setelah memperbarui tema, matikan lalu nyalakan tema saat baris itu tampil, atau respring lalu Inject.
- Ikon Jam tetap menunjukkan waktu sebenarnya. Ikon Kalender tidak menampilkan tanggal.
- Ikon aplikasi Apple dan aplikasi lain bisa dimatikan terpisah. Kalau tweak dimatikan, ikon asli langsung kembali.
- Matikan tweak bawaan **Themes** di jinsb saat memakai tema ini.

Semua ikon digambar ulang untuk tema ini. Nama dan logo aplikasi adalah milik pemiliknya masing-masing; tema ini tidak berafiliasi dengan mereka.

## Fitur SKyislandGlow

Saat layar mati dan ada notifikasi baru, sekeliling Dynamic Island menyala sesuai warna ikon aplikasinya, lengkap dengan ikonnya. Bagian layar lainnya tetap hitam. Perlu iPhone dengan Dynamic Island dan jinsb 2.6.0.

- Tujuh efek: Glow, Running light, Ripple, Screen edge, Rainbow, Blink, dan Steady.
- Lama menyala bisa diatur dari 3 sampai 60 detik. Setelah itu layar mati lagi.
- Hanya untuk notifikasi yang masuk saat layar mati. Notifikasi yang tidak menyalakan layar (dibisukan atau tertahan Focus) tidak memicunya.
- Sentuh layar untuk melihat layar kunci. Latar hitam dan ikon aplikasi bisa dimatikan di pengaturan.
- Ikonnya ikut JosJis Theme kalau tema itu aktif.
- Telepon, alarm, dan timer dilewati, tetapi kemunculannya saat lampu sedang menyala belum diuji. Bersama Always On Display juga belum diuji.

## Fitur SKFolderPlus

Folder di Home Screen dibuka lebih besar, memuat lebih banyak ikon per halaman, dan punya warna sendiri-sendiri. Untuk iPhone dan iPad (iPad sejak versi 1.1).

- Tiga ukuran saat folder dibuka: Standard, Large, dan Full screen (satu layar penuh, sampai ke tepi).
- Empat pilihan kisi per halaman: Standard (bawaan iOS: 3 x 3 di iPhone, 4 x 4 di iPad), 4 x 4, 4 x 5, dan 5 x 5. Ikon kecil di folder ikut kisi yang dipilih.
- Di iPad ukurannya mengikuti layar, mendatar maupun tegak, termasuk saat iPad diputar ketika folder terbuka.
- Warna tiap folder diambil dari ikon di dalamnya, atau pilih satu warna untuk semua folder. Kepekatannya bisa diatur, dan warnanya bisa dimatikan.
- Di Full screen, ketuk tempat kosong mana saja untuk menutup folder.
- Kalau kisi dikecilkan, ikon yang tidak muat pindah ke halaman berikutnya dengan urutan yang sama. Folder yang akan butuh lebih dari 15 halaman dibiarkan apa adanya.
- Folder di App Library tidak ikut berubah.
- Belum diuji: folder sungguhan dengan lebih dari satu halaman, menggeser aplikasi keluar dari folder di Full screen, folder di Dock iPad, mode terang di iPhone, dan setelah respring.

Setiap fitur tweak bisa dinyalakan atau dimatikan di pengaturannya.

## Cara pakai tweak aplikasi

1. Buka aplikasinya (WhatsApp, Spotify, atau Instagram) dan tunggu sampai tampil normal.
2. Di jinsb, tekan **Inject** untuk aplikasi itu, lalu langsung kembali ke aplikasinya.
3. Ulangi Inject setiap kali aplikasinya ditutup atau perangkat dinyalakan ulang.

Kalau memakai versi lama dengan ID berikut, hapus dulu supaya tidak berjalan dua kali:

| Tweak | ID lama | ID sekarang |
|---|---|---|
| WeA Lite | `com.34306.whatsapplite` | `my.id.eskaseptian.wealite` |
| Spotipi | `com.34306.spotipi` | `my.id.eskaseptian.spotipi` |

## Kredit

jinsb oleh [34306](https://github.com/34306).

- **WeA Lite:** fitur-fiturnya mengikuti Watusi 3 oleh Fouad Raheb.
- **Spotipi:** mengikuti [EeveeSpotifyReincarnated](https://github.com/SideloadLabs/EeveeSpotifyReincarnated) dan berlisensi GPL-3.0 (`LICENSE-Spotipi.txt`). Data bagian podcast dari [SponsorBlock](https://sponsor.ajay.app).
- **RealCeCe Lite:** mengikuti ide [RealCC](https://github.com/jakeajames/RealCC) oleh Jake James, ditulis ulang untuk jinsb.
- **Axon Reborn Lite:** mengikuti ide Axon oleh Nepeta, ditulis dari awal untuk jinsb.
- **IG-Downloader:** ditulis dari awal untuk jinsb; beberapa nama kelas Instagram dari [SCInsta](https://github.com/SoCuul/SCInsta) (GPL-3.0).

Tidak berafiliasi dengan WhatsApp, Meta, atau Spotify.
