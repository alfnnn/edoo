# Action Patient

Owner: fuadnur12
Tags: action, icd9, tindakan

### Configuration

`{`

`"external_link" : {`

```json
"tindakan_data": {
    "source_type": "ws",
    "source": "[simrs]/e_doc_api/visitation/action_patient/<reg_number>",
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
"tindakan": [
		{
		    "nama_layanan": "Poliklinik Bedah, ",
		    "icd_9_code": "89.08",
		    "icd_9_name": "Other consultation"
		}
]

```

`“external_link” : {`

```json
"tindakan_data": [
    {
        "no_register": "2504280022",
        "id_pasien": "106560",
        "id_pendaftaran": 152,
        "id_layanan_pendaftaran": 437,
        "jenis": "Rawat Inap",
        "nama_layanan": "Jasa Perawatan",
        "qty": 1,
        "tanggal": "2025-04-28",
        "jam": "16:15:15",
        "user": "Isnan",
        "icd_9_code": "",
        "icd_9_name": ""
    },
    {
        "no_register": "2504280022",
        "id_pasien": "106560",
        "id_pendaftaran": 152,
        "id_layanan_pendaftaran": 437,
        "jenis": "Rawat Inap",
        "nama_layanan": "Askep",
        "qty": 1,
        "tanggal": "2025-04-28",
        "jam": "18:46:13",
        "user": "Isnan",
        "icd_9_code": "",
        "icd_9_name": ""
    },
    {
        "no_register": "2504280022",
        "id_pasien": "106560",
        "id_pendaftaran": 152,
        "id_layanan_pendaftaran": 437,
        "jenis": "Rawat Inap",
        "nama_layanan": "Pasang Infus (RI, D5, Asering)",
        "qty": 1,
        "tanggal": "2025-04-29",
        "jam": "08:45:04",
        "user": "Rohani",
        "icd_9_code": "",
        "icd_9_name": ""
    },
    {
        "no_register": "2504280022",
        "id_pasien": "106560",
        "id_pendaftaran": 152,
        "id_layanan_pendaftaran": 437,
        "jenis": "Rawat Inap",
        "nama_layanan": "Visite Dokter Spesialis",
        "qty": 1,
        "tanggal": "2025-04-29",
        "jam": "08:45:35",
        "user": "Rohani",
        "icd_9_code": "",
        "icd_9_name": ""
    }
]
```

`}`

`}`

---

### HTML File

### Script

```jsx
function configTindakan(data) {
    return {
        element: '#tindakan_auto',
        url: '/api/emr/autocomplete?source_name=tindakan',
        query_params: {
            kelas: '',
            jenis_tindakan: '',
            jenis: '',
            id_penjamin: ''
        },
        markup_template: function(repo) {
            return `<b>${repo.layanan || ''}</b>`; // Default ke string kosong jika repo.layanan undefined
        },
        selection_template: function(repo) {
            // Jika `repo.layanan` ada, gunakan nilainya; fallback ke `data.tindakan_tmp.nama_layanan`
            if (repo && repo.layanan !== undefined) {
                console.log("configTindakan : ", repo)
                data.tindakan_tmp = {
                    "nama_layanan": repo.layanan || "",
                    "icd_9_code": repo.code_icd9 || "",
                    "icd_9_name": repo.description_icd9 || ""
                }
            } else {
                data.tindakan_tmp = {
                    "nama_layanan": "",
                    "icd_9_code": "",
                    "icd_9_name": ""
                }
            }
            
            return repo.layanan || "";
        }
    };
}
```

`function init_doc(doc_id, data, operation){`

```xml
data.tindakan_tmp = {
    "nama_layanan": "",
    "icd_9_code": "",
    "icd_9_name": ""
};
```

`var app = new Vue({`

`…`

`methods : {`

`…`

init: function () {

```jsx
// Setup auto complete
autocomplete(configTindakan(data));
```

`},`

```jsx
addTindakan: function(event){
    this.tindakan.push(this.tindakan_tmp)
    setSelect2($('#tindakan_auto'), "", "")
    this.tindakan_tmp = {
        "nama_layanan": "",
        "icd_9_code": "",
        "icd_9_name": ""
    }
},
deleteTindakan: function(i){
    if(i > -1){
        this.tindakan.splice(i,1);
    }
}
```

`}`

`})`

`}`

`function init_doc_add(data) {`

```jsx
bridgingTindakan(data);
```

`}`

function init_doc_edit(data) {

```jsx

```

}

```jsx
function bridgingTindakan(data) {
  const extTindakan = data.external_link?.tindakan_data || [];
        
  if (extTindakan.length) {
      extTindakan.forEach((item)=>{
	      if (item.no_register) {
	         data.tindakan.push({
             "nama_layanan": item.nama_layanan || "",
              "icd_9_code": item.icd_9_code || "",
              "icd_9_name": item.icd_9_name || ""
	         });
         }
      });
  }
}
```

```html
<div class="col-md-12 mt-2">
    <div class="row">
        <div class="col-md-2 col-form-label">&emsp;&emsp;Nama Tindakan</div>
        <div class="col-md-10">
            <div class="row">
                <div class="col-md-8">
                    <select id="tindakan_auto" class="form-control" style="width:100%;"></select>
                </div>
                <div class="col-md-4">
                    <button type="button" class="btn btn-md btn-success" style="width: 100%" id="add_row_val" @click='addTindakan($event)' :disabled='isEmpty'><i class="fa fa-plus" ></i> Tambah Data</button><br/>
                </div>
            </div>
            <div class="row" v-for='(item,key) in tindakan' :key='key'>
                <div class="col-md-10">
                    <div class="row">
                        <div class="col-md-1">
                            <p class="mb-0">{{key+1}}.&nbsp;</p>
                        </div>
                        <div class="col-md-11">
                            <p v-html="item.nama_layanan" class="mb-0">{{item.nama_layanan}}</p>
                        </div>
                    </div>
                    <div class="row" v-show="item.icd_9_code !== '' || item.icd_9_name !== ''">
                        <div class="col-md-1"></div>
                        <div class="col-md-11">
                            <p>{{item.icd_9_code}} - {{item.icd_9_name}}</p>
                        </div>
                    </div>
                </div>
                <div class="col-md-2 text-right">
                    <button type="button" @click="deleteTindakan(key)" class="btn btn-sm btn-danger"><i class="fa fa-minus"></i></button>
                </div>
            </div>
        </div>
    </div>
</div>
```