# PRD — 9Gdrive

**Versi:** 1.0 (v1 scope lock)
**Status:** Disepakati, siap masuk tahap arsitektur
**Pemilik:** Muhammad Alwan Farras

---

## 1. Ringkasan

9Gdrive adalah *storage gateway* self-hosted yang menggabungkan beberapa akun Google Drive menjadi satu dashboard penyimpanan virtual. Pengguna melihat satu daftar file dan satu angka kuota gabungan, tanpa perlu tahu file mana tersimpan di akun mana. Saat upload, backend memilih sendiri akun Drive yang ruang kosongnya paling lega.

Byte file **tidak pernah melewati server aplikasi**. Server hanya mengelola metadata dan mengatur lalu lintas.

---

## 2. Masalah yang dipecahkan

Punya beberapa akun Google Drive gratis berarti punya ratusan GB penyimpanan yang tersebar dan merepotkan:

- Harus ingat file mana ada di akun mana.
- Harus logout–login untuk pindah akun.
- Tidak ada cara melihat total ruang kosong dari semua akun sekaligus.
- Saat mau upload file besar, harus cek manual akun mana yang masih muat.

Menyewa storage server untuk masalah ini mahal dan berlebihan, karena ruangnya sebenarnya sudah ada — cuma terpecah-pecah.

---

## 3. Pengguna

**Satu orang: pemilik aplikasi sendiri.**

Bukan produk multi-pengguna, bukan SaaS, tidak ada pendaftaran. Aplikasi dijalankan self-hosted di mesin lokal. Semua akun Drive yang terhubung adalah milik pengguna itu sendiri.

Konsekuensi desain: tidak ada tenancy, tidak ada peran/permission, tidak ada pemisahan data antar pengguna. Setiap kali muncul godaan menambah lapisan "kalau nanti banyak user", jawabannya adalah tidak.

---

## 4. Prinsip yang tidak bisa ditawar

Empat prinsip ini mengalahkan fitur apa pun. Kalau sebuah fitur melanggar salah satunya, fitur itu yang dibuang.

1. **Byte file tidak lewat server.** Upload dan download berjalan langsung antara browser dan Google. Server hanya menangani request kecil berisi JSON. Ini alasan utama projek ini ada.
2. **MySQL adalah cermin, bukan sumber kebenaran.** Google Drive yang memegang kebenaran. Kalau database dan Drive berbeda, Drive yang menang. Database harus bisa dibangun ulang dari nol lewat sync tanpa kehilangan apa pun yang penting.
3. **Satu file utuh di satu akun.** Tidak ada pemecahan file antar akun. File 40GB tidak bisa masuk ke gabungan empat akun yang masing-masing sisa 10GB.
4. **Gagal dengan jelas.** Kalau tidak ada akun yang muat, katakan sejak awal — jangan mulai upload lalu mati di tengah jalan.

---

## 5. Fitur v1

### F1 — Login admin tunggal
Satu kredensial, disimpan di `.env` atau di-seed sekali. Tidak ada halaman registrasi, tidak ada reset password, tidak ada Google sign-in untuk login aplikasi.

*Selesai kalau:* halaman selain login memerlukan sesi aktif, dan login berhasil menuju dashboard.

### F2 — Hubungkan akun Google Drive
Alur OAuth untuk menyambungkan akun Drive, bisa berkali-kali untuk akun berbeda. Refresh token disimpan terenkripsi di database. Setiap akun bisa diputus.

Kredensial OAuth aplikasi (client ID & secret) disimpan terenkripsi di database dan bisa diatur lewat halaman Pengaturan, supaya tidak perlu edit file untuk mengubahnya.

*Selesai kalau:* minimal tiga akun Drive tersambung bersamaan, terlihat di daftar akun, dan token yang kedaluwarsa diperbarui otomatis tanpa perlu OAuth ulang.

### F3 — Kuota gabungan
Dashboard menampilkan total terpakai, total tersedia, dan sisa gabungan dari semua akun terhubung, plus rincian per akun.

Catatan penting: kuota Google 15GB gratis itu dibagi bersama Gmail dan Google Photos, jadi ruang kosong nyata biasanya lebih kecil dari yang dibayangkan. Angka yang ditampilkan harus angka dari API, bukan asumsi.

*Selesai kalau:* angka di dashboard cocok dengan yang terlihat di Google Drive masing-masing akun, dan tidak crash saat satu akun tokennya bermasalah.

### F4 — Upload file besar
Inti dari aplikasi. Alurnya:

1. Browser memberi tahu backend nama dan ukuran file.
2. Backend memilih akun dengan ruang kosong terbesar yang cukup menampung file itu (*most-available*).
3. Backend meminta *resumable upload session* ke Google dan mengirim URL sesinya ke browser.
4. Browser mengirim file per potongan langsung ke Google.
5. Setelah selesai, browser melapor ke backend, dan backend menyimpan metadata.

File masuk ke folder bernama `9drive` di root Drive masing-masing akun, dibuat otomatis kalau belum ada.

Panel progress di kanan bawah menampilkan persentase per file, mendukung beberapa upload sekaligus, dan bisa dibatalkan.

*Selesai kalau:* file 5GB berhasil terupload, muncul di daftar, dan penggunaan disk server tetap nol selama proses berlangsung.

### F5 — Daftar file gabungan
Satu tabel berisi seluruh file dari semua akun. Kolom: nama, ukuran, tipe, tanggal, akun asal. Ada pencarian nama, filter tipe, urutan berdasarkan nama/ukuran/tanggal, dan paginasi.

*Selesai kalau:* file dari tiga akun berbeda tampil bercampur dalam satu daftar, dan pencarian menemukannya tanpa peduli akun asalnya.

### F6 — Aksi file
Download (diarahkan langsung ke Google, tidak lewat server), ganti nama, dan hapus. Menghapus berarti menghapus di Drive dan di database sekaligus.

Preview terbatas: gambar dan PDF ditampilkan di aplikasi. Tipe lain diarahkan ke tautan Google Drive. Tidak ada pemutar video sendiri — untuk file GB-an itu artinya menarik byte lewat server, yang melanggar Prinsip 1.

*Selesai kalau:* ketiga aksi bekerja dan efeknya terlihat di Google Drive asli.

### F7 — Sync manual
Tombol yang memindai folder `9drive` di semua akun terhubung, lalu menyelaraskan database: menambah file yang belum tercatat, memperbarui yang berubah, menandai yang sudah hilang.

*Selesai kalau:* database dikosongkan lalu di-sync, dan seluruh file kembali muncul lengkap.

---

## 6. Tidak dikerjakan di v1

Semuanya sudah dipertimbangkan dan sengaja ditunda. Kalau tidak ada di daftar fitur di atas, jangan dikerjakan.

| Yang ditunda | Alasan |
|---|---|
| Storage S3-compatible (MinIO, R2, Wasabi, B2, AWS) | Butuh lapisan abstraksi storage yang belum terbukti perlu. Kerjakan setelah jalur Drive benar-benar stabil. |
| API upload eksternal + manajemen API key | Hanya berguna kalau 9Gdrive jadi backend projek lain. Sekarang belum. |
| Folder virtual | Dengan file berukuran GB-an, jumlah file sedikit — pencarian sudah cukup. Menambahkannya nanti hanya butuh satu migration. |
| Routing *round-robin* dan *priority-order* | Untuk pemakaian satu orang, *most-available* menyelesaikan semuanya. |
| Multi-user, registrasi, peran | Bertentangan dengan bagian 3. |
| Memindahkan file antar akun Drive | Berarti menarik lalu mendorong ulang byte-nya. Melanggar Prinsip 1. |
| Tautan berbagi publik | Belum ada kebutuhan. |
| Tong sampah dan pemulihan file | Hapus berarti hapus. |
| Sync otomatis terjadwal | Manual dulu sampai perilaku sync-nya terbukti benar. |
| Melanjutkan upload setelah tab ditutup | Butuh penyimpanan state sesi upload. Pertimbangkan di v1.1 kalau ternyata sering terjadi. |
| Notifikasi, aplikasi mobile, mode gelap, i18n | Bukan prioritas. |

---

## 7. Keputusan yang dikunci

| Keputusan | Pilihan | Alasan |
|---|---|---|
| Stack | Laravel 12 + MySQL | Kecepatan iterasi lebih menentukan daripada keunggulan runtime pada projek solo. |
| Jalur upload | Resumable session URL, browser langsung ke Google | Satu-satunya cara memenuhi Prinsip 1 sekaligus mendukung file GB-an di atas PHP. |
| Strategi routing | *Most-available* saja | Cukup untuk satu pengguna. |
| Lokasi file di Drive | Folder `9drive` di root tiap akun | Terisolasi dari isi Drive pribadi, dan membuat sync bisa dibatasi cakupannya. |
| Sumber kebenaran | Google Drive | Database boleh dihapus dan dibangun ulang kapan saja. |

---

## 8. Risiko dan asumsi

**Kuota API Google Drive.** Ada batas jumlah request per satuan waktu. Sync yang memindai banyak akun sekaligus berpotensi menyentuh batas ini. Perlu penanganan *rate limit* dengan jeda bertingkat sejak awal, bukan ditambal belakangan.

**Ruang kosong berubah di luar aplikasi.** Kuota bisa berkurang gara-gara email masuk atau foto tersimpan otomatis. Angka kuota harus disegarkan sebelum memutuskan tujuan upload, bukan mengandalkan angka lama di database.

**Token kedaluwarsa atau dicabut.** Satu akun bermasalah tidak boleh menjatuhkan dashboard. Akun yang gagal ditandai dan dilewati, sisanya tetap jalan.

**Pola ini tidak didukung resmi Google.** Menggabungkan banyak akun bukan penggunaan yang dirancang Google. Untuk pemakaian pribadi dengan segelintir akun milik sendiri, risikonya kecil — tapi jangan bangun sesuatu yang penting di atasnya tanpa cadangan.

**Upload gagal di tengah jalan.** Koneksi putus saat mengirim file 5GB adalah kejadian normal, bukan kasus langka. Mekanisme potongan harus bisa mengulang potongan yang gagal, bukan mengulang seluruh file.

---

## 9. Definisi selesai untuk v1

v1 dianggap selesai ketika seluruh pernyataan berikut benar:

- Tiga akun Google Drive tersambung bersamaan dan kuotanya tampil akurat.
- File 5GB berhasil di-upload dan otomatis masuk ke akun yang ruangnya paling lega.
- Penggunaan disk server tetap nol sepanjang proses upload.
- Daftar file menampilkan isi ketiga akun secara bercampur, dan pencarian menemukannya.
- Download, ganti nama, dan hapus bekerja, dan efeknya terlihat di Google Drive asli.
- Database bisa dikosongkan lalu dipulihkan sepenuhnya lewat sync manual.
- Aplikasi berjalan dari mesin lokal tanpa perlu layanan berbayar apa pun.
