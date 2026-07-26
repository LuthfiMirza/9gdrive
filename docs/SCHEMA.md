# SCHEMA — 9Gdrive

**Versi:** 1.0
**Pendamping:** `docs/PRD.md`, `docs/ARCHITECTURE.md`

Empat tabel. Tidak lebih, sampai ada bukti kurang.

Ingat Prinsip 2 dari PRD: **Google Drive yang memegang kebenaran, database ini cuma cermin.** Kalau ada yang meragukan antara menyimpan atau menghitung ulang dari Drive, pilih menghitung ulang.

---

## Ringkasan relasi

```
settings              (berdiri sendiri)

drive_accounts ─┬──< drive_files
                └──< upload_sessions
```

---

## 1. `settings`

Penyimpanan konfigurasi yang harus bisa diubah lewat UI tanpa menyentuh file.

| Kolom | Tipe | Keterangan |
|---|---|---|
| `id` | bigint unsigned, PK | |
| `key` | string(100), unique | `google_client_id`, `google_client_secret` |
| `value` | text, **encrypted** | Terkunci pada `APP_KEY` |
| `created_at`, `updated_at` | timestamp | |

```php
$table->id();
$table->string('key', 100)->unique();
$table->text('value')->nullable();
$table->timestamps();
```

```php
// app/Models/Setting.php
protected $casts = ['value' => 'encrypted'];
```

Baca lewat helper berkesan-cache, jangan query langsung di banyak tempat.

---

## 2. `drive_accounts`

Satu baris untuk tiap akun Google Drive yang terhubung.

| Kolom | Tipe | Keterangan |
|---|---|---|
| `id` | bigint unsigned, PK | |
| `google_user_id` | string(100), unique | Identitas permanen dari Google. **Jangan pakai email sebagai kunci** — email bisa berganti, id tidak |
| `email` | string(255) | Untuk ditampilkan |
| `display_name` | string(255), nullable | |
| `avatar_url` | text, nullable | |
| `access_token` | text, nullable, **encrypted** | Umurnya sekitar satu jam |
| `refresh_token` | text, **encrypted** | Nyawa akun. Hilang berarti hubungkan ulang |
| `token_expires_at` | timestamp, nullable | Untuk tahu kapan harus disegarkan |
| `root_folder_id` | string(100), nullable | Id folder `9drive` di akun ini |
| `quota_limit` | bigint unsigned, **nullable** | `null` berarti tak terbatas, **bukan** nol |
| `quota_usage` | bigint unsigned, default 0 | Terpakai seluruh akun, termasuk Gmail dan Photos |
| `quota_usage_in_drive` | bigint unsigned, nullable | Terpakai khusus Drive |
| `quota_synced_at` | timestamp, nullable | Dianggap basi setelah 5 menit |
| `status` | enum, default `active` | `active`, `needs_reauth`, `error`, `disconnected` |
| `is_upload_target` | boolean, default true | Boleh dimatikan sebagai tujuan upload tanpa memutus akun |
| `last_error` | text, nullable | Pesan gagal terakhir, untuk ditampilkan di UI |
| `created_at`, `updated_at` | timestamp | |

```php
$table->id();
$table->string('google_user_id', 100)->unique();
$table->string('email');
$table->string('display_name')->nullable();
$table->text('avatar_url')->nullable();
$table->text('access_token')->nullable();
$table->text('refresh_token')->nullable();
$table->timestamp('token_expires_at')->nullable();
$table->string('root_folder_id', 100)->nullable();
$table->unsignedBigInteger('quota_limit')->nullable();
$table->unsignedBigInteger('quota_usage')->default(0);
$table->unsignedBigInteger('quota_usage_in_drive')->nullable();
$table->timestamp('quota_synced_at')->nullable();
$table->enum('status', ['active', 'needs_reauth', 'error', 'disconnected'])
      ->default('active')->index();
$table->boolean('is_upload_target')->default(true);
$table->text('last_error')->nullable();
$table->timestamps();
```

**Catatan penting soal `quota_limit` nullable.** Akun Workspace tanpa batas mengembalikan nilai limit kosong dari API. Kalau kolom ini dibuat `default 0`, routing akan menganggap akun itu penuh dan tidak pernah memilihnya. Bug ini sulit dilacak karena terlihat seperti "akunnya kok nggak kepilih".

**Memutus akun bukan berarti menghapus baris.** Ubah `status` menjadi `disconnected` dan kosongkan kedua token. Catatan filenya tetap utuh sehingga riwayatnya tidak hilang, dan menghubungkan ulang akun yang sama akan mencocokkan `google_user_id` yang sudah ada.

---

## 3. `drive_files`

Cermin dari isi folder `9drive` di semua akun.

| Kolom | Tipe | Keterangan |
|---|---|---|
| `id` | bigint unsigned, PK | |
| `drive_account_id` | FK → `drive_accounts` | |
| `drive_file_id` | string(100), unique | Id file dari Google |
| `name` | string(255), index | |
| `mime_type` | string(150), index | Dasar filter tipe |
| `size` | bigint unsigned, index | Byte. `bigint` wajib — `int` jebol di 2 GB |
| `md5_checksum` | string(32), nullable | Google tidak menyediakannya untuk semua tipe |
| `extension` | string(20), nullable | Diturunkan dari nama, mempermudah filter |
| `thumbnail_link` | text, nullable | **Cache, bukan kebenaran.** Tautannya berumur pendek |
| `web_view_link` | text, nullable | Tautan buka di Google Drive |
| `drive_created_at` | timestamp, nullable | Waktu dari Drive, bukan dari server |
| `drive_modified_at` | timestamp, nullable, index | Kolom urutan bawaan di UI |
| `last_seen_at` | timestamp, nullable | Ditandai tiap sync. Dasar deteksi file hilang |
| `deleted_at` | timestamp, nullable | Soft delete |
| `created_at`, `updated_at` | timestamp | |

```php
$table->id();
$table->foreignId('drive_account_id')->constrained()->cascadeOnDelete();
$table->string('drive_file_id', 100)->unique();
$table->string('name');
$table->string('mime_type', 150)->index();
$table->unsignedBigInteger('size')->index();
$table->string('md5_checksum', 32)->nullable();
$table->string('extension', 20)->nullable()->index();
$table->text('thumbnail_link')->nullable();
$table->text('web_view_link')->nullable();
$table->timestamp('drive_created_at')->nullable();
$table->timestamp('drive_modified_at')->nullable()->index();
$table->timestamp('last_seen_at')->nullable();
$table->softDeletes();
$table->timestamps();

$table->index(['drive_account_id', 'drive_file_id']);
$table->index('name');
```

**Soft delete dipakai untuk dua hal berbeda**, dan bedanya harus jelas di kode:
- Pengguna menghapus file → hapus di Drive, lalu soft delete barisnya.
- Sync menemukan file sudah tidak ada di Drive → soft delete barisnya saja.

Keduanya menghilang dari UI. PRD menyatakan tidak ada tong sampah, jadi tidak perlu ada tombol pemulihan — soft delete di sini murni supaya kesalahan sync bisa ditelusuri, bukan fitur untuk pengguna.

**Pencarian:** cukup `LIKE %kata%` di kolom `name`. Untuk ratusan file itu instan. Indeks fulltext baru masuk akal di puluhan ribu baris, dan projek ini tidak akan ke sana.

---

## 4. `upload_sessions`

Ada karena satu alasan konkret: **mencegah dua upload besar diarahkan ke akun yang sama padahal ruangnya cuma cukup untuk satu.** Tanpa tabel ini, melepas tiga file 5 GB sekaligus ke akun bersisa 8 GB akan menghasilkan dua kegagalan di tengah jalan.

| Kolom | Tipe | Keterangan |
|---|---|---|
| `id` | bigint unsigned, PK | |
| `uuid` | uuid, unique | Identitas yang dipegang frontend. Id numerik tidak diekspos |
| `drive_account_id` | FK → `drive_accounts` | Akun tujuan hasil routing |
| `file_name` | string(255) | |
| `file_size` | bigint unsigned | |
| `mime_type` | string(150) | |
| `session_uri` | text, **encrypted** | Bersifat kredensial. Jangan pernah masuk log |
| `bytes_reserved` | bigint unsigned | Sama dengan `file_size` selama sesi hidup, 0 setelah selesai |
| `bytes_uploaded` | bigint unsigned, default 0 | Diperbarui berkala, untuk diagnosa |
| `status` | enum, default `pending` | `pending`, `uploading`, `completed`, `failed`, `aborted`, `expired` |
| `drive_file_id` | string(100), nullable | Diisi saat selesai |
| `expires_at` | timestamp | `created_at` + 7 hari, mengikuti masa berlaku sesi Google |
| `last_error` | text, nullable | |
| `created_at`, `updated_at` | timestamp | |

```php
$table->id();
$table->uuid('uuid')->unique();
$table->foreignId('drive_account_id')->constrained()->cascadeOnDelete();
$table->string('file_name');
$table->unsignedBigInteger('file_size');
$table->string('mime_type', 150);
$table->text('session_uri')->nullable();
$table->unsignedBigInteger('bytes_reserved')->default(0);
$table->unsignedBigInteger('bytes_uploaded')->default(0);
$table->enum('status', ['pending','uploading','completed','failed','aborted','expired'])
      ->default('pending')->index();
$table->string('drive_file_id', 100)->nullable();
$table->timestamp('expires_at')->nullable()->index();
$table->text('last_error')->nullable();
$table->timestamps();

$table->index(['drive_account_id', 'status']);
```

### Rumus ruang kosong efektif

Inilah alasan seluruh tabel ini ada:

```sql
ruang_kosong_efektif = quota_limit
                     - quota_usage
                     - COALESCE(SUM(bytes_reserved WHERE status IN ('pending','uploading')), 0)
```

Untuk akun dengan `quota_limit` bernilai `null`, ruang kosong dianggap tak terbatas dan akun itu selalu memenuhi syarat.

`UploadRouter` memilih akun dengan `ruang_kosong_efektif` terbesar di antara yang nilainya masih melebihi ukuran file, dengan syarat `status = 'active'` dan `is_upload_target = true`.

### Melepas reservasi

`bytes_reserved` dikembalikan ke 0 pada empat keadaan: sesi selesai, gagal, dibatalkan, atau kedaluwarsa. Kalau ada satu jalur saja yang lupa melepasnya, kuota akan terlihat penuh padahal kosong — dan ini termasuk bug yang paling membingungkan untuk dilacak. Sediakan satu metode `release()` di model dan panggil dari semua jalur, jangan tulis `bytes_reserved = 0` tersebar di banyak tempat.

Perintah `php artisan gdrive:cleanup-sessions` menandai sesi yang sudah lewat `expires_at` menjadi `expired` sekaligus melepas reservasinya.

---

## Urutan migration

```
0001_create_settings_table
0002_create_drive_accounts_table
0003_create_drive_files_table
0004_create_upload_sessions_table
```

Tabel bawaan Laravel (`users`, `sessions`, `cache`) tetap ada. `users` hanya berisi satu baris admin hasil seed.

---

## Aturan integritas

1. `drive_file_id` unik di seluruh tabel, bukan per akun. Id Drive sudah unik secara global.
2. Ukuran file selalu `bigint unsigned`. Tidak ada pengecualian — projek ini memang dirancang untuk file GB-an.
3. Waktu asal Drive disimpan di kolom `drive_*_at` yang terpisah dari `created_at`/`updated_at` milik aplikasi. Jangan dicampur.
4. Semua token dan `session_uri` memakai cast `encrypted`. Tidak boleh ada kredensial dalam bentuk teks polos di database.
5. Kuota disimpan dalam byte mentah. Pemformatan ke KB/MB/GB hanya terjadi di lapisan tampilan lewat `Support\Bytes`, satu tempat saja.
