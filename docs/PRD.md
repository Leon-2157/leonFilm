# Kebutuhan produk LeonFilm

**Tujuan dokumen:** menentukan masalah yang diselesaikan, kemampuan yang dijanjikan, dan batas setiap rilis. Status implementasi tidak ditentukan oleh keberadaan baris di dokumen ini. Lihat [roadmap](ROADMAP.md) untuk kemajuan dan [desain](Design/DESIGN.md) untuk perilaku antarmuka.

## Masalah yang ingin diselesaikan

Seorang kreator solo merangkap penulis, animator, penyunting dan penanggung jawab hasil akhir. Ketika pekerjaan berpindah antaraplikasi, ia harus mengingat versi input, letak hasil, durasi, serta bagian mana yang perlu diulang. Revisi kecil dapat membuat satu rangkaian hasil tidak cocok lagi. Bantuan AI justru menambah beban bila keputusan dan perubahan aktual tidak bisa dibedakan.

LeonFilm berhasil bila kreator dapat menjawab tiga pertanyaan tanpa menelusuri folder kerja secara manual:

1. **Apa yang sedang saya lihat?** Sumber, kandidat, atau versi yang dipakai film.
2. **Apa akibat perubahan ini?** Klip, adegan, hasil produksi, atau ekspor mana yang terpengaruh.
3. **Bagaimana saya kembali?** Membatalkan edit, menolak usulan, membuka versi lama, atau memulihkan salinan proyek.

## Pengguna dan kondisi penggunaan

| Situasi kreator | Hasil yang ia butuhkan |
| --- | --- |
| Baru punya ide atau membawa skenario | Dapat mulai dari tulisan sendiri, membagi adegan, lalu mengembangkan bagian tertentu tanpa menulis ulang seluruh film. |
| Sudah punya gambar, rekaman, atau klip jadi | Dapat langsung menyunting bahan yang tersedia. Tidak perlu membuat ulang aset untuk memenuhi urutan aplikasi. |
| Menggunakan laptop sambil menjalankan alat produksi | Tetap bisa melihat status, berhenti, menyimpan dan melanjutkan pekerjaan walau proses besar harus bergantian. |
| Menilai revisi manual atau AI | Dapat membandingkan usulan dengan hasil yang dipakai dan mempertahankan bagian yang tidak ingin diubah. |
| Menyiapkan film untuk ditonton | Dapat membedakan bahan tinjauan sementara dari hasil final yang lengkap dan bisa diputar di luar editor. |

Pengguna utama bekerja sendiri pada satu proyek lokal. Alur tim dengan penyuntingan serentak, hak akses organisasi, dan persetujuan jarak jauh bukan dasar keputusan rilis pertama.

## Cakupan rilis

**MVP** adalah irisan desktop pertama yang dapat menyelesaikan **satu adegan bergerak 20–30 detik** dengan materi nyata dan suara, dari proyek kosong sampai keluaran yang dapat diputar ulang. Tujuannya membuktikan alur produksi yang bisa direvisi, bukan membuat semua panel V3.0 sekaligus.

**V1** memperluas irisan tersebut menjadi studio produksi film pendek **10–15 menit** dengan beberapa adegan, dukungan produksi lintas alat, dan AI Director opsional. Angka durasi adalah sasaran validasi produk pada mesin referensi, bukan batas durasi berkas. V3.0 adalah nomor versi desain, bukan nomor rilis aplikasi.

### Kebutuhan MVP

Setiap ID menyatakan satu kemampuan produk. Label MVP menetapkan kebutuhan hasil akhir, bukan urutan pengerjaan.

| ID | Kebutuhan | Batas minimum yang membedakan fitur berguna dari demo |
| --- | --- | --- |
| LF-01 | Mengelola pekerjaan sendiri | Buat proyek lokal, beri judul, simpan, tutup, dan lanjutkan tanpa kehilangan susunan atau memilih ulang media yang masih tersedia. |
| LF-02 | Merencanakan adegan | Tulis premis dan naskah adegan secara manual, buat shot sesuai kebutuhan, ubah urutan dan alokasi waktunya. Bedakan alokasi dari durasi edit sesungguhnya. |
| LF-03 | Memakai bahan yang sudah dimiliki | Impor gambar, klip bergerak dan suara pada format awal yang didukung. Kenali sumber hilang dan tautkan kembali tanpa menyusun ulang klip. |
| LF-04 | Membuat potongan yang presisi | Pilih, pindahkan, potong, duplikasi, pangkas batas, dan buang segmen. Dua pemakaian sumber yang sama dapat diberi transformasi berbeda. |
| LF-05 | Menilai gerak dan suara | Putar dan telusuri potongan, atur level klip serta track, dan pastikan suara yang dipilih benar-benar terdengar pada waktu yang dimaksud. |
| LF-06 | Menghasilkan satu revisi efek nyata | Kirim bagian yang dipilih ke alat efek, pantau hasilnya, bandingkan kandidat, lalu tolak atau gunakan pada sasaran yang dipilih. Jalur ini tidak memerlukan AI. |
| LF-07 | Memulihkan pekerjaan | Urungkan/ulangi edit, buka titik pemulihan sebagai salinan, dan pindahkan paket proyek yang tetap dapat diedit. Pekerjaan gagal tidak merusak versi baik terakhir. |
| LF-08 | Menyerahkan hasil | Periksa media, pilih rentang dan keluaran, ekspor adegan dengan audio atau sengaja tanpa audio. File harus bisa diputar di luar LeonFilm. |
| LF-09 | Bekerja tanpa layanan daring | Seluruh jalur manual di atas bisa dipakai tanpa login AI. Alat lokal yang dibutuhkan untuk suatu operasi tetap harus tersedia; tampilkan bagian yang tidak dapat dijalankan. |

### Tambahan untuk V1

| ID | Kebutuhan | Nilai yang harus dibuktikan |
| --- | --- | --- |
| LF-10 | Menyunting film lintas adegan | Pengguna dapat mengubah urutan adegan, menonton melewati batasnya, memperbaiki satu klip, dan kembali ke posisi film yang relevan. |
| LF-11 | Menjaga kesinambungan cerita | Draf panjang dapat dipecah, ditinjau dan direvisi. Acuan karakter, lokasi, properti dan gaya memiliki versi serta daftar pemakaian yang perlu diperiksa. |
| LF-12 | Menjalankan produksi sesuai kebutuhan | Kelima Craft dapat digunakan pada tugas yang relevan. Pengguna bisa melewati tahap yang tidak diperlukan, mengedit manual di luar, dan menerima hasil kembali tanpa kehilangan versi aktif. |
| LF-13 | Berdiskusi dengan AI Director | Diskusi film dan adegan dapat dilanjutkan. Pengguna membedakan saran dari keputusan yang diterima, dan dapat memakai hasil keputusan untuk permintaan berikutnya. |
| LF-14 | Merevisi dengan bantuan AI | Pengguna dapat meminta perubahan dalam bahasa biasa, memeriksa lingkup dan dampak, melindungi pengecualian, serta menyetujui atau membatalkan sebelum ada perubahan pada film. |
| LF-15 | Menyelesaikan produksi panjang | Pengguna dapat membuka ulang proyek representatif, meninjau masalah lintas adegan, membedakan beberapa pekerjaan ekspor, dan menyerahkan versi film yang dipilih. |

### Batas yang disengaja

- **Tidak membangun pengganti lengkap kelima editor.** LeonFilm menangani keputusan produksi dan penyuntingan umum. Pekerjaan spesialis boleh diselesaikan di aplikasi asal.
- **Tidak menjanjikan pembuatan film sekali klik.** Otomatisasi menjalankan pekerjaan yang dapat diverifikasi. Pembuatan aset generatif dari nol, model lokal, dan pembelian kredit layanan lain tidak menjadi syarat untuk memakai editor.
- **Tidak mengejar semua format dan semua mesin sekaligus.** Sasaran rilis pertama ditentukan oleh [platform dan media awal](TECHSTACK.md#1-platform-dan-batas-awal). Dukungan lintas platform, kolaborasi, plugin umum dan render terdistribusi berada di luar cakupan ini.

## Aturan prioritas produk

| Jika dua kebutuhan bertentangan | Keputusan |
| --- | --- |
| Otomatisasi cepat atau kendali atas hasil | Dahulukan kendali. Pengguna dapat meminta kandidat baru tanpa wajib mengganti film. |
| Fitur baru atau risiko kehilangan edit | Pulihkan keandalan edit dan penyimpanan sebelum menambah keluasan fitur. |
| Kelancaran kerja atau kualitas file akhir | Turunkan beban pratinjau dahulu. Penurunan kualitas hasil akhir memerlukan keputusan pengguna. |
| Syarat semua aplikasi terpasang atau jalur manual | Batasi ketergantungan pada tugas yang dipilih. Materi siap pakai tidak memerlukan alat pembuatnya. |
| Melanjutkan tanpa AI atau mengganti penyedia | Pertahankan pekerjaan lokal. Jangan beralih ke layanan berbayar atau model lain tanpa pilihan pengguna. |

## Keputusan kesiapan produk

Untuk menilai MVP, mulai dari proyek kosong dan bahan milik penguji, bukan sekuens contoh yang sudah jadi. Kreator harus dapat menyelesaikan LF-01 sampai LF-09 melalui aplikasi, termasuk menolak satu revisi dan memulihkan hasil yang pernah dipakai. **Tidak lulus** bila keberhasilan masih bergantung pada penyuntingan database, penggantian file internal dengan tangan, atau kontrol simulasi.

Untuk V1, ulangi jalur MVP pada proyek multiadegan dan buktikan LF-10 sampai LF-15. Nilai juga satu putaran revisi setelah ekspor pertama: perubahan yang disetujui harus terlihat pada keluaran baru dan versi lama tetap bisa diidentifikasi. Kualitas ide cerita dinilai kreator; persetujuan AI bukan kriteria kelulusan.

Gunakan [kasus pengujian](TESTING.md#katalog-pengujian) sebagai bukti. Jika sebuah kebutuhan tidak bisa diuji, catat kesenjangannya pada milestone terkait. Jangan menurunkan arti “selesai” hanya karena purwarupa interaksi sudah tersedia.
