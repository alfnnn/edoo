# Inpatient Information

Owner: fuadnur12
Tags: bangsal, kelas, rawat inap, ruang, waktu keluar, waktu masuk

### Configuration

`{`

`"external_link" : {`

`….`

```json
"inpatient_information": {
    "source_type": "ws",
    "source": "[simrs]/e_doc_api/visitation/inpatient_information/<reg_number>",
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

`"pasien" {`

```json
"ruang": "Kelas",
"bangsal": "bangsal",
"kelas": "10 MIPA 2"
```

`}`  ,

`"external_link" : {`

`…` `,`

```json
"inpatient_information": {
    "no_register": "2305010009",
    "id_pasien": "000151",
    "id_pendaftaran": 323,
    "id_layanan_pendaftaran": 396,
    "id_bangsal": 22,
    "nama_bangsal": "Yudhistira (Neurologi)",
    "id_kelas": 1,
    "nama_kelas": "III",
    "no_ruang": "1",
    "nomor_bed": "12",
    "titipan": "Tidak",
    "id_bangsal_titipan": 0,
    "nama_bangsal_titipan": "",
    "id_kelas_titipan": 0,
    "nama_kelas_titipan": "",
    "waktu_masuk": "2023-05-01 20:41:38",
    "waktu_keluar": "2023-05-01 20:43:46"
}
```

`}`

`}`

---

### HTML File

### Script

```jsx
function configRuang(data) {
  return {
    element: "#ruang_auto",
    url: "/api/emr/autocomplete?source_name=ruang_kelas",
    markup_template: function (repo) {
      return `<b>${repo.nama_bangsal}</b> - Ruang ${repo.nama_ruang}  <small>(${repo.nama_kelas})</small>`;
    },
    selection_template: function (repo) {
      // tulis format string untuk label autocomplete

      // Previous Code : Bug when edit doc
      // data.pasien.ruang = repo.nama
      var data_test = {
        nama_bangsal: repo.nama_bangsal || data.pasien.bangsal,
        nama_ruang: repo.nama_ruang || data.pasien.ruang,
        nama_kelas: repo.nama_kelas || data.pasien.kelas,
      }; // res = repo.nama ;

      data.pasien.bangsal = data_test.nama_bangsal;
      data.pasien.ruang = data_test.nama_ruang;
      data.pasien.kelas = data_test.nama_kelas;

      return `${data_test.nama_bangsal} - Ruang ${data_test.nama_ruang} - ${data_test.nama_kelas}`;
    },
  };
}
```

`function init_doc(doc_id, data, operation){`

`…`

`var app = new Vue({`

`…`

`methods : {`

`init: function () {`

```jsx
autocomplete(configRuang(data));
```

`}`

`}`

`})`

`}`

`function init_doc_add(data) {`

```jsx
bridgingInpatientInformation(data);
```

`}`

function init_doc_edit(data) {

```jsx
bridgingInpatientInformation(data, "edit");
```

}

```jsx
function bridgingInpatientInformation(data, operation = "add") {
	if (operation === "edit") {
		// Bridging ruangan
		setSelect2($('#ruang_auto'), data.pasien.ruang, data.pasien.ruang);
	} else {
		// Bridging ruangan
		const ruang = data.external_link.inpatient_information.no_ruang || "";
		data.pasien.ruang = data.external_link.inpatient_information.no_ruang || "";
		data.pasien.bangsal = data.external_link.inpatient_information.nama_bangsal || "";
		data.pasien.kelas = data.external_link.inpatient_information.nama_kelas || "";
		setSelect2($('#ruang_auto'), ruang, ruang);
		
		// Bridging waktu masuk
		data.pasien.tanggal_masuk = [dateTimeParse](../Custom%20Functions/Custom%20Functions%20And%20HTML%2010fad865ccce824d9ced8117a0e10b5b.md)(data.external_link.inpatient_information.waktu_masuk).date;
		data.pasien.tanggal_masuk_indo = [dateTimeParse](../Custom%20Functions/Custom%20Functions%20And%20HTML%2010fad865ccce824d9ced8117a0e10b5b.md)(data.external_link.inpatient_information.waktu_masuk).dateWithMonthName;
		data.pasien.jam_masuk = [dateTimeParse](../Custom%20Functions/Custom%20Functions%20And%20HTML%2010fad865ccce824d9ced8117a0e10b5b.md)(data.external_link.inpatient_information.waktu_masuk).time;
	}  
}
```

### HTML

```html
<select class="form-control" id="ruang_auto" name="ruang_tmp" style="width: 100%;"></select>
```