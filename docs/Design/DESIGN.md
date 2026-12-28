# Desain pengalaman pengguna LeonFilm

Dokumen ini menetapkan **perilaku produk yang terlihat pengguna**. Kepemilikan data, format serah terima, dan pemulihan dijelaskan di [ARCHITECTURE.md](../ARCHITECTURE.md). Pilihan library, encoder, dan konfigurasi perangkat ada di [TECHSTACK.md](../TECHSTACK.md).

- **Acuan visual:** [LeonFilm V3.0.figcraft](LeonFilm%20V3.0.figcraft).
- **Acuan interaksi:** [LeonFilm V3.0.html](LeonFilm%20V3.0.html).
- **Arti status:** **Prototipe** berarti interaksi dapat dicoba di HTML, bukan fitur desktop yang berfungsi. **Target** berarti perilaku yang harus dibangun atau diselaraskan dengan hasil diskusi terbaru. **Di luar MVP** berarti sengaja tidak menghambat adegan pertama.

## 1. Tujuan dan pengguna

Pengguna utama adalah kreator solo yang membagi perhatian antara menulis, mengatur shot, memeriksa hasil, dan menyunting. Dalam satu sesi ia mungkin bolak-balik antara panel Produksi dan Editing, menolak render efek, lalu mengekspor versi pratinjau tanpa harus menyetujui seluruh film.

Prinsip desain:

1. **Satu ruang kerja, satu konteks aktif.** Pertahankan identitas proyek, adegan, shot, posisi playhead, dan versi yang sedang dilihat saat berpindah ruang.
2. **Bedakan shot dari klip.** Shot adalah unit produksi; klip adalah satu pemakaian media di timeline. Dua klip dari shot yang sama boleh punya potongan, transformasi, dan level berbeda.
3. **Pisahkan hasil tersedia, hasil disetujui, dan hasil yang dipakai.** Tidak boleh menyamakan render selesai dengan perubahan pada film.
4. **Alur manual adalah jalur utama yang sah.** Jika AI, satu Craft, atau GPU tidak tersedia, jelaskan aksi yang masih bisa dilakukan.
5. **Tampilkan kontrol sesuai konteks.** Bahasa Indonesia adalah contoh utama; label shell bisa beralih ke Inggris tanpa mengubah isi naskah dan nama aset.

## 2. Ruang kerja

| Ruang | Fokus | Umpan balik dan kendali |
| --- | --- | --- |
| **Penulisan** | Draf, pengelompokan adegan, diskusi, acuan karakter/lokasi/properti/gaya. | Bandingkan usulan dengan draf, sunting sebelum terapkan, catat keputusan. Tampilkan koneksi dan kuota AI secara jujur. Tempel naskah bukan pengganti editor manual. |
| **Perencanaan** | Tentukan adegan, alokasi durasi, jumlah shot dan arahan kamera. | Bedakan estimasi dari timing aktual. Ubah pembagian sebelum membuat proyek draf dan tampilkan acuan yang belum tertaut atau perlu ditinjau. |
| **Produksi** | Papan status per shot dan satu panel aktif untuk tahap yang dipilih. | Lihat input, aksi berikutnya, progres atau pesan gagal, serta hasil yang bisa ditinjau. Tampilkan cakupan adegan untuk pekerjaan audio. |
| **Editing** | Film Timeline untuk susunan/pemutaran film; Scene Timeline untuk detail klip. | Scope kerja, timecode, monitor, properti klip, seleksi, kunci, dan status aset harus terlihat. Berpindah mode tidak membuat timeline alternatif. |
| **Audio** | Periksa klip suara, track, solo/mute, gain dan balance. | Bedakan tidak ada sumber dari mute. Jika melihat gambar simulasi tanpa audio nyata, tampilkan sebagai simulasi; jangan tunjukkan meter seolah ada sinyal nyata. |
| **Tinjau** | Bandingkan hasil kandidat dengan versi yang dipakai, atau bandingkan usulan teks. | Keadaan kosong yang jelas jika tidak ada usulan. Setujui versi atau terapkan ke penggunaan terpilih adalah keputusan yang eksplisit. |
| **Ekspor** | Pilih cakupan dan keluaran, lihat pemeriksaan awal, jalankan/lihat antrean. | Preview dan Master harus berbeda. Tampilkan encoder aktual setelah pekerjaan, bukan sekadar GPU yang terdeteksi. Tautan **Tunjukkan** menuju sumber masalah. |

### Navigasi dan tata letak

- Menu **Berkas**: baru, buka, impor, simpan, buat titik pemulihan, buka/unduh salinan, ekspor. Bedakan simpan biasa dari checkpoint.
- **Edit**: Undo/Redo menampilkan sasaran atau tindakan terbaru; perintah timeline tidak boleh diam-diam memindah fokus keluar dari editor naskah.
- **Sekuens**: pilih Film/Adegan, atur adegan, arahkan ke naskah/shot dan penanda. **Jendela** mengelola panel, mixer, fokus timeline, dan antrean. **Bantuan** menjelaskan pintasan serta batas simulasi.
- Pertahankan area media/shot, monitor, inspektor dan timeline. Preset **Seimbang**, **Monitor besar**, **Timeline luas**, dan **Fokus timeline** mengatur panel yang sama. Divider dapat digeser; perintah kembali dari mode fokus harus selalu tersedia.
- Pada 1366×768, utamakan teks yang dapat dibaca dan panel yang dapat digulir, bukan mengecilkan seluruh UI. Uji juga 1024×768, pembesaran Windows, keyboard, pemulihan fokus setelah dialog, dan label aksesibel untuk kontrol berulang.
- Keadaan interaksi penting: belum dipilih, fokus, dipilih, tidak dapat dipakai beserta alasan, memuat, kosong, offline, gagal, selesai. Status jangan dibedakan hanya dengan warna.

## 3. Jalur utama pengguna

### A. Dari ide ke sekuens

1. Buat proyek baru, atau buka proyek lokal/salinan portabel. Proyek kosong menuju **Penulisan**.
2. Tulis manual atau mulai diskusi Director dengan cakupan **Film** atau **Adegan**. Dialog dan keputusan tidak otomatis mengubah naskah atau shot list.
3. Jika membawa naskah dari luar, tempel lalu tinjau batas adegan, durasi, dan jumlah shot. Labeli pembagian otomatis sebagai perkiraan; pengguna dapat menyesuaikannya sebelum membuat rencana.
4. Tautkan acuan karakter, lokasi, properti, atau gaya di **Penulisan → Acuan visual**. Tautan **Acuan** di Perencanaan membawa pengguna kembali ke panel yang sama. Jika acuan berubah, tampilkan apa yang berubah dan di mana akan berdampak. Perubahan acuan tidak mengganti media secara otomatis.
5. Impor sumber yang sudah ada. Klip jadi boleh langsung masuk timeline tanpa melewati semua tahap produksi.

### B. Mengerjakan dan meninjau hasil Craft

Papan menampilkan **kebutuhan** dan **status** per tahap. Kolom PhotoCraft, AniCraft, EffectCraft, SoundCraft, dan FilmCraft adalah titik masuk, **bukan checklist wajib** per shot. Misalnya shot yang sudah punya video tidak perlu dianimasikan lagi; mix dikerjakan satu kali untuk satu adegan; ekspor dilakukan untuk rentang yang dipilih.

| Status yang terlihat | Aksi utama |
| --- | --- |
| Tidak diperlukan / hasil lama masih berlaku | Lanjutkan tanpa merender lagi; buka detail jika ingin tahu alasan atau sumber. |
| Butuh input atau sumber offline | Impor atau tautkan kembali. Tunjukkan item yang hilang; jangan tampilkan seolah bisa mulai. |
| Siap / menunggu giliran / berjalan | Mulai, pantau, atau batalkan. Jeda hanya ditampilkan jika aplikasi dan operasi mendukungnya. |
| Siap ditinjau | Lihat versi input, hasil kandidat, dan perbandingan A/B. Pilih revisi atau setujui. |
| Hasil dari input lama | Tampilkan perbedaan versi. Pertahankan hasil di riwayat, tetapi jangan otomatis terapkan. |
| Gagal / dibatalkan | Lihat pesan ringkas, detail log bila diminta, dan ulangi jika input masih valid; isi timeline tidak berubah. |
| Disetujui / dipakai di timeline | Tampilkan sebagai dua penanda berbeda. Jika memakai versi baru, perlihatkan klip yang akan berubah. |

Contoh: di **Lentera diangkat**, minta revisi kabut. Panel menunjukkan versi efek lama sebagai A dan kandidat sebagai B. Tinjau satu klip atau setiap pemakaian yang terpengaruh. Menerapkan efek tidak boleh menggeser timing atau audio. Jika target tidak lagi cocok setelah editing lain, minta tinjau lagi alih-alih menerapkan usulan lama.

**Edit manual di Craft (target):** perintah **Buka di Craft** membuka salinan kerja, bukan hasil yang telah disetujui. Monitor LeonFilm tetap menampilkan versi aktif dan label **Sedang diedit di luar**. Setelah menyimpan di Craft, pengguna memilih **Ambil hasil** untuk memeriksa kandidat. Jika belum ada file baru atau aplikasi ditutup tanpa menyimpan, tampilkan bahwa versi aktif tidak berubah. Monitor tunggal menampilkan hasil atau preview; desain tidak mengasumsikan jendela GUI eksternal bisa ditanam di LeonFilm.

**Status perangkat (target):** Preferensi menampilkan alat yang tersedia beserta aksi **Uji koneksi**. Saat bekerja, tampilkan hanya informasi yang memengaruhi tugas aktif, misalnya **Menunggu render lain**, **Preview 540p**, atau **Sumber hilang**. Detail job memisahkan kompositor dan encoder yang benar-benar dipakai. Jika alat tidak melaporkannya, tampilkan **Tidak diketahui**, bukan label RTX berdasarkan perangkat yang terpasang.

### C. Editing, audio, pemeriksaan, dan ekspor

1. **Film/Adegan:** klik blok adegan untuk masuk ke konteksnya. Putar film melintasi batas adegan; navigasi kembali ke detail mempertahankan posisi yang relevan.
2. **Klip:** badan klip untuk geser, tepi untuk rolling trim; trim tidak boleh menukar urutan. Split membuat penggunaan yang independen. Ripple delete menjelaskan clip/track yang ikut bergeser dan mustahil melanggar kunci track.
3. **Undo:** satu tindakan yang dikonfirmasi adalah satu langkah. Mengubah premis lalu mengurungkan tidak boleh mengembalikan perubahan naskah sebelumnya. Pindah panel/adegan bukan edit dan tidak menghapus riwayat sesi.
4. **Audio:** edit level klip tanpa mengubah track lain. Gunakan source yang benar; tidak ada stream berbeda dengan sengaja dibuat senyap. Untuk kerja lanjut, buka SoundCraft dari artefak yang benar.
5. **Ekspor:** pilih klip, adegan, atau film, lalu Preview/Master dan lokasi. Preview boleh menerima sebagian hasil belum final dengan peringatan eksplisit; aset yang dipakai hilang tidak diam-diam dianggap valid. Master menahan ekspor jika hasil yang diperlukan belum disetujui, media hilang, atau keluaran audio yang diminta tidak tersedia. **Tanpa audio** adalah pilihan sah. Tampilkan identitas, rentang In/Out, status, dan versi sekuens pada setiap job.

### D. Menyimpan, melanjutkan, dan pindah perangkat

- Indikator simpan harus membedakan perubahan belum disimpan, menyimpan, tersimpan, dan gagal. Dengan autosave mati tampilkan **Simpan / Buang / Batal** saat pindah proyek.
- Checkpoint adalah pemulihan yang disengaja. Buka hasil pulihan sebagai salinan, sehingga proyek aktif tidak tertimpa tanpa keputusan pengguna.
- Proyek dipindah sebagai paket yang menyertakan media yang diperlukan. Jika media hilang, tampilkan lokasi terakhir dan opsi **Tautkan kembali**. Membersihkan proxy/thumbnail tidak boleh menghapus hasil yang masih dirujuk.

## 4. Kesenjangan V3.0 dan prioritas desain

Semua alur di bagian 2–3 adalah **target desktop**. Untuk mencoba **HTML V3.0** saat ini:

- **Berkas → Impor gambar shot** hanya menerima PNG, JPEG, atau WebP. Belum ada impor video dan audio nyata. Pilih **Penulisan → Konsep cerita → Tempel naskah** untuk menguji pembagian adegan; kepala adegan diawali `INT.` atau `EXT.`.
- **Produksi** masih mengikuti lima tahap simulasi per shot. Tahap opsional, mix lintas shot, dan ekspor pada level sekuens adalah koreksi yang dituju, bukan perilaku simulasi saat ini.
- **Berkas → Unduh salinan proyek** menyimpan `.leonfilm.json` untuk dibuka lagi di prototipe. Simpan salinan sebelum mengganti browser atau membersihkan datanya. Format ini bukan paket desktop, dan impor otomatis ke aplikasi Rust belum tersedia.

| Bagian | Yang sudah ditunjukkan V3.0 | Yang belum selesai untuk produk |
| --- | --- | --- |
| Cerita | Diskusi simulasi dua arah, opsi usulan, riwayat dan keputusan. | Koneksi Codex, respons nyata, serta alur usulan yang tidak diterapkan dua kali. |
| Produksi | Tahap simulasi dan persetujuan; satu panel Craft aktif. | Tahap opsional, dependensi nyata, input/output versi, diagnostik, dan alur edit eksternal. |
| Editing | Film/Adegan, split, rolling trim, duplikasi, ripple delete, kontrol klip. | Playback media nyata, sinkronisasi audio, gestur/fokus keyboard yang konsisten, dan penanganan trim pada dependensi yang terkunci. |
| Simpan | Penyimpanan browser dan salinan JSON prototipe. | Paket desktop berbasis berkas, relink aset, pemulihan setelah proses terputus. |
| Ekspor | Antrean serta pemeriksaan Preview/Master simulasi. | Hasil yang dapat diputar ulang, bukti encoder, pemeriksaan integritas media dan audio. |

Batas rilis mengikuti [cakupan produk](../PRD.md#cakupan-rilis), bukan jumlah layar yang sudah digambar. Jangan menampilkan kontrol yang belum tersedia seolah sudah berfungsi. HTML/FigCraft adalah acuan desain; bagian **Target** di sini mengoreksi perilaku simulasi yang sudah tidak sesuai keputusan terkini.

## 5. Uji penerimaan UX

Tabel berikut adalah pembanding dari sudut pandang pengguna. Untuk langkah reproduksi, data dan pengukuran teknis, lihat [katalog pengujian](../TESTING.md#katalog-pengujian).

| Skenario | Lulus bila |
| --- | --- |
| Proyek kosong tanpa login | Pengguna menemukan jalur tulis manual, impor, buat shot, edit, dan ekspor tanpa AI. |
| Shot tanpa animasi | AniCraft tampil tidak diperlukan; tidak memblokir tahap lain atau Master hanya karena dilewati. |
| Revisi kabut gagal atau ditolak | Kandidat gagal terlihat, versi sebelumnya masih di monitor dan timeline, serta ada jalan untuk mengulang. |
| Split, trim, dan Undo | Dua potongan bisa diubah secara independen; drag gagang hanya menggeser batas; Undo mengembalikan satu tindakan. |
| Pemutaran lintas adegan | Mode Film melewati batas adegan, timecode tetap benar, detail yang terbuka sesuai adegan aktif. |
| Master menemukan masalah | Alasan bisa dipahami dan **Tunjukkan** membuka lokasi masalah yang tepat tanpa kehilangan rentang ekspor. |
| Pindah proyek dan pulihkan | Pengguna dapat membuang atau menyimpan perubahan, relink aset yang hilang, dan memastikan versi asal tidak tertimpa. |
| Laptop dan keyboard | Panel tidak menelan kontrol keluar layar; perintah mematuhi fokus, status tidak bergantung pada warna saja, dan mode fokus bisa ditutup. |
| Serah terima manual | Membuka lalu membatalkan edit Craft tidak mengubah versi aktif. Kandidat baru bisa dibandingkan dan diterapkan hanya ke klip yang dipilih. |
| Alat atau jaringan tidak tersedia | Aksi yang terdampak menjelaskan penyebabnya. Pekerjaan yang tidak memerlukan alat itu, termasuk penyimpanan lokal, tetap bisa dilanjutkan. |
