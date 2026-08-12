# Diagnosis Autocomplete

Owner: fuadnur12
Tags: autocomplete, diagnosa, diagnosis

### Configuration

`{`

`"external_link" : {`

`….`

```json
"diagnosa_data": {
    "source_type": "ws",
    "source": "[simrs]/e_doc_api/visitation/diagnosa/<reg_number>",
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
...
```

`“external_link” : {`

```json
"diagnosa_data": [
  {
    "no_register":"2211160432",
    "id_pasien":285984,
    "id_pendaftaran":110410,
    "id_layanan_pendaftaran":115103,
    "id_dokter":26,
    "nama_dokter":"Ilonna Putri Pertiwi, dr",
    "id_spesialis":2,
    "nama_spesialis":"Umum",
    "id_profesi":1,
    "nama_profesi":"Dokter",
    "id_sebab_sakit":8486,
    "kode_sebab_sakit":"O809",
    "nama_sebab_sakit":"Single spontaneous delivery, unspecified",
    "icd_x":"O80.9",
    "deskripsi":"",
    "kasus":"Baru",
    "post":"Diagnosa Akhir",
    "primer":"Primer"
  },
  {
    "no_register":"2211160432",
    "id_pasien":285984,
    "id_pendaftaran":110410,
    "id_layanan_pendaftaran":115103,
    "id_dokter":26,
    "nama_dokter":"Ilonna Putri Pertiwi, dr",
    "id_spesialis":2,
    "nama_spesialis":"Umum",
    "id_profesi":1,
    "nama_profesi":"Dokter",
    "id_sebab_sakit":8486,
    "kode_sebab_sakit":"O809",
    "nama_sebab_sakit":"Single spontaneous delivery, unspecified",
    "icd_x":"O80.9",
    "deskripsi":"",
    "kasus":"Baru",
    "post":"Diagnosa Akhir",
    "primer":"Primer"
  }
]
```

`}`

`}`

---

### HTML File

### Script

```jsx
function configDiagnosa(data) {
    return {
        element: '#icdx_auto',
        url: '/api/emr/autocomplete?source_name=diagnosa',
        markup_template: function (repo) {
            return `<b>${repo.icd_x}</b> | ${repo.deskripsi}`;
        },
        selection_template: function (repo) {
            // tulis format string untuk label autocomplete
            var res = '';
            if (repo.icd_x != undefined) {
                DIAGNOSA_TMP = [{ icd_x: repo.icd_x, nama_sebab_sakit: repo.deskripsi }];
                res = (repo.icd_x + ' - ' + repo.deskripsi);
            }

            return res;
        }
    }
}
```

`function init_doc(doc_id, data, operation){`

`…`

`var app = new Vue({`

`…`

`methods : {`

`init : {`

```jsx
autocomplete(configDiagnosa(data));
```

`},`

```jsx
add_diagnosa: function () {
    data.<sesuaikan_data>.push(...DIAGNOSA_TMP)
},
del_diagnosa: function (i) {
    if (i > -1) {
        this.<sesuaikan_data>.splice(i, 1);
    }
}
```

`}`

`})`

`}`

`function init_doc_add(data) {`

```jsx
bridgingDiagnosis(data);
```

`}`

function init_doc_edit(data) {

```jsx
bridgingDiagnosis(data);
```

}

```jsx
function bridgingDiagnosis(data) {
		const diagnosis_ext = data.external_link.diagnosa_data || [];
		
    data.<sesuaikan_data> = diagnosis_ext;
}
```

### HTML

`<form>`

```html
<div class="col-md-12">
    <div class="row mb-2 justify-content-center">
        <div class="col-md-8 pr-0">
            <select class="form-control" id="icdx_auto" name="icdx_tmp"
                style="width:100%;"></select>
        </div>
        <div class="col-md-4 text-right">
            <button type="button" style="width: 100%; height: 100%;" @click="add_diagnosa()"
                class="btn btn-sm btn-success"><i class="fa fa-plus"></i> Tambah Data</button>&ensp;
        </div>
    </div>
</div>
<div class="col-md-12" v-for='(item, key) in diagnosis_pra_operasi_list' :key='key'>
    <div class="row mb-2">
        <div class="col-md-10">
            <div class="">{{key+1}}.&nbsp;{{item.icd_x}}&nbsp;-&nbsp;{{item.nama_sebab_sakit}} <span
                    v-if='item.nama_sebab_sakit == "Belum diketahui"'>&nbsp;-&nbsp;{{item.deskripsi}}</span>
            </div>
        </div>
        <div class="col-md-2 text-right">
            <button type="button" @click="del_diagnosa(key)" class="btn btn-sm btn-danger"><i
                    class="fa fa-minus"></i></button>
        </div>
    </div>
</div>
```

`</form>`