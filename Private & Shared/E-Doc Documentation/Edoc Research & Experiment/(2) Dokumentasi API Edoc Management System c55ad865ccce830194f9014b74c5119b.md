# (2) Dokumentasi API Edoc Management System

Owner: fuadnur12
Tags: Docs API, Edoc Management System, Json Contract

# DOKUMENTASI API

NOTE :
Masih dalam pengembangan dan ini gambaran kasar referensi API nanti nya

Step by step liat dokumentasi : 

1. buka https://editor.swagger.io/
2. paste code di bawah ini di tab kiri
3. hasilnya di tab kanan

```markdown
openapi: 3.0.3
info:
  title: eDoc Management System API
  description: |
    Dokumentasi Central API eDoc Management System. System ini digunakan untuk mengelola metadata template dokumen EMR, melakukan plotting template dokumen ke berbagai Rumah Sakit (RS), serta memantau status sinkronisasi log dari server lokal rumah sakit ke server pusat secara real-time.
    
    ### Hak Akses / Role Management:
    * `SUPER_ADMIN`: Memiliki hak penuh atas user management, master data rumah sakit, dokumen, dan audit log.
    * `DEVELOPER`: Mengelola dokumen, mengubah status template development, melakukan simulasi sinkronisasi, dan melihat log.
    * `VIEWER`: Hanya memiliki hak baca data (Read-Only) pada modul dokumen, RS, dashboard, dan log.
  version: 1.0.0
servers:
  - url: http://localhost:8000/api/v1
    description: Server Pengembangan Lokal (Local Development)
paths:
  /auth/login:
    post:
      summary: User Login
      description: Endpoint untuk masuk ke dalam sistem menggunakan akun yang terdaftar. Menghasilkan Bearer JWT Token.
      tags:
        - Authentication
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required:
                - username
                - password
              properties:
                username:
                  type: string
                  description: Akun login unik milik pengguna
                  example: admin
                password:
                  type: string
                  format: password
                  description: Password kata sandi rahasia
                  example: securepassword123
      responses:
        '200':
          description: Login sukses, token berhasil digenerate.
          content:
            application/json:
              schema:
                type: object
                properties:
                  success:
                    type: boolean
                    description: Status indikator keberhasilan request
                    example: true
                  message:
                    type: string
                    description: Pesan informasi dari server
                    example: Login berhasil
                  data:
                    type: object
                    properties:
                      token_type:
                        type: string
                        description: Tipe token otentikasi
                        example: Bearer
                      access_token:
                        type: string
                        description: JWT String token token untuk header otorisasi berikutnya
                        example: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6MX0.signature
                      expires_in:
                        type: integer
                        description: Durasi masa berlaku token dalam satuan detik (86400 detik = 24 Jam)
                        example: 86400
                      user:
                        $ref: '#/components/schemas/User'
        '400':
          $ref: '#/components/responses/400BadRequest'
        '422':
          $ref: '#/components/responses/422ValidationError'
        '500':
          $ref: '#/components/responses/500InternalServerError'

  /auth/logout:
    post:
      summary: User Logout
      description: Menghapus sesi token aktif saat ini dari database/blacklist system.
      tags:
        - Authentication
      security:
        - BearerAuth: []
      responses:
        '200':
          description: Sesi logout sukses.
          content:
            application/json:
              schema:
                type: object
                properties:
                  success:
                    type: boolean
                    example: true
                  message:
                    type: string
                    example: Berhasil keluar dari sistem (Logout sukses)
                  data:
                    type: string
                    nullable: true
                    example: null
        '401':
          $ref: '#/components/responses/401Unauthorized'

  /auth/me:
    get:
      summary: Dapatkan Profil Pengguna Login
      description: Mengambil detail informasi object user yang sedang login berdasarkan payload token yang dikirimkan.
      tags:
        - Authentication
      security:
        - BearerAuth: []
      responses:
        '200':
          description: Profil ditemukan.
          content:
            application/json:
              schema:
                type: object
                properties:
                  success:
                    type: boolean
                    example: true
                  message:
                    type: string
                    example: Profil pengguna berhasil diambil
                  data:
                    $ref: '#/components/schemas/User'
        '401':
          $ref: '#/components/responses/401Unauthorized'

  /users:
    get:
      summary: Ambil List Pengguna (SUPER_ADMIN Only)
      description: Mengambil seluruh data user dengan sistem paginasi, pencarian nama/username, serta penyaringan urutan data.
      tags:
        - Users API
      security:
        - BearerAuth: []
      parameters:
        - $ref: '#/components/parameters/PageQuery'
        - $ref: '#/components/parameters/PerPageQuery'
        - $ref: '#/components/parameters/SearchQuery'
        - $ref: '#/components/parameters/SortByQuery'
        - $ref: '#/components/parameters/SortDirQuery'
      responses:
        '200':
          description: Berhasil mengambil list data user.
          content:
            application/json:
              schema:
                allOf:
                  - $ref: '#/components/schemas/StandardListMeta'
                  - type: object
                    properties:
                      data:
                        type: array
                        items:
                          $ref: '#/components/schemas/User'
        '401':
          $ref: '#/components/responses/401Unauthorized'
        '403':
          $ref: '#/components/responses/403Forbidden'
    post:
      summary: Tambah User Baru (SUPER_ADMIN Only)
      description: Membuat user akun sistem eDoc baru. Nilai `soft_delete` otomatis di-set ke 1 (Aktif).
      tags:
        - Users API
      security:
        - BearerAuth: []
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required:
                - name
                - username
                - password
                - role
              properties:
                name:
                  type: string
                  description: Nama lengkap personil user
                  example: Muhammad Abdanul Ikhlas
                username:
                  type: string
                  description: Username unik kredensial login akun
                  example: abdanul98
                password:
                  type: string
                  description: Kata sandi mentah sebelum di-hash Bcrypt/Argon2 oleh backend
                  example: RahasiaNegara53!
                role:
                  type: string
                  enum: [SUPER_ADMIN, DEVELOPER, VIEWER]
                  description: Role hak akses tingkatan user
                  example: DEVELOPER
      responses:
        '201':
          description: User baru berhasil dibuat.
          content:
            application/json:
              schema:
                type: object
                properties:
                  success:
                    type: boolean
                    example: true
                  message:
                    type: string
                    example: User baru berhasil didaftarkan
                  data:
                    $ref: '#/components/schemas/User'
        '409':
          $ref: '#/components/responses/409Conflict'
        '422':
          $ref: '#/components/responses/422ValidationError'

  /users/{id}:
    get:
      summary: Detail User berdasarkan ID
      tags:
        - Users API
      security:
        - BearerAuth: []
      parameters:
        - $ref: '#/components/parameters/IdPath'
      responses:
        '200':
          description: User ditemukan.
          content:
            application/json:
              schema:
                type: object
                properties:
                  success:
                    type: boolean
                    example: true
                  message:
                    type: string
                    example: Detail pengguna ditemukan
                  data:
                    $ref: '#/components/schemas/User'
        '404':
          $ref: '#/components/responses/404NotFound'
    put:
      summary: Ubah/Edit Data User
      description: Mengubah data profile user secara penuh. Password opsional (jika diisi akan mengubah password lama).
      tags:
        - Users API
      security:
        - BearerAuth: []
      parameters:
        - $ref: '#/components/parameters/IdPath'
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                name:
                  type: string
                  example: Muhammad Abdanul Ikhlas M.Kom
                role:
                  type: string
                  enum: [SUPER_ADMIN, DEVELOPER, VIEWER]
                  example: SUPER_ADMIN
      responses:
        '200':
          description: Data user terupdate.
          content:
            application/json:
              schema:
                type: object
                properties:
                  success:
                    type: boolean
                    example: true
                  message:
                    type: string
                    example: Data user berhasil diperbarui
                  data:
                    $ref: '#/components/schemas/User'
        '404':
          $ref: '#/components/responses/404NotFound'
    delete:
      summary: Hapus User (Soft Delete)
      description: Mengubah status `soft_delete` menjadi 0 (terhapus logis), tanpa menghapus record fisik database secara permanen.
      tags:
        - Users API
      security:
        - BearerAuth: []
      parameters:
        - $ref: '#/components/parameters/IdPath'
      responses:
        '200':
          description: Soft delete berhasil dilakukan.
          content:
            application/json:
              schema:
                type: object
                properties:
                  success:
                    type: boolean
                    example: true
                  message:
                    type: string
                    example: User berhasil dihapus (soft delete sukses)

  /users/{id}/restore:
    patch:
      summary: Kembalikan User Terhapus (Restore)
      description: Mengembalikan user yang telah terhapus logis dengan mengubah kembali field `soft_delete` menjadi 1.
      tags:
        - Users API
      security:
        - BearerAuth: []
      parameters:
        - $ref: '#/components/parameters/IdPath'
      responses:
        '200':
          description: User diaktifkan kembali.
          content:
            application/json:
              schema:
                type: object
                properties:
                  success:
                    type: boolean
                    example: true
                  message:
                    type: string
                    example: Akun user berhasil direstore kembali
                  data:
                    $ref: '#/components/schemas/User'

  /hospitals:
    get:
      summary: Ambil Master Data Rumah Sakit
      description: Mengambil seluruh daftar RS mitra pengguna eDoc system lengkap dengan paginasi, searching nama/code, serta filter soft delete data.
      tags:
        - Hospitals API
      security:
        - BearerAuth: []
      parameters:
        - $ref: '#/components/parameters/PageQuery'
        - $ref: '#/components/parameters/PerPageQuery'
        - $ref: '#/components/parameters/SearchQuery'
        - name: include_deleted
          in: query
          required: false
          description: Masukkan angka 1 jika ingin menampilkan data yang berstatus terhapus (soft delete)
          schema:
            type: integer
            enum: [0, 1]
            default: 0
      responses:
        '200':
          description: List data RS didapatkan.
          content:
            application/json:
              schema:
                allOf:
                  - $ref: '#/components/schemas/StandardListMeta'
                  - type: object
                    properties:
                      data:
                        type: array
                        items:
                          $ref: '#/components/schemas/Hospital'
    post:
      summary: Tambah Data Rumah Sakit (SUPER_ADMIN & DEVELOPER)
      description: Mendaftarkan satu entitas rumah sakit baru dengan kode unik manual dari admin.
      tags:
        - Hospitals API
      security:
        - BearerAuth: []
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required:
                - hospital_code
                - hospital_name
              properties:
                hospital_code:
                  type: string
                  description: Kode unik inisial RS penanda router sync client
                  example: RS53
                hospital_name:
                  type: string
                  description: Nama lengkap instansi rumah sakit
                  example: RSUD Bantul
      responses:
        '201':
          description: RS Berhasil disimpan.
          content:
            application/json:
              schema:
                type: object
                properties:
                  success:
                    type: boolean
                    example: true
                  message:
                    type: string
                    example: Master data rumah sakit sukses ditambahkan
                  data:
                    $ref: '#/components/schemas/Hospital'
        '409':
          $ref: '#/components/responses/409Conflict'

  /hospitals/{id}:
    get:
      summary: Detail Rumah Sakit berdasarkan ID
      tags:
        - Hospitals API
      security:
        - BearerAuth: []
      parameters:
        - $ref: '#/components/parameters/IdPath'
      responses:
        '200':
          description: RS ditemukan.
          content:
            application/json:
              schema:
                type: object
                properties:
                  success:
                    type: boolean
                    example: true
                  message:
                    type: string
                    example: Data Rumah Sakit ditemukan
                  data:
                    $ref: '#/components/schemas/Hospital'
        '404':
          $ref: '#/components/responses/404NotFound'
    put:
      summary: Perbarui Data Rumah Sakit
      tags:
        - Hospitals API
      security:
        - BearerAuth: []
      parameters:
        - $ref: '#/components/parameters/IdPath'
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                hospital_name:
                  type: string
                  example: RSUD Nyak Sandang Sleman
      responses:
        '200':
          description: Perubahan data berhasil dilakukan.
          content:
            application/json:
              schema:
                type: object
                properties:
                  success:
                    type: boolean
                    example: true
                  message:
                    type: string
                    example: Data rumah sakit berhasil diupdate
                  data:
                    $ref: '#/components/schemas/Hospital'
    delete:
      summary: Hapus Rumah Sakit (Soft Delete)
      tags:
        - Hospitals API
      security:
        - BearerAuth: []
      parameters:
        - $ref: '#/components/parameters/IdPath'
      responses:
        '200':
          description: RS dinonaktifkan sementara.
          content:
            application/json:
              schema:
                type: object
                properties:
                  success:
                    type: boolean
                    example: true
                  message:
                    type: string
                    example: Rumah sakit sukses di-soft delete

  /hospitals/{id}/restore:
    patch:
      summary: Restore Data Rumah Sakit
      tags:
        - Hospitals API
      security:
        - BearerAuth: []
      parameters:
        - $ref: '#/components/parameters/IdPath'
      responses:
        '200':
          description: RS aktif kembali.
          content:
            application/json:
              schema:
                type: object
                properties:
                  success:
                    type: boolean
                    example: true
                  message:
                    type: string
                    example: Rumah sakit berhasil diaktifkan kembali

  /documents:
    get:
      summary: List Metadata Dokumen EMR (Dengan Filter Kompleks)
      description: Mengambil seluruh data master metadata dokumen pendukung EMR. Mendukung filter status pengembangan template (`DRAFT`, `IN_PROGRESS`, `PUBLISHED`) serta filter plotting spesifik berdasarkan Rumah Sakit.
      tags:
        - Documents API
      security:
        - BearerAuth: []
      parameters:
        - $ref: '#/components/parameters/PageQuery'
        - $ref: '#/components/parameters/PerPageQuery'
        - $ref: '#/components/parameters/SearchQuery'
        - name: template_status
          in: query
          required: false
          description: Saring dokumen berdasarkan siklus hidup pengerjaan template
          schema:
            type: string
            enum: [DRAFT, IN_PROGRESS, PUBLISHED]
        - name: hospital_id
          in: query
          required: false
          description: Filter untuk melacak dokumen apa saja yang sedang ter-plotting atau digunakan oleh ID RS tertentu
          schema:
            type: integer
      responses:
        '200':
          description: List dokumen didapatkan.
          content:
            application/json:
              schema:
                allOf:
                  - $ref: '#/components/schemas/StandardListMeta'
                  - type: object
                    properties:
                      data:
                        type: array
                        items:
                          $ref: '#/components/schemas/Document'
    post:
      summary: Create Metadata Dokumen Baru (Otomatis Plotting Multi-RS)
      description: Programmer membuat data metadata baru. Pada rancangan arsitektur ini, user bisa langsung melempar array `hospital_ids`. Data baru akan langsung ter-insert ke tabel `DOCUMENT_HOSPITALS` secara bulk dengan status awal `PENDING`.
      tags:
        - Documents API
      security:
        - BearerAuth: []
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required:
                - document_code
                - document_name
                - repository_path
              properties:
                document_code:
                  type: string
                  description: Kode unik dokumen, disarankan menggunakan SNAKE_CASE huruf kapital
                  example: SOAP_NOTE
                document_name:
                  type: string
                  description: Judul/nama form lembar dokumen medis
                  example: SOAP Note Asesmen Medis
                repository_path:
                  type: string
                  description: Path direktori folder template pada Git Repository core EMR
                  example: /template/SOAP_NOTE
                overwrite_status:
                  type: boolean
                  description: Set true jika ingin saat sinkronisasi, data template di lokal client RS wajib dipaksa replace/timpa habis tanpa validasi versi file
                  example: false
                hospital_ids:
                  type: array
                  description: Kumpulan ID rumah sakit yang langsung mau ditargetkan dipasang dokumen ini
                  items:
                    type: integer
                  example: [1, 2, 3]
      responses:
        '201':
          description: Dokumen baru sukses dibuat.
          content:
            application/json:
              schema:
                type: object
                properties:
                  success:
                    type: boolean
                    example: true
                  message:
                    type: string
                    example: Metadata dokumen berhasil dibuat dan plotting RS terpasang
                  data:
                    $ref: '#/components/schemas/Document'
        '409':
          $ref: '#/components/responses/409Conflict'

  /documents/{id}:
    get:
      summary: Detail Dokumen + Embedded Array Assigning Rumah Sakit
      description: Endpoint spesifik untuk menampilkan isi detail metadata dokumen tunggal, lengkap dengan relasi objek array RS mana saja yang dipasang berserta status singkronisasi masing-masing RS (`DOCUMENT_HOSPITALS`).
      tags:
        - Documents API
      security:
        - BearerAuth: []
      parameters:
        - $ref: '#/components/parameters/IdPath'
      responses:
        '200':
          description: Detail dokumen komplit ditemukan.
          content:
            application/json:
              schema:
                type: object
                properties:
                  success:
                    type: boolean
                    example: true
                  message:
                    type: string
                    example: Detail data dokumen berhasil dimuat
                  data:
                    allOf:
                      - $ref: '#/components/schemas/Document'
                      - type: object
                        properties:
                          assigned_hospitals:
                            type: array
                            description: Detail mapping status sinkronisasi tiap RS terelasi
                            items:
                              type: object
                              properties:
                                relation_id:
                                  type: integer
                                  description: Primary Key dari tabel jembatan DOCUMENT_HOSPITALS
                                  example: 7
                                hospital_id:
                                  type: integer
                                  example: 1
                                hospital_code:
                                  type: string
                                  example: RS53
                                hospital_name:
                                  type: string
                                  example: RSUD Bantul
                                sync_status:
                                  type: string
                                  enum: [PENDING, OUTDATED, UP_TO_DATE]
                                  example: UP_TO_DATE
                                last_sync_at:
                                  type: string
                                  format: date-time
                                  nullable: true
                                  example: "2026-07-06T09:00:00Z"
        '404':
          $ref: '#/components/responses/404NotFound'
    put:
      summary: Perbarui Metadata Dokumen
      tags:
        - Documents API
      security:
        - BearerAuth: []
      parameters:
        - $ref: '#/components/parameters/IdPath'
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                document_name:
                  type: string
                  example: SOAP Note IGD Edisi Revisi II
                repository_path:
                  type: string
                  example: /template/v2/SOAP_NOTE
      responses:
        '200':
          description: Dokumen sukses di-update.
          content:
            application/json:
              schema:
                type: object
                properties:
                  success:
                    type: boolean
                    example: true
                  message:
                    type: string
                    example: Metadata dokumen berhasil diubah
                  data:
                    $ref: '#/components/schemas/Document'
    delete:
      summary: Soft Delete Dokumen Metadata
      tags:
        - Documents API
      security:
        - BearerAuth: []
      parameters:
        - $ref: '#/components/parameters/IdPath'
      responses:
        '200':
          description: Dokumen terhapus secara logis.
          content:
            application/json:
              schema:
                type: object
                properties:
                  success:
                    type: boolean
                    example: true
                  message:
                    type: string
                    example: Dokumen berhasil di soft delete

  /documents/{id}/template-status:
    patch:
      summary: Update Template Development Status (Aksi Developer)
      description: Digunakan developer untuk mengubah state pengerjaan template dari `DRAFT` menjadi `IN_PROGRESS` via button UI klik. Jika status diubah menjadi `PUBLISHED`, sistem core otomatis mengubah status relasi seluruh RS di tabel `DOCUMENT_HOSPITALS` menjadi `OUTDATED` (kecuali yang statusnya masih awal `PENDING`).
      tags:
        - Documents API
      security:
        - BearerAuth: []
      parameters:
        - $ref: '#/components/parameters/IdPath'
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required:
                - template_status
              properties:
                template_status:
                  type: string
                  enum: [DRAFT, IN_PROGRESS, PUBLISHED]
                  description: Status pengerjaan template code di repository git
                  example: IN_PROGRESS
      responses:
        '200':
          description: Status template berhasil diperbarui.
          content:
            application/json:
              schema:
                type: object
                properties:
                  success:
                    type: boolean
                    example: true
                  message:
                    type: string
                    example: Status template dokumen berhasil diubah ke IN_PROGRESS
                  data:
                    $ref: '#/components/schemas/Document'
        '422':
          $ref: '#/components/responses/422ValidationError'

  /documents/{id}/overwrite-status:
    patch:
      summary: Ubah Pengaturan Force Overwrite Status Dokumen
      description: Berfungsi mengaktifkan/mematikan fitur paksa timpa file template saat sync berjalan di sisi client.
      tags:
        - Documents API
      security:
        - BearerAuth: []
      parameters:
        - $ref: '#/components/parameters/IdPath'
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required:
                - overwrite_status
              properties:
                overwrite_status:
                  type: boolean
                  description: Boolean flag overwrite
                  example: true
      responses:
        '200':
          description: Status overwrite berhasil diganti.
          content:
            application/json:
              schema:
                type: object
                properties:
                  success:
                    type: boolean
                    example: true
                  message:
                    type: string
                    example: Overwrite status berhasil diperbarui menjadi true

  /document-hospitals/assign:
    post:
      summary: Plotting Hubungan Dokumen Baru ke Rumah Sakit (Assign RS)
      description: Menambahkan relasi penugasan baru ke dalam tabel jembatan `DOCUMENT_HOSPITALS`. Status awal otomatis dibuat `PENDING`.
      tags:
        - Document Hospitals API
      security:
        - BearerAuth: []
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required:
                - document_id
                - hospital_id
              properties:
                document_id:
                  type: integer
                  description: ID database dokumen EMR
                  example: 1
                hospital_id:
                  type: integer
                  description: ID database instansi Rumah Sakit tujuan
                  example: 3
      responses:
        '201':
          description: Hubungan relasi baru tersimpan.
          content:
            application/json:
              schema:
                type: object
                properties:
                  success:
                    type: boolean
                    example: true
                  message:
                    type: string
                    example: Rumah sakit berhasil ditambahkan ke dalam daftar plotting dokumen
                  data:
                    type: object
                    properties:
                      id:
                        type: integer
                        example: 12
                      document_id:
                        type: integer
                        example: 1
                      hospital_id:
                        type: integer
                        example: 3
                      sync_status:
                        type: string
                        example: PENDING
                      last_sync_at:
                        type: string
                        nullable: true
                        example: null
        '422':
          $ref: '#/components/responses/422ValidationError'

  /document-hospitals/remove:
    post:
      summary: Cabut Hubungan Dokumen dari Rumah Sakit (Remove RS)
      description: Memutuskan pemakaian template dokumen tertentu dari suatu rumah sakit dengan menghapus datanya dari tabel relasi `DOCUMENT_HOSPITALS`.
      tags:
        - Document Hospitals API
      security:
        - BearerAuth: []
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required:
                - document_id
                - hospital_id
              properties:
                document_id:
                  type: integer
                  example: 1
                hospital_id:
                  type: integer
                  example: 3
      responses:
        '200':
          description: Relasi berhasil dihapus.
          content:
            application/json:
              schema:
                type: object
                properties:
                  success:
                    type: boolean
                    example: true
                  message:
                    type: string
                    example: Hubungan plotting dokumen dengan rumah sakit berhasil dicabut
        '404':
          $ref: '#/components/responses/404NotFound'

  /document-hospitals/{id}/sync-status:
    patch:
      summary: Update Sync Status Secara Manual (Override State)
      description: Digunakan untuk mengubah state singkronisasi jembatan data secara paksa (`PENDING`, `OUTDATED`, `UP_TO_DATE`) lewat manajemen web admin.
      tags:
        - Document Hospitals API
      security:
        - BearerAuth: []
      parameters:
        - $ref: '#/components/parameters/IdPath'
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required:
                - sync_status
              properties:
                sync_status:
                  type: string
                  enum: [PENDING, OUTDATED, UP_TO_DATE]
                  example: OUTDATED
      responses:
        '200':
          description: Sync status tabel relasi berhasil diubah.
          content:
            application/json:
              schema:
                type: object
                properties:
                  success:
                    type: boolean
                    example: true
                  message:
                    type: string
                    example: Status sinkronisasi relasi berhasil dipaksa berubah

  /sync/check-update:
    get:
      summary: Polling Check Update Otomatis (Ditembak oleh Service RS Lokal)
      description: Endpoint khusus yang di-polling secara otomatis oleh background worker aplikasi lokal eDoc client di masing-masing RS untuk mengecek apakah ada berkas template baru yang berstatus `OUTDATED` atau `PENDING` untuk instansi mereka.
      tags:
        - Sync Engine Core API
      security:
        - BearerAuth: []
      parameters:
        - name: hospital_code
          in: query
          required: true
          description: Identitas unik kode rumah sakit lokal penembak request polling
          schema:
            type: string
          example: RS53
      responses:
        '200':
          description: Respon balik daftar berkas pembaharuan jika tersedia.
          content:
            application/json:
              schema:
                type: object
                properties:
                  success:
                    type: boolean
                    example: true
                  message:
                    type: string
                    example: Pemindaian pembaruan selesai diproses
                  data:
                    type: object
                    properties:
                      has_update:
                        type: boolean
                        description: Penanda apakah ada file template yang wajib didownload ulang oleh client local RS
                        example: true
                      updates:
                        type: array
                        items:
                          type: object
                          properties:
                            document_id:
                              type: integer
                              example: 1
                            document_code:
                              type: string
                              example: SOAP_NOTE
                            repository_path:
                              type: string
                              example: /template/SOAP_NOTE
                            overwrite_status:
                              type: boolean
                              example: false
                            sync_status:
                              type: string
                              example: OUTDATED

  /sync/template:
    post:
      summary: Trigger Sinkronisasi Manual Berkas Template (Dispatch Queue Job)
      description: Tombol aksi yang diklik oleh Super Admin/Developer di UI untuk memicu paksa pengiriman tugas sinkronisasi dari pusat menuju RS tertentu. Request ini masuk ke dalam sistem antrean broker (Queue Job).
      tags:
        - Sync Engine Core API
      security:
        - BearerAuth: []
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required:
                - document_id
                - hospital_id
              properties:
                document_id:
                  type: integer
                  example: 1
                hospital_id:
                  type: integer
                  example: 1
      responses:
        '200':
          description: Pekerjaan sync berhasil dimasukkan ke antrean worker.
          content:
            application/json:
              schema:
                type: object
                properties:
                  success:
                    type: boolean
                    example: true
                  message:
                    type: string
                    example: Sinkronisasi berhasil dijadwalkan ke sistem antrean (Queue Dispatched)
                  data:
                    type: object
                    properties:
                      document_id:
                        type: integer
                        example: 1
                      hospital_id:
                        type: integer
                        example: 1
                      queue_status:
                        type: string
                        example: PROCESSING

  /sync/callback:
    post:
      summary: Webhook Callback Pelaporan Hasil Sync Aplikasi Lokal RS
      description: Endpoint pintu masuk (Webhook) yang dipanggil secara otomatis oleh server lokal RS setelah mereka selesai mengeksekusi download template git di lokal server mereka untuk melaporkan apakah hasil akhirnya `SUCCESS` atau `FAILED`. Endpoint ini otomatis mencatat riwayat log ke tabel `SYNC_LOGS`.
      tags:
        - Sync Engine Core API
      security:
        - BearerAuth: []
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required:
                - document_code
                - hospital_code
                - status
                - sync_type
              properties:
                document_code:
                  type: string
                  example: SOAP_NOTE
                hospital_code:
                  type: string
                  example: RS53
                status:
                  type: string
                  enum: [SUCCESS, FAILED]
                  description: Status akhir eksekusi file script di lokal RS
                  example: SUCCESS
                sync_type:
                  type: string
                  enum: [CREATE, UPDATE]
                  description: Otomatis CREATE jika sync perdana, dan UPDATE jika file merupakan versi revisi
                  example: UPDATE
                message:
                  type: string
                  description: Log rincian informasi error atau string pesan sukses dari server lokal RS
                  example: Berhasil mendownload berkas template dan menimpa database lokal EMR RSUD Bantul
      responses:
        '200':
          description: Hasil callback diproses dan terekam di pusat.
          content:
            application/json:
              schema:
                type: object
                properties:
                  success:
                    type: boolean
                    example: true
                  message:
                    type: string
                    example: Callback laporan sinkronisasi berhasil dicatat pada audit trail log pusat
                  data:
                    type: string
                    nullable: true
                    example: null

  /sync-logs:
    get:
      summary: Ambil Audit Logs Histori Sinkronisasi (Semua Role)
      description: Mengambil seluruh riwayat log audit sinkronisasi dokumen dari server lokal RS. Dapat diakses oleh SUPER_ADMIN, DEVELOPER, dan VIEWER.
      tags:
        - Sync Logs API
      security:
        - BearerAuth: []
      parameters:
        - $ref: '#/components/parameters/PageQuery'
        - $ref: '#/components/parameters/PerPageQuery'
        - $ref: '#/components/parameters/SearchQuery'
      responses:
        '200':
          description: List logs berhasil dimuat.
          content:
            application/json:
              schema:
                allOf:
                  - $ref: '#/components/schemas/StandardListMeta'
                  - type: object
                    properties:
                      data:
                        type: array
                        items:
                          $ref: '#/components/schemas/SyncLogSchema'

  /sync-logs/{id}:
    get:
      summary: Ambil Detail Informasi Log Sinkronisasi Tunggal
      tags:
        - Sync Logs API
      security:
        - BearerAuth: []
      parameters:
        - $ref: '#/components/parameters/IdPath'
      responses:
        '200':
          description: Detail object log sinkronisasi ditemukan.
          content:
            application/json:
              schema:
                type: object
                properties:
                  success:
                    type: boolean
                    example: true
                  message:
                    type: string
                    example: Log detail sinkronisasi ditemukan
                  data:
                    $ref: '#/components/schemas/SyncLogSchema'
        '404':
          $ref: '#/components/responses/404NotFound'

  /publish-logs:
    get:
      summary: Ambil Histori Log Publish Git Repository (Semua Role)
      description: Menampilkan rekaman log ketika dokumen berstatus merge main branch oleh developer/programmer sistem eDoc.
      tags:
        - Publish Logs API
      security:
        - BearerAuth: []
      parameters:
        - $ref: '#/components/parameters/PageQuery'
        - $ref: '#/components/parameters/PerPageQuery'
      responses:
        '200':
          description: List publish logs dimuat.
          content:
            application/json:
              schema:
                allOf:
                  - $ref: '#/components/schemas/StandardListMeta'
                  - type: object
                    properties:
                      data:
                        type: array
                        items:
                          $ref: '#/components/schemas/PublishLogSchema'

  /publish-logs/{id}:
    get:
      summary: Ambil Detail Informasi Log Publish Tunggal
      tags:
        - Publish Logs API
      security:
        - BearerAuth: []
      parameters:
        - $ref: '#/components/parameters/IdPath'
      responses:
        '200':
          description: Log item didapatkan.
          content:
            application/json:
              schema:
                type: object
                properties:
                  success:
                    type: boolean
                    example: true
                  message:
                    type: string
                    example: Detail data publish log didapatkan
                  data:
                    $ref: '#/components/schemas/PublishLogSchema'
        '404':
          $ref: '#/components/responses/404NotFound'

  /dashboard/statistics:
    get:
      summary: Mengambil Semua Agregasi Data Grafik Statistik Dashboard Utama
      description: Mengembalikan seluruh metrik kalkulasi data dalam sekali hit request untuk menyusun widget-widget counter chart dashboard front-end.
      tags:
        - Dashboard API
      security:
        - BearerAuth: []
      responses:
        '200':
          description: Data statistik dashboard berhasil dikalkulasi.
          content:
            application/json:
              schema:
                type: object
                properties:
                  success:
                    type: boolean
                    example: true
                  message:
                    type: string
                    example: Statistik data ringkasan dashboard berhasil dimuat
                  data:
                    type: object
                    properties:
                      counters:
                        type: object
                        properties:
                          total_documents:
                            type: integer
                            description: Total kuantitas dokumen yang terdaftar dalam sistem
                            example: 42
                          total_hospitals:
                            type: integer
                            description: Total kuantitas mitra rumah sakit aktif
                            example: 12
                      document_status_breakdown:
                        type: object
                        description: Pengelompokan kuantitas total berdasarkan status tahapan pengerjaan dokumen
                        properties:
                          draft:
                            type: integer
                            example: 5
                          in_progress:
                            type: integer
                            example: 12
                          published:
                            type: integer
                            example: 25
                      sync_status_breakdown:
                        type: object
                        description: Pengelompokan kuantitas total hubungan jembatan RS berdasarkan kondisi singkronisasi aktual berkas template
                        properties:
                          pending:
                            type: integer
                            example: 4
                          outdated:
                            type: integer
                            example: 6
                          up_to_date:
                            type: integer
                            example: 22

components:
  securitySchemes:
    BearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT
      description: Masukkan string JWT Token aktif hasil login kamu ke kolom isian value (Contoh penulisan di sistem header otentikasi asli -> Bearer eyJhbGci...)

  parameters:
    PageQuery:
      name: page
      in: query
      required: false
      description: Nomor halaman data yang mau dimuat saat ini
      schema:
        type: integer
        default: 1
    PerPageQuery:
      name: per_page
      in: query
      required: false
      description: Batasan jumlah baris data per single halaman table view
      schema:
        type: integer
        default: 10
    SearchQuery:
      name: search
      in: query
      required: false
      description: Kata kunci pencarian string global data (Case Insensitive)
      schema:
        type: string
    SortByQuery:
      name: sort_by
      in: query
      required: false
      description: Target nama field kolom tabel database untuk pengurutan data
      schema:
        type: string
        default: created_at
    SortDirQuery:
      name: sort_dir
      in: query
      required: false
      description: Arah orientasi pengurutan data tabel
      schema:
        type: string
        enum: [asc, desc]
        default: desc
    IdPath:
      name: id
      in: path
      required: true
      description: Nomor urut unik identifier Primary Key data di database
      schema:
        type: integer

  schemas:
    StandardListMeta:
      type: object
      properties:
        success:
          type: boolean
          example: true
        message:
          type: string
          example: List data retrieved successfully
        pagination:
          type: object
          description: Blok informasi metadata pembagi halaman table grid front-end
          properties:
            current_page:
              type: integer
              description: Halaman aktif yang saat ini sedang dirender di layar screen
              example: 1
            per_page:
              type: integer
              description: Batasan muatan data maksimal per baris grid table
              example: 10
            total_data:
              type: integer
              description: Jumlah akumulasi total baris record data bersih yang lolos filter pencarian di database
              example: 135
            total_pages:
              type: integer
              description: Total hitungan jumlah lembar halaman pembagi hasil kalkulasi backend (total_data dibagi per_page)
              example: 14

    User:
      type: object
      properties:
        id:
          type: integer
          description: Primary key user account
          example: 1
        name:
          type: string
          description: Nama lengkap personel pengguna
          example: Muhammad Abdanul Ikhlas
        username:
          type: string
          description: Akun unik string ID penembak login kredensial
          example: abdanul98
        role:
          type: string
          enum: [SUPER_ADMIN, DEVELOPER, VIEWER]
          description: Jabatan/tingkatan privilege hak akses user account
          example: SUPER_ADMIN
        created_at:
          type: string
          format: date-time
          description: Timestamp rekaman pertama kali user didaftarkan
          example: "2026-07-06T09:00:00Z"
        updated_at:
          type: string
          format: date-time
          description: Timestamp perubahan modifikasi terakhir profil user
          example: "2026-07-06T09:00:00Z"

    Hospital:
      type: object
      properties:
        id:
          type: integer
          example: 1
        hospital_code:
          type: string
          description: Kode unik inisial RS penanda router sync client
          example: RS53
        hospital_name:
          type: string
          description: Nama lengkap instansi rumah sakit mitra eDoc
          example: RSUD Bantul
        created_at:
          type: string
          format: date-time
          example: "2026-07-06T09:00:00Z"
        updated_at:
          type: string
          format: date-time
          example: "2026-07-06T09:00:00Z"

    Document:
      type: object
      properties:
        id:
          type: integer
          example: 1
        document_code:
          type: string
          description: Kode unik string penanda berkas form rekam medis EMR
          example: SOAP_NOTE
        document_name:
          type: string
          description: Judul lembar cetak formulir rekam medis elektronik
          example: SOAP Note Asesmen Medis
        repository_path:
          type: string
          description: Alamat folder penempatan script template berkas di Git Repository core EMR pusat
          example: /template/SOAP_NOTE
        template_status:
          type: string
          enum: [DRAFT, IN_PROGRESS, PUBLISHED]
          description: Kondisi workflow tahapan pengerjaan script template oleh programmer
          example: PUBLISHED
        overwrite_status:
          type: boolean
          description: Status indikator penimpaan file lokal secara paksa tanpa pengecekan versi file lama
          example: false
        created_by:
          type: integer
          description: Relasi FK ID user pembuat record awal dokumen ini
          example: 2
        created_at:
          type: string
          format: date-time
          example: "2026-07-06T09:00:00Z"
        updated_at:
          type: string
          format: date-time
          example: "2026-07-06T09:00:00Z"

    SyncLogSchema:
      type: object
      properties:
        id:
          type: integer
          example: 1
        document_id:
          type: integer
          description: ID dokumen ter-sync
          example: 1
        document_code:
          type: string
          example: SOAP_NOTE
        hospital_id:
          type: integer
          description: ID Rumah Sakit pengirim callback log
          example: 1
        hospital_code:
          type: string
          example: RS53
        sync_type:
          type: string
          enum: [CREATE, UPDATE]
          example: CREATE
        status:
          type: string
          enum: [SUCCESS, FAILED]
          description: Indikator hasil eksekusi akhir proses sinkronisasi lokal server
          example: SUCCESS
        message:
          type: string
          description: Catatan info detail error log komplit dari terminal client server RS
          example: Berhasil mendownload berkas template dan menimpa database lokal EMR RSUD Bantul
        created_at:
          type: string
          format: date-time
          example: "2026-07-06T09:00:00Z"

    PublishLogSchema:
      type: object
      properties:
        id:
          type: integer
          example: 1
        document_id:
          type: integer
          example: 1
        document_code:
          type: string
          example: SOAP_NOTE
        commit_hash:
          type: string
          description: String hash commit dari Git Repository pusat sebagai penanda versi rilis pengerjaan kode
          example: a73b92d81dc8ab20260706
        branch:
          type: string
          description: Nama cabang/branch target deployment merge repository git pusat
          example: main
        published_by:
          type: integer
          description: FK User ID Developer pelaksana aksi publish
          example: 2
        published_name:
          type: string
          description: Nama jelas developer pelaksana aksi publish dokumen
          example: Certa
        published_at:
          type: string
          format: date-time
          example: "2026-07-06T09:00:00Z"

  responses:
    400BadRequest:
      description: Gagal Request (Bad Request). Terjadi kesalahan struktur payload atau kesalahan logika validasi bisnis global.
      content:
        application/json:
          schema:
            type: object
            properties:
              success:
                type: boolean
                example: false
              message:
                type: string
                example: Format payload request tidak sesuai atau terjadi kesalahan logika urutan proses.
              errors:
                type: string
                nullable: true
                example: null
    401Unauthorized:
      description: Gagal Otorisasi (Unauthorized). Token JWT kosong, salah ketik, atau masa berlaku token sudah kedaluwarsa.
      content:
        application/json:
          schema:
            type: object
            properties:
              success:
                type: boolean
                example: false
              message:
                type: string
                example: Token otentikasi tidak valid atau telah kedaluwarsa. Silakan lakukan login ulang.
    403Forbidden:
      description: Hak Akses Ditolak (Forbidden). Token valid tetapi tingkatan role akun tidak memiliki izin mengeksekusi endpoint ini.
      content:
        application/json:
          schema:
            type: object
            properties:
              success:
                type: boolean
                example: false
              message:
                type: string
                example: Akun Anda tidak memiliki hak akses (privilege) untuk menjalankan aksi operasi ini.
    404NotFound:
      description: Data Tidak Ditemukan (Not Found). ID parameter yang dicari tidak ada di table atau sudah dihapus permanen.
      content:
        application/json:
          schema:
            type: object
            properties:
              success:
                type: boolean
                example: false
              message:
                type: string
                example: Baris target data yang Anda minta tidak berhasil ditemukan pada sistem database.
    409Conflict:
      description: Konflik Data Duplikat (Conflict). Terjadi pelanggaran aturan unique constraint nilai database kembar.
      content:
        application/json:
          schema:
            type: object
            properties:
              success:
                type: boolean
                example: false
              message:
                type: string
                example: Terjadi bentrok data. Nilai kode unik pengenal yang Anda masukkan sudah terdaftar oleh pengguna lain.
    422ValidationError:
      description: Gagal Validasi Form Isian (Unprocessable Entity). Ada field wajib belum diisi atau format tipe data masukan salah.
      content:
        application/json:
          schema:
            type: object
            properties:
              success:
                type: boolean
                example: false
              message:
                type: string
                example: Proses gagal. Beberapa parameter input form validasi tidak memenuhi prasyarat standard baku sistem.
              errors:
                type: object
                description: Daftar rincian eror field form isian yang wajib diperbaiki pengguna
                additionalProperties:
                  type: array
                  items:
                    type: string
                example:
                  username: ["The username field is required."]
                  role: ["The selected role is invalid. Allowed values are SUPER_ADMIN, DEVELOPER, VIEWER."]
    500InternalServerError:
      description: Kerusakan Internal Server (Internal Server Error). Terjadi crash code, database putus, atau kegagalan system fatal lainnya.
      content:
        application/json:
          schema:
            type: object
            properties:
              success:
                type: boolean
                example: false
              message:
                type: string
                example: Terjadi gangguan fatal pada server pusat. Silakan hubungi tim DevOps teknis terkait.
              errors:
                type: string
                example: Connection timeout to primary database cluster node.
```