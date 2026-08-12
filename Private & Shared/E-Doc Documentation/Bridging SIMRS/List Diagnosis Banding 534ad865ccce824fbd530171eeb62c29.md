# List Diagnosis Banding

Owner: fuadnur12
Tags: banding, diagnosa, diagnosis, list, pilih semua

> Penyesuaian diagnosa September 18, 2025
> 
- Diagnosa Banding / Sementara : Text Area + Autocomplete (tanpa bridging)

### Preview

### Configuration

`{`

`"external_link" : {`

`…`

```json
"diagnosa_list": {
    "source_type": "ws",
    "source": "[simrs]/e_doc_api/visitation/diagnosa_list/<reg_number>",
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

```jsx
// DIAGNOSA BANDING / SEMENTARA
"diagnosa_banding_group" : "",
"diagnosa_banding_freetext": "",
"diagnosa_banding_autocomplete": [],
```

`“external_link” : {`

```json
"diagnosa_list": [
	{
      "no_register": "2202230010",
      "id_pasien": "00206957",
      "id_pendaftaran": 10,
      "id_layanan_pendaftaran": 1652,
      "jenis": "Rawat Inap",
      "tanggal": "2022-03-01",
      "jam": "09:27:15",
      "layanan": [{
          "id_diagnosa": 823,
          "id_dokter": 177,
          "nama_dokter": "Reizkiana Feva K.D. dr.Hj.,SpA                    ",
          "id_spesialis": 1,
          "nama_spesialis": "Anak",
          "id_profesi": 2,
          "nama_profesi": "Dokter Spesialis",
          "id_sebab_sakit": 3504,
          "kode_sebab_sakit": "J180",
          "nama_sebab_sakit": "Bronchopneumonia, unspecified",
          "icd_x": "J18.0",
          "deskripsi": "",
          "kasus": "Baru",
          "post": "Diagnosa Sementara",
          "primer": "Primer"
      },
      {
          "id_diagnosa": 826,
          "id_dokter": 177,
          "nama_dokter": "Reizkiana Feva K.D. dr.Hj.,SpA                    ",
          "id_spesialis": 1,
          "nama_spesialis": "Anak",
          "id_profesi": 2,
          "nama_profesi": "Dokter Spesialis",
          "id_sebab_sakit": 3504,
          "kode_sebab_sakit": "J180",
          "nama_sebab_sakit": "Bronchopneumonia, unspecified",
          "icd_x": "J18.0",
          "deskripsi": "BP",
          "kasus": "Baru",
          "post": "Diagnosa Akhir",
          "primer": "Primer"
      }]
  },
  {
      "no_register": "2202230010",
      "id_pasien": "00206957",
      "id_pendaftaran": 10,
      "id_layanan_pendaftaran": 1652,
      "jenis": "Rawat Inap",
      "tanggal": "2022-03-01",
      "jam": "09:27:15",
      "layanan": [{
          "id_diagnosa": 823,
          "id_dokter": 177,
          "nama_dokter": "Reizkiana Feva K.D. dr.Hj.,SpA                    ",
          "id_spesialis": 1,
          "nama_spesialis": "Anak",
          "id_profesi": 2,
          "nama_profesi": "Dokter Spesialis",
          "id_sebab_sakit": 3504,
          "kode_sebab_sakit": "J180",
          "nama_sebab_sakit": "Bronchopneumonia, unspecified",
          "icd_x": "J18.0",
          "deskripsi": "",
          "kasus": "Baru",
          "post": "Diagnosa Sementara",
          "primer": "Primer"
      },
      {
          "id_diagnosa": 826,
          "id_dokter": 177,
          "nama_dokter": "Reizkiana Feva K.D. dr.Hj.,SpA                    ",
          "id_spesialis": 1,
          "nama_spesialis": "Anak",
          "id_profesi": 2,
          "nama_profesi": "Dokter Spesialis",
          "id_sebab_sakit": 3504,
          "kode_sebab_sakit": "J180",
          "nama_sebab_sakit": "Bronchopneumonia, unspecified",
          "icd_x": "J18.0",
          "deskripsi": "BP",
          "kasus": "Baru",
          "post": "Diagnosa Akhir",
          "primer": "Primer"
      }]
  }
],
```

`}`

`}`

---

### HTML File

### Script

```jsx
// DIAGNOSA BANDING / SEMENTARA
function configDiagnosaBanding(data){
    return  {
        element : '#icdx_auto_banding',
        url: '/api/emr/autocomplete?source_name=diagnosa',
        markup_template: function(repo){
            return `<b>${repo.icd_x}</b> | ${repo.deskripsi}`;
        },
        selection_template: function(repo){
            // tulis format string untuk label autocomplete
            var res = '';
            if (repo.icd_x != undefined) {
                DIAGNOSA_BANDING_TMP = [{icd_x: repo.icd_x, nama_sebab_sakit: repo.deskripsi}];
                res = (repo.icd_x +' - '+repo.deskripsi);
            }
            
            return res;
        }
    }
}
```

`function init_doc(doc_id, data, operation){`

`var app = new Vue({`

`methods : {`

`init : {`

```jsx
// DIAGNOSA BANDING / SEMENTARA
autocomplete(configDiagnosaBanding(data));
if(operation === 'add'){
    init_doc_add(data);
}
```

`}`

`saveDoc: function () {`

```jsx
this.diagnosa_banding_group = [combineDiagnoses](../Custom%20Functions/combineDiagnoses%20ac6ad865ccce8200b6e981804f380ffc.md)(this.diagnosa_banding_freetext, this.diagnosa_banding_autocomplete);
```

`}`

```jsx
// DIAGNOSA BANDING / SEMENTARA
add_diagnosa_banding: function () {
    this.diagnosa_banding_autocomplete.push(...DIAGNOSA_BANDING_TMP)
},
del_diagnosa_banding: function (i) {
    if (i > -1) this.diagnosa_banding_autocomplete.splice(i, 1);
}

```

`}`

`})`

`}`

### HTML

`<form>`

```html
<!--FORM DIAGNOSA BANDING / SEMENTARA-->
<div class="row">
    <div class="col-md-12 row mt-1">
        <label for="text_diag_banding" class="col-md-12 col-form-label pb-0">
            <span class="pt-2" ><b>DIAGNOSIS BANDING</b></span>
        </label>
    </div>
    <div class="col-md-12 mt-2">
        <div class="row">
            <div class="col-md-12">
                <textarea type="text" id="text_diag_banding" class="form-control"
                    v-model="diagnosa_banding_freetext"></textarea>
            </div>
        </div>
        <div class="row">
            <div class="col-md-9">
                <select id="icdx_auto_banding" class="form-control" style="width:100%;"></select>
            </div>
            <div class="col-md-3">
                <p class="text-left" style="margin-top: 3px">
                    <button type="button" @click="add_diagnosa_banding()" class="btn btn-sm btn-success w-100"><i
                            class="fa fa-plus"></i> Tambah Diagnosa Banding</button>&ensp;
                </p>
            </div>
        </div>
    </div>
    <div class="col-md-12 mt-2">
        <div class="row" v-for="(item, key) in diagnosa_banding_autocomplete" :key="key">
            <div class="col-sm-1 text-left mt-2">{{ key + 1 }}</div>
            <div class="col-sm-10 mt-2">
                {{ item.icd_x }} - {{ item.nama_sebab_sakit }} | {{ item.deskripsi }}
            </div>
            <div class="col-sm-1 mt-2 text-end">
                <button type="button" @click="del_diagnosa_banding(key)" class="btn btn-sm btn-danger">
                    <i class="fa fa-trash"></i>
                </button>
            </div>
        </div>
    </div>
</div>
```

`</form>`

### Jasper Field

```xml
<field name="diagnosa_freetext" class="java.lang.String">
	<property name="net.sf.jasperreports.json.field.expression" value="diagnosa_banding_group"/>
	<fieldDescription><![CDATA[diagnosa_banding_group]]></fieldDescription>
</field>
```

### Update Issue

- update icon button delete autocomplete menjadi fa-trash   | February 27, 2026
- update warna tambah data diagnosa   | February 23, 2026
- Perbaikan layout form html | September 26, 2025