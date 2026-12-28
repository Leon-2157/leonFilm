# LeonFilm

LeonFilm adalah rancangan studio produksi film pendek untuk kreator solo di Windows. Tujuannya: menyusun cerita, mengerjakan shot, menyunting satu timeline, dan mengekspor film 2D/2.5D dari satu ruang kerja. Pengguna tetap menentukan perubahan mana yang diterapkan; AI dan aplikasi produksi membantu mengerjakan tugas, bukan mengambil alih proyek.

**Status: prototipe desain V3.0. Aplikasi desktop Rust belum tersedia.** Prototipe HTML memperagakan interaksi, penyimpanan lokal browser, serta simulasi AI, pekerjaan Craft, playback, audio, dan ekspor. Mencoba prototipe tidak akan menghasilkan video final atau memakai kuota AI.

Repositori tujuan: [Leon-2157/leonFilm](https://github.com/Leon-2157/leonFilm).

## Mulai dari sini

1. Buka [prototipe interaktif V3.0](docs/Design/LeonFilm%20V3.0.html) di browser lokal. Jika GitHub hanya menampilkan kode HTML, unduh berkas dan buka dari disk. Coba **Editing → Film / Adegan**, lalu **Produksi** dan **Tinjau**. Untuk mulai tanpa proyek contoh, pilih **Berkas → Proyek baru**.
2. Untuk memeriksa dan menyunting desain sumber, buka [berkas V3.0 di FigCraft](docs/Design/LeonFilm%20V3.0.figcraft). Gunakan HTML untuk menguji perilaku yang membutuhkan input dinamis atau penyimpanan; jangan menganggap semua interaksi itu tersedia di frame FigCraft.
3. Sebelum implementasi, baca dokumen yang sesuai dengan keputusan yang sedang dibuat.

## Peta dokumentasi

| Jika ingin mengetahui… | Baca |
| --- | --- |
| Untuk siapa produk dibuat, apa yang termasuk MVP, dan apa yang ditunda | [PRD.md](docs/PRD.md) |
| Urutan implementasi, prasyarat, dan status tiap tahap | [ROADMAP.md](docs/ROADMAP.md) |
| Alur pengguna, perilaku kontrol, dan kesenjangan antara V3.0 dan target desktop | [DESIGN.md](docs/Design/DESIGN.md) |
| Pemilik data, transaksi, serah terima pekerjaan, dan pemulihan | [ARCHITECTURE.md](docs/ARCHITECTURE.md) |
| Pilihan teknologi, dukungan mesin, format media, dan bukti uji CLI | [TECHSTACK.md](docs/TECHSTACK.md) |
| Cara menguji kebutuhan, mengukur hasil, dan melaporkan regresi | [TESTING.md](docs/TESTING.md) |
| Cara agen bekerja di repositori ini | [AGENTS.md](AGENTS.md) |

[Catatan percakapan awal](diskusi1.md) dan [audit UX V2.5](LeonFilm%20V2.5%20-%20Audit%20UX.html) adalah arsip konteks, bukan spesifikasi terbaru.

## Target pertama

Lihat [cakupan MVP](docs/PRD.md#cakupan-rilis) untuk hasil yang ingin dicapai dan [posisi saat ini](docs/ROADMAP.md#posisi-saat-ini) untuk langkah implementasi berikutnya. Sebelum menyiapkan lingkungan pengembang, periksa [inventaris dan dukungan alat](docs/TECHSTACK.md#4-inventaris-mesin-referensi). Belum ada perintah build desktop yang dapat dijalankan di folder ini.
