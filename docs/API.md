# API Documentation — Go Survey Backend

Base URL (local dev): `http://localhost:8080`

Dokumentasi interaktif (Swagger UI): `http://localhost:8080/swagger-ui.html`

## Autentikasi

Semua endpoint **kecuali** `/api/auth/**` butuh header:

```
Authorization: Bearer <token>
```

Token didapat dari `POST /api/auth/login`.

## Format Response

**Sukses:**
```json
{
  "success": true,
  "message": "Success",
  "data": { }
}
```

**Error:**
```json
{
  "message": "Format data tidak valid.",
  "errors": { "umur": "Umur minimal 17 tahun" }
}
```
`errors` hanya muncul untuk error validasi (400), bisa `null` untuk error lain.

| Status | Arti |
|---|---|
| 200 | Sukses (GET) |
| 201 | Sukses, data berhasil dibuat (POST) |
| 400 | Format data tidak valid / validasi gagal |
| 401 | Token tidak ada / tidak valid / expired, atau login gagal |
| 403 | Tidak punya izin (role tidak sesuai) |
| 404 | Data tidak ditemukan |
| 500 | Kesalahan server |

---

## 1. Auth

### POST /api/auth/register

Daftar akun marketing baru.

Request:
```json
{
  "username": "marketing1",
  "password": "password123",
  "nama": "Budi Santoso"
}
```

Validasi: `username` min 4 karakter, `password` min 8 karakter, `nama` wajib diisi.

Response `201`:
```json
{
  "success": true,
  "message": "Success",
  "data": {
    "id": 1,
    "username": "marketing1",
    "nama": "Budi Santoso",
    "role": "MARKETING"
  }
}
```

Response `400` (username sudah dipakai):
```json
{ "message": "Username sudah digunakan." }
```

```bash
curl -X POST http://localhost:8080/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"username":"marketing1","password":"password123","nama":"Budi Santoso"}'
```

### POST /api/auth/login

Request:
```json
{ "username": "marketing1", "password": "password123" }
```

Response `200`:
```json
{
  "success": true,
  "message": "Success",
  "data": {
    "token": "eyJhbGciOiJIUzI1NiJ9...",
    "nama": "Budi Santoso",
    "role": "MARKETING"
  }
}
```

Response `401`:
```json
{ "message": "Username atau password salah." }
```

```bash
curl -X POST http://localhost:8080/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"marketing1","password":"password123"}'
```

Token berlaku 8 jam (`app.jwt.expiration-ms` di `application.yaml` / `.env`).

---

## 2. Master Data

Dipakai untuk populate dropdown di sisi frontend, dan referensi kode saat input survey.

### GET /api/master/questions

Mengembalikan seluruh kombinasi pertanyaan-jawaban beserta kodenya.

Response `200`:
```json
{
  "success": true,
  "message": "Success",
  "data": [
    { "id": 1, "codeQuestion": "LK001", "codeAnswerId": "A001", "codeAnswerValue": "<1 Tahun", "status": true, "createdAt": "2026-07-03T15:00:00" },
    { "id": 2, "codeQuestion": "LK001", "codeAnswerId": "A002", "codeAnswerValue": "1-3 Tahun", "status": true, "createdAt": "2026-07-03T15:00:00" }
  ]
}
```

> Catatan: `codeAnswerId` untuk grup yang di-*share* antar pertanyaan (misal grup durasi dipakai `LK001` dan `LU001`) akan muncul berulang dengan `codeQuestion` berbeda — itu memang disengaja (lihat `docs/ERD.md`).

Referensi lengkap `field_key` → `codeQuestion` → contoh jawaban ada di tabel bagian 5 (Referensi Kode) di bawah.

### GET /api/master/vehicle-brands

```json
{ "success": true, "message": "Success", "data": [ { "id": 1, "code": "TYT", "name": "Toyota" } ] }
```

### GET /api/master/vehicle-brands/{id}/types

```json
{ "success": true, "message": "Success", "data": [ { "id": 1, "code": "AVZ", "name": "Avanza" } ] }
```

Response `404` kalau `id` merk tidak ada:
```json
{ "message": "Merk kendaraan tidak ditemukan." }
```

---

## 3. Survey

### POST /api/survey

Input survey baru. Request berupa **multipart/form-data** dengan 4 part:

| Part | Tipe | Wajib | Keterangan |
|---|---|---|---|
| `data` | JSON (`application/json`) | Ya | Data konsumen, rumah, kendaraan, usaha (lihat struktur di bawah) |
| `fotoBuktiPekerjaan` | file (jpeg/png, max 5MB) | Ya | Foto bukti pekerjaan konsumen |
| `fotoBuktiRumah` | file (jpeg/png, max 5MB) | Ya | Foto bukti kepemilikan rumah |
| `fotoUsaha` | file (jpeg/png, max 5MB) | Ya, hanya jika `konsumen.hasUsaha = true` | Foto bukti usaha |

Struktur `data`:
```json
{
  "konsumen": {
    "nama": "Testing Dua",
    "umur": 30,
    "pekerjaanAnswerCode": "A003",
    "jabatan": "Owner",
    "penghasilan": 15000000,
    "lamaKerjaAnswerCode": "A002",
    "buktiPekerjaanAnswerCode": "A002",
    "alamat": "Jl. Contoh No 1",
    "kondisiRumah": "Layak huni",
    "hasUsaha": true
  },
  "rumah": {
    "buktiRumahAnswerCode": "A002",
    "kepemilikanRumahAnswerCode": "A001",
    "lamaTinggalTahun": 5
  },
  "kendaraan": {
    "brandId": 1,
    "typeId": 1,
    "tahun": 2020,
    "warna": "Hitam",
    "tujuanKreditAnswerCode": "A001"
  },
  "usaha": {
    "namaUsaha": "Toko Maju",
    "kepemilikanTempatUsahaAnswerCode": "A002",
    "lamaUsahaAnswerCode": "A003",
    "omzet": 25000000
  }
}
```

> `...AnswerCode` diisi dengan `codeAnswerId` dari `GET /api/master/questions` (bukan `id` numerik). `brandId`/`typeId` diisi dengan `id` numerik dari endpoint master kendaraan. `usaha` boleh dihilangkan/`null` kalau `konsumen.hasUsaha = false`.

Response `201`:
```json
{ "success": true, "message": "Success", "data": { "id": 12 } }
```

Response `400` (contoh: usaha wajib diisi):
```json
{ "message": "Format data tidak valid.", "errors": { "usaha": "Wajib diisi jika konsumen memiliki bisnis" } }
```

```bash
curl -X POST http://localhost:8080/api/survey \
  -H "Authorization: Bearer <token>" \
  -F 'data={"konsumen":{...},"rumah":{...},"kendaraan":{...},"usaha":{...}};type=application/json' \
  -F 'fotoBuktiPekerjaan=@/path/ke/foto-kerja.jpg' \
  -F 'fotoBuktiRumah=@/path/ke/foto-rumah.jpg' \
  -F 'fotoUsaha=@/path/ke/foto-usaha.jpg'
```

### GET /api/survey

History survey dengan pagination & filter opsional.

| Query param | Wajib | Keterangan |
|---|---|---|
| `page` | Tidak (default 0) | Halaman ke berapa (mulai dari 0) |
| `size` | Tidak (default 10) | Jumlah data per halaman |
| `marketingId` | Tidak | Filter berdasarkan id user marketing |
| `startDate` | Tidak | Format `YYYY-MM-DD`, filter dari tanggal ini |
| `endDate` | Tidak | Format `YYYY-MM-DD`, filter sampai tanggal ini |

```bash
curl "http://localhost:8080/api/survey?page=0&size=10&startDate=2026-07-01&endDate=2026-07-03" \
  -H "Authorization: Bearer <token>"
```

Response `200`:
```json
{
  "success": true,
  "message": "Success",
  "data": {
    "content": [
      { "id": 12, "namaKonsumen": "Testing Dua", "namaMarketing": "Budi Santoso", "createdAt": "2026-07-03T15:00:00" }
    ],
    "page": 0,
    "size": 10,
    "totalElements": 1,
    "totalPages": 1
  }
}
```

### GET /api/survey/{id}

Detail satu survey lengkap dengan mapping kode pertanyaan-jawaban per field dropdown.

Response `200`:
```json
{
  "success": true,
  "message": "Success",
  "data": {
    "survey": { "id": 12, "status": true, "createdAt": "2026-07-03T15:00:00" },
    "konsumen": {
      "nama": "Testing Dua",
      "umur": 30,
      "pekerjaan": { "codeQuestion": "PK001", "codeAnswer": "A003", "value": "Wiraswasta" },
      "jabatan": "Owner",
      "penghasilan": 15000000,
      "lamaKerja": { "codeQuestion": "LK001", "codeAnswer": "A002", "value": "1-3 Tahun" },
      "buktiPekerjaan": { "codeQuestion": "BP001", "codeAnswer": "A002", "value": "Slip Gaji", "fotoUrl": "/api/files/pekerjaan/xxx.jpg" },
      "alamat": "Jl. Contoh No 1",
      "kondisiRumah": "Layak huni",
      "hasUsaha": true
    },
    "rumah": {
      "buktiRumah": { "codeQuestion": "BR001", "codeAnswer": "A002", "value": "AJB", "fotoUrl": "/api/files/rumah/xxx.jpg" },
      "kepemilikanRumah": { "codeQuestion": "KR001", "codeAnswer": "A001", "value": "Milik Sendiri" },
      "lamaTinggalTahun": 5
    },
    "kendaraan": {
      "merk": "Toyota",
      "tipe": "Avanza",
      "tahun": 2020,
      "warna": "Hitam",
      "tujuanKredit": { "codeQuestion": "TK001", "codeAnswer": "A001", "value": "Pribadi" }
    },
    "usaha": {
      "namaUsaha": "Toko Maju",
      "kepemilikanTempatUsaha": { "codeQuestion": "KU001", "codeAnswer": "A002", "value": "Milik Sendiri" },
      "lamaUsaha": { "codeQuestion": "LU001", "codeAnswer": "A003", "value": "3-5 Tahun" },
      "omzet": 25000000,
      "fotoUsahaUrl": "/api/files/usaha/xxx.jpg"
    }
  }
}
```

`data.usaha` bernilai `null` kalau konsumen tidak punya usaha.

Response `404`:
```json
{ "message": "Survey tidak ditemukan." }
```

---

## 4. File

### GET /api/files/{kategori}/{filename}

Ambil isi foto yang sudah diupload. `kategori` salah satu dari `rumah`, `usaha`, `pekerjaan`. `filename` didapat dari `fotoUrl`/`fotoUsahaUrl` pada response detail survey (bagian setelah `/api/files/`).

Butuh header `Authorization: Bearer <token>`. Response berupa binary image (`Content-Type: image/jpeg` atau `image/png`).

---

## 5. Referensi Kode (Master Question)

| field_key | codeQuestion | Contoh jawaban (`codeAnswerId`: value) |
|---|---|---|
| pekerjaan | PK001 | A001: Karyawan, A002: PNS, A003: Wiraswasta, A004: Profesional, A005: IRT, A006: Pengacara |
| lama_kerja | LK001 | A001: <1 Tahun, A002: 1-3 Tahun, A003: 3-5 Tahun, A004: 5-10 Tahun, A005: >10 Tahun |
| bukti_pekerjaan | BP001 | A001: SKK, A002: Slip Gaji, A003: ID Card, A004: Kontrak Kerja |
| bukti_rumah | BR001 | A001: SHM, A002: AJB, A003: Perjanjian Sewa, A004: PBB |
| kepemilikan_rumah | KR001 | A001: Milik Sendiri, A002: Sewa, A003: Rumah Dinas, A004: Menumpang |
| tujuan_kredit | TK001 | A001: Pribadi, A002: Bisnis |
| kepemilikan_tempat_usaha | KU001 | A001: Sewa, A002: Milik Sendiri |
| lama_usaha | LU001 | A001: <1 Tahun, A002: 1-3 Tahun, A003: 3-5 Tahun, A004: 5-10 Tahun, A005: >10 Tahun (grup sama dengan `lama_kerja`) |

Daftar ini juga tersedia secara dinamis lewat `GET /api/master/questions` — gunakan endpoint tersebut sebagai sumber kebenaran (bukan tabel statis ini) karena data master bisa berubah lewat migration baru.

Detail skema database & alasan desain ada di [`docs/ERD.md`](./ERD.md).
