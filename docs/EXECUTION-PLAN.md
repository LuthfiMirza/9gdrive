# EXECUTION PLAN — 9Gdrive v1

**Versi:** 1.0
**Pendamping:** `docs/PRD.md`, `docs/ARCHITECTURE.md`, `docs/SCHEMA.md`, `CLAUDE.md`

File ini adalah **satu-satunya sumber kebenaran** soal apa yang dikerjakan berikutnya.
Kalau sebuah pekerjaan tidak tertulis di sini, pekerjaan itu tidak dikerjakan.

**Aturan main:**
- Satu task = satu sesi CLI. Selesai → `/clear` → task berikutnya.
- Bagian `TIDAK DIKERJAKAN` dipatuhi harfiah. Melihat peluang perbaikan di luar
  task bukan izin mengerjakannya.
- Setelah task selesai: test hijau → ubah `**Status:**` jadi `selesai` → commit atomic.
- Muncul keputusan baru di tengah task (butuh tabel baru, paket baru, atau bentrok
  dengan salah satu dari empat prinsip)? **Berhenti dan laporkan.** Jangan putuskan
  sendiri di CLI — perbaikannya di file ini dulu.

**Urutan tidak boleh diloncat.** Task 0 memvalidasi asumsi yang menopang Task 4–5.

---

## Task 0 — Spike: buktikan asumsi Google sebelum menulis kode

**Tujuan:** membuktikan tiga hal yang menopang seluruh arsitektur, memakai skrip
sekali pakai yang dibuang setelahnya. Kalau salah satu gagal, seluruh rencana
upload ditinjau ulang — dan jauh lebih murah mengetahuinya sekarang.

**Yang harus dibuktikan:**
1. OAuth berjalan, refresh token diterima, dan consent screen sudah berstatus
   **"In production"** (bukan "Testing" — lihat jebakan 1 di `CLAUDE.md`).
2. `about.get?fields=storageQuota` mengembalikan angka dengan scope `drive.file`.
   Kalau tidak, tambahkan `drive.metadata.readonly` dan catat di sini.
3. File 100 MB berhasil naik dari halaman HTML polos langsung ke session URI
   buatan server, chunk 16 MiB, tanpa satu byte pun lewat server.
4. Download lewat `302` ke `files/{id}?alt=media&access_token=…` benar-benar
   mengunduh file. Kalau parameter `access_token` di query ditolak Google,
   **berhenti dan laporkan** — ini mengubah keputusan F6 di PRD.

**File yang disentuh:** `spike/` (di luar aplikasi, masuk `.gitignore`):
`spike/oauth.php`, `spike/quota.php`, `spike/init-session.php`, `spike/upload.html`,
`spike/download.php`

**Selesai kalau:** keempat poin di atas terbukti dan hasilnya ditulis sebagai
bagian "Hasil Spike" di bawah task ini (termasuk scope final yang dipakai dan
apakah CORS mengizinkan PUT lintas origin ke session URI). Folder `spike/` tidak
ikut ter-commit.

**TIDAK DIKERJAKAN:** instalasi Laravel, migration, model, UI, test otomatis,
penanganan error yang rapi, retry, refactor. Skrip boleh jelek — ia akan dibuang.

**Status:** belum

### Hasil Spike
_(diisi setelah Task 0 selesai)_

---

## Task 1 — Kerangka aplikasi, login admin, halaman Pengaturan

**Tujuan:** aplikasi Laravel berdiri, admin tunggal bisa login, dan kredensial
OAuth Google bisa disimpan lewat UI tanpa menyentuh file.

**File yang disentuh:** instalasi Laravel 13 di root projek,
`database/migrations/*_create_settings_table.php`, `app/Models/Setting.php`,
`database/seeders/AdminUserSeeder.php`, `app/Http/Controllers/LoginController.php`,
`app/Livewire/SettingsManager.php`, `app/Support/Bytes.php`,
`config/gdrive.php`, `routes/web.php`,
`resources/views/layouts/app.blade.php`, `resources/views/auth/login.blade.php`,
`resources/views/livewire/settings-manager.blade.php`,
`tests/Feature/LoginTest.php`, `tests/Unit/BytesTest.php`

**Selesai kalau:** `php artisan test` hijau; semua rute selain `/login` menolak
tamu; login dengan kredensial hasil seed sampai ke dashboard kosong; `client_id`
dan `client_secret` bisa disimpan lewat halaman Pengaturan dan tersimpan
**terenkripsi** di kolom `value` (buktikan dengan melihat baris mentahnya di DB).

**TIDAK DIKERJAKAN:** apa pun yang menyentuh Google API, tabel `drive_accounts` /
`drive_files` / `upload_sessions`, registrasi, reset password, remember-me,
desain dashboard (cukup halaman kosong bertuliskan "Dashboard"), dark mode.

**Status:** belum

---

## Task 2 — Hubungkan dan putuskan akun Google Drive

**Tujuan:** beberapa akun Drive bisa disambungkan lewat OAuth, tokennya tersimpan
terenkripsi, dan yang kedaluwarsa disegarkan otomatis.

**File yang disentuh:**
`database/migrations/*_create_drive_accounts_table.php`,
`app/Models/DriveAccount.php`,
`app/Services/Google/GoogleClientFactory.php`,
`app/Services/Google/TokenManager.php`,
`app/Services/Google/DriveApi.php` (baru sebatas `about()`, `createFolder()`,
`findFolder()`, plus pembungkus retry),
`app/Http/Controllers/DriveAccountController.php`,
`app/Livewire/AccountManager.php`,
`resources/views/livewire/account-manager.blade.php`, `routes/web.php`,
`tests/Unit/TokenManagerTest.php`, `tests/Feature/DriveAccountTest.php`

**Selesai kalau:** `php artisan test` hijau; tiga akun Drive berbeda tersambung
bersamaan dan tampil di daftar akun; folder `9drive` otomatis dibuat di root tiap
akun dan `root_folder_id` tersimpan; `prompt=consent` ada di URL otorisasi dan
refresh token benar-benar diterima pada akun kedua dan ketiga; access token yang
kedaluwarsa disegarkan otomatis tanpa OAuth ulang; refresh yang dijawab
`invalid_grant` menandai akun `needs_reauth` dan mengosongkan tokennya; memutus
akun mengubah status jadi `disconnected` **tanpa menghapus barisnya**.

**TIDAK DIKERJAKAN:** ringkasan kuota gabungan, dashboard, tabel `drive_files`,
upload apa pun, sync, penyegaran kuota berkala, avatar/desain kartu akun
(cukup teks polos).

**Status:** belum

---

## Task 3 — Kuota gabungan di dashboard

**Tujuan:** dashboard menampilkan total terpakai, total kapasitas, dan sisa
gabungan dari semua akun, plus rincian per akun.

**File yang disentuh:** `app/Services/QuotaService.php`,
`app/Livewire/Dashboard.php`, `resources/views/livewire/dashboard.blade.php`,
`app/Services/Google/DriveApi.php` (penyempurnaan `about()`),
`tests/Unit/QuotaServiceTest.php`

**Selesai kalau:** `php artisan test` hijau; angka di dashboard cocok dengan yang
terlihat di Google Drive tiap akun; akun `quota_limit` `null` diperlakukan sebagai
tak terbatas dan **tidak** dihitung sebagai nol; satu akun yang tokennya rusak
menampilkan pesan error di barisnya sendiri sementara akun lain tetap tampil
normal (dashboard tidak boleh jatuh); angka lebih tua dari 5 menit disegarkan
otomatis saat dashboard dibuka.

**TIDAK DIKERJAKAN:** grafik, animasi, riwayat pemakaian kuota, penyegaran
otomatis di latar belakang, notifikasi kuota hampir penuh, upload, daftar file.

**Status:** belum

---

## Task 4 — Routing upload dan reservasi kuota (backend saja)

**Tujuan:** backend bisa memilih akun tujuan yang benar dan membuka sesi resumable,
dengan reservasi yang mencegah beberapa upload besar diarahkan ke akun yang sama.

**File yang disentuh:**
`database/migrations/*_create_drive_files_table.php`,
`database/migrations/*_create_upload_sessions_table.php`,
`app/Models/DriveFile.php`, `app/Models/UploadSession.php` (termasuk `release()`),
`app/Services/UploadRouter.php`, `app/Services/UploadOrchestrator.php`,
`app/Services/Google/DriveApi.php` (`startResumable()`, `getFile()`),
`app/Http/Controllers/UploadController.php` (baru `initiate` saja),
`routes/web.php`, `tests/Unit/UploadRouterTest.php`,
`tests/Feature/UploadInitiateTest.php`

**Selesai kalau:** `php artisan test` hijau; `POST /uploads/initiate` mengembalikan
`uuid`, `sessionUri`, dan `chunkSize`; akun terpilih adalah yang ruang kosong
efektifnya terbesar dan masih melebihi ukuran file; **tiga permintaan 5 GB
berurutan ke akun bersisa 8 GB menghasilkan satu sesi dan dua penolakan `422`,
bukan tiga sesi** (ini uji inti task ini); pesan `422` menyebut ukuran file dan
ruang kosong terbesar yang tersedia; akun `quota_limit` `null` selalu memenuhi
syarat; `session_uri` tersimpan terenkripsi dan tidak muncul di log mana pun.

**TIDAK DIKERJAKAN:** JavaScript apa pun, panel progress, endpoint `status` /
`complete` / `abort`, perintah pembersih sesi, UI upload, daftar file, retry
di sisi browser.

**Status:** belum

---

## Task 5 — Uploader browser dan panel progress

**Tujuan:** file benar-benar bisa diunggah dari browser langsung ke Google, dengan
progress yang terlihat dan pemulihan saat chunk gagal.

**File yang disentuh:** `resources/js/uploader.js`,
`resources/views/partials/upload-panel.blade.php`,
`app/Http/Controllers/UploadController.php` (`status`, `complete`, `abort`),
`app/Services/UploadOrchestrator.php` (verifikasi + simpan metadata),
`app/Console/Commands/CleanupSessionsCommand.php`, `routes/web.php`,
`resources/js/app.js`, `tests/Feature/UploadCompleteTest.php`

**Selesai kalau:** `php artisan test` hijau; file **5 GB** berhasil diunggah dan
muncul di Google Drive di dalam folder `9drive`; **penggunaan disk server tetap
nol sepanjang proses** (dipantau selama upload berlangsung); panel kanan bawah
menampilkan persen per file dan menangani beberapa upload sekaligus; membatalkan
upload menghentikannya dan melepas reservasinya; chunk yang gagal diulang 1s/4s/9s
lalu melanjutkan dari offset hasil `GET /uploads/{uuid}/status` — **bukan** dari
header `Range` yang dibaca browser; `complete` memverifikasi ulang lewat
`files.get` dan tidak mempercayai data dari browser; menutup tab di tengah upload
menyisakan sesi `uploading` yang menjadi `expired` dan reservasinya lepas setelah
`php artisan gdrive:cleanup-sessions`.

**TIDAK DIKERJAKAN:** melanjutkan upload setelah tab ditutup, drag-and-drop folder,
upload paralel antar-chunk untuk satu file, kompresi, enkripsi sisi klien,
daftar file, animasi panel.

**Status:** belum

---

## Task 6 — Daftar file gabungan

**Tujuan:** satu tabel berisi seluruh file dari semua akun, bisa dicari, difilter,
diurutkan, dan dipaginasi.

**File yang disentuh:** `app/Livewire/FileBrowser.php`,
`resources/views/livewire/file-browser.blade.php`, `routes/web.php`,
`tests/Feature/FileBrowserTest.php`

**Selesai kalau:** `php artisan test` hijau; file dari tiga akun berbeda tampil
bercampur dalam satu daftar; kolom nama, ukuran, tipe, tanggal, dan akun asal ada;
pencarian `LIKE` di kolom nama menemukan file tanpa peduli akun asalnya; filter
tipe dan urutan nama/ukuran/tanggal bekerja; paginasi bekerja; file yang
`deleted_at`-nya terisi tidak muncul; ukuran diformat lewat `Support\Bytes`,
bukan perhitungan lokal di view.

**TIDAK DIKERJAKAN:** download, rename, hapus, preview, thumbnail, aksi massal,
seleksi baris, folder virtual, drag-and-drop, tampilan grid.

**Status:** belum

---

## Task 7 — Aksi file: download, ganti nama, hapus, thumbnail

**Tujuan:** file bisa diunduh, diganti namanya, dan dihapus — dan efeknya terlihat
di Google Drive asli.

**File yang disentuh:** `app/Http/Controllers/FileActionController.php`,
`app/Services/Google/DriveApi.php` (`rename()`, `delete()`),
`app/Livewire/FileBrowser.php` (tombol aksi),
`resources/views/livewire/file-browser.blade.php`, `routes/web.php`,
`tests/Feature/FileActionTest.php`

**Selesai kalau:** `php artisan test` hijau; download membalas `302` ke Google dan
**tidak ada byte file yang melewati Laravel** (tidak ada `Storage::`, `readfile()`,
atau `->download()` di seluruh diff); ganti nama berubah di Drive dan di DB;
hapus menghapus di Drive lalu soft-delete barisnya; gambar menampilkan thumbnail
dari `thumbnail_link`, dan tipe lain — **termasuk PDF** — hanya punya tombol
"Buka di Google Drive" ke `web_view_link`; thumbnail yang tautannya sudah mati
tidak merusak tampilan tabel.

**TIDAK DIKERJAKAN:** preview PDF di aplikasi, pemutar video atau audio, viewer
teks, tong sampah dan pemulihan, memindahkan file antar akun, tautan berbagi
publik, aksi massal, konfirmasi hapus yang berlapis (satu dialog cukup).

**Status:** belum

---

## Task 8 — Sync manual Drive → MySQL

**Tujuan:** database bisa diselaraskan ulang dari Google Drive, dan bisa dibangun
dari nol kalau dihapus.

**File yang disentuh:** `app/Services/SyncService.php`,
`app/Console/Commands/SyncDriveCommand.php`,
`app/Livewire/Dashboard.php` (tombol sync + hasilnya),
`resources/views/livewire/dashboard.blade.php`,
`tests/Unit/SyncServiceTest.php`

**Selesai kalau:** `php artisan test` hijau; `php artisan migrate:fresh` lalu sync
mengembalikan seluruh file dari ketiga akun secara lengkap; menjalankan sync dua
kali berturut-turut menghasilkan keadaan **identik** (idempoten — ini uji inti
task ini); file yang dihapus langsung dari Google Drive ikut ter-soft-delete
setelah sync; paginasi `files.list` bekerja untuk isi folder lebih dari satu
halaman; satu akun yang error dicatat di barisnya dan **tidak menghentikan** sync
akun lain; kena `429` atau `403 rateLimitExceeded` memicu mundur bertingkat, bukan
gagal langsung.

**TIDAK DIKERJAKAN:** sync terjadwal otomatis, sync dua arah (MySQL → Drive),
webhook / push notification dari Drive, sync inkremental berbasis `changes.list`,
progress bar per file, sync sebagian.

**Status:** belum

---

## Setelah semua task selesai

Cocokkan dengan bagian 9 `docs/PRD.md` — "Definisi selesai untuk v1". Kalau ada
satu pernyataan yang belum benar, v1 belum selesai, dan perbaikannya jadi task
baru di file ini, bukan tambalan diam-diam di sesi terakhir.
