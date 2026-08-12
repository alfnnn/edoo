# Inpatient

Owner: fuadnur12
Tags: bangsal, inpatient, kelas, rawat inap, ruang, waktu keluar, waktu masuk

### URL Simple

```
[simrs_address]/e_doc_api/visitation/inpatient_information/<registration_number>/<id_layanan_pendaftaran>
```

registration_number [Required]

id_layanan_pendaftaran [Optional]

### Response Simple

```json
{
  "no_register": "2502120389",
  "id_pasien": "354369",
  "id_pendaftaran": 903264,
  "id_layanan_pendaftaran": 992682,
  "id_dokter_pengirim": "000580",
  "nama_dokter_pengirim": "dr. Riza Amalia",
  "id_bangsal": 46,
  "nama_bangsal": "Perawatan Dewasa",
  "id_kelas": 2,
  "nama_kelas": "II",
  "no_ruang": "108",
  "nomor_bed": "1",
  "titipan": "Ya",
  "id_bangsal_titipan": 46,
  "nama_bangsal_titipan": "Perawatan Dewasa",
  "id_kelas_titipan": 2,
  "nama_kelas_titipan": "II",
  "waktu_masuk": "2025-02-12 16:03:49",
  "waktu_keluar": ""
}
```

---

### URL List

```
[simrs_address]/e_doc_api/visitation/inpatient_information_list/<registration_number>
```

registration_number [Required]

### Response List

```json
[
  {
    "no_register":"2305020609",
    "id_pasien":"100380",
    "id_pendaftaran":10079,
    "id_layanan_pendaftaran":11488,
    "id_dokter_pengirim":"000301",
    "nama_dokter_pengirim":"dr. Stefi Geovani Valentin Hayon",
    "id_bangsal":25,
    "nama_bangsal":"Pandu (Kusta)",
    "id_kelas":1,
    "nama_kelas":"III",
    "no_ruang":"1",
    "nomor_bed":"6",
    "titipan":"Tidak",
    "id_bangsal_titipan":0,
    "nama_bangsal_titipan":"",
    "id_kelas_titipan":0,
    "nama_kelas_titipan":"",
    "waktu_masuk":"2023-05-02 17:41:56",
    "waktu_keluar":null
  }
]
```

---

### Usage

[List Vital Sign](../Bridging%20SIMRS/List%20Vital%20Sign%20495ad865ccce83ecb38e01bf34575e79.md)