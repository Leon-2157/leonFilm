# Strategi pengujian LeonFilm

Dokumen ini menjelaskan **cara membuktikan** [kebutuhan produk](PRD.md), bukan laporan bahwa tes telah dijalankan. ID T menunjuk kasus yang dapat diulang. Lihat [roadmap](ROADMAP.md) untuk memilih tahap yang dinilai dan [kriteria UX](Design/DESIGN.md#5-uji-penerimaan-ux) untuk perilaku layar yang diharapkan.

## Pemilihan uji

| Perubahan | Pemeriksaan pertama | Lanjutkan bila menyentuh batas sistem |
| --- | --- | --- |
| Dokumen atau referensi desain | Tautan, anchor, tabel, istilah, ID yang dirujuk, niat pengguna | Jika alur berubah, telusuri dari menu awal sampai hasil dan perbarui kasus terdampak. |
| Domain edit dan waktu | Unit test untuk rentang, ID, kunci, urutan, invers perintah | Uji pointer dan keyboard nyata; bandingkan monitor dengan keluaran pada batas cut. |
| Penyimpanan dan migrasi | Database uji dan folder media sementara | Tutup dan buka proses baru, pindahkan folder, putuskan commit, periksa sumber asal. |
| Adapter atau antrean | Proses tiruan yang bisa gagal secara terkendali | Jalankan binary sesungguhnya pada masukan yang sama, cek file dan hasil yang terdaftar. |
| Interaksi Director | Respons uji berdasarkan kontrak usulan, termasuk respons salah | Jalankan satu sesi resmi jika tersedia, lalu putuskan koneksi dan buktikan jalur manual. |
| GPU, media, audio atau paket | Data kecil dengan urutan frame dan sampel yang diketahui | Gunakan build release, pemutar independen dan perangkat tujuan; laporkan jalur yang benar-benar dipakai. |

Perubahan lokal cukup diuji di area yang terkena dampak. Untuk kelulusan milestone, jalankan rangkaian yang dirujuk milestone tersebut. Bedakan lapisan yang diuji: **prototipe**, **domain Rust**, **adapter tiruan**, **CLI nyata**, **desktop terintegrasi**, dan **paket rilis**. Bukti dari satu lapisan tidak otomatis meluluskan lapisan lainnya.

### Perintah ketika workspace Rust tersedia

Dari direktori yang berisi manifest workspace, gunakan pemeriksaan berikut sesuai cakupan perubahan dan komponen toolchain yang sudah dipasang. Ini bukan perintah untuk menjalankan HTML.

```powershell
cargo fmt --all -- --check
cargo check --workspace -j 2
cargo test --workspace -j 2
cargo clippy --workspace --all-targets -j 2
cargo build --release -j 2
```

Jika belum ada manifest, jangan melaporkan rangkaian Rust sebagai lulus. Untuk validasi dokumen dan prototipe tidak perlu membuat workspace kosong. Uji yang memerlukan GPU, aplikasi Craft atau akun nyata dicatat terpisah dari tes deterministik yang dapat berjalan tanpa perangkat tersebut.

## Data uji

Gunakan folder terisolasi dan sumber milik penguji. Simpan salinan awal yang tidak diubah agar hasil dapat dibandingkan. Nama di bawah adalah **resep data**, bukan file yang diasumsikan sudah tersedia di repositori.

| Set | Susunan | Tujuan |
| --- | --- | --- |
| D0 — kosong | Proyek tanpa media, tidak login, satu adegan kosong. | Menemukan ketergantungan tersembunyi pada proyek contoh. |
| D1 — potongan | Adegan 24 fps, lima klip berurutan. Batas lokal dalam frame: `[0,120,246,390,474,576]`. Sumber ketiga mempunyai media tambahan di kedua sisi untuk trim. | Regresi gesture, durasi, identitas klip dan pemakaian ulang sumber. |
| D2 — waktu | Klip sumber bergerak dengan nomor frame yang terbaca, perubahan posisi, area warna, dua penanda visual dan dua pulsa audio pendek yang sejajar. Siapkan pula versi tanpa stream audio. | Frame terlewat/berulang, sinkronisasi, perbedaan mute dan sumber kosong. |
| D3 — versi | Dua klip memakai hasil V3 yang sama, satu versi pengganti V4, satu target terlindungi dan satu berkas yang bisa dipindah. | Isolasi revisi, hasil terlambat, relink dan pembatalan. |
| D4 — multiadegan | Dua adegan berdurasi 5 dan 7 detik pada 24 fps, shot berbeda, satu acuan bersama dan satu acuan privat. Tambahkan satu masukan 24000/1001 fps untuk pengujian konversi terpisah. | Pemetaan waktu global, dependensi dan perbedaan time base. |
| D5 — ketahanan | Perbanyak adegan menggunakan campuran sumber unik dan sumber berulang hingga mencapai sasaran V1. Sertakan layer transparan, klip bergerak, dialog dan satu bagian yang hanya memakai gambar diam. | Pertumbuhan memori, kebutuhan disk, biaya seek, stabilitas dan ekspor panjang. |

Jangan membuat seluruh set hanya dengan menggandakan satu gambar: deduplikasi dan cache dapat membuat pengukuran tampak terlalu baik. Untuk uji kegagalan, gunakan injeksi kegagalan atau volume uji terbatas. Jangan mengisi drive utama, mengubah izin proyek pengguna, atau memutus jaringan seluruh mesin.

## Katalog pengujian

Setiap baris memuat ID kasus, ID kebutuhan yang dibuktikan, tindakan dan pembanding. T01 memeriksa fondasi teknis sebelum jalur produk lengkap tersedia.

### T01–T04 · Lingkungan dan persistensi

| ID | Sasaran | Langkah dan bukti lulus |
| --- | --- | --- |
| T01 | Fondasi | Jalankan build native dari sumber, catat versi toolchain, backend aktual, dan ukuran jendela. Buka, resize, minimalkan, pulihkan, lalu tutup. Ulangi dengan satu alat opsional tidak ditemukan. UI tetap dapat dipakai dan status alat sesuai kenyataan. |
| T02 | LF-01, LF-02 | Dari D0, buat judul, naskah, nama shot dan urutan yang berbeda dari demo. Simpan lalu buka lewat proses baru. Bandingkan ID, isi teks, urutan, durasi rencana dan durasi edit, bukan nama jendela saja. |
| T03 | LF-03, LF-07 | Impor di folder dengan spasi dan karakter non-ASCII. Buat salinan portabel, buka dari lokasi lain tanpa akses ke folder asli. Pindahkan satu sumber di salinan; coba relink ke file berbeda dengan nama sama, lalu ke sumber benar. Tidak ada penggantian tanpa konfirmasi dan cut tetap utuh. |
| T04 | LF-01, LF-07 | Simpan keadaan A, buat checkpoint, matikan autosave dan edit ke B. Uji **Batal**, **Buang**, dan **Simpan** pada sesi terpisah. Harapkan berturut-turut: B tetap di layar dengan A di disk; A dimuat ulang; B tersimpan. Pulihkan checkpoint ke salinan, pastikan asal tidak berubah. |

### T05–T09 · Timeline dan media

| ID | Sasaran | Langkah dan bukti lulus |
| --- | --- | --- |
| T05 | LF-04 | Pada D1 seret gagang kanan klip ketiga ke dua arah dengan pointer nyata. Coba zoom berbeda dan lintasi tepi klip tetangga. Hanya batas 390 yang boleh bergeser dalam rentang valid. Seret badan klip sebagai pembanding: baru kali ini urutan boleh berubah. Satu Undo memulihkan keadaan awal setiap transaksi. |
| T06 | LF-04, LF-05 | Split klip ketiga D1 di frame 318. Periksa dua ID berbeda, masing-masing 72 frame. Ubah skala, efek lokal dan gain kanan saja; sisi kiri tetap. Duplikasi, pindah, lalu ripple delete satu bagian. Periksa rentang, pergeseran layer tertaut dan total durasi. Ulangi dengan track terkait terkunci: tidak boleh ada edit parsial. |
| T07 | LF-07 | Simpan revisi naskah lalu ubah premis. Undo pertama hanya memulihkan premis. Pindah adegan dan kembali; Undo kedua memulihkan naskah. Redo, lalu buat edit baru dan pastikan cabang Redo yang tidak lagi sesuai tidak diterapkan. Ulangi dengan penerapan satu perubahan batch. |
| T08 | LF-04, LF-05 | Gunakan D2 untuk seek maju, mundur dan langkah satu frame di sekitar cut. Periksa frame pertama, terakhir serta `out - 1` dan `out`. Bandingkan gambar pada proxy dengan posisi waktu sumber. Hentikan playback, ubah posisi, dan pastikan frame lama tidak muncul setelah hasil decode baru. |
| T09 | LF-05, LF-08 | Jalankan [pengukuran A/V](#pengukuran-av) pada monitor dan file. Uji gain klip, gain track, mute dan solo bergantian. Putuskan perangkat keluaran di lingkungan uji. Aplikasi tidak boleh membeku atau menyimpulkan bahwa file kehilangan stream hanya karena perangkat playback gagal. |

### T10–T15 · Produksi dan penyerahan

| ID | Sasaran | Langkah dan bukti lulus |
| --- | --- | --- |
| T10 | LF-06 | Kirim satu shot ke EffectCraft. Periksa efek nyata pada frame hasil, bukan hanya exit code. Tolak kandidat pertama, setujui kandidat kedua dan terapkan hanya ke satu pemakaian di D3. Bandingkan ID versi, parameter, audio dan titik potong kedua klip. |
| T11 | LF-06, LF-07 | Saat job berlangsung, ubah input, hapus target pada salinan uji, atau kunci track. Ulangi terpisah dengan hanya mengganti nama adegan. Periksa setiap hasil terhadap [matriks keputusan](ARCHITECTURE.md#contoh-keputusan-saat-hasil-kembali). Kirim notifikasi selesai dua kali: hanya satu versi hasil yang didaftarkan. |
| T12 | LF-07 | Jalankan [matriks gangguan](#gangguan-dan-pemulihan) pada proses uji. Buka ulang melalui jalur normal setelah setiap gangguan. Periksa versi aktif, akses ke media asli, status job, dan kemampuan retry. |
| T13 | LF-08 | Ekspor dua klip berdurasi sama dari sumber yang sama dengan In berbeda. Ubah urutan proyek ketika antrean berjalan. Identitas, rentang dan revisi job tetap sesuai permintaan. Bandingkan frame pertama masing-masing file, batalkan satu job lalu ulangi ke tujuan baru. |
| T14 | LF-08 | Jalankan Preview dan Master dengan satu sumber hilang, kandidat belum disetujui, audio tidak ada, dan ekspor sengaja senyap. Periksa daftar masalah dan tujuan navigasi terhadap [aturan ekspor](Design/DESIGN.md#c-editing-audio-pemeriksaan-dan-ekspor). Selesaikan masalah, periksa lagi, lalu validasi file hasil. |
| T15 | LF-09 | Untuk pengujian dari proyek kosong sampai ekspor, jalankan [alur penerimaan](#uji-penerimaan-adegan) tanpa kredensial AI dan dengan koneksi layanan dinonaktifkan pada proses uji. Tidak ada permintaan login wajib, panggilan AI tersembunyi atau biaya API. Ulangi tanpa satu alat yang tidak dipakai sekuens. |

### T16–T22 · Film, integrasi dan distribusi

| ID | Sasaran | Langkah dan bukti lulus |
| --- | --- | --- |
| T16 | LF-10 | D4: frame global 119 adalah frame terakhir adegan pertama, 120 adalah frame lokal 0 adegan kedua. Tukar urutan; batas baru 168 dan durasi total tetap 288 frame. Uji playback, seek dan kembali ke mode detail. Untuk sumber 24000/1001, periksa pemetaan waktu, bukan hanya angka fps keluaran. |
| T17 | LF-11 | Tempel naskah dengan judul pembuka, kepala adegan valid dan satu pemisah salah. Periksa koreksi batas, urutan, alokasi dan isi setelah pembagian. Ubah acuan bersama D4, lalu acuan privat. Hitung adegan yang perlu tinjauan pada masing-masing kasus; menerima satu tidak mengubah lainnya. |
| T18 | LF-12 | Jalankan [uji pasangan Craft](#uji-pasangan-craft). Dalam proyek yang sama gunakan klip jadi yang tidak perlu dianimasikan dan sesi audio per adegan. Periksa bahwa tidak ada job wajib untuk tahap yang tidak dibutuhkan. |
| T19 | LF-13 | Buat dua giliran diskusi Film dan satu giliran Adegan. Tinjau, ubah lalu terima satu saran dialog. Buka ulang; periksa cakupan, satu keputusan, dan tidak ada baris ganda. Uji tanpa login, kuota habis dan stream terputus dengan respons tiruan sebelum satu sesi resmi. |
| T20 | LF-14 | Kirim instruksi negatif seperti “Jangan ubah kabut. Naikkan kontras 70%.” Periksa bahwa larangan dihormati atau usulan ditolak bila tak didukung. Uji usulan dengan ID salah, nilai di luar batas dan target terlindungi. Persetujuan membuat kandidat tidak boleh otomatis mengubah cut. |
| T21 | LF-15 | Jalankan [profil sesi](#profil-sesi) pada D2 sebagai pembanding, lalu D5. Ekspor, revisi satu bagian, ekspor lagi. Verifikasi hasil lama masih dapat diidentifikasi, bagian tak terkait tidak ikut dibuat ulang tanpa alasan, dan media final tidak menggunakan proxy sebagai pengganti sumber. |
| T22 | LF-09, LF-15 | Di instalasi Windows bersih, buka paket aplikasi tanpa lingkungan pengembangan. Coba proyek portabel, ubah jalur alat, hilangkan satu adapter opsional, lalu pulihkan. Uji keyboard dan ukuran jendela sesuai [spesifikasi navigasi](Design/DESIGN.md#navigasi-dan-tata-letak). Catat dependensi yang masih harus dipasang pengguna akhir. |

## Uji penerimaan adegan

Gunakan D0, D1, D2, dan D3 sebagai bahan untuk **satu perjalanan pengguna utuh**. Durasi dan batas produk mengikuti [cakupan MVP](PRD.md#cakupan-rilis); format mengikuti [profil pertukaran](TECHSTACK.md#3-pilihan-format-pertukaran-awal).

1. Buat proyek melalui aplikasi tanpa sesi AI. Masukkan naskah, gambar, klip dengan gerak, dan audio. Jangan menulis sekuens langsung ke database.
2. Potong dan pangkas dengan mouse; lakukan edit melalui keyboard. Urungkan, ulangi, simpan, tutup, dan buka kembali. Catat susunan serta waktu yang diharapkan sebelum proses berikutnya.
3. Kirim revisi nyata melalui panel produksi. Bandingkan, tolak sekali, lalu terapkan versi yang dipilih. Pastikan klip lain yang berasal dari sumber sama tidak ikut berubah.
4. Buat satu kendala pada salinan uji, temukan dari pemeriksaan awal, perbaiki dan ulangi pemeriksaan. Ekspor dari revisi yang dicatat, bukan keadaan UI yang kebetulan aktif saat job selesai.
5. Buka file di pemutar independen dari engine ekspor. Periksa metadata, hitung frame yang benar-benar didekode, bandingkan batas cut dan penanda A/V. Uji dengan audio dan tanpa audio sesuai pilihan. Ulangi jalur hardware bila tersedia.
6. Buka salinan proyek di lokasi baru. Pastikan bisa melanjutkan penyuntingan, bukan hanya memutar MP4. Simpan bukti dengan [format laporan](#pelaporan).

### Pengukuran AV

- Gunakan frame penanda yang bertepatan dengan awal pulsa audio dekat awal dan akhir klip. Catat indeks yang dimaksud sebelum render. Gunakan media yang sama untuk pembanding antarmode.
- Pada 24 fps, frame ke-`n` berbasis nol mulai pada `n/24` detik; pada 48 kHz itu sama dengan `n × 2.000` sample frame. Contoh D1: panjang 24 detik berarti 576 frame video dan 1.152.000 sample frame per kanal sebelum padding. Untuk 20 dan 30 detik, harapkan 480 dan 720 frame video.
- Periksa timestamp presentasi, titik mulai stream, serta priming/padding codec sebelum menilai durasi efektif. Hitung selisih waktu pulsa dan frame penanda di kedua titik. Catat juga perubahan selisih antara awal dan akhir untuk menemukan drift.
- **Ambang awal:** nilai absolut tiap selisih maksimal satu frame proyek, sekitar 41,67 ms pada 24 fps. Hitung pada data yang didekode; angka di header atau penilaian pendengaran saja tidak cukup. Untuk fps rasional lain, hitung dari rasio asli, jangan mengakumulasi durasi frame yang dibulatkan.
- Hasil visual terkompresi tidak harus identik byte demi byte dengan sumber. Periksa urutan, perubahan gerak, framing, tingkat efek, warna dan tepi alpha. Gunakan checksum untuk memastikan sumber yang tidak dituju tetap utuh, bukan untuk membandingkan dua encoder lossy.

## Gangguan dan pemulihan

| Titik gangguan | Cara memicu pada salinan uji | Keadaan yang harus ditemukan setelah pemulihan |
| --- | --- | --- |
| Sebelum render | Binary hilang atau format masukan tak didukung | Kesalahan menunjuk operasi; tidak ada kandidat palsu. |
| Saat menulis output | Batalkan, kembalikan kode gagal, atau simulasi ruang habis | Tidak ada file parsial yang dipakai timeline. Job dapat dijelaskan dan dicoba ulang. |
| Setelah proses selesai | Kembalikan exit sukses dengan output kosong, rusak, atau rentang kurang satu frame | Validasi menolak hasil; tidak ada perubahan pada versi yang dipakai. |
| Sesudah promosi file, sebelum commit | Hentikan proses uji tepat pada batas itu | Hasil yatim dapat diidentifikasi tanpa membuat rujukan aktif baru. |
| Sesudah commit | Ulangi pemberitahuan hasil, tutup lalu buka | Tidak ada versi, job selesai, atau langkah Undo ganda akibat replay. |
| Migrasi dan backup | Gunakan proyek lama yang diketahui, versi lebih baru yang tak didukung, dan simulasi kegagalan penulisan | Versi lama yang didukung dapat dipulihkan; format lebih baru tidak dirusak. Backup tetap dapat dibuka tanpa cache. |
| Pembersihan | Kunci file sementara atau tahan satu rujukan lewat checkpoint | Kegagalan cleanup dilaporkan terpisah dari hasil render. Media yang dirujuk tetap ada. |

## Uji pasangan Craft

Gunakan [kontrak serah terima](ARCHITECTURE.md#5-serah-terima-dan-penjadwalan-craft) dan [inventaris mesin](TECHSTACK.md#4-inventaris-mesin-referensi) sebagai rujukan. Jalankan dengan isi yang sengaja membedakan kegagalan berikut:

- **PhotoCraft → AniCraft:** dua lapisan dengan posisi berbeda, gambar tidak simetris dan area transparan. Bandingkan terhadap latar gelap dan terang. Periksa bahwa gerak satu lapisan tidak menggeser yang lain.
- **AniCraft → EffectCraft:** nomor frame dan posisi objek berubah setiap frame. Periksa frame pertama/terakhir, satu urutan dengan celah dan satu urutan yang lengkap. Konfirmasi bahwa gambar dibaca sebagai sekuens, bukan satu still.
- **EffectCraft → FilmCraft:** satu versi tanpa efek dan satu dengan nilai parameter yang jelas. Periksa perbedaan pada frame yang sama, lalu ekspor rentang yang melintasi cut. Pastikan hasil lama masih bisa ditinjau.
- **SoundCraft → FilmCraft:** dua stem dengan penanda waktu berbeda. Solo dan mute bergantian, lalu uji mix gabungan. Verifikasi kanal, offset dan durasi setelah encode. WAV hening hanya cukup untuk memeriksa struktur stream.
- **GUI eksternal → LeonFilm:** buka salinan, tutup tanpa menyimpan, lalu ulangi dengan hasil baru. Uji juga ketika file masih dipegang proses lain. Pastikan hanya hasil yang diserahkan dan lolos verifikasi yang dapat ditinjau.

## Profil sesi

Gunakan [kondisi mesin dan metrik](TECHSTACK.md#strategi-pengembangan-pada-ram-8-gb) dan catat ukuran proyek serta setelan proxy. Bandingkan beban yang sama pada build release.

1. Rekam kondisi diam sebelum membuka film. Jalankan putar, seek acak dan pindah adegan dengan cache proyek kosong. Ulangi dengan cache hangat. Jangan menyebut cache OS dingin bila hanya cache aplikasi yang dibersihkan.
2. Jalankan satu job berat sambil melakukan seek dan menyimpan. Catat puncak serta keadaan sesudah job selesai. Bedakan proses LeonFilm, proses anak, dan pemakaian seluruh mesin.
3. Ulangi siklus yang sama minimal tiga kali untuk melihat pertumbuhan yang tidak kembali stabil. Catat durasi, median, nilai terburuk, waktu ke frame pertama, frame terlambat, insiden UI tak merespons dan perubahan kualitas proxy.
4. Bandingkan CPU dan GPU pada bahan, resolusi dan rentang identik. Jangan menyimpulkan backend dari nama GPU. Jika alat tidak melaporkan suatu metrik, tandai tidak diketahui.
5. Kehilangan data, hasil salah atau proses mati pada beban sasaran menggagalkan uji. Jika pekerjaan selesai tetapi playback tersendat, laporkan sebagai keterbatasan performa dan ukur ulang sesudah perubahan. Angka SLA real-time belum ditetapkan.

## Pelaporan

Gunakan **Lulus**, **Gagal**, **Terhambat**, atau **Belum diuji**. Tandai **Tidak berlaku** hanya bila variannya di luar konfigurasi yang dinilai, beserta alasan. Hasil percobaan manual, tiruan, dan integrasi langsung dilaporkan terpisah. Hindari memasukkan data akun, jalur pribadi, atau media pengguna ke catatan yang dibagikan.

```text
Tanggal / revisi build / milestone:
Kasus T… / kebutuhan LF… / lapisan:
Lingkungan, versi alat, mode aktual:
Set data, ukuran, time base, cache:
Tindakan dan kondisi awal:
Harapan / hasil teramati / selisih:
Bukti (log ringkas, probe, frame atau metrik):
Status / batas kesimpulan / kasus yang perlu diulang:
```

Simpan hasil pada catatan kerja atau laporan pengujian yang terkait, lalu tautkan dari milestone bila dipakai sebagai bukti kelulusan. Untuk regresi, catat masukan minimum yang memicu masalah dan bandingkan kondisi sebelum serta sesudah perbaikan.
