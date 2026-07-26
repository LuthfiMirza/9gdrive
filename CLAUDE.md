# CLAUDE.md — 9Gdrive

Storage gateway self-hosted satu pengguna. Menggabungkan beberapa akun Google Drive
jadi satu dashboard virtual. **Byte file tidak pernah lewat server.**

Baca dulu sebelum menulis kode: `docs/PRD.md`, `docs/ARCHITECTURE.md`, `docs/SCHEMA.md`.
Apa yang dikerjakan berikutnya HANYA ditentukan oleh `docs/EXECUTION-PLAN.md`.

---

## Empat prinsip — mengalahkan permintaan fitur apa pun

1. **Byte file tidak lewat server.** Upload dan download langsung browser ↔ Google.
   Server cuma request JSON kecil. Ini alasan projek ini ada.
2. **MySQL cermin, Drive kebenaran.** Kalau beda, Drive menang. DB harus bisa
   dibangun ulang dari nol lewat sync.
3. **Satu file utuh di satu akun.** Tidak ada pemecahan file antar akun.
4. **Gagal dengan jelas.** Tidak muat = tolak di awal, jangan mati di tengah jalan.

Kalau sebuah permintaan melanggar salah satunya, **berhenti dan tanya** — jangan
kerjakan lalu minta maaf.

---

## Perintah

```bash
php artisan serve --host=127.0.0.1 --port=8000   # jangan bind 0.0.0.0
npm run dev                                       # Vite, terminal terpisah
php artisan test                                  # Pest — wajib hijau sebelum commit
php artisan test --filter=UploadRouterTest        # satu test
./vendor/bin/pint                                 # format, wajib sebelum commit
php artisan migrate:fresh --seed                  # reset DB lokal
php artisan gdrive:sync                           # sync Drive → MySQL
php artisan gdrive:cleanup-sessions               # lepas reservasi sesi kedaluwarsa
```

DB lokal: MariaDB XAMPP di `127.0.0.1:3306`, socket `/Applications/XAMPP/xamppfiles/var/mysql/mysql.sock`.

---

## Stack terkunci

| | |
|---|---|
| Laravel 13 · PHP 8.5 | Laravel 12 di ARCHITECTURE.md sudah usang, pakai 13 |
| MariaDB 10.4 (XAMPP) | EOL, hanya untuk lokal. Hindari fitur MySQL 8-only (CTE window, JSON_TABLE) |
| Blade + Livewire 3 + Alpine + Tailwind | |
| Uploader: JS murni `resources/js/uploader.js` | **Livewire tidak boleh menyentuh jalur upload** |
| Pest | |

Jangan tambah paket tanpa alasan yang ditulis di EXECUTION-PLAN. Tidak ada Redis,
queue, broadcasting, repository pattern, atau DTO berlapis.

---

## Konvensi kode

- Logika Google API **hanya** di `app/Services/Google/`. Controller dan komponen
  Livewire tidak boleh menyentuh `Google\Client` langsung.
- Semua panggilan Google lewat satu pembungkus retry di `DriveApi`. Jangan tulis
  backoff berulang di tiap pemanggil.
- Ukuran file selalu `unsignedBigInteger`. Tidak ada pengecualian.
- Byte disimpan mentah. Format ke KB/MB/GB hanya di `Support\Bytes`.
- Token dan `session_uri` wajib cast `encrypted`. Tidak boleh ada kredensial teks
  polos di DB, dan **tidak boleh masuk log** — termasuk `Log::debug`.
- Waktu dari Drive di kolom `drive_*_at`, terpisah dari `created_at`/`updated_at`.
- `quota_limit` `null` = tak terbatas, **bukan nol**.
- Lepas reservasi hanya lewat `UploadSession::release()`. Jangan tulis
  `bytes_reserved = 0` tersebar.
- Bahasa Indonesia untuk teks yang dilihat pengguna; Inggris untuk nama kode.
- Komentar seperlunya. Jangan komentari kode yang sudah jelas.

---

## Test

- Test Google API **selalu** pakai `Http::fake()`. Tidak ada test yang memanggil
  Google beneran — CI tidak punya kredensial dan kuotanya terbatas.
- Yang wajib punya test unit: `UploadRouter` (routing + reservasi), `Bytes`,
  `TokenManager` (refresh + `invalid_grant`), `SyncService` (idempotensi).
- Yang cukup feature test: rute terlindungi auth, endpoint upload menolak file
  yang tidak muat dengan 422.
- UI tidak perlu di-test di v1.

---

## Commit

- Atomic: satu task = satu atau beberapa commit yang berhubungan. Jangan campur task.
- Format: `feat(upload): ...`, `fix(sync): ...`, `chore: ...`, `test: ...`, `docs: ...`
- Sebelum commit: `./vendor/bin/pint` lalu `php artisan test` hijau.
- **Jangan commit** `.env`, kredensial OAuth, file spike, atau `CLAUDE.local.md`.
- Setelah task selesai: ubah `**Status:**` task itu di `docs/EXECUTION-PLAN.md`
  jadi `selesai`, masuk ke commit yang sama.

---

## Jebakan — sudah memakan waktu orang, jangan diulang

1. **OAuth consent screen wajib "In production".** Kalau masih "Testing", Google
   mencabut refresh token tiap 7 hari dan semua akun minta dihubungkan ulang tiap
   minggu. Gejalanya baru muncul seminggu setelah semuanya terasa berhasil, dan
   kelihatan seperti bug di kode. Verifikasi Google tidak wajib untuk pemakaian
   pribadi <100 pengguna.
2. **`prompt=consent` wajib di URL otorisasi.** Tanpa itu Google tidak selalu
   mengirim refresh token pada otorisasi kedua dan seterusnya. Akun tersambung,
   lalu mati satu jam kemudian.
3. **Jangan andalkan browser membaca header `Range`.** Terhalang CORS lintas origin.
   Pemulihan upload harus lewat `GET /uploads/{uuid}/status` di sisi server.
4. **Chunk wajib kelipatan 256 KiB.** Dipakai 16 MiB (16.777.216). Syarat protokol,
   bukan preferensi. Hanya chunk terakhir boleh lebih kecil.
5. **Reservasi kuota bukan opsional.** Tanpa `bytes_reserved`, tiga file 5 GB
   sekaligus ke akun bersisa 8 GB akan diarahkan ke akun yang sama dan dua gagal.
6. **Jangan pakai `Storage::`, `readfile()`, `->download()`, atau Livewire upload
   untuk isi file.** Semuanya melanggar Prinsip 1.
7. **Download = `302` ke Google.** Mekanisme terkunci: redirect ke
   `files/{id}?alt=media&access_token=…`. Jangan stream lewat Laravel.
8. **Satu akun rusak tidak boleh menjatuhkan dashboard.** Catat error di baris
   akun itu, lanjutkan akun lain.
9. **Segarkan kuota sebelum routing.** Angka >5 menit dianggap basi — kuota Drive
   bisa berubah karena Gmail atau Photos di luar kendali aplikasi.

---

## Aturan main dengan EXECUTION-PLAN

- `docs/EXECUTION-PLAN.md` adalah satu-satunya sumber kebenaran soal apa yang
  dikerjakan berikutnya. **Kalau tidak ada di situ, tidak dikerjakan.**
- Patuhi bagian `TIDAK DIKERJAKAN` tiap task secara harfiah. Melihat peluang
  memperbaiki sesuatu di luar task bukan izin untuk mengerjakannya.
- Satu task satu sesi. Jangan mulai task berikutnya di sesi yang sama.
- Kalau muncul keputusan arsitektur baru di tengah task (butuh tabel baru, paket
  baru, atau melanggar prinsip) — **berhenti, jangan putuskan sendiri.** Laporkan
  ke pengguna supaya EXECUTION-PLAN diperbarui lebih dulu.
