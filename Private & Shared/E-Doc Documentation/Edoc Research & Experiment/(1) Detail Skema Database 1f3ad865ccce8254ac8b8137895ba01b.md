# (1) Detail Skema Database

Owner: fuadnur12
Tags: ERD, database, detail skema database, json

# A. ERD

```mermaid
erDiagram

    USERS {
        bigint id PK
        string name
        string username
        string password
        enum role
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
        int soft_delete
    }

    HOSPITALS {
        bigint id PK
        string hospital_code
        string hospital_name
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
        int soft_delete
    }

    DOCUMENTS {
        bigint id PK
        string document_code
        string document_name
        string repository_path
        enum template_status
        boolean overwrite_status
        bigint created_by FK
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
        int soft_delete
    }

    DOCUMENT_HOSPITALS {
        bigint id PK
        bigint document_id FK
        bigint hospital_id FK
        enum sync_status
        timestamp last_sync_at
    }

    SYNC_LOGS {
        bigint id PK
        bigint document_id FK
        bigint hospital_id FK
        enum sync_type
        enum status
        text message
        timestamp created_at
    }

    DOCUMENT_PUBLISH_LOGS {
        bigint id PK
        bigint document_id FK
        string commit_hash
        string branch
        bigint published_by FK
        timestamp published_at
    }

    USERS ||--o{ DOCUMENTS : creates
    USERS ||--o{ DOCUMENT_PUBLISH_LOGS : publishes

    DOCUMENTS ||--o{ DOCUMENT_HOSPITALS : assigned_to
    HOSPITALS ||--o{ DOCUMENT_HOSPITALS : uses

    DOCUMENTS ||--o{ SYNC_LOGS : sync_history
    HOSPITALS ||--o{ SYNC_LOGS : syncs

    DOCUMENTS ||--o{ DOCUMENT_PUBLISH_LOGS : published
```

---

# B. DETAIL TABEL

## 1. USERS

Fungsi : Menyimpan seluruh pengguna yang dapat mengakses eDoc Management System

Sedikit gambaran :
Jadi ada UI untuk menambahkan user, dan yang tambahkan itu hanya superadmin. 

Require : 
ini perlu  UI untuk tambah data, edit, dan hapus data untuk role SUPER_ADMIN saja

Relasi :

- Tabel DOCUMENTS  → 1 to many
- Tabel DOCUMENT_PUBLISH_LOGS  → 1 to Many

### Struktur

| Field | Type | Keterangan |
| --- | --- | --- |
| id | bigint PK | Primary Key |
| name | varchar | Nama pengguna |
| username | varchar unique | Akun login |
| password | varchar | Password hasil hashing |
| role | enum | Hak akses user |
| created_at | timestamp | Waktu dibuat |
| updated_at | timestamp | Waktu diperbarui |
| soft_delete | int | Keterangan hapus (0 → kehapus | 1 → tidak hapus) |

### Role Option

- SUPER_ADMIN → Memiliki akses penuh ke seluruh fitur
- DEVELOPER → Mengelola dokumen, publish, dan sinkronisasi
- VIEWER → Hanya dapat melihat data

Contoh:

| id | name | username | password | role | created_at | updated_at | soft_delete |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | admin | admin | xxxxxxxxxxxx | SUPER_ADMIN | 2026-07-06T09:00:00Z | 2026-07-06T09:00:00Z | 1 |
| 2 | Certa | Caca123 | xxxxxxxxxxxx | DEVELOPER | 2026-07-06T09:00:00Z | 2026-07-06T09:00:00Z | 1 |
| 3 | Klaz | KLaz123 | xxxxxxxxxxxx | DEVELOPER | 2026-07-06T09:00:00Z | 2026-07-06T09:00:00Z | 1 |

---

## 2. HOSPITALS

Fungsi : Master data seluruh rumah sakit yang menggunakan eDoc dengan ketentuan satu rumah sakit hanya ada satu kali

Sedikit Gambaran :
kode rumah sakit nya di tambahin manual dari admin

Require : 
ini perlu  UI untuk tambah data, edit, dan hapus data untuk role SUPER_ADMIN dan DEVELOPER

Relasi :

- Tabel DOCUMENTS  → many to many  (via DOCUMENT_HOSPITALS)
- Tabel SYNC_LOGS   → 1 to Many

### Struktur

| Field | Type | Keterangan |
| --- | --- | --- |
| id | bigint PK | Primary Key |
| hospital_code | varchar unique | Kode RS |
| hospital_name | varchar | Nama RS |
| created_at | timestamp | Waktu Dibuat |
| updated_at | timestamp | Waktu Diubah |
| soft_delete | int | Keterangan hapus (0 → kehapus | 1 → tidak hapus) |

### Contoh

| id | hospital_code | hospital_name | created_at | updated_at | soft_delete |
| --- | --- | --- | --- | --- | --- |
| 1 | RS53 | RSUD Bantul | 2026-07-06T09:00:00Z | 2026-07-06T09:00:00Z | 1 |
| 2 | RS25 | RSUD Sleman | 2026-07-06T09:00:00Z | 2026-07-06T09:00:00Z | 1 |
| 3 | RS09 | RS Jeumpa | 2026-07-06T09:00:00Z | 2026-07-06T09:00:00Z | 1 |

---

## 3. DOCUMENTS

Fungsi : Semua metadata dokumen berada di sini dan BUKAN SOURCE CODE.

Sedikit Gambaran :
Dokumen di buat manual oleh programmer, dan otomatis kebuat di EMR Template Repository, kemudian template_status nya tuh masih DRAFT, kemudian ada button yang bisa di klik oleh developer untuk menandakan bahwa dokumen itu telah di kerjakan dan template_status berubah menjadi IN_PROGRESS, setelah dokumen tersebut di merge ke main branch dari EMR Template Repository,  maka otomatis keubah template_status nya menjadi PUBLISHED dan updated_at nya ke update.

Untuk overwrite_status, ini sebagai penanda jika ada case dokumen dengan kode tersebut udah ada, dan isi nya mau di timpa, bisa di ganti jadi true, biar ketika sync di edoc nya, dokumen dengan code tersebut ke timpa

Require : 
ini sudah pasti harus ada UI untuk tambah data, edit, dan hapus data untuk role SUPER_ADMIN dan DEVELOPER. Dan untuk role VIEWER bisa liat saja

Relasi :

- Tabel HOSPITAL → many to many  (via DOCUMENT_HOSPITALS)
- Tabel USERS → many to 1

### Struktur

| Field | Type | Keterangan |
| --- | --- | --- |
| id | bigint PK | Primary Key |
| document_code | varchar unique | Kode unik dokumen |
| document_name | varchar | Nama dokumen |
| repository_path | varchar | Lokasi folder pada repository |
| template_status | enum | Status template |
| overwrite_status | boolean | Replace otomatis saat sync |
| created_by | FK users | User pembuat |
| created_at | timestamp | Registrasi pertama |
| updated_at | timestamp | Publish terakhir |
| soft_delete | int | Keterangan hapus (0 → kehapus | 1 → tidak hapus) |

### Template Status Option

- DRAFT → Baru dibuat
- IN_PROGRESS → Sedang dikembangkan
- PUBLISHED → Siap digunakan dan dapat disync

### Contoh

| id | document_code | document_name | template_status | repository_path | template_status | overwrite_status | created_by | created_at | updated_at | soft_delete |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | SOAP_NOTE | SOAP Note | PUBLISHED | /template/SOAP_NOTE | PUBLISHED  | false | 2026-07-06T09:00:00Z | 2026-07-06T09:00:00Z | 2026-07-06T09:00:00Z | 1 |
| 2 | CPPT_IGD | CPPT IGD | IN_PROGRESS | /template/CPPT_IGD | IN_PROGRESS  | false | 2026-07-06T09:00:00Z | 2026-07-06T09:00:00Z | 2026-07-06T09:00:00Z | 1 |

---

## 4. DOCUMENT_HOSPITALS

Fungsi : Ini merupakan tabel relasi untuk tabel DOCUMENTS dan HOSPITALS

Sedikit Gambaran :

jadi pas mau buat dokumen, kan bisa di plotting RS nya by code dan nama RS, nah disini relasi nya. Ketika sudah pilih rumah sakit nya apa saja pas buat dokumen, di insert ke tabel ini dengan Sync Status PENDING, ketika DOCUMENTS template_status nya udah PUBLISHED, maka sync_status jadi OUTDATED, dan ketika di edoc sudah sinkronisasi maka sync_status jadi UP_TO_DATE

last_sync_at setelah baru buat (PENDING) otomatis “” dulu last_sync_at, saat OUTDATED, bisa “” jika sama skali belum pernah sync atau bisa ada timestamp nya

### Struktur

| Field | Type | Keterangan |
| --- | --- | --- |
| id | bigint PK | Primary Key |
| document_id | FK documents | Dokumen |
| hospital_id | FK hospitals | Rumah sakit |
| sync_status | enum | Status sinkronisasi |
| last_sync_at | timestamp | Waktu terakhir sync (bisa null) |

### Sync Status Option

- PENDING → Belum pernah sync
- OUTDATED → Ada update baru
- UP_TO_DATE → Sudah menggunakan template terbaru

### Contoh

| id | document_id | hospital_id | sync_status | last_sync_at |
| --- | --- | --- | --- | --- |
| 1 | 1  | 1 | UP_TO_DATE | 2026-07-06T09:00:00Z |
| 2 | 1 | 2 | OUTDATED | 2026-07-06T09:00:00Z |
| 3 | 1 | 3 | PENDING | “” |

---

## 5. SYNC_LOGS

Fungsi : semua proses sinkronisasi harus dapat diaudi

Sedikit Gambaran :

ini sebagai informasi saja saat proses sinkronisasi nya. sync_type otomatis CREATE jika baru pertama kali sinkronisasi, dan UPDATE jika dokumen itu revisi atau di update. Harus nya si ini auto ya

Require : ada UI untuk lihat logs, bisa di lihat untuk SUPER_ADMIN, DEVELOPER, dan VIEWER

Relasi :

- Tabel DOCUMENTS  → many to 1
- Tabel HOSPITALS → many to 1

### Struktur

| Field | Type | Keterangan |
| --- | --- | --- |
| id | bigint PK | Primary Key |
| document_id | FK documents | Dokumen |
| hospital_id | FK hospitals | Rumah sakit |
| sync_type | enum | CREATE / UPDATE |
| status | enum | SUCCESS / FAILED |
| message | text | Error atau informasi |
| created_at | timestamp | Waktu sync |

Contoh

| id | document_id | hospital_id | sync_type | status | message | created_at |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | SOAP_NOTE | RS53 | CREATE  | SUCCESS | “berhasil sinkronisasi” | 2026-07-06T09:00:00Z |
| 2 | SOAP_NOTE | RS25 | CREATE  | FAILED | “gagal sinkronisasi” | 2026-07-06T09:00:00Z |

---

## 6. DOCUMENT_PUBLISH_LOGS (OPTIONAL)

Fungsi : informasi log ketika publish atau sinkronisasi

Require : ada UI untuk lihat logs, bisa di lihat untuk SUPER_ADMIN, DEVELOPER, dan VIEWER

Relasi :

- Tabel DOCUMENTS  → many to 1
- Tabel USERS → many to 1

### Struktur

| Field | Type | Keterangan |
| --- | --- | --- |
| id | bigint PK | Primary Key |
| document_id | FK documents | Dokumen |
| commit_hash | varchar | Commit Git |
| branch | varchar | Branch yang dipublish |
| published_by | FK users | Developer |
| published_at | timestamp | Waktu publish |

### Contoh

| id | document_id | commit_hash | branch | published_by | published_at |
| --- | --- | --- | --- | --- | --- |
| 1 | 1 | a73b92d | main | 1 | 2026-07-06T09:00:00Z |
| 2 | 2 | 81dc8ab | main | 1 | 2026-07-06T09:00:00Z |