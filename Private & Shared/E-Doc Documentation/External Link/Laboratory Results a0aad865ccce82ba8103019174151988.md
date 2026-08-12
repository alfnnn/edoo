# Laboratory Results

Owner: fuadnur12
Tags: laboratorium, pemeriksaan penunjang

### URL Simple

```
[simrs_address]/e_doc_api/visitation/laboratorium/<registration_number>/<id_layanan_pendaftaran>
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
    "id_layanan_pendaftaran":115027,
    "id_detail_laboratorium":59731,
    "nama_layanan":"Hematologi rutin",
    "hasil_laboratorium":[
      {
        "item_laboratorium":"Hematokrit",
        "hasil":"36,1",
        "abnormal":"Tidak",
        "catatan":"",
        "nama_satuan":"%"
      },
      {
        "item_laboratorium":"Hemoglobin",
        "hasil":"11,9",
        "abnormal":"Tidak",
        "catatan":"",
        "nama_satuan":"g\/dL"
      },
      {
        "item_laboratorium":"Eritrosit",
        "hasil":"4,04",
        "abnormal":"Tidak",
        "catatan":"",
        "nama_satuan":"10<sup>6<\/sup> \/ &mu;L"
      },
      {
        "item_laboratorium":"Leukosit",
        "hasil":"14.470",
        "abnormal":"Ya",
        "catatan":"",
        "nama_satuan":"\/ &mu;L"
      },
      {
        "item_laboratorium":"Trombosit",
        "hasil":"280.000",
        "abnormal":"Tidak",
        "catatan":"",
        "nama_satuan":"\/ &mu;L"
      }
    ]
  },
  {
    "no_register":"2211160432",
    "id_pasien":"00285984",
    "id_pendaftaran":110410,
    "id_layanan_pendaftaran":115027,
    "id_detail_laboratorium":59732,
    "nama_layanan":"Golongan Darah",
    "hasil_laboratorium":[
      {
        "item_laboratorium":"Golongan darah",
        "hasil":"B",
        "abnormal":"Tidak",
        "catatan":"",
        "nama_satuan":null
      }
    ]
  },
  {
    "no_register":"2211160432",
    "id_pasien":"00285984",
    "id_pendaftaran":110410,
    "id_layanan_pendaftaran":115027,
    "id_detail_laboratorium":59733,
    "nama_layanan":"HbsAg",
    "hasil_laboratorium":[
      {
        "item_laboratorium":"HbsAg",
        "hasil":"-",
        "abnormal":"Tidak",
        "catatan":"",
        "nama_satuan":null
      }
    ]
  },
  {
    "no_register":"2211160432",
    "id_pasien":"00285984",
    "id_pendaftaran":110410,
    "id_layanan_pendaftaran":115027,
    "id_detail_laboratorium":59734,
    "nama_layanan":"Antigen",
    "hasil_laboratorium":[
      {
        "item_laboratorium":"Antigen",
        "hasil":"NEGATIF",
        "abnormal":"Tidak",
        "catatan":"",
        "nama_satuan":null
      }
    ]
  }
]
```

---

### URL List

```
[simrs_address]/e_doc_api/visitation/laboratorium_list/<registration_number>/<id_layanan_pendaftaran>
```

registration_number [Required]

### Response List

```json
[
  {
    "no_register": "2305190078",
    "id_pasien": "169213",
    "id_pendaftaran": 78,
    "id_layanan_pendaftaran": 294,
    "id_laboratorium": 81,
    "jenis": "Poliklinik",
    "tanggal": "2023-05-19",
    "jam": "18:18:23",
    "layanan": [
      {
        "id_detail_laboratorium": 125,
        "nama_layanan": "SARS-COV-2 Antigen",
        "hasil_laboratorium": [
          {
            "item_laboratorium": "SARS- COV-2 Antigen",
            "id_item_laboratorium": "203",
            "hasil": "-",
            "abnormal": "Tidak",
            "catatan": "",
            "nama_satuan": "",
            "nilai_normal": " Negatif \u003Cbr/\u003E"
          }
        ]
      }
    ]
  },
  {
    "no_register": "2305190078",
    "id_pasien": "169213",
    "id_pendaftaran": 78,
    "id_layanan_pendaftaran": 831,
    "id_laboratorium": 100,
    "jenis": "Rawat Inap",
    "tanggal": "2023-05-19",
    "jam": "22:23:13",
    "layanan": [
      {
        "id_detail_laboratorium": 146,
        "nama_layanan": "Darah Lengkap",
        "hasil_laboratorium": [
          {
            "item_laboratorium": "Hemoglobin",
            "id_item_laboratorium": "61",
            "hasil": "8,2",
            "abnormal": "Ya",
            "catatan": "duplo",
            "nama_satuan": "g/dL",
            "nilai_normal": "\u003E 5 TAHUN LAKI : 13 - 17\u003Cbr/\u003E"
          },
          {
            "item_laboratorium": "Leukosit",
            "id_item_laboratorium": "62",
            "hasil": "11.000",
            "abnormal": "Ya",
            "catatan": "",
            "nama_satuan": "sel/uL",
            "nilai_normal": "\u003E 10 TAHUN : 4000 - 10500\u003Cbr/\u003E"
          },
          {
            "item_laboratorium": "Hematokrit",
            "id_item_laboratorium": "63",
            "hasil": "24",
            "abnormal": "Ya",
            "catatan": "",
            "nama_satuan": "%",
            "nilai_normal": "LAKI-LAKI : 40 - 48\u003Cbr/\u003E"
          },          
          {
            "item_laboratorium": "MCHC",
            "id_item_laboratorium": "77",
            "hasil": "33,7",
            "abnormal": "Tidak",
            "catatan": "",
            "nama_satuan": "g/dL",
            "nilai_normal": "DEWASA : 32 - 36\u003Cbr/\u003E"
          }
        ]
      }
    ]
  }
]
```

---

### Usage

[List Vital Sign](../Bridging%20SIMRS/List%20Vital%20Sign%20495ad865ccce83ecb38e01bf34575e79.md)