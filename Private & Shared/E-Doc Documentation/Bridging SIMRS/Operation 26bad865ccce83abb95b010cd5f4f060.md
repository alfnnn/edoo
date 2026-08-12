# Operation

Owner: fuadnur12
Tags: operasi

### Configuration

`{`

`"external_link" : {`

```json
"operasi_data": {
	"source_type": "ws",
	"source": "[simrs]/e_doc_api/visitation/operation/<reg_number>",
	"data_usage": [
		"copy"
	]
}
```

`}`

`}`

### Data Sample

`{`

`“sample” : {`

`…` 

`“external_link” : {`

```json
"operasi_data": [
  {
    "no_register": "2503140001",
    "id_pasien": "217819",
    "id_pendaftaran": 102972,
    "id_layanan_pendaftaran": 112693,
    "no_registrasi_operasi": 3226,
    "id_kamar_operasi": 1,
    "mulai_operasi": "2025-03-14 16:58:00",
    "selesai_operasi": "2025-03-14 18:57:00",
    "status": "Confirmed",
    "deskripsi_pra_ops": "testing yaw",
    "deskripsi_pasca_ops": "",
    "nama_kamar_operasi": "OK 1 (Orthopedi Khusus)",
    "operasi": [
      {
        "id_bobot_operasi": 0,
        "nama_layanan": "Apendiktomi Dengan Insisi Mediana (Bawah Umbilikus)",
        "nama_bobot_operasi": ""
      },
      {
        "id_bobot_operasi": 0,
        "nama_layanan": "Aff ETT, dr Umum",
        "nama_bobot_operasi": ""
      },
      {
        "id_bobot_operasi": 0,
        "nama_layanan": "Sectio Caesarea",
        "nama_bobot_operasi": ""
      },
      {
        "id_bobot_operasi": 0,
        "nama_layanan": "Apendiktomi",
        "nama_bobot_operasi": ""
      },
      {
        "id_bobot_operasi": 0,
        "nama_layanan": "Aff Hecting Corne / Tambah Jahitan Kornea",
        "nama_bobot_operasi": ""
      }
    ],
    "diagnosa_pra_ops": [],
    "diagnosa_pasca_ops": [],
    "pemeriksaan": []
  }
]
```

`}`

`}`

---

### HTML File

### Script

`function init_doc(doc_id, data, operation){`

`…`

`var app = new Vue({`

`…`

`methods : {`

`…`

`}`

`})`

`}`

`function init_doc_add(data) {`

```jsx
bridgingOperasi(data);
```

`}`

function init_doc_edit(data) {

```jsx

```

}

```jsx
function bridgingOperasi(data) {
    // Pastikan data dan struktur yang dibutuhkan tersedia
    if (!data || !data.external_link || !data.external_link.operasi_data || 
        !Array.isArray(data.external_link.operasi_data) || 
        data.external_link.operasi_data.length === 0 ||
        !Array.isArray(data.external_link.operasi_data[0].operasi)) {
        data.tindakan_freetext = "Data operasi tidak tersedia.";
        return;
    }

    // Proses data jika valid
    data.tindakan_freetext = data.external_link.operasi_data[0].operasi
        .map((item, index) => `- ${item.nama_layanan} ${item.icd_9_code || item.icd_9_name ? ' - ' + item.icd_9_code + ' - ' + item.icd_9_name : ''}`)
        .join("\n") || "Tidak ada operasi.";
}
```

### Update Issue

- hapus parameter embeded pada configuration data_usage | July 14, 2026