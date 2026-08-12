# Diagnosis

Owner: fuadnur12
Tags: diagnosa, diagnosis, list

### URL Simple

```
[simrs_address]/e_doc_api/visitation/diagnosa/<registration_number>/<all>/<id_layanan_pendaftaran>
```

registration_number [Required]

all [Optional | ‘all’ or ‘’]

id_layanan_pendaftaran [Optional]

### Response Simple

```json
[
  {
    "no_register":"2211160432",
    "id_pasien":285984,
    "id_pendaftaran":110410,
    "id_layanan_pendaftaran":115103,
    "id_dokter":26,
    "nama_dokter":"Ilonna Putri Pertiwi, dr",
    "id_spesialis":2,
    "nama_spesialis":"Umum",
    "id_profesi":1,
    "nama_profesi":"Dokter",
    "id_sebab_sakit":8486,
    "kode_sebab_sakit":"O809",
    "nama_sebab_sakit":"Single spontaneous delivery, unspecified",
    "icd_x":"O80.9",
    "deskripsi":"",
    "kasus":"Baru",
    "post":"Diagnosa Akhir",
    "primer":"Primer"
  }
]
```

---

### URL List

```
[simrs_address]/e_doc_api/visitation/diagnosa_list/<registration_number>/<all>/<id_layanan_pendaftaran>
```

registration_number [Required]

all [Optional | ‘all’ or ‘’]

id_layanan_pendaftaran [Optional]

### Response List

```json
[
  {
    "no_register": "2305190078",
    "id_pasien": "169213",
    "id_pendaftaran": 78,
    "id_layanan_pendaftaran": 294,
    "jenis": "Poliklinik",
    "tanggal": "2023-05-30",
    "jam": "19:07:27",
    "layanan": [
      {
        "id_diagnosa": 9441,
        "id_dokter": 234,
        "nama_dokter": "dr. Abdul Rahman, Sp.PD",
        "id_spesialis": 42,
        "nama_spesialis": "Penyakit Dalam",
        "id_profesi": 2,
        "nama_profesi": "Dokter Spesialis",
        "id_sebab_sakit": 7850,
        "kode_sebab_sakit": "N189",
        "nama_sebab_sakit": "Chronic renal failure, unspecified",
        "icd_x": "N18.9",
        "deskripsi": "",
        "kasus": "Baru",
        "post": "Diagnosa Akhir",
        "primer": "Primer"
      },
      {
        "id_diagnosa": 9442,
        "id_dokter": 234,
        "nama_dokter": "dr. Abdul Rahman, Sp.PD",
        "id_spesialis": 42,
        "nama_spesialis": "Penyakit Dalam",
        "id_profesi": 2,
        "nama_profesi": "Dokter Spesialis",
        "id_sebab_sakit": 32927,
        "kode_sebab_sakit": "",
        "nama_sebab_sakit": "Belum diketahui",
        "icd_x": "",
        "deskripsi": "",
        "kasus": "Lama",
        "post": "Diagnosa Akhir",
        "primer": "Sekunder"
      }
    ]
  },
  {
    "no_register": "2305190078",
    "id_pasien": "169213",
    "id_pendaftaran": 78,
    "id_layanan_pendaftaran": 831,
    "jenis": "Rawat Inap",
    "tanggal": "2023-05-30",
    "jam": "19:07:43",
    "layanan": [
      {
        "id_diagnosa": 9443,
        "id_dokter": 234,
        "nama_dokter": "dr. Abdul Rahman, Sp.PD",
        "id_spesialis": 42,
        "nama_spesialis": "Penyakit Dalam",
        "id_profesi": 2,
        "nama_profesi": "Dokter Spesialis",
        "id_sebab_sakit": 7850,
        "kode_sebab_sakit": "N189",
        "nama_sebab_sakit": "Chronic renal failure, unspecified",
        "icd_x": "N18.9",
        "deskripsi": "",
        "kasus": "Baru",
        "post": "Diagnosa Akhir",
        "primer": "Primer"
      },
      {
        "id_diagnosa": 9445,
        "id_dokter": 234,
        "nama_dokter": "dr. Abdul Rahman, Sp.PD",
        "id_spesialis": 42,
        "nama_spesialis": "Penyakit Dalam",
        "id_profesi": 2,
        "nama_profesi": "Dokter Spesialis",
        "id_sebab_sakit": 40566,
        "kode_sebab_sakit": "I15",
        "nama_sebab_sakit": "Secondary hypertension",
        "icd_x": "I15",
        "deskripsi": "",
        "kasus": "Baru",
        "post": "Diagnosa Akhir",
        "primer": "Sekunder"
      },
      {
        "id_diagnosa": 9446,
        "id_dokter": 234,
        "nama_dokter": "dr. Abdul Rahman, Sp.PD",
        "id_spesialis": 42,
        "nama_spesialis": "Penyakit Dalam",
        "id_profesi": 2,
        "nama_profesi": "Dokter Spesialis",
        "id_sebab_sakit": 3841,
        "kode_sebab_sakit": "K30",
        "nama_sebab_sakit": "DYSPEPSIA",
        "icd_x": "K30",
        "deskripsi": "",
        "kasus": "Baru",
        "post": "Diagnosa Akhir",
        "primer": "Sekunder"
      },
      {
        "id_diagnosa": 9448,
        "id_dokter": 234,
        "nama_dokter": "dr. Abdul Rahman, Sp.PD",
        "id_spesialis": 42,
        "nama_spesialis": "Penyakit Dalam",
        "id_profesi": 2,
        "nama_profesi": "Dokter Spesialis",
        "id_sebab_sakit": 222,
        "kode_sebab_sakit": "A499",
        "nama_sebab_sakit": "Bacterial infection, unspecified",
        "icd_x": "A49.9",
        "deskripsi": "",
        "kasus": "Baru",
        "post": "Diagnosa Akhir",
        "primer": "Sekunder"
      }
    ]
  }
]
```

---

### Usage

[List Vital Sign](../Bridging%20SIMRS/List%20Vital%20Sign%20495ad865ccce83ecb38e01bf34575e79.md)