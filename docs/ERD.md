# ERD — Go Survey Backend

Backend survey konsumen kredit kendaraan untuk tim marketing (Spring Boot + MSSQL + Flyway).

## Diagram

```mermaid
erDiagram
    USERS ||--o{ SURVEY : "membuat"
    SURVEY ||--|| KONSUMEN : "punya"
    SURVEY ||--|| DATA_RUMAH : "punya"
    SURVEY ||--|| DATA_KENDARAAN : "punya"
    SURVEY ||--o| DATA_USAHA : "punya (opsional)"

    MASTER_ANSWER_GROUP ||--o{ MASTER_ANSWER : "berisi"
    MASTER_ANSWER_GROUP ||--o{ MASTER_QUESTION : "dipakai oleh"

    MASTER_VEHICLE_BRAND ||--o{ MASTER_VEHICLE_TYPE : "punya tipe"

    MASTER_ANSWER ||--o{ KONSUMEN : "pekerjaan / lama_kerja / bukti_pekerjaan"
    MASTER_ANSWER ||--o{ DATA_RUMAH : "bukti_rumah / kepemilikan_rumah"
    MASTER_ANSWER ||--o{ DATA_KENDARAAN : "tujuan_kredit"
    MASTER_ANSWER ||--o{ DATA_USAHA : "kepemilikan_tempat_usaha / lama_usaha"

    MASTER_VEHICLE_BRAND ||--o{ DATA_KENDARAAN : "dipilih"
    MASTER_VEHICLE_TYPE ||--o{ DATA_KENDARAAN : "dipilih"

    USERS {
        bigint id PK
        varchar username UK
        varchar password_hash
        varchar nama
        varchar role
        bit is_active
        datetime2 created_at
    }

    MASTER_ANSWER_GROUP {
        bigint id PK
        varchar group_code UK "GRP_DURASI, GRP_PEKERJAAN, ..."
        varchar group_name
    }

    MASTER_QUESTION {
        bigint id PK
        varchar code UK "LK001, PK001, BR001, ..."
        varchar field_key "lama_kerja, pekerjaan, bukti_rumah, ..."
        varchar entity_name "KONSUMEN/RUMAH/KENDARAAN/USAHA"
        varchar question_text
        bigint group_id FK
        bit is_active
    }

    MASTER_ANSWER {
        bigint id PK
        varchar code "A001, A002, ..."
        bigint group_id FK
        varchar value
        int sort_order
        bit is_active
    }

    MASTER_VEHICLE_BRAND {
        bigint id PK
        varchar code UK
        varchar name
    }

    MASTER_VEHICLE_TYPE {
        bigint id PK
        bigint brand_id FK
        varchar code
        varchar name
    }

    SURVEY {
        bigint id PK
        bigint marketing_id FK
        bit status
        datetime2 created_at
        datetime2 updated_at
    }

    KONSUMEN {
        bigint id PK
        bigint survey_id FK
        varchar nama
        int umur
        bigint pekerjaan_answer_id FK
        varchar jabatan
        decimal penghasilan
        bigint lama_kerja_answer_id FK
        bigint bukti_pekerjaan_answer_id FK
        varchar bukti_pekerjaan_foto_path
        varchar alamat
        varchar kondisi_rumah
        bit has_usaha
    }

    DATA_RUMAH {
        bigint id PK
        bigint survey_id FK
        bigint bukti_rumah_answer_id FK
        varchar bukti_rumah_foto_path
        bigint kepemilikan_rumah_answer_id FK
        int lama_tinggal_tahun
    }

    DATA_KENDARAAN {
        bigint id PK
        bigint survey_id FK
        bigint brand_id FK
        bigint type_id FK
        int tahun
        varchar warna
        bigint tujuan_kredit_answer_id FK
    }

    DATA_USAHA {
        bigint id PK
        bigint survey_id FK
        varchar nama_usaha
        bigint kepemilikan_tempat_usaha_answer_id FK
        bigint lama_usaha_answer_id FK
        decimal omzet
        varchar foto_usaha_path
    }
```

## Keputusan Desain

1. **Normalized, bukan EAV.** Semua field survey adalah kolom biasa di `konsumen` / `data_rumah` / `data_kendaraan` / `data_usaha`. Field dropdown menyimpan FK ke `master_answer`. Bentuk `{codeQuestion, codeAnswer, value}` di response API disusun saat query (join), bukan disimpan begitu di tabel.
2. **`master_answer_group`** memungkinkan satu set jawaban (misal grup durasi `<1 / 1-3 / 3-5 / 5-10 / >10 tahun`) dipakai bersama oleh beberapa `master_question` (`lama_kerja` di konsumen dan `lama_usaha` di usaha), tanpa duplikasi data jawaban.
3. **`master_question.field_key`** adalah kunci teknis (bukan ditampilkan ke user) yang dipakai backend untuk tahu kolom FK mana yang direpresentasikan question tersebut saat membangun response (mis. `field_key='pekerjaan'` ↔ `konsumen.pekerjaan_answer_id`).
4. **Relasi kendaraan**: `master_vehicle_brand` 1—N `master_vehicle_type`. `data_kendaraan` menyimpan FK ke `brand_id` dan `type_id` (bukan text bebas), sehingga bisa dipakai dropdown bertingkat (pilih merk → tipe muncul sesuai merk).
5. **`data_usaha` opsional** — hanya dibuat kalau `konsumen.has_usaha = true`. Kalau tidak, tidak ada baris untuk survey tersebut (bukan baris kosong).
6. **Foto** disimpan sebagai file di folder lokal `uploads/{kategori}/`, path relatif disimpan di kolom `*_foto_path` (bukan BLOB/base64 di DB). Kategori yang butuh foto: `rumah`, `usaha`, `pekerjaan`.

## Daftar Kode (contoh awal, lengkap ada di seed Flyway)

| field_key | code question | group_code | contoh jawaban |
|---|---|---|---|
| pekerjaan | PK001 | GRP_PEKERJAAN | Karyawan(A001) / PNS(A002) / Wiraswasta(A003) / Profesional(A004) / IRT(A005) / Pengacara(A006) |
| lama_kerja | LK001 | GRP_DURASI | <1 Tahun(A001) / 1-3 Tahun(A002) / 3-5 Tahun(A003) / 5-10 Tahun(A004) / >10 Tahun(A005) |
| bukti_pekerjaan | BP001 | GRP_BUKTI_KERJA | SKK(A001) / Slip Gaji(A002) / ID Card(A003) / Kontrak Kerja(A004) |
| bukti_rumah | BR001 | GRP_BUKTI_RUMAH | SHM(A001) / AJB(A002) / Perjanjian Sewa(A003) / PBB(A004) |
| kepemilikan_rumah | KR001 | GRP_KEPEMILIKAN_RUMAH | Milik Sendiri(A001) / Sewa(A002) / Rumah Dinas(A003) / Menumpang(A004) |
| tujuan_kredit | TK001 | GRP_TUJUAN_KREDIT | Pribadi(A001) / Bisnis(A002) |
| kepemilikan_tempat_usaha | KU001 | GRP_KEPEMILIKAN_USAHA | Sewa(A001) / Milik Sendiri(A002) / ... |
| lama_usaha | LU001 | GRP_DURASI | (sama dengan lama_kerja, grup di-share) |

> `GRP_DURASI` dipakai ulang oleh `LK001` (lama_kerja) dan `LU001` (lama_usaha) — inilah contoh shared answer group.
