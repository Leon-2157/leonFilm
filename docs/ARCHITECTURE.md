# Arsitektur LeonFilm

Dokumen ini menetapkan **batas sistem, sumber kebenaran, kontrak data, dan alur kegagalan** aplikasi desktop yang akan dibangun. Ini rancangan implementasi, bukan pernyataan bahwa modul sudah ada. Perilaku yang terlihat pengguna ada di [DESIGN.md](Design/DESIGN.md); pemilihan implementasi dan alat uji ada di [TECHSTACK.md](TECHSTACK.md).

## 1. Keputusan dasar

- LeonFilm adalah **modular monolith lokal**, satu aplikasi desktop dengan modul internal dan proses eksternal hanya untuk kebutuhan nyata. Tidak ada server proyek atau microservice sebagai syarat membuka film.
- **Sekuens LeonFilm adalah sumber kebenaran editing.** Proyek native Craft menyimpan detail yang perlu diedit di alatnya masing-masing, bukan otoritas atas timeline film.
- **Media sumber dan hasil versi adalah berkas**; SQLite berisi relasi, metadata, transaksi, keputusan, dan catatan operasi. Hanya LeonFilm yang menulis database.
- Setiap pekerjaan eksternal memakai **input yang dipatok ke versi tertentu**. Progres, kandidat hasil, persetujuan, dan penggunaan di timeline adalah keadaan yang berbeda.
- Fitur manual menggunakan jalur perintah yang sama dengan tindakan yang disetujui dari usulan AI. Fungsi penting tidak bergantung pada koneksi AI.

## 2. Modul dan arah dependensi

```text
Desktop UI ── perintah / kueri ──> Application
Codex adapter ── usulan ─────────> Application
                                    ├── Domain: proyek, timeline, produksi, review
                                    ├── Project store: metadata, revisi, media
                                    ├── Media engine: preview, playback, preflight
                                    └── Job runner ──> Adapter Craft / encoder ──> proses eksternal
```

| Batas | Tanggung jawab | Yang bukan tanggung jawabnya |
| --- | --- | --- |
| **Domain** | Tipe proyek, adegan, shot, klip, rentang, versi aset, aturan perubahan. | Widget, SQLite, panggilan proses, jaringan. |
| **Application** | Validasi perintah, koordinasi simpan/undo, pemilihan input, persetujuan, dan penghentian pekerjaan. | Gambar UI atau pengetahuan argumen CLI tertentu. |
| **Project store** | Transaksi metadata, versi skema, direktori media, snapshot dan recovery. | Mengubah dokumen internal Craft untuk mengejar sinkronisasi editor. |
| **Media engine** | Cache terbatas, baca metadata media, decode, compositing pratinjau, sinkronisasi media, preflight. | Keputusan kreatif atau penggantian versi aset tanpa perintah aplikasi. |
| **Job runner** | Antrean persisten, batas resource, eksekusi/cancel, membaca keluaran dan memvalidasi hasil melalui adapter. | Menjalankan teks perintah model mentah atau mengubah timeline. |
| **Adapter** | Menerjemahkan kontrak LeonFilm ke operasi yang didukung versi alat tertentu dan memetakan kegagalan. | Menjadi salinan state proyek atau menyentuh input asli saat proses sedang berjalan. |

Awali dari modul dalam satu workspace Cargo. Pisahkan crate tambahan hanya ketika membantu pengujian atau pengelolaan dependensi; batas tanggung jawab tidak mengharuskan setiap baris tabel menjadi crate.

## 3. Model proyek dan waktu

| Entitas konseptual | Isi dan hubungan |
| --- | --- |
| `project`, `scene` | ID stabil, versi skema, urutan, time base, naskah, dan durasi rencana terpisah dari durasi cut aktif. |
| `shot`, `reference_revision` | Maksud shot, adegan pemilik, acuan versi karakter/lokasi/properti/gaya, serta aturan tahap yang diperlukan. ID tidak sama dengan label urutan seperti SC02. |
| `asset`, `asset_version`, `asset_file` | Identitas aset, versi yang tidak ditimpa, sumber/hasil, tipe peran file, path relatif, metadata media, ukuran dan checksum integritas. Satu versi dapat memiliki beberapa file, misalnya proyek layer dan hasil render. |
| `sequence`, `track`, `clip` | Urutan pemutaran. Klip menyimpan rujukan versi, rentang sumber, posisi timeline, dan parameter edit lokal. Track menentukan aturan visibilitas, mute, kunci dan linkage. |
| `job`, `job_input`, `job_output` | Jenis operasi, adapter & versinya, revisi sumber, input/output, parameter, tahapan, asal/artifact/log. Simpan setelan ekspor sebagai snapshot, bukan referensi ke setelan UI terkini. |
| `revision`, `decision`, `proposal` | Perubahan yang dikonfirmasi, snapshot/checkpoint yang dirujuk, usulan AI dan keputusan pengguna. Transkrip dapat disimpan sebagai catatan proyek sesuai pengaturan pengguna; bukan pengganti perintah edit. |

Nama tabel di atas adalah model rujukan, bukan migrasi SQL final. Untuk implementasi pertama, sederhanakan tabel yang belum diperlukan tetapi jangan hilangkan identitas stabil dan relasi yang akan dipakai untuk penelusuran.

### Invarian

- ID tidak berubah karena rename, reorder, atau pindah folder. Nomor urut untuk tampilan dihitung terpisah.
- Mode Film memetakan rentang dari sekuens adegan ke posisi global; mode Adegan memetakan ke posisi lokal. Perubahan durasi menggeser titik mulai global sesuai susunan, bukan mengubah titik potong sumber klip lain.
- Simpan posisi video sebagai **frame integer pada time base rasional** dan posisi audio presisi sebagai sample integer. Rentang menggunakan `[in, out)`. Durasi draf dapat dibulatkan untuk tampilan, bukan dimasukkan kembali sebagai angka waktu edit.
- Adapter wajib menerjemahkan unit dan asal indeks waktu secara eksplisit. Uji 23,976 (`24000/1001`) versus 24 (`24/1`), urutan frame yang mulai dari 0 atau 1, dan konversi resample. Jangan melabeli ulang frame rate untuk memperbaiki sinkronisasi.
- Propagasi perubahan mengikuti tipe: perubahan parameter klip tidak menimpa versi aset, dan perubahan backdrop/animasi hanya menandai hasil yang memang memakai versi lama. Versi di timeline tidak diganti otomatis.
- Perintah pengguna divalidasi terhadap revisi dasar, target, dan kunci track. Aksi multi-klip yang satu maksud menjadi satu transaksi/peristiwa Undo, bukan beberapa langkah parsial.

### Batas revisi dan riwayat

Model kerja memiliki revisi yang sedang disunting dan revisi terakhir yang berhasil disimpan. Dengan autosave mati, menyimpan progres job tidak boleh ikut menyimpan perubahan editorial yang belum dikonfirmasi. Saat pengguna membuang edit, pulihkan revisi tersimpan dan periksa ulang kandidat yang dibuat dari draf tersebut. Saat penyimpanan gagal, status draf tetap belum tersimpan.

Catat perubahan domain dan inversnya, bukan salinan media pada setiap Undo. Navigasi, seek, progres render, dan pesan status bukan transaksi editorial. Undo atas penerapan hasil mengembalikan rujukan klip sebelumnya, bukan menghapus berkas hasil atau menjalankan ulang Craft. Setelah Undo, edit baru membatalkan jalur Redo yang tidak lagi cocok. Checkpoint persisten terpisah dari Undo sesi dan dari checkpoint internal SQLite.

## 4. Penyimpanan dan pemulihan

```text
Lentera Terakhir/
├── project.sqlite        # Metadata, sekuens, revisi, job
├── media/                # Sumber yang dikelola, tidak ditimpa
├── craft/                # Proyek editable, per alat dan versi
├── results/              # Artefak hasil yang telah divalidasi, per versi
├── cache/                # Proxy, thumbnail, waveform yang bisa dibuat ulang
├── exports/              # Keluaran publikasi; dapat dipilih di luar folder
└── work/                 # Staging dan log sementara per job
```

- **MVP:** salin media impor ke folder proyek supaya mudah dipindah. Salinan portabel harus menyertakan sumber, hasil yang dirujuk, dokumen Craft yang diperlukan untuk edit ulang, dan snapshot metadata. Saat dipindah, periksa juga rujukan yang tertanam di dokumen Craft: jika masih absolut, remap lewat adapter atau laporkan sebagai perlu relink. Membuka ekspor final saja tidak membuktikan paket dapat diedit ulang.
- Path internal relatif terhadap root proyek dan ditangani sebagai path, bukan teks perintah. Adapter mendapat path yang sudah dinormalisasi. Tautan keluar root tidak diam-diam dianggap berkas internal.
- Berkas video, WAV, gambar, dan dokumen Craft tetap di filesystem. Catatan file di SQLite menyimpan peran, ukuran, tipe/metadata, serta checksum validasi/relink. Gunakan referensi file yang sama jika dua klip memakai versi yang sama.
- Terapkan versi skema dengan migrasi transaksional, foreign key, dan indeks sesuai kueri nyata (sekuens, pemakaian versi, input job, status antrean). Backup sebelum migrasi yang mengubah format disk; tolak pembukaan schema yang lebih baru tanpa merusaknya.
- Pekerjaan lama yang dibuka kembali tidak otomatis dilanjutkan. Pada startup, rekonsiliasi job yang terputus, staging yang masih ada, artefak yatim, file hilang, dan status commit. Hanya tandai selesai jika rekaman dan output tervalidasi konsisten.
- Paket backup dibuat dari **snapshot database yang konsisten**, bersama berkas yang dirujuk snapshot; tahan pembersihan versi yang masih diperlukan selama paket dibuat. Cache, file sementara, dan kredensial tidak ikut. Jika memakai WAL, jangan membuat backup dengan hanya menyalin SQLite aktif. [SQLite Online Backup](https://sqlite.org/backup.html) · [SQLite WAL](https://sqlite.org/wal.html)
- **Cache boleh dibuang.** Hasil yang masih dipakai oleh timeline, checkpoint, dan input job tidak boleh dibuang oleh pembersih cache. Penghapusan versi produksi adalah operasi terpisah dengan pemeriksaan rujukan.

### Commit hasil lintas database dan SSD

File dan transaksi SQLite tidak otomatis atomik bersama. Urutan normal: adapter menulis di staging → LeonFilm menunggu proses dan pegangan berkas selesai → validasi isi → promosikan direktori hasil ke lokasi versi baru pada volume yang sama → commit metadata/status hasil dalam transaksi singkat. Jangan arahkan klip ke hasil yang belum dipromosikan.

Jika aplikasi terhenti setelah promosi berkas tetapi sebelum transaksi, folder yang tidak punya catatan direkonsiliasi atau ditandai yatim; ia bukan versi aktif. Jika disk penuh, izin berubah, atau Windows menolak rename karena file terkunci, laporkan kegagalan dan pertahankan versi lama. Jangan menahan transaksi database selama render. Untuk ekspor ke volume lain, salin dulu ke berkas sementara di direktori tujuan, verifikasi, lalu finalisasi di sana.

## 5. Serah terima dan penjadwalan Craft

LeonFilm membentuk **spesifikasi pekerjaan versi tertentu**. Minimal: ID job, jenis operasi, ID proyek dan entitas, revisi dasar, daftar versi input, time base/rentang, pengaturan operasi, peran output yang diharapkan, dan lokasi staging. Adapter memakai argumen bertipe tanpa shell interpolation, memeriksa exit status dan membaca stdout/stderr sesuai kontrak CLI. Keberhasilan proses saja tidak membuktikan media bisa digunakan.

| Adapter | Cakupan dan input | Artefak yang didaftarkan |
| --- | --- | --- |
| PhotoCraft | Per aset/shot: gambar sumber, arahan, ukuran dan kebutuhan layer. | Proyek editable dan gambar/layer yang akan dipakai tahap berikutnya. |
| AniCraft | Per shot: layer yang dirujuk, animasi, rentang frame dan resolusi. | Proyek editable dan media gerak, atau urutan frame bila alpha diperlukan. |
| EffectCraft | Per shot/komposit: video/gambar yang dipatok, mask, parameter dan rentang. | Proyek komposit dan klip/urutan hasil yang bisa direview. |
| SoundCraft | Per klip atau adegan: sumber suara, gambar acuan, sample rate, titik awal dan rentang. | Sesi edit, stems, atau mix yang terikat pada posisi awal yang jelas. |
| FilmCraft | Per ekspor: snapshot susunan, versi media, in/out, audio dan setelan keluaran. | Media final/preview, metadata ekspor, status encoder/log. Jika perlu proyek kerja, bukan sumber timeline. |

Dukungan format antaradapter dinilai per operasi melalui [uji pasangan Craft](TESTING.md#uji-pasangan-craft). Adapter boleh memakai dokumen native untuk edit ulang, tetapi jangan mengasumsikan round trip fitur native tanpa kontrak yang diuji.

### Contoh keputusan saat hasil kembali

Misalkan klip C03 dan C04 memakai versi efek V3 dari shot yang sama. Pengguna meminta efek baru hanya untuk C04. Job menyimpan ID stabil C04, ID V3, versi input animasi, parameter dan rentang sumber, bukan sekadar teks “shot 03”. Hasil V4 hanya menjadi kandidat.

| Kondisi saat akan menerapkan V4 | Keputusan aplikasi |
| --- | --- |
| C04 masih menunjuk V3 dan semua input relevan sama | Setelah persetujuan, ubah rujukan C04 saja dalam satu transaksi. C03, audio, dan timing tetap. |
| Hanya urutan adegan atau nama tampilan berubah | Cari target melalui ID, hitung ulang posisi tampilan, lalu periksa dependensi. Selisih revisi proyek saja tidak membuktikan hasilnya usang. |
| C04 sudah dihapus, terkunci, atau input/rentang berubah | Jangan menimpa edit. Simpan kandidat beserta sebab konflik; tawarkan tinjau ulang atau job baru. |
| Hasil yang sama dilaporkan dua kali | Gunakan ID job dan peran output untuk menemukan hasil yang sudah terdaftar; jangan membuat versi atau langkah Undo kedua. |

Untuk edit GUI eksternal, ekstrak salinan kerja yang menyimpan ID versi asal. Simpan manual atau perubahan timestamp saja bukan tanda selesai. Adapter mengambil hasil setelah penyerahan eksplisit, memvalidasi dokumen dan media turunannya, kemudian mengikuti jalur kandidat yang sama dengan CLI. Jangan mengakhiri proses GUI milik pengguna saat membatalkan job.

### Siklus job

```text
Direncanakan → Siap → Dalam antrean → Berjalan → Memvalidasi → Kandidat
                              └─────→ Dibatalkan / Gagal / Terputus
Kandidat → Disetujui atau Ditolak
Disetujui + perintah terapkan → versi yang dipakai oleh klip
```

- Sebelum mulai, pastikan dependency tersedia dan ruang disk memadai. Tahap yang tidak dibutuhkan tidak membuat job; input yang sudah disetujui dapat dipakai ulang dengan kecocokan versi dan parameter.
- Antrean awal memakai **satu pekerjaan berat** pada satu waktu. Penyelesaian dependensi mengikuti versi artefak, bukan aturan bahwa seluruh Craft harus hidup berurutan pada setiap shot.
- Batalkan proses dan proses anak yang dimilikinya secara terkendali. Pause/resume hanya ada jika adapter benar-benar bisa mendukungnya; pekerjaan terputus umumnya diulang melalui job baru.
- Retry tidak menimpa output lama. Setelah job selesai, cek ulang versi input dan target saat ini. Kandidat dari revisi lama tetap dapat dilihat, tetapi penerapan harus kembali melewati validasi.
- Uji keluaran minimum: file dapat dibuka, tipe stream benar, time base/dimensi cocok, rentang utuh, audio/alpha sesuai kebutuhan. Jika konversi dibutuhkan, jadikan operasi eksplisit dan catat metadata setelah konversi.
- Render final memakai snapshot sekuens dan berkas yang dipatok. Editing yang dilakukan sambil ekspor menghasilkan revisi proyek baru, bukan perubahan diam-diam pada job berjalan.

## 6. Jalur Codex dan operasi manual

**AI Director** mengirim konteks yang diperlukan saja (cakupan film/adegan, naskah, keputusan, dan versi acuan relevan). Keluaran yang akan mengubah proyek masuk sebagai **usulan bertipe**, berisi target, revisi yang dilihat, perubahan, dan alasan. Aplikasi memvalidasi, menampilkan perbedaan dan dampak, lalu menjalankan perintah domain setelah pengguna menyetujui. Tolak operasi yang tidak dikenal, target yang tidak sesuai, dan nilai di luar batas. Percakapan bukan izin untuk menulis file proyek atau menjalankan shell bebas.

Contoh: persetujuan **buat kandidat efek** mengizinkan job render, bukan penggantian media di timeline. Hanya perintah **terapkan kandidat** yang memindahkan rujukan. Untuk edit parameter manual langsung, gunakan transaksi klip biasa tanpa memanggil Codex. Jika respons AI terputus, simpan teks yang belum lengkap sebagai draf, bukan perintah siap eksekusi.

Komunikasi resmi dengan Codex ditangani adapter; tidak ada token di SQLite, paket proyek atau log. Kondisi belum login, offline, gagal respons, dan kuota habis tidak mematikan penyimpanan/editing/ekspor manual. Jangan otomatis mengalihkan permintaan ke API berbayar. Model lokal **tidak termasuk implementasi pertama**; jika diperlukan kelak, masukkan sebagai penyedia usulan melalui batas yang sama.

CLI internal, UI, dan nanti MCP dapat memakai kontrak perintah domain yang sama. MCP relevan untuk menghubungkan agent dengan operasi terpilih, tetapi **bukan jalur wajib** untuk menjadwalkan pekerjaan Craft yang sudah diketahui.

## 7. Anggaran dan observabilitas

- Baca media per rentang pendek; proxy dan cache disimpan di disk, dengan cache RAM/VRAM terbatas. Pisahkan playback real-time dari batch export. Kirim event status tanpa menghambat thread UI.
- Catat ID job, adapter dan versi binary, durasi, revisi input, fase, exit code, progres nyata jika tersedia dan encoder aktual. Jangan tampilkan persen fiktif jika alat hanya melaporkan status; gunakan indikator tanpa angka.
- Alur metrik: ukuran buffer, peak RAM, peak VRAM, waktu decode/compose/encode, frame yang terlambat, dan ruang staging. Ukuran proyek di disk bukan ukuran RAM; batas nyata dipilih setelah mengukur perangkat target.
- Gunakan [matriks gangguan](TESTING.md#gangguan-dan-pemulihan) untuk memeriksa batas transaksi dan [uji penerimaan UX](Design/DESIGN.md#5-uji-penerimaan-ux) untuk menilai hasil yang terlihat pengguna.
