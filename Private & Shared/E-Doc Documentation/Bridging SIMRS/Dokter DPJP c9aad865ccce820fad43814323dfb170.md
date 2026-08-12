# Dokter DPJP

Owner: fuadnur12
Tags: DPJP, dokter

### Configuration

`{`

`"external_link" : {`

```json
"dokter_dpjp_data": {
    "source_type": "ws",
    "source": "[simrs]/e_doc_api/visitation/doctor_dpjp/<reg_number>",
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
"drawer_ttd": {
    "ttd_1": {
        "qr_code": true,
        "stroke": "",
        "label": "DPJP Anestesi",
        "name": "Julaikha"
    }
}
```

`“external_link” : {`

```json
"dokter_dpjp_data": {
    "no_register": "1910250010",
    "id_pasien": "00002248",
    "id_pendaftaran": 225,
    "id_layanan_pendaftaran": 276,
    "id_dokter_dpjp": 634,
    "nama_dokter_dpjp": "dr. Priyo Budi Santosa, Sp.A M.Kes",
    "id_spesialis": 1,
    "nama_spesialis": "Anak",
    "id_profesi": 2,
    "nama_profesi": "Dokter Spesialis",
    "nip": "",
    "no_sip": "",
    "no_str": "",
    "no_sik": "",
    "ttd_image" : "000002_682b2a74c336d.png"
}
```

`}`

`}`

---

### HTML File

### Script

```jsx
function configDokterTTD1(data) {
  return {
      element: '#dokter_ttd_auto1',
      url: '/api/emr/autocomplete?source_name=dokter',
      query_params: {
          status: '',
          spesialisasi: ''
      },
      markup_template: function (repo) {
          return `<b>${repo.nama}</b>`;
      },
      selection_template: function (repo) {
          // tulis format string untuk label autocomplete
          if (repo.id != '') {
              // Newest code
              data.drawer_ttd.ttd_1.name = repo.nama || data.drawer_ttd.ttd_1.name;
          }

          return data.drawer_ttd.ttd_1.name || "";
      }
  }
}
```

`function init_doc(doc_id, data, operation){`

`…`

`var app = new Vue({`

`…`

`methods : {`

`…`

init: function () {

```jsx
// Setup auto complete
autocomplete(configDokterTTD1(data));
```

`}`

`}`

`})`

`}`

`function init_doc_add(data) {`

```jsx
bridgingDokterDPJP(data);
```

`}`

function init_doc_edit(data) {

```jsx

```

}

```jsx
function bridgingDokterDPJP(data) {
  const dpjp = data.external_link.dokter_dpjp_data.nama_dokter_dpjp || "";
  data.drawer_ttd.ttd_1.name = data.external_link.dokter_dpjp_data.nama_dokter_dpjp || "";
  setSelect2($('#dokter_ttd_auto1'), dpjp, dpjp);
  
  // Set Tanda Tangan Dokter (jika ada)
  const ttd_image = data.external_link.dokter_dpjp_data.ttd_image;  
  if (ttd_image) {
      const full_url = getUrlHandler() + ttd_image;
      data.tanda_tangan = full_url;
  } else {
      data.tanda_tangan = "";
  }
}
```

```html
<select id="dokter_ttd_auto1" class="form-control" style="width: 300px;"></select>
```