# Patient Data

Owner: fuadnur12
Tags: alamat, kelamin, no rm, pekerjaan, tanggal lahir, tempat lahir

### Configuration

`{`

`"external_link" : {`

```json
"px_data": {
	"source_type": "ws",
	"source": "[simrs]/e_doc_api/patient/get/<patient_id>/full",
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
"pasien": {
    "nama": "Garga",
    "no_rm": "876754",
    "tanggal_lahir": "2000-08-08",
    "tanggal_lahir_indo": "8 Agustus 2000",
    "kelamin": "Laki-laki",
    "alamat": "Sleman",
    "tempat_lahir": "Bandung",
    "pekerjaan": "Influencer",
    "pendidikan": "Diplomat",
    "agama": "Islam",
    "umur": "35"
}
```

`“external_link” : {`

```json
"px_data": {
  "no_rm": "00000001",
  "nama": "HANA AMIRA NN",
  "kelamin": "P",
  "tanggal_lahir": "1985-10-24",
  "alamat": "Jln. Magelang, Pantai Timur",
  "tempat_lahir": "Kuningan",
  "pekerjaan": "Wiraswasta",
  "agama": "Islam",
  "pendidikan": "SMA",
  "status_perkawinan": "Belum Kawin",
  "no_identitas": "1234",
  "kelurahan": "14 ILIR",
  "kecamatan": "ILIR TIMUR",
  "kabupaten": "Palembang",
  "provinsi": "SUMATERA SELATAN",
  "telp": "085647387654",
  "email": "hana@gmail.com",
  "nama_ibu": "Ani",
  "nama_ayah": "Budi",
  "gol_darah": "A"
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
bridgingPatientData(data);
```

`}`

`function init_doc_edit(data) {`

```jsx

```

`}`

```jsx
function bridgingPatientData(data) {
		const ext_patient = data.external_link.px_data;
	
		// sesuaikan dengan kebutuhan dokumen
		data.pasien.nama = ext_patient.nama || "";
		data.pasien.no_rm = ext_patient.no_rm || "";
		data.pasien.alamat = ext_patient.alamat || "";
		data.pasien.tempat_lahir = ext_patient.tempat_lahir || "";
		data.pasien.pekerjaan = ext_patient.pekerjaan || "";
		data.pasien.agama = ext_patient.agama || "";
		data.pasien.pendidikan = ext_patient.pendidikan || "";
		data.pasien.tanggal_lahir = ext_patient.tanggal_lahir || "";
		data.pasien.tanggal_lahir_indo = [dateParse](../Custom%20Functions/Custom%20Functions%20And%20HTML%2010fad865ccce824d9ced8117a0e10b5b.md)(new Date(ext_patient.tanggal_lahir || "")) // tanggal lahir indo
		data.pasien.kelamin = [showKelamin](../Custom%20Functions/Custom%20Functions%20And%20HTML%2010fad865ccce824d9ced8117a0e10b5b.md)(ext_patient.kelamin);
		data.pasien.umur = getAge(ext_patient.tanggal_lahir).toString() || "";
		data.pasien.ttd_stroke = getUrlHandler() + `patient/${ext_patient.no_rm}.png?t=` + new Date().getTime();
}
```

### Update Issue

- Update url ttd pasien | July 25, 2026
- hapus parameter embeded pada configuration data_usage | July 14, 2026