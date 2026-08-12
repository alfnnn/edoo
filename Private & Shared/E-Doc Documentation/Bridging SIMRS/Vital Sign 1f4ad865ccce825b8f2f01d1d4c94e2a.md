# Vital Sign

Owner: fuadnur12
Tags: vital sign

### Configuration

`{`

`"external_link" : {`

`…` `,`

```json
"vital_sign_data": {
		"source_type": "ws",
		"source": "[simrs]/e_doc_api/visitation/patient_vital_sign/<reg_number>",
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

`…` `,`

`“external_link” : {`

`…` `,`

```json
"vital_sign_data": {
	"no_register":"2303190004",
	"id_pasien":"00014882",
	"id_pendaftaran":27070,
	"id_layanan_pendaftaran":49976,
	"jenis_igd":"Umum",
	"alergi":"tidak ada",
	"tinggi_badan":175,
	"berat_badan":70,
	"buta_warna":"Tidak",
	"tensi": {
	    "sistole":140,
			"diastole":77
	},
	"nadi":98,
	"suhu":36,
	"nafas":24,
	"anamnesis":"sesak, pusing mata kunang2 sejak 1 jam smrs",
	"anamnesis_lalu":"mabok",
	"keluhan_utama":"sesak nafas, badan kaku2 linu2, nyeri ulu hati, pusing., mata berkunang2",
	"pemeriksaan_fisik":"k\/l dbn pulmo sdv +\/+",
	"plan":"pake nanya",
	"instansi_perujuk":"Pribadi",
	"assesmen_igd": {
	    "disability_keadaan_umum":"Baik",
	    "gcs_e":"4",
	    "gcs_v":"5",
	    "gcs_m":"6",
	    "disability_kesadaran":"Compos Mentis",
	    "refleks_cahaya":"\/",
	    "pulang_pukul":"",
	    "pulang_gcs_e":"",
	    "pulang_gcs_v":"",
	    "pulang_gcs_m":"",
	    "pulang_nadi":0,
	    "pulang_nafas":0,
	    "pulang_tensi": {
	        "sistole":0,
	        "diastole":0
	    },
	    "pulang_suhu":0,
	    "pulang_spo2":0,
	    "transportasi_pulang":"",
	    "pendidikan_pasien":""
	}
}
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
bridgingVitalSign(data);
```

`}`

function init_doc_edit(data) {

```jsx
bridgingVitalSign(data);
```

}

```jsx
function bridgingVitalSign(data) {
    if (data.external_link?.vital_sign_data) {
        const vital_data = data.external_link?.vital_sign_data;

        // Sesuaikan data dibawah ini
				data.<sesuaikan_objek> = vital_data.dokter || "";
				data.<sesuaikan_objek> = vital_data.tinggi_badan || 0;
				data.<sesuaikan_objek> = vital_data.berat_badan || 0;				
				data.<sesuaikan_objek> = vital_data.tensi?.sistole || 0;
				data.<sesuaikan_objek> = vital_data.tensi?.diastole || 0;
				data.<sesuaikan_objek> = vital_data.nadi || 0;
				data.<sesuaikan_objek> = vital_data.suhu || 0;
				data.<sesuaikan_objek> = vital_data.nafas || 0;
				data.<sesuaikan_objek> = vital_data.anamnesis || "";
				data.<sesuaikan_objek> = vital_data.anamnesis_lalu || "";
				data.<sesuaikan_objek> = vital_data.keluhan_utama || "";
				data.<sesuaikan_objek> = vital_data.pemeriksaan_fisik || "";
				data.<sesuaikan_objek> = vital_data.pemeriksaan_penunjang || "";
				data.<sesuaikan_objek> = vital_data.plan || "";
				data.<sesuaikan_objek> = vital_data.spo2 || "";
    }
}
```

### HTML

`<form>`

```html

```

`</form>`