# List Action Patient

Owner: fuadnur12
Tags: action, icd9, list, pilih semua, tindakan

### Preview

![image.png](List%20Action%20Patient/image.png)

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
"tindakan_group": "",
"tindakan_freetext": "",
"tindakan_list": [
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
                TINDAKAN_TMP = {
                    "nama_layanan": repo.layanan || "",
                    "icd_9_code": repo.code_icd9 || "",
                    "icd_9_name": repo.description_icd9 || ""
                }
            } else {
                TINDAKAN_TMP = {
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

```jsx
[setupIndexExpand](../Custom%20Functions/setupIndexExpand%20c96ad865ccce8356b2a8816e373ae4c0.md)(data, 'index_expand_tindakan', 'tindakan_data', false);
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

saveDoc: function () {

```jsx
this.tindakan_group = [combineActions](../Custom%20Functions/combineActions%20167ad865ccce835abc5901b256d15b82.md)(this.tindakan_freetext, this.tindakan_list);
```

}

```jsx
saveTindakan: function () {
    this.tindakan_freetext = "";
    let no = 1;
    this.external_link.tindakan_data.forEach((x, i) => {
      if (this.index_expand_tindakan[i][0].selected === true) {
          const tindak = this.external_link.tindakan_data[i];
          this.tindakan_freetext += `${no}. ${tindak.id_layanan_pendaftaran} - ${tindak.nama_layanan}\n`;
          no++;
      }
    });
    $('#hasilTindakanModal').modal('toggle');
},
addTindakan: function(event){
    this.tindakan_list.push(TINDAKAN_TMP)
    setSelect2($('#tindakan_auto'), "", "")
    TINDAKAN_TMP = {
        "nama_layanan": "",
        "icd_9_code": "",
        "icd_9_name": ""
    }
},
deleteTindakan: function(i){
    if(i > -1){
        this.tindakan_list.splice(i,1);
    }
}
```

```jsx
checkAllBridgingList: function (indexExpand, isSingleCheck = false, primerFilter = null) {
    const hasAnyUnselected = this[indexExpand].some((subArray) => {
        return subArray.some((item) => !item.selected);
    });

    const areAllSelected = this[indexExpand].every((subArray) => {
        return subArray.every((item) => item.selected);
    });

    if (!isSingleCheck) {
        // Iterasi array lapis pertama
        this[indexExpand].forEach((subArray, parentIndex) => {
            // Iterasi array lapis kedua
            subArray.forEach((item, childIndex) => {
                // Ambil data diagnosa terkait

                // Jika ada filter primer, cek dulu sebelum set selected
                if (primerFilter) {
                    const diag = this.external_link.diagnosa_list[parentIndex].layanan[childIndex];
                    if (diag.primer === primerFilter) {
                        this.$set(item, "selected", this[`${indexExpand}_check_all`]);
                    }
                } else {
                    // Tanpa filter → set semua
                    this.$set(item, "selected", this[`${indexExpand}_check_all`]);
                }
            });
        });
    } else {
        if (areAllSelected) this[`${indexExpand}_check_all`] = true;
        else this[`${indexExpand}_check_all`] = false;
    }
},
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
bridgingTindakan(data);
```

}

`// Bridging function here`

```jsx
function bridgingTindakan(data) {
    // Jika hanya ada satu data tindakan
    if (data.external_link.tindakan_data.length === 1) {
        let hasil_tindakan = "";
        data.external_link.tindakan_data.map((v, i) => {
            hasil_tindakan += `${i + 1}. ${v.id_layanan_pendaftaran} - ${v.nama_layanan}\n`;
        });

        // Simpan hasil tindakan
        data.tindakan_free_text = hasil_tindakan;
    }
}
```

### HTML

`<form>`

```html
<!-- TINDAKAN -->
<div class="col-md-12 mt-4">
    <div class="row">
        <div class="col-md-12">
            <label for="aspek_medis_tindakan_medis">
                <b>Tindakan Medis &nbsp; &nbsp;</b>
                <button
                    v-if="external_link.tindakan_data.length > 1"
                    type="button"
                    title="Tindakan"
                    data-toggle="modal"
                    data-target="#hasilTindakanModal"
                    class="btn btn-info btn-sm"
                >
                    Pilih Hasil Tindakan
                </button>
            </label>
            <textarea class="form-control" id="aspek_medis_tindakan_medis" rows="3" v-model="tindakan_freetext"></textarea>
        </div>
    </div>
    <div class="row mt-1">
        <div class="col-md-12">
            <div class="row mb-2 justify-content-center">
                <div class="col-md-8 pr-0">
                    <select class="form-control" id="tindakan_auto" name="tindakan_auto" title="Tindakan" style="width: 100%"></select>
                </div>
                <div class="col-md-4 text-right">
                    <button type="button" style="width: 100%; height: 100%" @click="addTindakan()" class="btn btn-sm btn-success">
                        <i class="fa fa-plus"></i>
                        Tambah Data
                    </button>
                    &ensp;
                </div>
            </div>
        </div>
        <!-- perulangan untuk list tindakan -->
        <div class="col-md-12" v-for="(item, key) in tindakan_list" :key="key">
            <div class="row mb-2">
                <div class="col-md-10">
                    <div>
                        {{ key + 1 }}.
                        <!--&nbsp;{{ item.id_layanan }}&nbsp;-&nbsp;-->
                        <span v-html="item.nama_layanan"></span>
                        <span v-if="item.nama_layanan === 'Belum diketahui'">Belum Di ketahui</span>
                    </div>
                </div>
                <div class="col-md-2 text-right">
                    <button type="button" @click="deleteTindakan(key)" class="btn btn-sm btn-danger" title="Hapus3"><i class="fa fa-minus"></i></button>
                </div>
            </div>
        </div>
    </div>
</div>
```

```html
<!--START TINDAKAN MODAL-->
<div class="modal fade" id="hasilTindakanModal" tabindex="-1" role="dialog" aria-labelledby="hasilTindakanModalTitle" aria-hidden="true">
    <div class="modal-dialog modal-lg" role="document">
        <div class="modal-content">
            <div class="modal-header">
                <h5 class="modal-title">Hasil Tindakan Utama</h5>
                <button type="button" class="close" data-dismiss="modal" aria-label="Close">
                    <span aria-hidden="true">&times;</span>
                </button>
            </div>
            <div class="modal-body">
                <div>
                    <!-- Modal Loop Tindakan -->
                    <div
                        v-for="(tindakanItem, i) in external_link.tindakan_data"
                        :key="i"
                        class="mb-2 px-3 py-2 rounded border-bottom font-weight-bold d-flex justify-content-between align-items-center tindakan-item"
                        :class="{
                            'bg-primary text-white': index_expand_tindakan[i][0].selected,
                            'bg-light': !index_expand_tindakan[i][0].selected
                        }"
                        @click="index_expand_tindakan[i][0].selected = !index_expand_tindakan[i][0].selected, checkAllBridgingList('index_expand_tindakan', true)"
                    >
                        <div class="nav-link mb-0">
                            <strong>{{ i + 1 }}.</strong>
                            {{ tindakanItem.id_layanan_pendaftaran }} - {{ tindakanItem.nama_layanan }}
                        </div>
                        <div>
                            <div class="custom-control custom-checkbox">
                                <input
                                    type="checkbox"
                                    class="custom-control-input"
                                    :id="'customCheckTindakanUtama'+i"
                                    :checked="index_expand_tindakan[i][0].selected"
                                    @change="index_expand_tindakan[i][0].selected = !index_expand_tindakan[i][0].selected, checkAllBridgingList('index_expand_tindakan', true)"
                                />

                                <label class="custom-control-label" :for="'customCheckTindakanUtama'+i"></label>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
            <div class="modal-footer">
                <div class="input-group mb-0" style="display: flex; flex-wrap: nowrap; align-items: stretch; width: fit-content; height: 38px">
                    <div class="input-group-prepend">
                        <div class="input-group-text">
                            <input
                                id="checkAllButtonTindakan"
                                type="checkbox"
                                @change="checkAllBridgingList('index_expand_tindakan')"
                                v-model="index_expand_tindakan_check_all"
                            />
                        </div>
                    </div>
                    <label
                        for="checkAllButtonTindakan"
                        class="form-check-label font-weight-bold rounded-right"
                        style="padding: 0.375rem 0.75rem; border: 1px solid #ced4da; display: flex; align-items: center; font-size: 16px"
                    >
                        Pilih semua
                    </label>
                </div>
                <button type="button" class="btn btn-primary mb-0" @click="saveTindakan">Simpan</button>
                <button type="button" class="btn btn-secondary mb-0" data-dismiss="modal">Tutup</button>
            </div>
        </div>
    </div>
</div>
<!--END TINDAKAN MODAL-->
```

`</form>`

### Jasper

```xml
<field name="tindakan_group" class="java.lang.String">
	<property name="net.sf.jasperreports.json.field.expression" value="tindakan_group"/>
	<fieldDescription><![CDATA[tindakan_group]]></fieldDescription>
</field>
```

### Update Issue

- Pembaruan fungsi checkAllBridgingList | October 3, 2025
- Pembaruan tindakan data pada external_link | October 1, 2025