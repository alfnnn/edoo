# Prescription

Owner: fuadnur12
Tags: list, not complete, obat, obat pulang, resep

### URL Simple

```
[simrs_address]/e_doc_api/visitation/prescription/<registration_number>/<id_layanan_pendaftaran>
```

registration_number [Required]

id_layanan_pendaftaran [Optional]

### Response Simple

```json

```

---

### URL List

```
[simrs_address]/e_doc_api/visitation/prescription_list/<registration_number>
```

registration_number [Required]

### Response List

```json
[
  {
    "no_register":"2307050001",
    "id_pasien":"166536",
    "id_pendaftaran":59,
    "id_layanan_pendaftaran":83,
    "id_resep":62,
    "status_obat_pulang":"",
    "telaah_resep":[
      {
        "no":"1",
        "question":"Tepat Identitas",
        "answer":"Ya",
        "user_entry":"Tri Wahyu Yuni Kosiah"
      }
    ],
    "telaah_obat":[
      {
        "no":"1",
        "question":"Tepat Identitas",
        "answer":"Ya",
        "user_entry":"Tri Wahyu Yuni Kosiah"
      }
    ],
    "order_resep":[
      {
        "r_no":1,
        "nama_pendek":"HARNAL OCAS 0,4",
        "nama_obat":"HARNAL OCAS 0,4 0.4 mg tablet <i>ASTELLAS, PT<\/i>",
        "qty":30,
        "nama_satuan":"tablet",
        "kekuatan":0.4,
        "nama_kekuatan":"mg",
        "aturan_pakai":"1dd1",
        "ket_aturan_pakai":"1 x sehari 1 Tablet ",
        "timing":"Sesudah",
        "admintime":"Pagi: 20.00",
        "kronis":"0"
      }
    ],
    "resep":[
      {
        "id_penjualan":505,
        "r_no":1,
        "nama_pendek":"HARNAL OCAS 0,4",
        "nama_obat":"HARNAL OCAS 0,4 0.4 mg tablet <i>ASTELLAS, PT<\/i>",
        "qty":30,
        "nama_satuan":"tablet",
        "kekuatan":0.4,
        "nama_kekuatan":"mg",
        "aturan_pakai":"1dd1",
        "ket_aturan_pakai":"1 x sehari 1 Tablet ",
        "timing":"Sesudah",
        "admintime":"Malam: 20.00",
        "kronis":"0"
      }
    ]
  }
]
```

---

### Usage

[List Vital Sign](../Bridging%20SIMRS/List%20Vital%20Sign%20495ad865ccce83ecb38e01bf34575e79.md)