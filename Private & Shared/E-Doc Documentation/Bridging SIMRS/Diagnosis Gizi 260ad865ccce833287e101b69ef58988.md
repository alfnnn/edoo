# Diagnosis Gizi

Owner: fuadnur12
Tags: diagnosis, diagnosis gizi, diet, gizi

### Configuration

`{`

`"external_link" : {`

```json
"diet_data": {
	"source_type": "ws",
	"source": "[simrs]/e_doc_api/visitation/diet/<reg_number>",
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

```json
"diagnosis_gizi" : ""
```

`“external_link” : {`

```json
"diet_data": [
	{
		"no_register": "2211160432",
		"id_pasien": "00285984",
		"id_pendaftaran": 110410,
		"id_layanan_pendaftaran": 115103,
		"diet": [
			{
				"id_lp_diet": 11088,
				"nama_makanan_pokok": "MB Nasi",
				"ket_diet": null,
				"waktu_pemberian": "Siang",
				"jam_pemberian": "12:00"
			},
			{
				"id_lp_diet": 11131,
				"nama_makanan_pokok": "MB Nasi",
				"ket_diet": null,
				"waktu_pemberian": "Sore",
				"jam_pemberian": "17:00"
			}
		],
		"diagnosa_gizi": [
			{
				"id_diet_diagnosa_gizi": 6,
				"nama_diet_diagnosa_gizi": "Kesulitan menelan",
				"kode_nama": "NC.1.1 - Kesulitan menelan"
			},
			{
				"id_diet_diagnosa_gizi": 7,
				"nama_diet_diagnosa_gizi": "Kesulitan mengunyah",
				"kode_nama": "NC.1.2 - Kesulitan mengunyah"
			}
		]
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
bridgingDiagnosisGizi(data);
```

`}`

`function init_doc_edit(data) {`

```jsx

```

`}`

```jsx
function bridgingDiagnosisGizi(data) {
	const ext_diet_data = data?.external_link?.diet_data;
	const result = [];
	const separator = '\n';

	if (ext_diet_data && Array.isArray(ext_diet_data)) {
		ext_diet_data.forEach(dietItem => {
			if (dietItem && Array.isArray(dietItem.diagnosa_gizi)) {
				dietItem.diagnosa_gizi.forEach(diagnosaItem => {
					if (diagnosaItem && diagnosaItem.kode_nama) {
						result.push(diagnosaItem.kode_nama);
					}
				});
			}
		});
	}

	// Menggabungkan array menjadi string menggunakan separator yang diberikan
	data.diagnosis_gizi = result.join(separator);
}
```