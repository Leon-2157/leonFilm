# Panduan kerja agen di LeonFilm

Panduan ini untuk agen yang **mengubah repositori**, bukan instruksi bagi AI Director di dalam film. Berlaku dari akar proyek. Ikuti permintaan pengguna yang sedang dikerjakan dan petunjuk yang lebih spesifik di direktori terkait.

## Sebelum mengubah sesuatu

1. Baca [status proyek dan peta dokumen](README.md). Bedakan permintaan menyunting spesifikasi, membuat prototipe, menguji CLI, dan mengimplementasikan desktop. Jangan mengubah satu jenis pekerjaan menjadi jenis lain hanya karena ada langkah berikutnya di roadmap.
2. Periksa isi folder aktual. Jika ada checkout Git, lihat status dan perubahan yang sudah ada. Jika tidak, kerjakan berkas lokal tanpa menginisialisasi Git atau menganggap URL repositori sebagai instruksi untuk menerbitkan perubahan.
3. Temukan kebutuhan yang disentuh di [PRD](docs/PRD.md) dan, untuk pekerjaan implementasi, prasyaratnya di [roadmap](docs/ROADMAP.md). Baca bagian desain, arsitektur, atau stack yang relevan, bukan seluruh arsip percakapan setiap kali.
4. Tentukan hasil yang bisa diamati. Untuk bug, simpan kondisi awal dan cara memunculkannya sebelum memilih perbaikan. Untuk fitur, tentukan bagaimana pengguna mencapai aksi itu dari aplikasi, bukan hanya bagaimana memanggil fungsi internal.

## Menjaga satu sumber untuk setiap keputusan

Gunakan [peta dokumentasi](README.md#peta-dokumentasi) untuk menentukan pemilik informasi. Jangan menyalin spesifikasi antardokumen. Perubahan lintas topik cukup dihubungkan lewat ID atau tautan relatif.

- Jika hanya mengubah prosedur uji, pertahankan arti kebutuhan produk. Jika arti kebutuhan berubah, telusuri juga semua milestone dan pengujian yang merujuk ID tersebut.
- Pertahankan ID lama untuk kasus yang sama. Jika kebutuhan dibatalkan, tandai alasan dan penggantinya alih-alih memakai nomor tersebut untuk fitur lain.
- Pisahkan bukti eksperimen dari keputusan. Contoh: hasil ekspor melalui CLI dicatat pada bagian bukti stack; milestone desktop hanya boleh diperbarui setelah jalur aplikasi diuji.
- Bila memindahkan judul, berkas atau aset, perbaiki tautan masuk. Gunakan kapitalisasi nama yang tepat agar tautan tidak hanya bekerja di Windows.

## Saat mengerjakan prototipe

- Gunakan [folder desain](docs/Design/) untuk mencari sumber aktif. Jangan mengedit generasi lama sebagai pengganti sumber terbaru. Sebelum membuat versi baru, periksa apakah pengguna meminta revisi versi aktif, perbandingan, atau versi terpisah.
- HTML dan FigCraft perlu diperiksa secara berbeda. Uji HTML melalui kontrol nyata; periksa tujuan interaksi dan render frame utama di FigCraft. Jangan menganggap perubahan pada salah satunya otomatis mengubah yang lain.
- Untuk tindakan yang menyimpan otomatis, pakai salinan uji dengan penyimpanan browser terpisah atau profil uji. Jangan menghapus database browser pengguna. Periksa aksi dengan judul proyek dan adegan yang berbeda dari demo agar perpindahan ke data contoh mudah diketahui.
- Jangan memasukkan gambar privat, jalur absolut mesin, token atau data akun ke prototipe yang akan dibagikan. Jika mengganti aset tertanam, periksa kembali bahwa berkas dapat dibuka dari lokasi baru.

## Saat mengerjakan Rust dan integrasi

- Cari kode yang sudah menangani operasi serupa. Perbaiki aturan pada pemiliknya, lalu gunakan jalur yang sama dari semua pemicu. Perubahan tampilan tidak memerlukan perubahan format proyek jika tidak ada data baru.
- Untuk perubahan yang memengaruhi waktu, versi media, atau penyimpanan, periksa contoh lama selain proyek yang baru dibuat. Bedakan migrasi data pengguna dari pembuatan ulang cache.
- Gunakan proses uji dengan input salinan, output bernama unik, serta direktori kerja yang diketahui. Jangan mengganti aset asli, hasil yang disetujui, atau sesi Craft yang sedang dipakai kreator. Jika suatu perintah gagal, periksa status keluar, pesan diagnostik dan file yang sempat terbentuk sebelum mencoba ulang.
- Jalankan proses eksternal dengan argumen terpisah. Periksa bantuan dan versi binary lokal sebelum mengandalkan opsi. Jangan menganggap contoh perintah dari arsip sesuai dengan versi yang terpasang.
- Saat menghubungkan AI, gunakan data contoh nonpribadi untuk pengujian. Jangan mencatat token, isi autentikasi, atau seluruh percakapan dalam log yang dibagikan. Bedakan akun yang aktif di editor dengan sesi yang dibuka oleh aplikasi.
- Pertahankan kode dan pesan kesalahan yang mudah ditelusuri. Gunakan nama domain yang sama dengan dokumentasi. Jangan menambah layanan, framework, atau abstraksi untuk kebutuhan yang belum ada dalam tugas.

## Sebelum menyerahkan hasil

Pilih pemeriksaan berdasarkan perubahan, bukan berdasarkan banyaknya alat yang tersedia.

- **Dokumentasi:** cocokkan keputusan lintas dokumen, periksa tujuan tautan dan anchor, integritas tabel, blok kode, serta contoh perintah. Jangan mencatat contoh yang hanya dibaca sebagai perintah yang sudah berhasil dijalankan.
- **Implementasi:** gunakan [peta pengujian](docs/TESTING.md#pemilihan-uji). Jalankan perintah build/test hanya pada workspace yang benar-benar sudah tersedia. Pengujian adapter tiruan tidak menggantikan pembuktian CLI nyata.
- **Hasil kerja:** periksa perubahan akhir, pertahankan pekerjaan pengguna, dan bersihkan hanya keluaran sementara milik tugas ini. Perbarui status roadmap bila bukti keluarnya memang ada.
- **Laporan:** sebutkan hasil, cara memeriksanya, apa yang diuji, serta batas yang masih ada. Bila sebuah pemeriksaan tidak bisa dijalankan, sebutkan penyebab yang teramati dan pemeriksaan alternatif yang dilakukan. Jangan menyatakan rilis siap hanya karena proses berakhir sukses.
