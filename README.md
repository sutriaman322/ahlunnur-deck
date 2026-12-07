# Ahlunnur — Deck Presentasi

Deck 8 slide untuk aplikasi **Ahlunnur**: pendamping ibadah harian (Al-Qur'an,
Al-Ma'tsurat Qubra, Ushul Isyrin) yang berjalan tanpa internet.

Satu berkas HTML, tanpa dependensi build. Slide ditulis pada kanvas tetap lalu
diskalakan utuh, jadi tata letak tidak berubah di layar mana pun.

## Dua versi

| Versi | Kanvas | Alamat | Untuk |
|---|---|---|---|
| Mendatar (16:9) | 1920x1080 | https://sutriaman322.github.io/ahlunnur-deck/ | laptop, proyektor, HP mendatar |
| Potret (9:16) | 1080x1920 | https://sutriaman322.github.io/ahlunnur-deck/potret/ | HP tegak, dibagikan lewat chat |

Isi kedua versi sama. Bedanya tata letak: versi 16:9 menyusun kolom ke samping,
versi potret menumpuknya ke bawah (angka di lengkung mihrab, fakta di baris
bawah, tiga kolom jadi tiga baris).

Latar kedua versi: **lingkaran merah agak menyala** — cincin konsentris dari
tengah plus empat bulatan lembut di sudut, di atas dasar hitam hangat
(`--night:#0C0705`). Warna diatur di `.atmos` dan `.glow`; naikkan/turunkan
nilai `rgba(232,58,44, …)` untuk membuatnya lebih atau kurang menyala.

Ukuran deck di layar:

| Layar | 16:9 (tinggi terpakai) | Potret (tinggi terpakai) |
|---|---|---|
| HP 412x915 tegak | 412x232 px — 25% | 412x732 px — 80% |
| HP 360x800 tegak | 360x203 px — 25% | 360x640 px — 80% |
| Tablet 800x1280 | 800x450 px — 35% | 720x1280 px — 100% |
| Desktop 1440x900 | 1440x810 px — 90% | 506x900 px — 100% (kolom tengah) |

Saat deck 16:9 dibuka di layar tegak, muncul bar petunjuk dengan tombol
**Versi potret** dan **Putar** (layar penuh + kunci mendatar). Bar bisa ditutup.

## Buka luring

Buka `index.html` (mendatar) atau `potret/index.html` (potret) langsung di
peramban — tidak perlu server.

## Navigasi

| Aksi | Tombol |
|---|---|
| Slide berikutnya | `→` `↓` `Spasi` `PageDown` · geser kiri · scroll |
| Slide sebelumnya | `←` `↑` `PageUp` · geser kanan |
| Slide pertama / terakhir | `Home` / `End` |
| Lompat ke slide | titik di bagian bawah |
| Layar penuh | `F` atau tombol ⤢ di kanan kontrol |
| Layar penuh + kunci mendatar | tombol **Putar** di bar petunjuk (versi 16:9) |

Di versi potret, geser atas-bawah juga berpindah slide (arah yang wajar untuk
layar tegak).

## Mode edit

Tekan `E` atau arahkan kursor ke pojok kiri atas untuk memunculkan tombol
**Edit**. Semua teks bertanda `data-edit` bisa diubah langsung di halaman;
perubahan disimpan di `localStorage` (kunci terpisah per versi:
`ahlunnur-deck-v1` dan `ahlunnur-deck-potret-v1`). `Ctrl+S` mengunduh salinan
HTML hasil editan.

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
