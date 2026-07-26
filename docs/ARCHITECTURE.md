# ARCHITECTURE — 9Gdrive

**Versi:** 1.0
**Pendamping:** `docs/PRD.md`, `docs/SCHEMA.md`

---

## 1. Gambaran umum

Server aplikasi berperan sebagai *control plane*, bukan *data plane*. Ia memutuskan, mencatat, dan mengarahkan — tapi tidak pernah menyentuh isi file.

```
┌──────────┐   1. "mau upload video.mkv, 5 GB"    ┌──────────────┐
│          │ ───────────────────────────────────► │              │
│          │                                      │   9Gdrive    │
│          │   4. session URI + upload id         │   (Laravel)  │
│ Browser  │ ◄─────────────────────────────────── │              │
│          │                                      └──────┬───────┘
│          │                                             │ 2. cek kuota
│          │                                             │ 3. minta session
│          │   5. PUT chunk demi chunk (5 GB)            ▼
│          │ ═══════════════════════════════════► ┌──────────────┐
│          │                                      │ Google Drive │
│          │   6. "selesai, fileId=abc"           │  API + CDN   │
│          │ ──────────────────────────► 9Gdrive  └──────────────┘
└──────────┘        7. verifikasi + simpan metadata ke MySQL
```

Garis tebal (`═══`) adalah satu-satunya jalur yang membawa byte file, dan jalur itu tidak melewati server. Garis tipis semuanya request JSON berukuran kecil.

---

## 2. Stack

| Lapisan | Pilihan | Catatan |
|---|---|---|
| Backend | Laravel 12, PHP 8.4 | Sama seperti KeySaku, tidak ada kurva belajar baru |
| Database | MySQL 8 | Hanya metadata, ukurannya kecil |
| UI | Blade + Livewire 3 + Tailwind + Alpine | Livewire untuk tabel, form, dan dashboard |
| Uploader | JavaScript murni (`resources/js/uploader.js`) | Livewire tidak dilibatkan sama sekali di jalur upload |
| Google API | `google/apiclient` | Dipakai untuk metadata dan sesi, bukan untuk transfer file |
| Build | Vite | Bawaan Laravel |

**Kenapa uploader ditulis JS murni, bukan Livewire:** Livewire mengirim file lewat request ke server. Itu persis yang tidak boleh terjadi di sini. Uploader harus bicara langsung ke Google, jadi ia hidup di luar siklus Livewire dan hanya melapor ke backend lewat dua panggilan kecil di awal dan akhir.

---

## 3. Struktur folder

```
9gdrive/
├── app/
│   ├── Console/Commands/
│   │   └── SyncDriveCommand.php          # php artisan gdrive:sync
│   ├── Http/Controllers/
│   │   ├── LoginController.php
│   │   ├── DriveAccountController.php    # OAuth connect, callback, disconnect
│   │   ├── UploadController.php          # initiate, status, complete, abort
│   │   └── FileActionController.php      # download redirect, rename, delete
│   ├── Livewire/
│   │   ├── Dashboard.php                 # ringkasan kuota
│   │   ├── AccountManager.php            # daftar akun Drive
│   │   ├── FileBrowser.php               # tabel file + cari + filter
│   │   └── SettingsManager.php           # kredensial OAuth
│   ├── Models/
│   │   ├── DriveAccount.php
│   │   ├── DriveFile.php
│   │   ├── UploadSession.php
│   │   └── Setting.php
│   ├── Services/
│   │   ├── Google/
│   │   │   ├── GoogleClientFactory.php   # rakit client dari Setting + akun
│   │   │   ├── DriveApi.php              # pembungkus tipis panggilan Drive
│   │   │   └── TokenManager.php          # refresh token + tandai gagal
│   │   ├── QuotaService.php              # baca & segarkan kuota
│   │   ├── UploadRouter.php              # pilih akun tujuan
│   │   ├── UploadOrchestrator.php        # buka & tutup sesi upload
│   │   └── SyncService.php               # Drive → MySQL
│   └── Support/
│       └── Bytes.php                     # format ukuran, satu sumber
├── config/gdrive.php                     # chunk size, scope, nama folder root
├── database/migrations/
├── docs/
│   ├── PRD.md
│   ├── ARCHITECTURE.md
│   ├── SCHEMA.md
│   └── EXECUTION-PLAN.md
├── resources/js/uploader.js
├── routes/web.php
└── CLAUDE.md
```

**Aturan:** logika Google API hanya boleh ada di `app/Services/Google/`. Controller dan komponen Livewire tidak boleh memanggil `Google\Client` secara langsung. Kalau nanti v2 menambah S3, hanya folder itu yang perlu diperluas.

---

## 4. Tanggung jawab tiap service

| Service | Tugasnya | Tidak boleh |
|---|---|---|
| `GoogleClientFactory` | Merakit `Google\Client` berbekal kredensial dari tabel `settings` dan token dari satu akun | Menyimpan state |
| `TokenManager` | Menyegarkan access token yang kedaluwarsa, menyimpan hasilnya, menandai akun yang tokennya ditolak | Melempar exception mentah ke UI |
| `DriveApi` | Pembungkus tipis: `about()`, `listFiles()`, `getFile()`, `rename()`, `delete()`, `createFolder()`, `startResumable()`, `queryUploadStatus()` | Memuat isi file ke memori |
| `QuotaService` | Membaca kuota per akun, menyegarkannya, menghitung total gabungan | Menebak angka saat API gagal |
| `UploadRouter` | Memilih satu akun yang muat menampung ukuran tertentu | Memecah file |
| `UploadOrchestrator` | Membuka sesi resumable, mencatatnya, memverifikasi dan menyimpan metadata saat selesai | Menerima byte file |
| `SyncService` | Menyelaraskan isi folder `9drive` semua akun ke MySQL | Menulis apa pun ke Drive |

---

## 5. Alur kritis

### 5.1 Menghubungkan akun Drive

```
GET  /accounts/connect   → redirect ke consent Google (access_type=offline, prompt=consent)
GET  /accounts/callback  → tukar code jadi token
                         → ambil identitas akun (email, id unik)
                         → cari/buat folder "9drive" di root, simpan folder id
                         → ambil kuota awal
                         → simpan baris drive_accounts
```

`prompt=consent` wajib dipasang. Tanpa itu, Google tidak selalu mengirim refresh token pada otorisasi kedua dan seterusnya, dan akun akan tersambung tapi mati begitu access token habis satu jam kemudian.

**Scope yang diminta:** `drive.file` sebagai dasar. Scope ini hanya memberi akses ke file yang dibuat aplikasi ini sendiri — Drive pribadi pengguna tetap tak tersentuh, dan itu memang yang diinginkan. Kalau ternyata pembacaan kuota memerlukan scope tambahan, tambahkan `drive.metadata.readonly` dan tidak lebih dari itu.

### 5.2 Upload — alur inti

**Langkah 1 — browser meminta izin**

```
POST /uploads/initiate  { name, size, mimeType }
```

Backend menjalankan `UploadRouter`:

1. Segarkan kuota semua akun aktif (paralel, dengan batas waktu).
2. Hitung ruang kosong efektif tiap akun: `limit − usage − byte yang sedang direservasi`.
3. Pilih akun dengan ruang kosong efektif terbesar yang nilainya masih lebih besar dari `size`.
4. Kalau tidak ada yang muat, kembalikan `422` dengan pesan jelas. Jangan buat sesi.

**Reservasi itu bukan detail sepele.** Kalau kamu melepas tiga file 5GB sekaligus ke akun yang sisanya 8GB, ketiganya akan diarahkan ke akun yang sama dan dua di antaranya mati di tengah jalan. Itu sebabnya tabel `upload_sessions` menyimpan `bytes_reserved`, dan reservasi itu ikut dikurangkan saat menghitung ruang kosong.

Setelah akun terpilih, backend meminta sesi resumable ke Google dan menyimpan URI-nya. <cite index="11-1">Sesi resumable ini kedaluwarsa setelah satu minggu.</cite> Yang dikembalikan ke browser: `uploadId` internal, `sessionUri`, dan `chunkSize`.

**Langkah 2 — browser mengirim isi file**

Potongan dikirim berurutan dengan `PUT` ke `sessionUri`:

```
PUT <sessionUri>
Content-Range: bytes 0-16777215/5368709120
<isi potongan>
```

Ukuran potongan: **16 MiB** (16.777.216 byte). Harus kelipatan 256 KiB — ini syarat protokolnya, bukan preferensi. Potongan terakhir boleh lebih kecil.

Respons `308` berarti "lanjut", `200`/`201` berarti seluruh file diterima.

**Langkah 3 — saat potongan gagal**

Di sinilah ada jebakan CORS yang perlu diketahui sejak awal: <cite index="14-1">ada pembatasan akses ke header respons ketika memakai Fetch API lintas origin.</cite> Artinya browser mungkin tidak bisa membaca header `Range` yang memberitahu sampai byte ke berapa Google sudah menerima — padahal itu yang dibutuhkan untuk melanjutkan.

Solusinya: jangan andalkan browser untuk itu. Sediakan endpoint

```
GET /uploads/{uploadId}/status
```

Backend yang melakukan query status ke Google (PUT kosong dengan `Content-Range: bytes */total`), membaca header `Range`, lalu mengembalikan offsetnya sebagai JSON. Dari sisi server tidak ada CORS, jadi header selalu terbaca. Browser tinggal melanjutkan dari offset itu.

Kebijakan percobaan ulang: potongan yang gagal diulang sampai 3 kali dengan jeda 1, 4, dan 9 detik. Setelah itu tanya status ke backend dan lanjutkan dari offset sebenarnya. Kalau tetap gagal, tandai sesi `failed` dan lepaskan reservasinya.

**Langkah 4 — penutup**

```
POST /uploads/{uploadId}/complete  { driveFileId }
```

Backend **tidak mempercayai data dari browser**. Ia memanggil `files.get` ke Drive memakai akun yang bersangkutan untuk mengambil nama, ukuran, mime type, checksum, dan waktu asli, baru menyimpannya. Sesi ditandai `completed`, reservasi dilepas, kuota akun disegarkan.

Kalau tab ditutup di tengah jalan, sesi menggantung di status `uploading`. Sebuah perintah pembersih menandainya `expired` setelah lewat masa berlaku dan melepaskan reservasinya. Tidak ada file setengah jadi yang muncul di Drive, karena Google baru membuat file setelah seluruh potongan diterima.

### 5.3 Download

Backend memanggil Drive untuk mendapatkan tautan unduhan, lalu membalas `302` ke tautan itu. Byte mengalir dari Google ke browser. Jangan pernah memakai `Storage::download()` atau membaca isi file ke respons Laravel.

### 5.4 Sync manual

Untuk tiap akun aktif: telusuri isi folder `9drive` dengan paginasi (`files.list`, `q="'{rootFolderId}' in parents and trashed=false"`), lalu untuk tiap file lakukan *upsert* berdasarkan `drive_file_id` dan tandai `last_seen_at`. Setelah semua halaman selesai, file di akun itu yang `last_seen_at`-nya lebih lama dari waktu mulai sync dianggap hilang di Drive dan di-*soft delete*.

Sync bersifat *idempotent*: menjalankannya dua kali berturut-turut harus menghasilkan keadaan yang sama persis.

### 5.5 Menyegarkan kuota

`about.get` dengan `fields=storageQuota` per akun. Hasilnya disimpan beserta `quota_synced_at`. Angka dianggap basi setelah 5 menit dan disegarkan otomatis sebelum keputusan routing — kuota Drive bisa berubah gara-gara email masuk atau foto tersimpan otomatis, di luar kendali aplikasi ini.

Akun berkuota tak terbatas mengembalikan nilai limit kosong. Perlakukan sebagai "muat apa saja", jangan sebagai nol.

---

## 6. Penanganan kegagalan

| Kejadian | Perlakuan |
|---|---|
| `401` saat panggil API | Refresh access token sekali, ulangi. Kalau tetap gagal, akun ditandai `needs_reauth` |
| `invalid_grant` saat refresh | Refresh token mati. Akun ditandai `needs_reauth`, tokennya dikosongkan, UI meminta hubungkan ulang |
| `403 rateLimitExceeded` / `429` | Mundur bertingkat dengan variasi acak: 1s, 2s, 4s, 8s, 16s, maksimal 5 percobaan |
| `5xx` dari Google | Diperlakukan sama seperti rate limit |
| Satu akun bermasalah saat sync/kuota | Catat errornya di baris akun itu, lanjutkan akun lain. Satu akun rusak tidak boleh menjatuhkan dashboard |
| Tidak ada akun yang muat | `422` dengan pesan yang menyebut ukuran file dan ruang kosong terbesar yang tersedia |

Semua panggilan Google melewati satu pembungkus percobaan-ulang di `DriveApi`. Jangan tulis logika mundur-bertingkat berulang kali di tiap pemanggil.

---

## 7. Keamanan

- **Token** disimpan di kolom bertipe `encrypted` bawaan Laravel, terkunci pada `APP_KEY`. Kehilangan `APP_KEY` berarti semua akun harus dihubungkan ulang — bukan bencana, tapi catat di README.
- **Kredensial OAuth aplikasi** (client id & secret) disimpan terenkripsi di tabel `settings`, bisa diubah lewat halaman Pengaturan tanpa menyentuh file.
- **Session URI bersifat seperti kredensial.** <cite index="12-1">URI sesi resumable berfungsi sebagai token otentikasi — permintaan yang memakainya tidak perlu ditandatangani lagi.</cite> Simpan terenkripsi, jangan pernah dicatat ke log, dan hanya kirim ke browser pemilik sesi yang sudah login.
- **Ikat server ke `127.0.0.1`.** Aplikasi ini tidak dirancang menghadap internet. Kalau nanti perlu diakses dari luar, lewat terowongan, bukan dengan membuka port.
- Satu kredensial admin dari `.env`, di-*hash*, tanpa halaman pendaftaran.

---

## 8. Jebakan yang wajib diketahui sebelum menulis kode

Dua hal ini bukan detail implementasi. Keduanya bisa membatalkan rencana kalau baru ketahuan di tengah jalan.

### 8.1 Refresh token mati tiap 7 hari kalau status OAuth masih "Testing"

Ini yang paling berbahaya, karena gejalanya baru muncul seminggu setelah semuanya terasa berhasil. <cite index="26-1">Proyek dengan status publikasi "Testing" dibatasi maksimal 100 test user, dan otorisasi oleh test user kedaluwarsa tujuh hari sejak persetujuan diberikan.</cite> Semua akunmu akan minta dihubungkan ulang setiap minggu, selamanya.

**Yang harus dilakukan:** ubah status OAuth consent screen menjadi **"In production"**. <cite index="24-1">Setelah dipublikasikan, masa berlaku refresh token menjadi tidak terbatas.</cite> Verifikasi Google tidak wajib untuk kasus ini — <cite index="21-1">aplikasi untuk pemakaian pribadi dengan kurang dari 100 pengguna tidak diwajibkan menjalani verifikasi; pengguna cukup melewati layar peringatan "aplikasi belum terverifikasi" saat masuk.</cite>

Penyebab lain refresh token dicabut, supaya tidak salah menuduh: <cite index="25-1">tidak dipakai selama enam bulan, dicabut sendiri oleh pengguna, atau jumlah token hidup per pengguna melewati batas.</cite>

### 8.2 Header respons lintas origin

Sudah dijelaskan di 5.3 langkah 3. Rencana cadangannya sudah ada di arsitektur ini (endpoint status di sisi server), jadi ini bukan penghalang — tapi jangan sampai Claude Code menulis pemulihan upload yang mengandalkan pembacaan header `Range` dari browser.

### Spike wajib sebelum Task 1

Sebelum menulis baris kode aplikasi apa pun, buktikan tiga hal ini dengan skrip sekali pakai:

1. OAuth berjalan, refresh token diterima, dan statusnya sudah "In production".
2. `about.get` mengembalikan `storageQuota` dengan scope yang dipilih.
3. Sebuah file 100 MB berhasil diunggah dari halaman HTML polos langsung ke sesi resumable, dengan potongan 16 MiB, tanpa melewati server.

Kalau nomor 3 gagal karena CORS, seluruh rencana upload perlu ditinjau ulang — dan jauh lebih murah mengetahuinya sekarang daripada di Task 5. Skrip spike ini dibuang setelah terbukti; ia bukan bagian dari aplikasi.

---

## 9. Yang sengaja tidak dipakai

| Tidak dipakai | Alasan |
|---|---|
| Queue dan worker | Tidak ada pekerjaan panjang di sisi server. Upload dikerjakan browser, sync cukup sinkron |
| Broadcasting / WebSocket | Progress upload sudah diketahui browser sendiri |
| Laravel Filesystem (`Storage`) | Memakainya berarti byte lewat server. Melanggar Prinsip 1 |
| Livewire file upload | Alasan sama |
| Redis / cache eksternal | Skala satu pengguna. `database` atau `file` cukup |
| Repository pattern, DTO berlapis | Empat model dan tujuh service tidak butuh lapisan tambahan |
