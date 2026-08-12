# Radiology Results

Owner: fuadnur12
Tags: not complete, pemeriksaan penunjang, radiologi

### URL Simple

```
[simrs_address]/e_doc_api/visitation/radiologi/<registration_number>/<id_layanan_pendaftaran>
```

registration_number [Required]

id_layanan_pendaftaran [Optional]

### Response Simple

```json
[
  {
    "no_register":"2211230152",
    "id_pasien":"00286549",
    "id_pendaftaran":113103,
    "id_layanan_pendaftaran":117876,
    "id_detail_radiologi":20225,
    "hasil":"<p>Water&rsquo;s<\/p><p><br><\/p><p>\n<div>\n<\/div><div>Sinus maxillaries kiri tampak berselubung.\n<\/div><div>Sinus maxillaries kanan, frontalis dan ethmoidalis masih cerah.\n<\/div><div>Septum nasi tidak mengalami deviasi.\n<\/div><div>Conchae tidak tebal.\n<\/div><div>Tulang-tulang sekitar sinus tak ada kelainan.<\/div><div><br><\/div><div>\n<\/div><div>Kesan\t:\tSinusitis maxillaries sinistra.\n<\/div><div><br><\/div><div>\n<\/div><div>\n<\/div><\/p>",
    "kesan":"",
    "anjuran":"",
    "nama_layanan":"Caldwell \/ Water`s"
  }
]
```

### URL List

```
[simrs_address]/e_doc_api/visitation/radiologi_list/<registration_number>/<id_layanan_pendaftaran>
```

registration_number [Required]

### Response List

```json
[
  {
    "no_register": "2506260457",
    "id_pasien": "360150",
    "id_pendaftaran": 967013,
    "id_layanan_pendaftaran": 1061690,
    "id_radiologi": 38917,
    "jenis": "IGD",
    "tanggal": "2025-06-26",
    "jam": "12:10:32",
    "status_expertise": "ACCEPTED",
    "final": "FINAL",
    "layanan": [
      {
        "id_detail_radiologi": 39669,
        "hasil": "Foto Wrist joint kanan PA/Lateral:&nbsp;\u003Cdiv\u003EAlignment baik\n\u003C/div\u003E\u003Cdiv\u003ETrabekulasi tulang normal\n\u003C/div\u003E\u003Cdiv\u003ECelah dan permukaan sendi dalam batas normal\n\u003C/div\u003E\u003Cdiv\u003ETak tampak kalsifikasi abnormal\n\u003C/div\u003E\u003Cdiv\u003ETak tampak erosi/destruksi tulang\n\u003C/div\u003E\u003Cdiv\u003ETampak soft tissue swelling minimal di regio wrist kanan sisi volar\n\u003C/div\u003E\u003Cdiv\u003EPergeseran sendi (-)\u003C/div\u003E",
        "kesan": " \n\u003Cdiv\u003E- Tak tampak fraktur maupun dislokasi\u003C/div\u003E\u003Cdiv\u003E- Soft tissue swelling minimal di regio wrist kanan sisi volar\u003C/div\u003E",
        "anjuran": "",
        "status_expertise": "ACCEPTED",
        "final": "FINAL",
        "nama_layanan": "Wrist Joint"
      }
    ]
  },
  {
    "no_register": "2506260457",
    "id_pasien": "360150",
    "id_pendaftaran": 967013,
    "id_layanan_pendaftaran": 1061690,
    "id_radiologi": 38920,
    "jenis": "IGD",
    "tanggal": "2025-06-26",
    "jam": "12:42:31",
    "status_expertise": "ACCEPTED",
    "final": "FINAL",
    "layanan": [
      {
        "id_detail_radiologi": 39672,
        "hasil": "Foto Toraks PA (asimetris):&nbsp;\u003Cdiv\u003ECor : Ukuran dan bentuk normal, CTR &lt;0,5\n\u003C/div\u003E\u003Cdiv\u003EPulmo : Tak tampak infiltrat&nbsp;di kedua lapang pulmo, corakan bronkovaskuler normal \n\u003C/div\u003E\u003Cdiv\u003ESinus costophrenicus kanan kiri tajam\n\u003C/div\u003E\u003Cdiv\u003EHemidiaphragma kanan kiri normal\n\u003C/div\u003E\u003Cdiv\u003ETrakhea di tengah\n\u003C/div\u003E\u003Cdiv\u003ESistema tulang baik\u003C/div\u003E",
        "kesan": " \n\u003Cdiv\u003E- Tak tampak fraktur maupun dislokasi\u003C/div\u003E\u003Cdiv\u003E- Cor tak tampak kelainan\n\u003C/div\u003E\u003Cdiv\u003E- Tak tampak gambaran pneumonia maupun proses spesifik\u003C/div\u003E",
        "anjuran": "",
        "status_expertise": "ACCEPTED",
        "final": "FINAL",
        "nama_layanan": "Thorax PA / AP"
      }
    ]
  }
]
```

---

### Usage

[List Radiologi](../Bridging%20SIMRS/List%20Radiologi%20766ad865ccce82b3a07001c5f86a4def.md)