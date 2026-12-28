# Roadmap implementasi LeonFilm

Dokumen ini mengatur **urutan kerja, dependensi, titik keputusan, dan status pencapaian**. ID LF merujuk ke [kebutuhan produk](PRD.md#cakupan-rilis); ID T merujuk ke [kasus pengujian](TESTING.md#katalog-pengujian). Urutan didasarkan pada risiko teknis, bukan urutan tab di layar. Tidak ada estimasi tanggal sebelum diketahui biaya pengerjaan di mesin referensi.

## Posisi saat ini

**Langkah implementasi berikutnya: M0.** Desain sudah dapat ditinjau di [prototipe V3.0](Design/DESIGN.md). Tersedia [bukti pertukaran file melalui CLI](TECHSTACK.md#bukti-uji-lintas-cli--28-desember-2026), tetapi belum ada build aplikasi native yang mengoordinasikan pekerjaan tersebut. Hasil awal itu mengurangi risiko kompatibilitas, bukan tanda bahwa milestone desktop telah lulus.

Status: **Siap** = prasyarat pekerjaan tersedia atau termasuk dalam langkah itu; **Dikerjakan** = ada implementasi yang sedang diverifikasi; **Menunggu** = bergantung pada keluaran sebelumnya; **Terhambat** = ada kendala spesifik yang tidak bisa diselesaikan dalam langkah aktif; **Lulus** = bukti keluar dapat diperiksa.

## Peta dependensi

| Tahap | Hasil yang membuka tahap berikutnya | Bergantung pada | Status |
| --- | --- | --- | --- |
| [M0](#m0--buktikan-aplikasi-bisa-berjalan) | Aplikasi native minimum dan catatan kemampuan mesin | — | Siap |
| [M1](#m1--tetapkan-proyek-sebagai-sumber-pekerjaan) | Satu proyek yang bisa disimpan dan dibuka kembali | M0 | Menunggu |
| [M2](#m2--satukan-gambar-waktu-dan-audio) | Potongan pendek yang bisa diputar dan disunting | M1 | Menunggu |
| [M3](#m3--tutup-satu-siklus-efek) | Satu siklus produksi efek nyata | M2 | Menunggu |
| [M4](#m4--serahkan-adegan-pertama) | Kandidat MVP yang bisa diuji dari proyek kosong | M3 | Menunggu |
| [M5](#m5--naik-dari-adegan-ke-film) | Film multiadegan dan revisi acuan | M4 | Menunggu |
| [M6](#m6--perluas-operasi-craft-yang-terbukti) | Serah terima dengan aplikasi spesialis | M4 | Menunggu |
| [M7](#m7--tambahkan-director-tanpa-mengambil-alih-editor) | AI Director dan penerapan usulan terkendali | M5 untuk konteks cerita; M6 untuk operasi Craft | Menunggu |
| [M8](#m8--buktikan-kelayakan-untuk-film-panjang) | Kandidat V1 pada proyek panjang dan mesin kedua | M5, M6, M7 | Menunggu |

M5 dan M6 dapat dikerjakan dalam urutan mana pun setelah M4. Integrasi AI tidak menghambat jalur manual. Uji eksploratif boleh dilakukan lebih awal untuk menjawab risiko tertentu; hasilnya tidak menggantikan uji dari titik masuk pengguna.

## Jalur menuju MVP

### M0 — Buktikan aplikasi bisa berjalan

- Periksa [instalasi pengembang](TECHSTACK.md#pemeriksaan-instalasi), lalu buat workspace native minimum dan satu jendela yang dapat dibuka, diubah ukurannya dan ditutup.
- Gambar satu tekstur di monitor dan sebuah kontrol timeline yang menerima pointer serta keyboard. Bedakan proses gambar dari thread pekerjaan berat.
- Buat cara membaca informasi perangkat aktif dan ketersediaan alat tanpa memulai produksi.

**Syarat lulus:** build yang dapat diulang dari sumber, hasil T01, dan daftar kemampuan yang terdeteksi. Jika renderer utama gagal, catat alasan serta jalur alternatif yang benar-benar berjalan sebelum memperluas tampilan. M0 menguji fondasi, belum menandakan fitur produk selesai.

### M1 — Tetapkan proyek sebagai sumber pekerjaan

**Cakupan:** LF-01, LF-02, LF-03 dan dasar LF-07.

1. Buat proyek kosong, adegan dan shot, impor bahan uji, lalu simpan dan buka ulang.
2. Sambungkan identitas media ke penggunaan di sekuens; bedakan media hilang dari item yang dihapus pengguna.
3. Tambahkan transaksi perubahan, pemulihan salinan dan pemindahan folder. Buktikan relink sebelum mengandalkan media dari proses lain.

**Syarat lulus:** T02–T04 dan bagian T07 tentang naskah dan premis pada versi proyek pertama. Bila belum ada migrasi nyata, uji penolakan versi tidak dikenal dan tandai pengujian migrasi belum berlaku. Jangan membuat data dummy seolah proyek lama sudah berhasil dimigrasikan.

### M2 — Satukan gambar, waktu, dan audio

**Cakupan:** LF-04, LF-05 dan jalur Undo LF-07.

1. Implementasikan evaluasi waktu dengan data uji pendek **5–10 detik**. Waktu yang diminta timeline dan frame yang benar-benar tampil harus dapat dibandingkan.
2. Hubungkan playback, seek, seleksi, potong, geser dan pangkas ke model proyek yang sama. Uji tindakan berurutan yang pernah memicu regresi.
3. Tambahkan audio nyata dan uji satu sumber yang digunakan beberapa kali. Ukur pratinjau sebelum menambah efek berat.

**Syarat lulus:** T05–T07 memakai data regresi yang ditetapkan dalam [resep data uji](TESTING.md#data-uji). T08–T09 memakai potongan pendek. T09 di tahap ini membuktikan playback; pengukuran file hasil dilakukan setelah encoder terhubung. Jika playback terlambat, tentukan dulu apakah keterlambatan berasal dari decode, pemindahan tekstur, komposit, atau audio.

### M3 — Tutup satu siklus efek

**Cakupan:** LF-06, termasuk kegagalan yang memengaruhi LF-07.

- Gunakan EffectCraft untuk satu perubahan yang mudah dilihat. Jalankan job nyata dari aplikasi, periksa hasilnya, lalu hubungkan kandidat ke tinjauan.
- Coba dua jalur: menolak hasil dan menerapkannya. Ubah input di tengah pekerjaan untuk menguji hasil yang terlambat.
- Hentikan proses uji di titik kegagalan yang berbeda dan periksa keadaan proyek setelah dibuka kembali.

**Syarat lulus:** T10–T12 beserta contoh ID pekerjaan, versi sebelum/sesudah dan hasil pemulihan. Jika efek belum dapat diterjemahkan dengan benar, kecilkan jenis operasi yang ditawarkan; jangan mengganti operasi dengan animasi progres palsu.

### M4 — Serahkan adegan pertama

**Cakupan:** LF-08, LF-09 dan verifikasi gabungan seluruh kebutuhan MVP.

1. Uji terjemahan sekuens ke jalur ekspor dan periksa gambar di sekitar titik potong. Jika hasilnya berbeda, uji render perantara sebelum mempertimbangkan engine kedua.
2. Sambungkan pemeriksaan awal, antrean, dan laporan hasil ke proses nyata. Verifikasi ekspor tanpa internet dan tanpa sesi AI.
3. Jalankan [uji penerimaan adegan](TESTING.md#uji-penerimaan-adegan) dari awal, termasuk satu putaran revisi dan perbandingan file yang diputar di luar aplikasi.

**Syarat lulus:** T01–T15 sesuai cakupan MVP, satu catatan performa awal T21, dan keputusan menurut [kriteria produk](PRD.md#keputusan-kesiapan-produk). Rekam hasil software dan, jika tersedia, hardware pada sumber yang sama. Ketiadaan encoder hardware tidak menggagalkan jalur software yang memenuhi target; jangan menyatakan jalur hardware lulus tanpa hasilnya.

## Jalur menuju V1

### M5 — Naik dari adegan ke film

**Cakupan:** LF-10 dan LF-11.

- Rangkai minimal dua adegan yang berbeda durasi dan sumber. Buktikan urutan global dapat diubah tanpa mengubah titik potong sumber.
- Hubungkan pemecahan naskah, pemetaan acuan dan pemakaian ulang. Coba perubahan pada satu acuan bersama setelah adegan disunting.
- Bedakan ketergantungan yang usang dari hal yang hanya berubah nama atau posisi.

**Syarat lulus:** T16 dan T17; ulangi T07 dan T13 pada proyek multiadegan. Hasilnya menentukan apakah pemetaan waktu dan identitas sudah layak digunakan untuk revisi lintas alat.

### M6 — Perluas operasi Craft yang terbukti

**Cakupan:** LF-12.

- Sambungkan jalur gambar dan gerak, kemudian audio per adegan. Gunakan kembali jalur efek dan ekspor yang sudah diuji, bukan membangun antrean terpisah untuk tiap alat.
- Catat pasangan format yang bekerja, operasi yang hanya bisa lewat GUI, dan kondisi saat suatu tahap dapat dilewati.
- Uji pengambilan kembali hasil edit manual dan keberlanjutan proyek setelah dipindah ke lokasi berbeda.

**Syarat lulus:** T18 serta pengulangan T03, T10–T12 dan T14 untuk adapter terkait. Bila satu operasi tidak tersedia, tandai secara spesifik. Keberhasilan impor manual tidak membuktikan dukungan headless untuk operasi yang sama.

### M7 — Tambahkan Director tanpa mengambil alih editor

**Cakupan:** LF-13 dan LF-14.

1. Buktikan login dan diskusi terpisah pada cakupan film dan adegan dengan data uji.
2. Hubungkan satu usulan teks ke perbandingan dan keputusan. Lanjutkan ke satu usulan efek yang mempunyai sasaran jelas.
3. Uji kehilangan koneksi, hasil dari konteks lama, dan penolakan pengguna. Pastikan film dapat diselesaikan lewat jalur MVP ketika layanan AI tidak tersedia.

**Syarat lulus:** T19–T20 dengan pengujian layanan nyata dan simulasi kegagalan yang diberi label berbeda; ulangi T15. Jika akses layanan belum tersedia, catat bagian yang terhambat tanpa menahan pengembangan lokal.

### M8 — Buktikan kelayakan untuk film panjang

**Cakupan:** LF-15 dan regresi gabungan V1.

- Siapkan proyek representatif sesuai [sasaran V1](PRD.md#cakupan-rilis). Jalankan sesi penyuntingan, pemulihan, pekerjaan ulang parsial dan ekspor dalam kondisi cache dingin serta hangat.
- Uji paket aplikasi di luar lingkungan pengembang dan pindahkan salinan proyek ke instalasi bersih. Catat komponen mana yang benar-benar diperlukan pengguna.
- Bandingkan hasil dengan catatan M4. Buat keputusan tentang batas performa dan dukungan perangkat dari data, bukan estimasi dari sampel pendek.

**Syarat lulus:** T21–T22, pengulangan kasus yang relevan dari M0–M7, dan daftar batas dukungan yang dapat direproduksi. Bedakan “fitur tersedia” dari “telah diuji pada panjang film target”.

## Cara mencatat kemajuan

Gunakan baris tahap di atas sebagai satu-satunya status milestone. Ketika status berubah, sertakan rujukan singkat ke bukti yang sudah ada, misalnya hasil pengujian, revisi yang diuji, atau isu penghambat. Catat hasil parsial sebagai catatan tahap, bukan sebagai kelulusan seluruh tahap.

Jika pengujian mengungkap keputusan yang salah, perbaiki dokumen pemilik keputusan dan tandai bukti yang perlu diulang. Tidak perlu memulai semua tahap dari nol. Dokumentasi ini tidak menetapkan tanggal rilis atau persentase kemajuan fiktif.
