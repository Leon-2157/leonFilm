# Stack teknologi dan validasi LeonFilm

Dokumen ini menentukan **apa yang dipakai, alasannya, kapan diperlukan, dan cara membuktikan kompatibilitas**. Kontrak modul/data ada di [ARCHITECTURE.md](ARCHITECTURE.md). Desktop native belum dibangun; label **baseline** berarti keputusan untuk eksperimen pertama, bukan dependensi yang sudah terpasang atau diuji.

## 1. Platform dan batas awal

| Aspek | Baseline atau bukti |
| --- | --- |
| Platform pertama | Windows x64, Rust native; prioritaskan satu mesin sebelum menambah target platform. |
| Mesin referensi | Laptop dengan RAM 8 GB menurut spesifikasi pengguna. Deteksi lokal: AMD Ryzen 5 6600H dengan grafis Radeon, NVIDIA GeForce RTX 3050 Laptop, VRAM 6.144 MiB, driver 551.76 saat pemeriksaan. Ini bukan persyaratan minimum dan bukan benchmark. |
| Target media pertama | Pratinjau proxy 540p atau 720p; uji output 1080p, 24/1 fps, 48 kHz. 24 fps baseline proyek, bukan asumsi semua sumber. |
| Kekangan | Satu job berat pada mode laptop, cache terbatas, pekerjaan media selesai tanpa menunggu model AI. Laju frame, kuota cache, dan kebutuhan RAM ditetapkan setelah pengukuran. |
| Arti “native Rust” | Kode aplikasi, UI, pengendali job, dan pengelola data ditulis dalam Rust. Library grafis, SQLite, CLI Craft dan encoder boleh memakai dependensi luar. Tidak menjadikan HTML prototipe sebagai WebView produk. |

## 2. Pilihan teknologi

| Lapisan | Baseline | Alasan dan batas |
| --- | --- | --- |
| Toolchain | **Rust stable + Cargo**, target MSVC Windows. | Pakai toolchain yang cocok dengan dependensi saat workspace dibuat. Pin versi yang terbukti dan commit lockfile aplikasi. Untuk target MSVC diperlukan linker dan Windows SDK. [Prasyarat MSVC](https://rust-lang.github.io/rustup/installation/windows-msvc.html) |
| UI | **egui + eframe**. | Pendekatan native cocok untuk panel timeline dan gambar custom. Timeline, docking/resize, navigasi keyboard, DPI dan keberlanjutan fokus harus diuji; framework saja tidak memenuhi desain UX. [Dokumentasi eframe](https://docs.rs/eframe/latest/eframe/) |
| Grafis | **wgpu + WGSL**; uji DX12 dahulu di Windows, Vulkan sebagai alternatif. | Untuk komposit dan pratinjau, bukan encoder video. Mulai dengan perangkat grafis yang digunakan eframe agar UI dan monitor tidak menggandakan tekstur. Catat nama adapter dan backend aktual; jangan menganggap GPU default selalu RTX. [eframe](https://docs.rs/eframe/latest/eframe/struct.Frame.html#method.wgpu_render_state) · [Backend wgpu](https://docs.rs/wgpu/latest/wgpu/struct.Backends.html) |
| Gambar dan gerak | **image** sebagai kandidat pembaca PNG/JPEG/WebP dan pembuat thumbnail. Evaluasi transformasi 2D dan keyframe di CPU; komposit tekstur di GPU. | Uji orientasi, alpha, profil warna, dan batas ukuran gambar. Mulai dari posisi, skala, rotasi dan opasitas. Untuk SVG atau animasi vektor, dahulukan keluaran raster AniCraft sebelum membangun renderer vektor sendiri. [Crate image](https://docs.rs/image/latest/image/) |
| Penyimpanan | **SQLite melalui rusqlite**, SQLite bundled sebagai kandidat packaging. | Database embedded tidak membutuhkan service. Uji migrasi, integritas dan backup. Tetapkan fitur crate yang diperlukan setelah spike. [rusqlite](https://docs.rs/rusqlite/latest/rusqlite/) |
| Serialisasi dan observabilitas | **Serde + serde_json**, **tracing**; `std::process::Command` dan kanal/worker background di awal. | JSON untuk manifest, output adapter dan protokol. Log terstruktur untuk pekerjaan; jangan tambahkan async runtime besar sebelum kebutuhan I/O yang terukur. Jika integrasi banyak stream mulai kompleks, baru evaluasi Tokio. |
| Audio | Jalur file **WAV PCM** untuk interoperabilitas. **CPAL** kandidat playback PCM pada Windows setelah spike. | Pisahkan keluaran perangkat audio dari mix dan penyimpanan. Uji kanal, sample rate, sinkronisasi A/V, dan perilaku jika perangkat putus. |
| Decode/encode | **FilmCraft CLI** untuk percobaan ekspor sekuens; **FFmpeg/ffprobe** kandidat untuk probe, transcode, proxy, serta jalur encode CPU/NVENC. | Pilih operasi yang sudah tervalidasi; jangan menjalankan dua engine untuk pekerjaan yang sama. Deteksi kemampuan encode secara nyata. Sebelum bundling, pilih build yang cocok dan tinjau lisensi komponen serta codec untuk bentuk distribusi. [Dokumentasi FFmpeg](https://ffmpeg.org/documentation.html) |
| Craft | **CLI headless** per aplikasi, GUI manual opsional. | Jangan membundel atau meminta semua aplikasi berjalan terus. Catat versi, operasi dan format yang benar-benar didukung. Gunakan JSON lines/stdio atau MCP hanya ketika operasi yang dibutuhkan memang ada di jalur itu. [Dokumentasi Craft](https://craft.wiki/apps/connect-ai/codex-chatgpt/) |
| AI | **Codex App Server**, integrasi melalui **stdio JSON-RPC**, login ChatGPT resmi. | Satu penyedia AI untuk v1; pengguna dengan Plus dapat memakai Codex sesuai akses dan kuota. Responses API/kredit generatif pihak ketiga tidak termasuk. Tidak menggunakan browser scraping atau menyalin token sesi. [Dokumentasi App Server](https://developers.openai.com/codex/app-server) · [Paket ChatGPT dan Codex](https://help.openai.com/en/articles/11369540-using-codex-with-your-chatgpt-plan) |
| Desain | **FigCraft** untuk dokumen visual; HTML statis untuk model interaksi. | Alat pengembangan desain saja. Tidak dibutuhkan sebagai dependency runtime editor. Versi referensi dan batasnya ada di [DESIGN.md](Design/DESIGN.md). |

### Jalur media yang harus dibuktikan

| Operasi | Jalur pertama | Jika tidak tersedia atau tidak cocok |
| --- | --- | --- |
| Baca video | Uji decode software dengan proxy lebih dahulu; ukur **NVDEC** terpisah untuk codec yang didukung. | Pertahankan jalur software yang sudah lulus uji. Jika format belum bisa dibaca, tawarkan konversi atau tandai media offline. |
| Preview interaktif | GPU menyusun tekstur yang diperlukan untuk frame saat ini. Ukur waktu decode, upload, komposit, dan presentasi secara terpisah. | Turunkan resolusi proxy dan kurangi prefetch. Jangan mengubah sumber atau kualitas Master. |
| Ekspor sekuens | Uji terjemahan cut, layer dan audio ke FilmCraft. Bandingkan frame hasil dengan monitor LeonFilm, termasuk tepat sebelum/sesudah cut. | Jika operasi tidak setara, render bagian tersebut dahulu dan serahkan hasilnya. Bila jalur itu belum ada, laporkan operasi yang tidak didukung, jangan hilangkan efek. |
| Encoding H.264 | Bandingkan **NVENC** dan software pada input identik. Periksa identitas encoder dari hasil job, lalu gunakan probe untuk memeriksa stream. | Jika hardware gagal dan software mendukung setelan yang diminta, ulangi ke output baru dan laporkan fallback. Jangan mengganti codec atau rentang secara diam-diam. |

Adapter GPU yang terdeteksi, kompositor yang dipakai, decoder, dan encoder adalah empat informasi berbeda. Opsi GPU pada satu proses tidak mengatur proses lain. Jika kelak frame hasil wgpu dikirim ke encoder eksternal, mulai dengan antrean baca-balik GPU → CPU yang terbatas; ukur biayanya sebelum mengejar zero-copy.

### Strategi pengembangan pada RAM 8 GB

- **Saat coding:** Rust/MSVC dan Cargo adalah alat pengembang, bukan persyaratan pengguna akhir. Setelah ada `Cargo.toml`, mulai dengan `cargo check -j 2` untuk iterasi. Bila sistem mulai sering melakukan paging, coba `-j 1`. Bandingkan kinerja media memakai build release, bukan debug.
- **Saat playback:** sebagai contoh ukuran, satu frame RGBA8 1920×1080 tanpa padding butuh sekitar 7,91 MiB. Delapan frame saja sekitar 63,3 MiB **per salinan**, belum termasuk tekstur lain, audio, decoder, dan proses Craft. Gunakan batas byte selain jumlah frame; hindari antrean tak terbatas dan hentikan prefetch lama ketika seek.
- **Saat mengukur:** catat memori sistem tersedia, working set LeonFilm beserta proses anak, VRAM dedicated, pemakaian shared GPU memory, sisa ruang staging, waktu render, dan frame terlewat. Pisahkan kondisi idle, satu job aktif, dan sesudah selesai. Ulangi dengan cache dingin dan hangat; jangan menetapkan angka maksimum dari ukuran bobot aset atau satu run singkat.
- **Saat memori tertekan:** buang data cache yang dapat dibuat ulang, kecilkan buffer preview, lalu tunda job berat berikutnya. Jangan menghapus file produksi, mengubah resolusi Master, atau menganggap RAM dan VRAM sebagai satu kapasitas gabungan.

### Pilihan yang tidak dibawa ke MVP

- **Tauri/React/WebView** tidak dipilih karena targetnya UI native Rust. Evaluasi ulang hanya bila prototipe native gagal memenuhi interaksi penting, bukan untuk menghindari membuat engine media.
- **CUDA langsung, GPU zero-copy antarproses, multi-GPU, dan 4K real-time** bukan prasyarat. Ukur bottleneck decode, transfer, komposit, dan encode dulu.
- **AI lokal** ditunda untuk menjaga RAM/VRAM dan menyederhanakan operasi. Bila kebutuhan offline atau hemat kuota terbukti, model kecil seperti [Qwen3 1.7B melalui Ollama](https://ollama.com/library/qwen3:1.7b) adalah kandidat uji, bukan persyaratan. Ukuran model unduhan bukan penggunaan VRAM aktual.
- **Server database, cloud render, dan sandbox plugin yang dibangun sendiri** tidak diperlukan untuk adegan pertama. Jangan memasang komponen yang belum punya tugas produksi jelas.

## 3. Pilihan format pertukaran awal

Tabel ini menentukan **format yang akan diuji**, bukan jaminan setiap versi Craft dapat menerima semua kombinasi. Kontrak input/output dan lokasi tiap jenis file ditetapkan di arsitektur.

| Kebutuhan | Format awal | Apa yang harus diperiksa |
| --- | --- | --- |
| Gambar atau layer | PNG RGBA; simpan layer terpisah jika perlu dianimasikan. | Ukuran kanvas dan offset lapisan, urutan tumpuk, alpha, profil warna, dan penamaan stabil. |
| Animasi/efek dengan transparansi | Urutan PNG sebagai uji interoperabilitas. Gunakan media ber-alpha sebagai alternatif setelah dites. | Frame pertama/akhir, penomoran tanpa celah, straight/premultiplied alpha, fps dan kebutuhan SSD. Gunakan hanya saat memang perlu. |
| Klip dan proxy tanpa alpha | MP4/H.264 untuk uji preview dan pertukaran klip opaque. | Tidak boleh dipakai untuk meneruskan alpha; uji seek, aspect, color tag, fps dan durasi. |
| Audio | WAV PCM 48 kHz; uji stereo dan stems dengan peran jelas. | Kanal, sample count, offset awal, sinkronisasi dan kliping. Jangan menyamakan stereo setting dengan adanya stream suara valid. |
| Keluaran pertama | MP4, H.264 1080p, AAC stereo 48 kHz jika audio dipilih. Uji SDR BT.709 lebih dahulu. | Periksa codec, fps, rentang warna, durasi, sinkronisasi dan pemutaran di luar LeonFilm. “Master” adalah tingkat pemeriksaan, bukan nama codec atau jaminan lossless. Untuk master perantara tambahkan format lain hanya jika dibutuhkan. |

Jangan memakai proxy atau hasil H.264 terkompresi berulang sebagai sumber Master bila sumber berkualitas lebih tinggi tersedia. Catat orientasi, ukuran piksel, matriks warna, transfer, rentang penuh/terbatas dan interpretasi alpha. Untuk video variable frame rate, petakan timestamp ke waktu proyek atau buat salinan dengan frame rate konstan yang tervalidasi; jangan sekadar mengganti label fps.

## 4. Inventaris mesin referensi

| Alat | CLI yang terdeteksi (28 Desember 2026) | Bukti saat ini |
| --- | --- | --- |
| PhotoCraft | 0.24.6 | Konversi PNG → `.pcraft` → PNG berhasil. Ini belum membuktikan pemisahan layer kompleks. |
| AniCraft | 0.3.0 | Dokumen `.anicraft` baru, impor PNG dan render 12 PNG berhasil. Flag frame CLI berbasis 1; parameter engine berbasis 0. |
| EffectCraft | 0.27.0 | Impor urutan PNG ke `.ecproj`, atur Gaussian Blur dan render berhasil. Opsi `--gpu` mendeteksi RTX melalui Vulkan, tetapi kompositor awal memilih software untuk contoh ini. |
| SoundCraft | 0.21.0 | Konversi WAV stereo 44,1 → 48 kHz berhasil. `file.bounce_mix` dan `file.bounce_stems` terdaftar; belum diuji dengan sesi multitrack. |
| FilmCraft | 0.21.1 | Impor video dan WAV, penempatan V1/A1 di `.fcproj`, ekspor H.264/AAC melalui NVENC dan software, lalu decode keduanya berhasil. |

### Bukti uji lintas CLI — 28 Desember 2026

Uji dijalankan langsung melalui CLI lokal di folder sementara, **bukan** dari aplikasi Rust atau tombol HTML. Tujuannya memeriksa serah terima file dan parameter, bukan menilai kualitas film.

1. Gunakan satu gambar uji berisi detail visual yang bisa dikenali. Lewatkan ke PhotoCraft, lalu impor PNG hasilnya ke panggung AniCraft 480×270 pada 24 fps. Tahan gambar selama 12 frame, render `--from 1 --to 12`, dan hitung berkasnya.
2. Di EffectCraft, impor sebagai sequence dengan `frameRate: 24` dan buat komposisi. Durasi terbaca 0,5 detik. Terapkan Gaussian Blur, baca ulang nilai `blurriness: 6`, lalu render klip H.264 tanpa audio. Uji terpisah dengan `--gpu` menunjukkan pemilihan CPU untuk sampel ini, bukan bukti bahwa GPU selalu lebih lambat. Ada peringatan akses ditolak saat pembersihan file sementara; render selesai, tetapi pembersihan perlu diuji di folder kerja produk.
3. Lewat SoundCraft, resample WAV hening berdurasi sama menjadi PCM 16-bit stereo 48 kHz. Hasil: 24.000 sample frame per kanal.
4. Buat sekuens FilmCraft dengan `fps: 24` dan `sampleRate: 48000` secara eksplisit. Default `file.newSequence` tertera 23,976; probe demo lama melaporkan `24000/1001`. Letakkan video dan WAV mulai frame 0 pada V1 dan A1. Ekspor dua kali lewat `file.exportMedia` dengan `wait: true`, masing-masing ke file baru.

| Opsi FilmCraft | Encoder yang dilaporkan job | Pemeriksaan hasil |
| --- | --- | --- |
| `hardwareEncoding: "auto"` | NVENC | MP4 H.264 480×270, 24/1 fps, 12 frame, AAC stereo 48 kHz |
| `hardwareEncoding: "off"` | software | MP4 H.264 480×270, 24/1 fps, 12 frame, AAC stereo 48 kHz |

Kedua file berhasil didekode 12 frame dan diimpor ulang; gambar pada 0,25 detik menunjukkan efek blur. Sumber statis dan audio hening **tidak** membuktikan interpolasi gerak, urutan gambar yang berubah, sinkronisasi dialog, alpha, atau performa 1080p. Uji ini juga bukan verifikasi jalur FFmpeg/NVDEC atau integrasi Codex.

### Pemeriksaan instalasi

Rust/Cargo, FFmpeg/ffprobe dan CLI mandiri `codex` tidak ditemukan di PATH sesi pemeriksaan. Ini tidak membuktikan semuanya belum diinstal; ekstensi editor bukan bukti bahwa desktop dapat memanggil CLI. Periksa ulang dari lingkungan yang menjalankan LeonFilm. Versi di tabel adalah rekam uji, bukan persyaratan minimum.

```powershell
# Dilakukan setelah memasang alat yang dibutuhkan; bukan perintah build repositori.
Get-Command rustc, cargo, ffmpeg, ffprobe, codex -ErrorAction SilentlyContinue
if (Get-Command nvidia-smi -ErrorAction SilentlyContinue) {
    nvidia-smi --query-gpu=name,memory.total,memory.used,driver_version --format=csv
}
if (Get-Command ffmpeg -ErrorAction SilentlyContinue) {
    ffmpeg -hide_banner -encoders | Select-String 'h264_nvenc|hevc_nvenc|libx264'
}
foreach ($app in 'PhotoCraft','AniCraft','EffectCraft','SoundCraft','FilmCraft') {
    $cli = Join-Path $env:ProgramFiles "ArtCraft/$app/$($app.ToLowerInvariant())-cli.exe"
    if (Test-Path -LiteralPath $cli -PathType Leaf) { & $cli --version }
    else { Write-Output "$app : periksa lokasi instalasi yang dikonfigurasi" }
}
```

Daftar encoder membuktikan encoder tercantum dalam binary, **bukan** bahwa driver/GPU dapat menjalankannya. Uji encode kecil pada media uji sendiri, validasi dengan probe, lalu log encoder yang dipilih. Perintah FFmpeg di atas hanya relevan jika FFmpeg sudah tersedia. [Panduan akselerasi NVIDIA untuk FFmpeg](https://docs.nvidia.com/video-technologies/video-codec-sdk/13.1/ffmpeg-with-nvidia-gpu/index.html)

Untuk distribusi awal, uji build release di mesin Windows yang tidak memiliki Rust, Cargo, atau FigCraft. Perlakukan Craft dan Codex sebagai instalasi terpisah. Prioritaskan path eksplisit yang sudah diverifikasi, kemudian lokasi instalasi standar atau PATH. Periksa versi dan kemampuan operasi saat jalur berubah. Jika satu alat hilang, nonaktifkan hanya aksinya dan tawarkan impor hasil manual. Pastikan aplikasi masih dapat membuka proyek dan menjelaskan apa yang dibutuhkan untuk ekspor.

## 5. Validasi sebelum menambah fitur

Gunakan [urutan dan dependensi milestone](ROADMAP.md#peta-dependensi) untuk menentukan kapan sebuah pilihan teknologi perlu dibuktikan. Prosedur yang berkaitan dengan stack ini:

- [Uji pasangan Craft](TESTING.md#uji-pasangan-craft) untuk menilai dukungan format dan operasi, bukan hanya keberadaan binary.
- [Uji penerimaan adegan](TESTING.md#uji-penerimaan-adegan) untuk membandingkan hasil monitor dan file akhir.
- [Profil sesi](TESTING.md#profil-sesi) untuk menentukan batas sumber daya dari hasil pengukuran.

Jika hasil pengujian mengubah pilihan teknologi, catat versi, kondisi dan alasan perubahan di dokumen ini. Simpan hasil percobaan per build di catatan pengujian yang dirujuk milestone.
