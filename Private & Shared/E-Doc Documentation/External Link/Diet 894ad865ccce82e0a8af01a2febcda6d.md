# Diet

Owner: fuadnur12
Tags: diet

### URL Simple

```
[simrs_address]/e_doc_api/visitation/diet/<registration_number>/<id_layanan_pendaftaran>
```

registration_number [Required]

id_layanan_pendaftaran [Optional]

### Response Simple

```json
[
  {
    "no_register":"2211160432",
    "id_pasien":"00285984",
    "id_pendaftaran":110410,
    "id_layanan_pendaftaran":115103,
    "diet":[
      {
        "id_lp_diet":11088,
        "nama_makanan_pokok":"MB Nasi",
        "ket_diet":null,
        "waktu_pemberian":"Siang",
        "jam_pemberian":"12:00"
      },
      {
        "id_lp_diet":11131,
        "nama_makanan_pokok":"MB Nasi",
        "ket_diet":null,
        "waktu_pemberian":"Sore",
        "jam_pemberian":"17:00"
      }
    ],
    "diagnosa_gizi":[
      {
        "id_diet_diagnosa_gizi":6,
        "nama_diet_diagnosa_gizi":"Kesulitan menelan",
        "kode_nama":"NC.1.1 - Kesulitan menelan"
      },
      {
        "id_diet_diagnosa_gizi":7,
        "nama_diet_diagnosa_gizi":"Kesulitan mengunyah",
        "kode_nama":"NC.1.2 - Kesulitan mengunyah"
      }
    ]
  }
]
```

---

### Usage

[List Vital Sign](../Bridging%20SIMRS/List%20Vital%20Sign%20495ad865ccce83ecb38e01bf34575e79.md)