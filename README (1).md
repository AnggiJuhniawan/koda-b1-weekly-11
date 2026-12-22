# KodaDesk — Weekly 11 Database Extension

KodaDesk merupakan aplikasi Helpdesk Management System untuk mengelola laporan permasalahan dan permintaan layanan internal perusahaan. Weekly 11 melanjutkan database Weekly 10 dengan menambahkan Approval Workflow, Notification System, dan Audit Logging.

**Database Reference (Weekly 10) —** [KodaDesk Database](https://github.com/AnggiJuhniawan/koda-b1-weekly-10)

## 1. Database Changes

Pertahankan seluruh tabel, relasi, dan data dari Weekly 10. Perubahan pada Weekly 11 meliputi tiga tabel baru dan satu kolom tambahan.

| Table | Changes | Description |
| --- | --- | --- |
| `categories` | Add column `requires_approval` | Menentukan apakah kategori layanan membutuhkan persetujuan supervisor. |
| `ticket_approvals` | Create table | Menyimpan pengajuan dan keputusan persetujuan ticket. |
| `notifications` | Create table | Menyimpan notifikasi yang dapat dibaca oleh pengguna melalui aplikasi. |
| `audit_logs` | Create table | Menyimpan catatan aktivitas penting pengguna dan sistem. |

## 2. Entity Relationship Diagram (ERD)

Diagram berikut menampilkan perluasan database Weekly 11. Tabel `users`, `tickets`, dan `categories` hanya ditampilkan sebagian untuk memperlihatkan hubungan dengan tabel baru. Seluruh kolom dan hubungan lainnya tetap mengikuti ERD Weekly 10.

```mermaid
erDiagram
    USERS ||--o{ NOTIFICATIONS : receives
    TICKETS o|--o{ NOTIFICATIONS : triggers
    USERS o|--o{ AUDIT_LOGS : performs
    TICKETS ||--o| TICKET_APPROVALS : requires
    USERS ||--o{ TICKET_APPROVALS : requests
    USERS o|--o{ TICKET_APPROVALS : decides
    CATEGORIES ||--o{ TICKETS : categorizes

    USERS {
        BIGINT id PK
    }

    TICKETS {
        BIGINT id PK
        BIGINT category_id FK
    }

    CATEGORIES {
        BIGINT id PK
        BOOLEAN requires_approval
    }

    NOTIFICATIONS {
        BIGINT id PK
        BIGINT user_id FK
        BIGINT ticket_id FK
        VARCHAR type
        VARCHAR title
        TEXT message
        BOOLEAN is_read
        TIMESTAMPTZ read_at
        TIMESTAMPTZ created_at
    }

    AUDIT_LOGS {
        BIGINT id PK
        BIGINT actor_id FK
        VARCHAR action
        VARCHAR entity_type
        VARCHAR entity_id
        TIMESTAMPTZ created_at
    }

    TICKET_APPROVALS {
        BIGINT id PK
        BIGINT ticket_id FK,UK
        BIGINT requested_by FK
        BIGINT decided_by FK
        VARCHAR status
        TEXT rejection_reason
        TIMESTAMPTZ requested_at
        TIMESTAMPTZ decided_at
        BIGINT version
    }
```

### Relationship

| From | To | Relationship | Description |
| --- | --- | --- | --- |
| `categories` | `tickets` | One-to-Many | Satu kategori dapat digunakan oleh banyak ticket. |
| `tickets` | `ticket_approvals` | One-to-Zero-or-One | Satu ticket memiliki maksimal satu pengajuan approval. Ticket biasa tidak membutuhkan pengajuan. |
| `users` | `ticket_approvals.requested_by` | One-to-Many | Pengguna dapat mengajukan beberapa ticket yang membutuhkan approval. |
| `users` | `ticket_approvals.decided_by` | Many-to-One (optional dari approval) | Satu approval dapat belum memiliki pengambil keputusan, atau memiliki satu supervisor yang memutuskan. |
| `users` | `notifications` | One-to-Many | Satu pengguna dapat menerima banyak notifikasi. |
| `tickets` | `notifications` | Many-to-One (optional dari notification) | Notifikasi dapat berkaitan dengan satu ticket atau merupakan notifikasi umum tanpa ticket. |
| `users` | `audit_logs` | Many-to-One (optional dari audit log) | Audit log dapat dikaitkan dengan satu pengguna. Actor dapat kosong untuk aksi sistem atau login gagal ketika identitas pengguna tidak diketahui. |

## 3. Database Structure & Table Functions

Contoh data di bawah menggunakan ID development sebagai ilustrasi. Penamaan, nomor ticket, dan ID sebenarnya mengikuti data pada aplikasi masing-masing.

### Sample Users (Weekly 10)

| id | full_name | role |
| --- | --- | --- |
| 101 | Rani | REQUESTER |
| 102 | Dimas | SUPERVISOR |
| 103 | Bayu | AGENT |
| 104 | Maya | ADMIN |

Dimas dan Bayu merupakan anggota IT Support. Dimas bertanggung jawab sebagai supervisor, sedangkan Bayu bertugas sebagai agent. Role dan membership tetap menggunakan relasi dari Weekly 10.

### 3.1. Categories

Tabel `categories` merupakan tabel yang sudah tersedia pada Weekly 10. Tambahkan kolom `requires_approval` untuk menentukan bahwa sebuah permintaan layanan perlu mendapat persetujuan terlebih dahulu.

| Column | Data Type | Constraint | Description |
| --- | --- | --- | --- |
| requires_approval | BOOLEAN | NOT NULL, DEFAULT FALSE | Menentukan apakah ticket baru pada kategori tersebut membutuhkan approval. |

#### Business Rules

- Jika `requires_approval = false`, ticket mengikuti proses normal dari Weekly 10.
- Jika `requires_approval = true`, sistem membuat satu record di `ticket_approvals` dengan status `PENDING` ketika ticket dibuat.
- Ticket dan record approval disimpan dalam satu transaksi.
- Ticket tetap memiliki status awal `OPEN` dan agent belum dapat memulai pekerjaan sebelum approval disetujui.
- ADMIN mengelola konfigurasi kategori.
- Konfigurasi approval berlaku pada saat ticket dibuat. Untuk menjaga konsistensi ticket lama, keberadaan record `ticket_approvals` menjadi penanda kebutuhan approval pada ticket tersebut. Mengubah konfigurasi kategori tidak menghapus approval yang sudah ada atau otomatis membuat approval untuk ticket lama.

#### Example Data

| id | name | requires_approval |
| --- | --- | --- |
| 10 | Hardware Repair | false |
| 11 | Access Request | true |
| 12 | Asset Request | true |

Contohnya, laporan laptop rusak dapat langsung ditangani setelah assignment. Permintaan akses VPN atau laptop baru harus mendapatkan persetujuan supervisor terlebih dahulu.

### 3.2. Ticket Approvals

Tabel `ticket_approvals` menyimpan pengajuan approval dan keputusan supervisor terhadap ticket yang membutuhkan persetujuan. Weekly 11 menggunakan single-level approval, sehingga setiap ticket memiliki maksimal satu record approval.

| Column | Data Type | Constraint | Description |
| --- | --- | --- | --- |
| id | BIGINT | PK | ID unik pengajuan approval. |
| ticket_id | BIGINT | FK → tickets.id, UNIQUE, NOT NULL | Ticket yang membutuhkan persetujuan. Constraint UNIQUE mencegah dua pengajuan untuk satu ticket. |
| requested_by | BIGINT | FK → users.id, NOT NULL | ID requester yang mengajukan ticket. Diambil dari identitas pengguna yang terautentikasi. |
| decided_by | BIGINT | FK → users.id, NULLABLE | ID supervisor yang menyetujui atau menolak pengajuan. NULL selama belum diputuskan. |
| status | VARCHAR(30) | NOT NULL, DEFAULT PENDING | Status pengajuan approval. |
| rejection_reason | TEXT | NULLABLE | Alasan penolakan. Wajib jika status REJECTED. |
| requested_at | TIMESTAMPTZ | NOT NULL | Waktu pengajuan dibuat. |
| decided_at | TIMESTAMPTZ | NULLABLE | Waktu supervisor memberikan keputusan. |
| version | BIGINT | NOT NULL, DEFAULT 0 | Versi data untuk optimistic locking menggunakan `@Version`. |

#### Approval Status

| Status | Description |
| --- | --- |
| `PENDING` | Pengajuan telah dibuat dan menunggu keputusan supervisor. |
| `APPROVED` | Pengajuan telah disetujui. Agent dapat memulai pekerjaan setelah assignment dan validasi hak akses. |
| `REJECTED` | Pengajuan ditolak. Agent tidak dapat memulai pekerjaan. |

#### Business Rules

- Supervisor hanya dapat memberikan keputusan pada ticket dalam support team yang menjadi tanggung jawabnya.
- Supervisor tidak dapat menyetujui pengajuan miliknya sendiri.
- Keputusan hanya dapat diberikan pada approval berstatus `PENDING` dan ticket yang masih `OPEN`.
- Status akhir `APPROVED` dan `REJECTED` tidak dapat diproses kembali.
- Gunakan optimistic locking dan HTTP 409 Conflict untuk mencegah dua supervisor memproses approval yang sama. Sinkronkan pula keputusan approval dengan proses Cancel menggunakan lock atau pemeriksaan versi pada ticket yang sama agar validasi status tidak menggunakan data lama.
- Simpan keputusan approval, Ticket History, dan Audit Log dalam satu transaksi. Terbitkan event di dalam transaksi bisnis dan proses notifikasi setelah transaksi berhasil.
- Penolakan tidak otomatis mengubah Ticket Status menjadi `CANCELLED`. Ticket tetap `OPEN` sampai dibatalkan sesuai lifecycle Weekly 10.
- Jika ticket dibatalkan ketika approval masih menunggu keputusan, simpan record approval sebagai riwayat dan jangan tampilkan sebagai pengajuan yang masih dapat diproses. Validasi status ticket sebelum memutuskan approval.

#### Example Data (Tickets)

Berikut contoh kondisi ticket setelah beberapa aktivitas telah dilakukan. Data ticket tetap disimpan pada tabel `tickets` dari Weekly 10.

| id | ticket_number | title | requester_id | category_id | assignee_id | status |
| --- | --- | --- | --- | --- | --- | --- |
| 501 | KD-0501 | Laptop tidak menyala | 101 | 10 | NULL | OPEN |
| 502 | KD-0502 | Permintaan akses VPN | 101 | 11 | 103 | RESOLVED |
| 503 | KD-0503 | Permintaan laptop baru | 101 | 12 | NULL | OPEN |
| 504 | KD-0504 | Permintaan akses ERP | 101 | 11 | NULL | OPEN |

#### Example Data (Ticket Approvals)

| id | ticket_id | requested_by | decided_by | status | rejection_reason | requested_at | decided_at | version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 502 | 101 | 102 | APPROVED | NULL | 2026-12-22 09:00+07 | 2026-12-22 09:10+07 | 1 |
| 2 | 503 | 101 | 102 | REJECTED | Laptop existing masih layak digunakan. | 2026-12-22 09:05+07 | 2026-12-22 09:20+07 | 1 |
| 3 | 504 | 101 | NULL | PENDING | NULL | 2026-12-22 09:30+07 | NULL | 0 |

Ticket 501 tidak memiliki record approval karena kategorinya tidak membutuhkan persetujuan. Ticket 502 sudah disetujui dan berhasil ditangani. Ticket 503 ditolak, sedangkan ticket 504 masih menunggu keputusan.

### 3.3. Notifications

Tabel `notifications` menyimpan notifikasi di dalam aplikasi (in-app notification). Data ini dapat digunakan untuk menampilkan notification bell, unread count, daftar notifikasi, dan link menuju detail ticket pada frontend React.

| Column | Data Type | Constraint | Description |
| --- | --- | --- | --- |
| id | BIGINT | PK | ID unik notifikasi. |
| user_id | BIGINT | FK → users.id, NOT NULL | Pengguna penerima notifikasi. |
| ticket_id | BIGINT | FK → tickets.id, NULLABLE | Ticket yang berkaitan dengan notifikasi. NULL jika notifikasi bersifat umum. |
| type | VARCHAR(50) | NOT NULL | Jenis kejadian yang menghasilkan notifikasi. |
| title | VARCHAR(150) | NOT NULL | Judul singkat notifikasi. |
| message | TEXT | NOT NULL | Isi pesan yang ditampilkan kepada pengguna. |
| is_read | BOOLEAN | NOT NULL, DEFAULT FALSE | Menandakan apakah notifikasi sudah dibaca. |
| read_at | TIMESTAMPTZ | NULLABLE | Waktu pertama kali notifikasi dibaca. |
| created_at | TIMESTAMPTZ | NOT NULL | Waktu notifikasi dibuat. |

#### Notification Types

| Type | Event | Recipient |
| --- | --- | --- |
| `TICKET_CREATED` | Ticket baru berhasil dibuat. | Requester |
| `TICKET_ASSIGNED` | Supervisor menugaskan agent. | Assigned Agent |
| `TICKET_REASSIGNED` | Supervisor mengganti agent. | Agent yang baru ditugaskan |
| `TICKET_STATUS_CHANGED` | Status ticket berubah, misalnya Start Working atau Hold. | Requester atau agent sesuai aktivitas |
| `NEW_PUBLIC_REPLY` | Ada public reply baru pada ticket. | Requester atau agent yang dituju |
| `TICKET_RESOLVED` | Agent menyelesaikan ticket. | Requester |
| `TICKET_REOPENED` | Requester membuka kembali ticket. | Assigned Agent |
| `APPROVAL_REQUESTED` | Ada pengajuan approval baru. | Supervisor yang berwenang |
| `APPROVAL_APPROVED` | Pengajuan berhasil disetujui. | Requester |
| `APPROVAL_REJECTED` | Pengajuan ditolak. | Requester |

Penerima pada tabel di atas merupakan contoh mapping. Jika satu event membutuhkan notifikasi untuk beberapa pengguna, buat satu record per penerima dan validasi scope akses masing-masing. Gunakan jenis event yang lebih spesifik untuk Resolve dan Reopen agar penerima tidak memperoleh dua notifikasi untuk kejadian yang sama.

#### Example Data

| id | user_id | ticket_id | type | title | message | is_read | read_at | created_at |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 102 | 502 | APPROVAL_REQUESTED | Approval Requested | KD-0502 membutuhkan persetujuan. | true | 2026-12-22 09:08+07 | 2026-12-22 09:00+07 |
| 2 | 101 | 502 | APPROVAL_APPROVED | Approval Approved | Permintaan akses VPN disetujui. | true | 2026-12-22 09:12+07 | 2026-12-22 09:10+07 |
| 3 | 103 | 502 | TICKET_ASSIGNED | Ticket Assigned | Anda ditugaskan menangani KD-0502. | true | 2026-12-22 09:16+07 | 2026-12-22 09:15+07 |
| 4 | 101 | 503 | APPROVAL_REJECTED | Approval Rejected | Permintaan laptop baru ditolak. | false | NULL | 2026-12-22 09:20+07 |
| 5 | 102 | 504 | APPROVAL_REQUESTED | Approval Requested | KD-0504 membutuhkan persetujuan. | false | NULL | 2026-12-22 09:30+07 |
| 6 | 101 | 502 | TICKET_RESOLVED | Ticket Resolved | KD-0502 telah diselesaikan. | false | NULL | 2026-12-22 10:00+07 |

Pada contoh data ini, Rani (user ID 101) memiliki dua notifikasi yang belum dibaca, yaitu ID 4 dan 6. Saat membuka notifikasi 6, sistem mengubah `is_read` menjadi `true` dan mengisi `read_at`. Jumlah unread notification kemudian berkurang menjadi satu.

#### Business Rules

- Pengguna hanya dapat membaca dan mengubah status baca notifikasi miliknya sendiri.
- Isi notifikasi tidak boleh membocorkan internal note atau data ticket di luar izin pengguna. Akses detail ticket tetap divalidasi oleh backend.
- Mark as Read dan Mark All as Read mengubah `is_read` dan `read_at` secara bersamaan. Pemanggilan ulang terhadap notifikasi yang sudah dibaca tidak mengubah waktu baca awal.
- Terbitkan Spring Application Event di dalam transaksi bisnis setelah perubahan data disiapkan. Listener `AFTER_COMMIT` menyimpan in-app notification melalui transaksi baru yang terpisah.
- Pengiriman email eksternal dapat diproses di background dengan batas timeout dan retry, di luar transaksi bisnis utama. Minimal pada Ticket Assigned dan Ticket Resolved.
- Kolom `is_read` dan `read_at` menunjukkan aktivitas baca di aplikasi. Keduanya tidak digunakan sebagai status pengiriman email.

Untuk integrasi eksternal, gunakan identifier event yang stabil sebagai idempotency key bila provider mendukungnya. Skema sederhana ini hanya menyimpan notifikasi aplikasi. Pelacakan status pengiriman, rekonsiliasi, dan pemulihan setelah restart secara persisten dapat dikembangkan melalui outbox atau penyimpanan delivery status apabila diperlukan. Event `AFTER_COMMIT` saja belum menjamin delivery yang tahan terhadap crash.

### 3.4. Audit Logs

Tabel `audit_logs` menyimpan catatan aktivitas penting dalam sistem agar administrator dapat mengetahui siapa yang melakukan aktivitas, aksi apa yang dilakukan, terhadap data mana, dan kapan aktivitas tersebut terjadi.

| Column | Data Type | Constraint | Description |
| --- | --- | --- | --- |
| id | BIGINT | PK | ID unik audit log. |
| actor_id | BIGINT | FK → users.id, NULLABLE | ID pengguna yang melakukan aktivitas. NULL jika pengguna tidak diketahui atau aktivitas dilakukan oleh sistem. |
| action | VARCHAR(100) | NOT NULL | Kode aktivitas yang terjadi, misalnya TICKET_ASSIGNED. |
| entity_type | VARCHAR(100) | NOT NULL | Jenis resource yang berkaitan dengan aktivitas, misalnya TICKET atau USER. |
| entity_id | VARCHAR(100) | NULLABLE | ID atau referensi resource. Dapat berupa angka dalam bentuk string atau kode laporan. NULL jika tidak ada resource yang dapat diidentifikasi. |
| created_at | TIMESTAMPTZ | NOT NULL | Waktu aktivitas dicatat. |

#### Example Data

| id | actor_id | action | entity_type | entity_id | created_at |
| --- | --- | --- | --- | --- | --- |
| 1 | 101 | LOGIN_SUCCESS | USER | 101 | 2026-12-22 08:55+07 |
| 2 | NULL | LOGIN_FAILED | USER | NULL | 2026-12-22 08:57+07 |
| 3 | 102 | APPROVAL_APPROVED | TICKET_APPROVAL | 1 | 2026-12-22 09:10+07 |
| 4 | 102 | TICKET_ASSIGNED | TICKET | 502 | 2026-12-22 09:15+07 |
| 5 | 102 | APPROVAL_REJECTED | TICKET_APPROVAL | 2 | 2026-12-22 09:20+07 |
| 6 | 103 | TICKET_STATUS_CHANGED | TICKET | 502 | 2026-12-22 10:00+07 |
| 7 | 104 | REPORT_EXPORT_REQUESTED | REPORT | TICKET | 2026-12-22 10:15+07 |

Sebagai contoh, audit log ID 4 menunjukkan bahwa Dimas (actor ID 102) melakukan assignment terhadap ticket ID 502 pada pukul 09.15 WIB.

`entity_id` tidak menggunakan foreign key karena satu audit log dapat merujuk ke beberapa jenis resource yang berasal dari tabel berbeda. Backend menentukan `entity_type` dan `entity_id` berdasarkan aktivitas yang dijalankan.

#### Audited Actions

| Entity Type | Action |
| --- | --- |
| USER | LOGIN_SUCCESS, LOGIN_FAILED, USER_ROLE_CHANGED, USER_ACTIVATED, USER_DEACTIVATED |
| SUPPORT_TEAM | SUPPORT_TEAM_CHANGED |
| CATEGORY | CATEGORY_CREATED, CATEGORY_UPDATED |
| TICKET | TICKET_ASSIGNED, TICKET_REASSIGNED, TICKET_STATUS_CHANGED |
| TICKET_APPROVAL | APPROVAL_APPROVED, APPROVAL_REJECTED |
| REPORT | REPORT_EXPORT_REQUESTED |

#### Business Rules

- Audit Log bersifat append-only melalui aplikasi. ADMIN dapat melihat, mencari, memfilter, dan melakukan pagination, tanpa API untuk mengubah atau menghapus record.
- Untuk perubahan data bisnis yang berhasil, simpan Audit Log dalam transaksi yang sama dengan perubahan bisnis. Jika transaksi rollback, catatan keberhasilan tersebut juga harus rollback.
- Catat login gagal dan permintaan export yang diizinkan melalui transaksi pencatatan yang sesuai. LOGIN_FAILED tetap tersimpan walaupun autentikasi ditolak. REPORT_EXPORT_REQUESTED mencatat permintaan, sehingga tidak menyatakan bahwa pengiriman seluruh file telah berhasil.
- Jangan menyimpan password, password hash, JWT, API key, atau informasi sensitif pada audit log.

#### Audit Log vs Ticket History vs Notification

| Table | Purpose | Example |
| --- | --- | --- |
| `ticket_histories` (Weekly 10) | Menampilkan riwayat perubahan dan penanganan suatu ticket. | KD-0502 berubah dari IN_PROGRESS menjadi RESOLVED beserta detail aktivitas. |
| `audit_logs` | Mencatat actor, action, resource, dan waktu aktivitas untuk pengawasan sistem. | Agent melakukan TICKET_STATUS_CHANGED terhadap ticket 502. |
| `notifications` | Menyampaikan pemberitahuan kepada pengguna tertentu. | Rani menerima pesan bahwa KD-0502 telah diselesaikan. |

## 4. PostgreSQL Migration

Tambahkan file Flyway pada folder `src/main/resources/db/migration/` dengan versi berikutnya yang tersedia. Contohnya, jika migration terakhir Weekly 10 adalah `V5__...`, nama file tambahan dapat menggunakan `V6__weekly11_database_extension.sql`.

SQL berikut mengasumsikan tabel pada ERD Weekly 10 sudah ada menggunakan nama `users`, `tickets`, dan `categories` pada schema database yang sama, dengan primary key `id` bertipe BIGINT. Cocokkan nama tabel, tipe kolom, dan nomor versi dengan migration pada project masing-masing sebelum dijalankan.

```sql
-- 1. Add approval configuration to existing categories.
ALTER TABLE categories
    ADD COLUMN requires_approval BOOLEAN NOT NULL DEFAULT FALSE;

-- 2. Create approval table.
CREATE TABLE ticket_approvals (
    id BIGINT GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    ticket_id BIGINT NOT NULL UNIQUE REFERENCES tickets(id) ON DELETE RESTRICT,
    requested_by BIGINT NOT NULL REFERENCES users(id) ON DELETE RESTRICT,
    decided_by BIGINT REFERENCES users(id) ON DELETE RESTRICT,
    status VARCHAR(30) NOT NULL DEFAULT 'PENDING',
    rejection_reason TEXT,
    requested_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    decided_at TIMESTAMPTZ,
    version BIGINT NOT NULL DEFAULT 0,

    CONSTRAINT chk_ticket_approvals_status
        CHECK (status IN ('PENDING', 'APPROVED', 'REJECTED')),

    CONSTRAINT chk_ticket_approvals_decision
        CHECK (
            (status = 'PENDING'
                AND decided_by IS NULL
                AND decided_at IS NULL
                AND rejection_reason IS NULL)
            OR
            (status = 'APPROVED'
                AND decided_by IS NOT NULL
                AND decided_at IS NOT NULL
                AND rejection_reason IS NULL)
            OR
            (status = 'REJECTED'
                AND decided_by IS NOT NULL
                AND decided_at IS NOT NULL
                AND rejection_reason IS NOT NULL
                AND LENGTH(BTRIM(rejection_reason)) > 0)
        ),

    CONSTRAINT chk_ticket_approvals_no_self_approval
        CHECK (status <> 'APPROVED' OR decided_by <> requested_by),

    CONSTRAINT chk_ticket_approvals_decision_time
        CHECK (decided_at IS NULL OR decided_at >= requested_at),

    CONSTRAINT chk_ticket_approvals_version
        CHECK (version >= 0)
);

-- 3. Create in-app notification table.
CREATE TABLE notifications (
    id BIGINT GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    user_id BIGINT NOT NULL REFERENCES users(id) ON DELETE RESTRICT,
    ticket_id BIGINT REFERENCES tickets(id) ON DELETE RESTRICT,
    type VARCHAR(50) NOT NULL,
    title VARCHAR(150) NOT NULL,
    message TEXT NOT NULL,
    is_read BOOLEAN NOT NULL DEFAULT FALSE,
    read_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT chk_notifications_read_state
        CHECK (
            (is_read = FALSE AND read_at IS NULL)
            OR
            (is_read = TRUE AND read_at IS NOT NULL
                AND read_at >= created_at)
        )
);

-- 4. Create audit log table.
CREATE TABLE audit_logs (
    id BIGINT GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    actor_id BIGINT REFERENCES users(id) ON DELETE RESTRICT,
    action VARCHAR(100) NOT NULL,
    entity_type VARCHAR(100) NOT NULL,
    entity_id VARCHAR(100),
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);

-- 5. Indexes for foreign keys, notification lists,
--    pending approvals, and audit log filters.
CREATE INDEX idx_ticket_approvals_requested_by
    ON ticket_approvals (requested_by);

CREATE INDEX idx_ticket_approvals_decided_by
    ON ticket_approvals (decided_by);

CREATE INDEX idx_ticket_approvals_status_requested_at
    ON ticket_approvals (status, requested_at DESC, id DESC);

CREATE INDEX idx_notifications_user_created_at
    ON notifications (user_id, created_at DESC, id DESC);

CREATE INDEX idx_notifications_user_unread
    ON notifications (user_id) WHERE is_read = FALSE;

CREATE INDEX idx_notifications_ticket_id
    ON notifications (ticket_id);

CREATE INDEX idx_audit_logs_created_at
    ON audit_logs (created_at DESC, id DESC);

CREATE INDEX idx_audit_logs_actor_id
    ON audit_logs (actor_id);

CREATE INDEX idx_audit_logs_entity
    ON audit_logs (entity_type, entity_id, created_at DESC, id DESC);
```

### Migration Notes

- `PRIMARY KEY` memberikan identitas unik pada setiap record. `GENERATED BY DEFAULT AS IDENTITY` menghasilkan ID secara otomatis pada PostgreSQL.
- `FOREIGN KEY` menjaga validitas relasi dengan tabel dari Weekly 10. `ON DELETE RESTRICT` mencegah penghapusan data induk yang masih dirujuk.
- `UNIQUE (ticket_id)` pada approval menjamin maksimal satu record pengajuan untuk tiap ticket. PostgreSQL juga membuat index unik atas kolom tersebut.
- `CHECK` menjaga nilai status dan kelengkapan data keputusan. Hak akses, team membership, dan state transition tetap divalidasi pada Service Layer.
- Gunakan `TIMESTAMPTZ` untuk waktu kejadian. Aplikasi dapat menyimpan waktu secara konsisten dan menampilkan waktu dalam zona waktu pengguna, seperti WIB.
- Index membantu query yang sering digunakan. Evaluasi query menggunakan `EXPLAIN ANALYZE` dengan volume data yang representatif sebelum menambahkan index lain.
- Pertahankan konfigurasi Hibernate `ddl-auto: validate`. Gunakan Flyway untuk perubahan struktur database. Jangan mengubah migration yang sudah diterapkan.
- Gunakan development seeding terpisah untuk konfigurasi dan contoh data. Jangan memasukkan ID, akun, atau ticket contoh ke migration schema production.

## 5. Approval & Notification Flow

### 5.1. Create Ticket

```mermaid
flowchart TD
    A["Requester membuat ticket"] --> B["Baca konfigurasi category"]
    B --> C{"Requires approval?"}
    C -->|No| D["Ticket OPEN tanpa approval"]
    C -->|Yes| E["Ticket OPEN dan approval PENDING"]
    D --> F["Publish event dan commit transaksi"]
    E --> F
    F --> G["Proses notifikasi setelah commit"]
    F --> H["Ticket tersedia pada support team"]
```

### 5.2. Approval Decision

```mermaid
flowchart TD
    A["Supervisor membuka pengajuan"] --> B["Validasi team, actor, status, version"]
    B --> C{"Keputusan"}
    C -->|Approve| D["Approval APPROVED"]
    C -->|Reject| E["Approval REJECTED"]
    D --> F["Simpan approval, history, audit"]
    E --> F
    F --> G["Publish event dan commit transaksi"]
    G --> H["Notifikasi requester setelah commit"]
```

Approval dan Ticket Status merupakan dua atribut berbeda. Assignment dan keputusan approval tidak langsung memulai pekerjaan. Ticket berubah menjadi `IN_PROGRESS` hanya ketika agent menjalankan Start Working sesuai aturan.

| Ticket Status | Approval Status | Action Start Working |
| --- | --- | --- |
| OPEN | Tidak membutuhkan approval | Diizinkan untuk assigned agent. |
| OPEN | PENDING | Ditolak. |
| OPEN | APPROVED | Diizinkan untuk assigned agent. |
| OPEN | REJECTED | Ditolak. |

### 5.3. Example — Request VPN Access

| Step | Actor / Process | Database Changes |
| --- | --- | --- |
| 1 | Rani membuat ticket KD-0502 pada category Access Request. | `tickets` → OPEN, `ticket_approvals` → PENDING, dan pencatatan Ticket History. |
| 2 | Transaksi pembuatan ticket berhasil. | `notifications` → APPROVAL_REQUESTED untuk Dimas. |
| 3 | Dimas menyetujui pengajuan. | `ticket_approvals` → APPROVED, version bertambah dari 0 menjadi 1, `audit_logs` → APPROVAL_APPROVED, dan Ticket History. |
| 4 | Event persetujuan diproses. | `notifications` → APPROVAL_APPROVED untuk Rani. |
| 5 | Dimas menugaskan Bayu. | `tickets` → assignee Bayu, status tetap OPEN, serta Ticket History dan TICKET_ASSIGNED pada `audit_logs`. |
| 6 | Event assignment diproses. | `notifications` → TICKET_ASSIGNED untuk Bayu, dilanjutkan pengiriman email. |
| 7 | Bayu mulai mengerjakan ticket. | Ticket berubah menjadi IN_PROGRESS setelah Service memvalidasi assignment dan approval, serta mencatat history dan audit. |
| 8 | Bayu menyelesaikan pekerjaan. | Ticket berubah menjadi RESOLVED, resolution summary dan waktu penyelesaian tersimpan, serta Ticket History dan audit. Setelah commit, sistem membuat notifikasi TICKET_RESOLVED dan mengirim email. |
| 9 | Rani mengonfirmasi penyelesaian. | Ticket berubah menjadi CLOSED sesuai lifecycle Weekly 10. |

Contoh data pada bagian sebelumnya adalah snapshot sebelum langkah 9 dilakukan. Contoh tersebut menampilkan beberapa record utama agar hubungan antar tabel mudah dipahami.

## 6. Example SQL Queries

Contoh query berikut menggunakan ID development pada bagian 3. Pada implementasi Spring Boot, gunakan parameter binding, ambil identitas pengguna dari authentication context, dan batasi query berdasarkan hak akses.

### Get My Notifications

```sql
SELECT id, ticket_id, type, title, message, is_read, read_at, created_at
FROM notifications
WHERE user_id = 101
ORDER BY created_at DESC, id DESC
LIMIT 10;
```

### Get Unread Notification Count

```sql
SELECT COUNT(*) AS unread_count
FROM notifications
WHERE user_id = 101
  AND is_read = FALSE;
```

Berdasarkan contoh data, hasil query adalah `2`.

### Mark Notification as Read

```sql
UPDATE notifications
SET is_read = TRUE,
    read_at = CURRENT_TIMESTAMP
WHERE id = 6
  AND user_id = 101
  AND is_read = FALSE;
```

Setelah berhasil, unread count Rani menjadi `1`. Mark All as Read dapat menggunakan kondisi `user_id` dan `is_read = FALSE` yang sama tanpa membatasi ID notifikasi.

### Get Ticket Audit Logs

```sql
SELECT id, actor_id, action, entity_type, entity_id, created_at
FROM audit_logs
WHERE entity_type = 'TICKET'
  AND entity_id = '502'
ORDER BY created_at DESC, id DESC;
```

Hanya ADMIN yang boleh menjalankan fitur pencarian audit melalui API. Pencarian pengajuan approval dan Approval Report harus menggunakan relasi ticket serta pembatasan support team dari Weekly 10 agar tidak membocorkan data di luar scope.

## 7. Database Validation

Pastikan hasil implementasi memenuhi skenario berikut.

| Scenario | Expected Result |
| --- | --- |
| Membuat ticket biasa | Ticket OPEN tanpa record approval. |
| Membuat ticket yang membutuhkan approval | Ticket OPEN dan satu record approval PENDING tersimpan dalam transaksi yang sama. |
| Menambahkan dua approval pada ticket yang sama | Ditolak oleh UNIQUE constraint. |
| Mengubah approval menjadi REJECTED tanpa alasan | Ditolak oleh validasi dan CHECK constraint. |
| Agent mencoba Start Working sebelum approval disetujui | Ditolak oleh business validation. |
| Dua supervisor memberi keputusan pada approval yang sama | Hanya satu keputusan berhasil. Request kedua menerima HTTP 409 Conflict. |
| Pencatatan audit perubahan bisnis gagal | Transaksi perubahan bisnis rollback. |
| Transaksi utama gagal | Event tidak menghasilkan notifikasi dari transaksi yang rollback. |
| Email provider gagal setelah commit | Perubahan ticket atau approval yang sudah berhasil tetap tersimpan. |
| Pengguna mencoba membaca notifikasi milik pengguna lain | Ditolak oleh resource ownership validation. |
| Pengguna tanpa role ADMIN mengakses audit logs | Ditolak oleh authorization. |
| Menjalankan migration pada database kosong setelah migration Weekly 10 | Tabel dan kolom baru terbentuk, dan Hibernate schema validation berhasil. |

