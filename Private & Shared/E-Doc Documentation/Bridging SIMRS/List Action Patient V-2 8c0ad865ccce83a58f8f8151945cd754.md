# List Action Patient V-2

Owner: fuadnur12
Tags: action, icd9, list, pilih semua, tindakan

### Preview

![image.png](List%20Action%20Patient%20V-2/image.png)

![image.png](List%20Action%20Patient%20V-2/image%201.png)

### Configuration

`{`

`"external_link" : {`

```json
"tindakan_data_list": {
    "source_type": "ws",
    "source": "[simrs]/e_doc_api/visitation/action_patient_list/<reg_number>",
    "data_usage": ["copy"]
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
"tindakan_data_list": [
    {
        "no_register": "2410310418",
        "id_pasien": "181592",
        "id_pendaftaran": 847836,
        "id_layanan_pendaftaran": 932859,
        "jenis": "IGD",
        "tanggal": "2024-10-31",
        "jam": "16:45:40",
        "layanan": [
            {
                "id_tarif_tindakan": 996747,
                "nama_layanan": "Mengambil Darah Vena",
                "qty": 1
            },
            {
                "id_tarif_tindakan": 996748,
                "nama_layanan": "Suntik Oleh Perawat",
                "qty": 1
            },
            {
                "id_tarif_tindakan": 996749,
                "nama_layanan": "Observasi Medis IGD",
                "qty": 1
            },
            {
                "id_tarif_tindakan": 996750,
                "nama_layanan": "Tindakan Pasang Infus/Aff Infus",
                "qty": 1
            },
            {
                "id_tarif_tindakan": 996751,
                "nama_layanan": "Monitor Per Hari",
                "qty": 1
            },
            {
                "id_tarif_tindakan": 996752,
                "nama_layanan": "Pasang Monitor",
                "qty": 1
            },
            {
                "id_tarif_tindakan": 996755,
                "nama_layanan": "Pasang / Aff Cateter / DC",
                "qty": 1
            },
            {
                "id_tarif_tindakan": 996757,
                "nama_layanan": "Syiringe Pump Per Hari",
                "qty": 1
            }
        ]
    },
    {
        "no_register": "2410310418",
        "id_pasien": "181592",
        "id_pendaftaran": 847836,
        "id_layanan_pendaftaran": 933022,
        "jenis": "Rawat Inap",
        "tanggal": "2024-10-31",
        "jam": "22:15:53",
        "layanan": [
            {
                "id_tarif_tindakan": 997252,
                "nama_layanan": "Suntik Oleh Perawat",
                "qty": 1
            },
            {
                "id_tarif_tindakan": 997253,
                "nama_layanan": "Pasang Monitor",
                "qty": 1
            },
            {
                "id_tarif_tindakan": 997254,
                "nama_layanan": "Infus Pump Per Hari",
                "qty": 1
            },
            {
                "id_tarif_tindakan": 997255,
                "nama_layanan": "Syiringe Pump Per Hari",
                "qty": 1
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
[setupIndexExpand](../Custom%20Functions/setupIndexExpand%20c96ad865ccce8356b2a8816e373ae4c0.md)(data, 'index_expand_tindakan', 'tindakan_data_list');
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
    this.external_link.tindakan_data_list.forEach((x, i) => {
        x.layanan.forEach((v, j) => {
            if (this.index_expand_tindakan[i][j].selected) {
                const tindak = this.external_link.tindakan_data_list[i].layanan[j];
                this.tindakan_freetext += `${no}. ${tindak.id_tarif_tindakan} - ${tindak.nama_layanan}\n`;
                no++;
            }
        });
    });
    this.tindakan_freetext = this.tindakan_freetext.trim();
    $("#hasilTindakanModal").modal("toggle");
},
addTindakan: function (event) {
    this.tindakan_list.push(TINDAKAN_TMP);
},
deleteTindakan: function (i) {
    if (i > -1) this.tindakan_list.splice(i, 1);
},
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
    if (data.external_link.tindakan_data_list.length === 1) {
        let hasil_tindakan = "";
        data.external_link.tindakan_data_list.forEach((v, i) => {
            v.layanan.forEach((x, j) => {
                hasil_tindakan += `${j + 1}. ${x.id_tarif_tindakan} - ${x.nama_layanan}\n`;
            });
        });

        // Simpan hasil tindakan
        if (!data.tindakan_freetext.trim() && hasil_tindakan.trim()) {
            data.tindakan_freetext = hasil_tindakan.trim();
        }
    }
}
```

### HTML

`<form>`

```html
<!-- Start Tindakan -->
    <div class="card patient-card shadow-sm mt-5" id="tindakan">
        <div class="card-header bg-light">
            <h5 class="mb-0 text-dark">
                Tindakan
                <button v-if="external_link?.tindakan_data_list?.length > 1" type="button" title="Tindakan"
                    data-toggle="modal" data-target="#hasilTindakanModal" class="btn btn-info btn-sm">
                    Hasil tindakan
                </button>
            </h5>
        </div>
        <div class="card-body">
            <div class="row">
                <div class="col-md-12">
                    <div>
                        <div class="row">
                            <div class="col-md-12">
                                <textarea class="form-control" id="aspek_medis_tindakan_medis" rows="3"
                                    v-model="tindakan_freetext"></textarea>
                            </div>
                        </div>
                        <div class="row mt-1">
                            <div class="col-md-12">
                                <div class="row mb-2 justify-content-center">
                                    <div class="col-md-8 pr-0">
                                        <select class="form-control" id="tindakan_auto" name="tindakan_auto" title="Tindakan"
                                            style="width: 100%"></select>
                                    </div>
                                    <div class="col-md-4 text-right">
                                        <button type="button" style="width: 100%; height: 100%" @click="addTindakan()"
                                            class="btn btn-sm btn-success">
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
                                        <button type="button" @click="deleteTindakan(key)" class="btn btn-sm btn-danger" title="Hapus3">
                                            <i class="fa fa-trash"></i>
                                        </button>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>
    <!-- End Tindakan -->
```

```html
<!--START TINDAKAN MODAL-->
<div class="modal fade" id="hasilTindakanModal" tabindex="-1" role="dialog" aria-labelledby="hasilTindakanModalTitle" aria-hidden="true">
    <div class="modal-dialog modal-lg" role="document">
        <div class="modal-content">
            <div class="modal-header">
                <h5 class="modal-title">Hasil Tindakan</h5>
                <button type="button" class="close" data-dismiss="modal" aria-label="Close">
                    <span aria-hidden="true">&times;</span>
                </button>
            </div>
            <div class="modal-body">
                <div>
                    <div class="mb-3" v-for="(jenisLayanan,i) in external_link.tindakan_data_list" :key="i">
                        <h6><u>{{jenisLayanan.jenis}} {{jenisLayanan.tanggal}} {{jenisLayanan.jam}}</u></h6>
                        <div v-for="(TindakanItem,j) in jenisLayanan.layanan" :key="j" class="mb-1 mx-2">
                            <div
                                class="col-12 row justify-content-between px-3 rounded border-bottom font-weight-bold"
                                :class="{'bg-primary':index_expand_tindakan[i][j].expand, 'bg-light': !index_expand_tindakan[i][j].expand }"
                            >
                                <label
                                    style="cursor: pointer"
                                    :for="'customCheckTindakan'+i+j"
                                    class="nav-link col mb-0"
                                    :class="{'text-white':index_expand_tindakan[i][j].expand}"
                                    @click="navCollapse(i, j, 'index_expand_tindakan')"
                                >
                                    {{ TindakanItem.nama_layanan }}
                                </label>
                                <div class="nav-link">
                                    <div class="custom-control custom-checkbox">
                                        <input
                                            type="checkbox"
                                            @change="checkAllBridgingList('index_expand_tindakan', true)"
                                            class="custom-control-input"
                                            :id="'customCheckTindakan'+i+j"
                                            v-model="index_expand_tindakan[i][j].selected"
                                        />
                                        <label class="custom-control-label" :for="'customCheckTindakan'+i+j"></label>
                                    </div>
                                </div>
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
                <button type="button" class="btn btn-primary" @click="saveTindakan">Simpan</button>
                <button type="button" class="btn btn-secondary" data-dismiss="modal">Tutup</button>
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

- Update preview dan tampilan form | June 30, 2026
- Menambahkan operator chaining pada kondisi button modal | February 24, 2026
- Pembaruan tindakan data pada external_link | October 1, 2025