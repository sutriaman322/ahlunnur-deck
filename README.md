# Ahlunnur — Deck Presentasi

Deck 8 slide untuk aplikasi **Ahlunnur**: pendamping ibadah harian (Al-Qur'an,
Al-Ma'tsurat Qubra, Ushul Isyrin) yang berjalan tanpa internet.

Satu berkas HTML, tanpa dependensi build. Slide ditulis pada kanvas tetap
1920x1080 lalu diskalakan utuh, jadi tata letak tidak berubah di layar mana pun.

## Buka

- Daring: https://sutriaman322.github.io/ahlunnur-deck/
- Luring: buka `index.html` langsung di peramban

## Navigasi

| Aksi | Tombol |
|---|---|
| Slide berikutnya | `→` `↓` `Spasi` `PageDown` · geser kiri · scroll |
| Slide sebelumnya | `←` `↑` `PageUp` · geser kanan |
| Slide pertama / terakhir | `Home` / `End` |
| Layar penuh + kunci mendatar | `F` atau tombol ⤢ di kanan kontrol |

Deck ditulis pada kanvas 16:9, jadi di layar **tegak** ia hanya mengisi ~25%
tinggi layar (selebar layar, tetapi pendek) — itu bawaan rasio, bukan salah
skala. Tekan ⤢ (atau putar HP ke mendatar) untuk mengisi layar penuh; bar
petunjuk muncul sendiri saat layar masih tegak dan bisa ditutup.
| Lompat ke slide | titik di bagian bawah |

## Mode edit

Tekan `E` atau arahkan kursor ke pojok kiri atas untuk memunculkan tombol
**Edit**. Semua teks bertanda `data-edit` bisa diubah langsung di halaman;
perubahan disimpan di `localStorage`. `Ctrl+S` mengunduh salinan HTML hasil
editan.

## Isi slide

1. Sampul — 114 surah · 6.236 ayat · 44 bacaan · 20 materi
2. Masalah — ibadah harian tercecer di banyak aplikasi
3. Tiga amalan, satu tempat
4. Al-Qur'an — 30 juz, teks Utsmani, terjemahan Kemenag RI
5. Al-Ma'tsurat — Qubra, Ta'awudz sampai shalawat & doa
6. Ushul Isyrin — 20 prinsip dari Risalah Ta'lim
7. Jadwal salat & arah kiblat
8. Penutup — tautan unduh APK

## Angka dari mana

Semua angka diambil dari aset aplikasi, bukan perkiraan:

| Angka | Sumber |
|---|---|
| 114 surah, 6.236 ayat | `surah-meta.json` (jumlah `jumlahAyat` dijumlahkan) |
| 44 bacaan | `al-matsurat.json`, 44 bab; 44/44 punya medan `sumber` |
| 20 materi | `kajian.json`, `lengkap: 20` |
| Android 7.0 | `minSdk = 24` |
| 10,5 MB | APK rilis 11.004.882 byte |

## Lisensi

Aplikasi dan deck ini gratis dan **tidak untuk komersial**. Lisensi teks
pihak ketiga (mushaf Utsmani, terjemahan Kemenag) mengikuti ketentuan
masing-masing dan tidak berubah karena pernyataan di atas.
