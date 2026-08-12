# Flow Edoc 3 Interconnected Systems

Owner: fuadnur12
Tags: edoc, experiment, flow a, innovation, new, research

# Pendahuluan

## Goals

1. Bisa pake IDE dan Agentic AI untuk pengembangan kode
2. Ada template master data dokumen
3. Lebih efisien dalam deployment (tidak copy paste manual)
4. Komponen di dalam kode dokumen

# A. Gambaran Arsitektur

Terdapat 3 sistem yang saling terhubung

## 1. EMR Templates Repository

Berfungsi sebagai:

- Tempat seluruh source code master template disimpan.
- Menggunakan Git untuk versioning.
- Tempat developer melakukan development.

#### Contoh struktur repositori :

```markdown
emr-templates
├── defaults/
│   ├── config.json
│   ├── schema.json
│   ├── form.html
│   ├── print.jrxml
│   ├── print.php
│   └── sample.json
│
├── templates/
│   ├── {kode_dokumen}/
│   │   ├── config.json
│   │   ├── schema.json
│   │   ├── form.html
│   │   ├── print.jrxml
│   │   ├── print.php
│   │   └── sample.json
│   ├── CPPT_IGD/
│   │   ├── config.json
│   │   ├── schema.json
│   │   ├── form.html
│   │   ├── print.jrxml
│   │   ├── print.php
│   │   └── sample.json
│   └── RESUME_MEDIS/
│       ├── config.json
│       ├── schema.json
│       ├── form.html
│       ├── print.jrxml
│       ├── print.php
│       └── sample.json
└── README.md
```

## 2. Master Edoc Management UI

Berfungsi sebagai:

- Menampilkan seluruh dokumen yang ada di seluruh rumah sakit.
- Validasi apakah document code sudah pernah dibuat.
- Menampilkan dokumen digunakan oleh RS mana saja.
- Membuat metadata untuk sinkronisasi
- Sumber trigger untuk membuat folder dokumen pada template repo

NOTE : Master Management **tidak menyimpan source code template**

#### Contoh isi file metadata yang akan digunakan untuk sinkronisasi ke App Edoc

```json
{
  "templates": [
    {
      "document_code": "SOAP_NOTE",
      "document_name": "SOAP Note",
      "overwrite_status": false,
      "path": "templates/SOAP_NOTE",
      "template_status":"DRAFT" || "IN_PROGRESS" || "PUBLISHED",
      "rs_configuration": [
	        {
				    "code": "RS53",
		        "sync_status": "PENDING"
	        },
	        {
				    "code": "RS25",
		        "sync_status": "OUTDATED"
	        },
	        {
				    "code": "RS9",
		        "sync_status": "UP_TO_DATE"
	        },
      ],
      "created_at": "xxxxxxxx",
      "update_at": "xxxxxxxx"
    }
  ]
}
```

Keterangan :

## Struktur Manifest Template

| Object | Tipe Data | Wajib | Deskripsi | Contoh Value |
| --- | --- | --- | --- | --- |
| `templates` | Array | Ya | Daftar seluruh template dokumen yang tersedia pada repository. | `[]` |
| `document_code` | String | Ya | Kode unik dokumen. Digunakan sebagai identitas utama dokumen dan nama folder template. **Tidak boleh duplikat antar dokumen.** | `"SOAP_NOTE"` |
| `document_name` | String | Ya | Nama dokumen yang ditampilkan pada Management UI dan eDoc Runtime. | `"SOAP Note"` |
| `overwrite_status` | Boolean | Ya | Menentukan apakah saat proses sinkronisasi template lama boleh ditimpa otomatis oleh template terbaru. | `true`, `false` |
| `path` | String | Ya | Lokasi folder template pada repository. Digunakan saat proses download dan import template ke eDoc Runtime. | `"templates/SOAP_NOTE"` |
| `template_status` | Enum String | Ya | Status pengerjaan template oleh developer. Digunakan untuk menandai apakah template masih draft, sedang dikerjakan, atau sudah selesai dipublish. | `"DRAFT"` 
`"IN_PROGRESS"` 
`"PUBLISHED"`  |
| `rs_configuration` | Array | Ya | Daftar rumah sakit yang menggunakan dokumen tersebut beserta status sinkronisasinya. | {
"code": "RS53",
"sync_status": "PENDING"
}, |
| `created_at` | Datetime String | Ya | Tanggal dan waktu saat dokumen pertama kali diregistrasikan. | `"2026-06-19T08:00:00Z"` |
| `updated_at` | Datetime String | Ya | Tanggal dan waktu terakhir dokumen dipublish atau diperbarui. | `"2026-06-19T10:30:00Z"` |

# Detail `template_status`

Digunakan untuk memantau proses development template.

| Value | Nama Tampilan | Deskripsi |
| --- | --- | --- |
| `DRAFT` | Draft | Dokumen baru diregistrasikan dan belum mulai dikerjakan. Status default saat dokumen pertama kali dibuat. |
| `IN_PROGRESS` | Sedang Dikerjakan | Template sedang dalam proses pengembangan atau perubahan oleh developer. |
| `PUBLISHED` | Selesai Dipublish | Template telah selesai dikerjakan, sudah di-commit dan siap disinkronkan ke eDoc Runtime. |

# Detail `rs_configuration`

Digunakan untuk mencatat rumah sakit yang menggunakan template tertentu.

| Object | Tipe Data | Deskripsi | Contoh |
| --- | --- | --- | --- |
| `code` | String | Kode rumah sakit pengguna template. | `"RS53"` |
| `sync_status` | Enum String | Status sinkronisasi template pada rumah sakit tersebut. | `"UP_TO_DATE"` |

# Detail `sync_status`

Digunakan untuk mengetahui apakah rumah sakit sudah menggunakan template terbaru atau belum.

| Value | Nama Tampilan | Deskripsi |
| --- | --- | --- |
| `PENDING` | Belum Sync | Rumah sakit baru ditambahkan ke konfigurasi dokumen dan belum pernah melakukan sinkronisasi template. |
| `OUTDATED` | Versi Lama | Terdapat update template terbaru pada repository, namun rumah sakit belum melakukan sinkronisasi ulang. |
| `UP_TO_DATE` | Versi Terbaru | Rumah sakit sudah melakukan sinkronisasi dan menggunakan template terbaru. |

## 3. App Edoc (yang sekarang digunakan)

- Production yang menjalankan dokumen di masing-masing rumah sakit.
- Melakukan sinkronisasi template dari repository.
- Tetap mendukung workflow lama menggunakan Ace Editor.

# B. Flow Pembuatan Dokumen Baru

```mermaid
flowchart TD

A[Developer Membuka Management Templates UI]

A --> B[Klik 'Tambah Dokumen']
B --> C[Input Document Code]
C --> D[Input Document Name]
D --> E[Pilih Kode RS]
E --> F[Validasi Document Code]
F --> G{Apakah document_code sudah pernah terdaftar?}
G -->|Ya| H[Tampilkan Informasi Dokumen Existing]
G -->|Tidak| I[Simpan Metadata Dokumen]
I --> J[Status = DRAFT]
J --> K[Tambah data dokumen di database Register]
K --> L[Buat Folder Default Template Otomatis pada template repo]
L --> M[Developer mulai mengembangkan dokumen]
M --> N[Commit]
N --> O[Push Repository]
O --> P[Template Siap Disinkronkan]
```

### Detail Step :

1. Developer membuka Management Templates UI.
2. Klik "Tambah Dokumen".
3. Mengisi:
    - Document Code
    - Document Name
    - Kode RS
    - dll
4. Sistem melakukan validasi:
    - Apakah document_code sudah pernah terdaftar?
5. Jika sudah ada:
    - Tampilkan informasi dokumen.
    - Tampilkan RS yang menggunakan.
    - Tidak boleh membuat document code baru dengan kode yang sama.
6. Jika belum ada:
    - Simpan metadata ke database Management UI.
    - Status = New.
7. Dokumen terbuat otomatis pada template master repository.
8. Developer Pull repository terbaru.
9. Developer mengembangkan dokumen.
10. Commit.
11. Push.

# C. Flow Sinkronisasi ke eDoc

```mermaid
flowchart TD

A[Developer Klik Button Sync Template]

A --> B[eDoc Call Master API]

B --> C[Master API : Membaca Metadata Dari UI Berdasarkan Kode RS]

C --> D[Master API : Return List Template]

D --> E[Membandingkan Dengan Dokumen yang sudah ada di APP Edoc]

E --> F{Template Sudah Ada?}

F -->|Ya| G[Skip]

F -->|Tidak| H[Request Template Package]

H --> I[Download File Template Dokumen dari Templates Repository]

I --> J[Extract File Template Dokumen]

J --> K[Edoc Membuat PluginDir]

K --> L[Mapping File Template Filename]

L --> M[Copy File Ke Plugin Directory]

M --> N[Template Ready]

```

### Detail Step Sinkronisasi ke eDoc

1. User membuka Edoc App.
2. Klik Sync Template.
3. eDoc memanggil Master API.
4. Master API membaca manifest dari repository.
5. Master API mengembalikan daftar template.
6. eDoc membandingkan:
    - template di manifest
    - template yang sudah ada di Edoc App
7. Template yang belum ada akan diproses.
8. Edoc meminta package template.
9. Master API mengambil file dari repository.
10. Template dikirim ke Edoc .
11. Edoc membuat struktur pluginDir.
12. Edoc meng-copy source template ke pluginDir.
13. Edoc  membuat record dokumen.
14. Dokumen siap digunakan.

# D. Sequence Diagram Lengkap

```mermaid
sequenceDiagram

participant DEV as Developer
participant UI as Management Templates UI
participant DB as Registry Database
participant GIT as EMR Templates Repository
participant EDOC as Edoc App
participant API as Master API

DEV->>UI: Add New Document

UI->>DB: Check Document Code

DB-->>UI: Validation Result

alt Document Code Sudah Ada

UI-->>DEV: Show Information Existing

else Document Code Belum Ada

UI->>DB: Save Metadata Dokumen

DB-->>UI: Success

UI-->>GIT: Registry Success (automation create default template document)

DEV->>GIT: Pull Repository

DEV->>GIT: Develop Template

DEV->>GIT: Commit

DEV->>GIT: Push

end

DEV->>EDOC: Click Sync Template

EDOC->>API: Request Metadata

API->>UI: Read Metadata

UI-->>API: Send Update Template Data

API-->>EDOC: List Template Document Update (add/edit)

EDOC->>EDOC: Compare Existing Template

EDOC->>API: Request Template By Code

API->>GIT: Read Template Files

GIT-->>API: Template Package

API-->>EDOC: Template Package

EDOC->>EDOC: Extract Package

EDOC->>EDOC: Create Plugin Directory

EDOC->>EDOC: Mapping Extract Template Repo Result to PluginDir

EDOC-->>DEV: Sync Success

```

### Struktur Runtime Setelah Sync

Dari repository:

```markdown
templates/
└── {KODE_DOKUMEN}/
    ├── config.json
    ├── schema.json
    ├── form.html
    ├── print.jrxml
    ├── print.php
    └── sample.json
```

Dari repository:

```markdown
pluginDir/
└── {KODE_DOKUMEN}/
    └── v1/
        ├── {KODE_DOKUMEN}_config_v1_20260617.json
        ├── {KODE_DOKUMEN}_jsonschema_v1_20260617.json
        ├── {KODE_DOKUMEN}_form_v1_20260617.html
        ├── {KODE_DOKUMEN}_jasperprint_v1_20260617.jrxml
        ├── {KODE_DOKUMEN}_htmlprint_v1_20260617.php
        ├── {KODE_DOKUMEN}_datasample_v1_20260617.json
        └── preview.pdf
```

# E. Kesimpulan Masing-Masing Peran

### Management Templates UI

- Validasi document code.
- Registry dokumen.
- Mapping dokumen ↔ RS.
- Mengetahui dokumen sudah pernah dibuat atau belum
- Manajemen Dokumen yang diupdate
- Sumber metadata dokumen untuk sinkronisasi

### EMR Templates Repository

- Menyimpan source code template.
- Menjadi source of truth (Master Template).

### Master API

- Membaca metadata.
- Mengambil template dari repository.
- Mengirim package template ke Edoc .

### Edoc App

- Sinkronisasi template.
- Import template.
- Membuat pluginDir.
- Menjalankan dokumen di rumah sakit.

Dengan flow seperti ini, workflow lama Edoc  tetap masih bisa berjalan, tetap masih bisa membuat dokumen dari Edoc nya, dan workflow baru berbasis git dan IDE bisa berjalan tanpa mengganggu sistem yang sudah ada

---

# F. BEBERAPA CATATAN TAMBAHAN

## 1. Migrasi Data

Berikut gambaran rencana export/import data seluruh dokumen client ke Database Manajemen Edoc UI :

1. Export data manual satu persatu dari database client (bisa menggunakan script mungkin)
2. Import dan mapping ke database Manajemen Edoc UI dengan menggunakan script

## 2. Proses Update Dokumen

1. Developer mencari dokumen yang ingin di update di Management Edoc UI, kemudian mengganti update status menjadi In Progress (otomatis ada button untuk menyelesaikan status)
2. Ketika developer sudah meng-klik button selesai, status berubah jadi done, dan data last update ke update saat itu (timestamp ini yang digunakan untuk penanda ada dokumen yang berubah ketika sinkronisasi)

---

### Questions :

1. Waktu untuk pengembangan “Management Templates UI” serta tech stack yang akan digunakan??
2. Cara mengambil seluruh list dokumen yang sudah pernah dibuat disemua RS dan dimasukkan ke Database “Management Templates UI”?
Jawab : by export/import manual/scripting
3. Cara mengembangkan Master API untuk bisa berjalan sesuai flow?
4. Cara sinkronisasi template agar otomatis terbuat di “Edoc App” master data dan bisa digunakan dengan lancar di kunjungan?
5. Cara mengatasi kekurangan pengembangan secara modular, karena kemungkinan dokumen tetap dalam 1 file, belum tau cara pecah menjadi komponen karena proses sinkronisasi adalah pull/copy kode dari master repositori ke pluginDir Edoc?
tapi : dengan flow ini sudah tentu bisa mengatasi permasalahan untuk ngoding di IDE dan menggunakan Agentic AI
6. Bagaimana jika dokumen memiliki gambar?
7. Cara preview php di Master Repositori?
8. Apakah dengan menggunakan flow ini terasa lebih memudahkan programmer dalam pengembangan Edoc?
9. gimana kalo redundan? dari file yang lama
misalkan ada kode di rs A dan rs B punya dokumen CPPT. gimana masukin ke ui managementnya
Jawab: yang templatenya tumpang tindih, nanti editnya langsung via ace editor (case dokumen yang lama, sudah dibuat sebelum sistem ini diterapkan)
10. gak ada versi yah?
Jawab : Iya, ga ada