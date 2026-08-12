# List Diagnosis Pasca Ops

Owner: fuadnur12
Tags: diagnosa pasca ops, diagnosis pasca ops, fix format, list, pilih semua

### Preview

![image.png](List%20Diagnosis%20Pasca%20Ops/image.png)

![image.png](List%20Diagnosis%20Pasca%20Ops/image%201.png)

### Configuration

`{`

`"external_link" : {`

`…`

```json
"operation_data" : {
    "source_type": "ws",
		"source" : "[simrs]/e_doc_api/visitation/operation/<reg_number>",
		"data_usage" : ["copy"]
},
```

`}`

`}`

### Data Sample

`{`

`“sample” : {`

```jsx
"diagnosa_pasca_ops_freetext" : "",
"diagnosa_pasca_ops_group" : "",
"diagnosa_pasca_ops_list" : [],
```

`“external_link” : {`

```json
"operation_data" : [
    {
      "no_register":"2210030030",
      "id_pasien":"00010155",
      "id_pendaftaran":5759,
      "id_layanan_pendaftaran":5824,
      "no_registrasi_operasi":"00000002",
      "id_kamar_operasi":2,
      "mulai_operasi":"2022-10-03 17:15:00",
      "selesai_operasi":"2022-10-03 17:40:00",
      "status":"Confirmed",
      "deskripsi_pra_ops":"gigi terpendam",
      "deskripsi_pasca_ops":"post odontectomy. jahitan (+), bleeding (-)",
      "nama_kamar_operasi":"Kamar Operasi Minor",
      "operasi":[
        {
          "id_bobot_operasi":12,
          "nama_layanan":"Pencabuatan Kelas Emergency",
          "nama_bobot_operasi":"OPERASI SEDANG 2"
        }
      ],
      "diagnosa_pra_ops":[
        {
          "id_sebab_sakit":3684,
          "kode_sebab_sakit":"K010",
          "nama_sebab_sakit":"Embedded teeth",
          "icd_x":"K01.0"
        },
        {
          "id_sebab_sakit":3684,
          "kode_sebab_sakit":"K010",
          "nama_sebab_sakit":"Embedded teeth",
          "icd_x":"K01.0"
        }
      ],
      "diagnosa_pasca_ops":[
        {
          "id_sebab_sakit":32568,
          "kode_sebab_sakit":"Z489",
          "nama_sebab_sakit":"Surgical follow-up care, unspecified",
          "icd_x":"Z48.9"
        }
      ]
    },
    {
      "no_register":"2210030030",
      "id_pasien":"00010155",
      "id_pendaftaran":5759,
      "id_layanan_pendaftaran":5824,
      "no_registrasi_operasi":"00000002",
      "id_kamar_operasi":2,
      "mulai_operasi":"2022-10-03 17:15:00",
      "selesai_operasi":"2022-10-03 17:40:00",
      "status":"Confirmed",
      "deskripsi_pra_ops":"gigi terpendam",
      "deskripsi_pasca_ops":"post odontectomy. jahitan (+), bleeding (-)",
      "nama_kamar_operasi":"Kamar Operasi Minor",
      "operasi":[
        {
          "id_bobot_operasi":12,
          "nama_layanan":"Pencabuatan Kelas Emergency",
          "nama_bobot_operasi":"OPERASI SEDANG 2"
        }
      ],
      "diagnosa_pra_ops":[
        {
          "id_sebab_sakit":3684,
          "kode_sebab_sakit":"K010",
          "nama_sebab_sakit":"Embedded teeth",
          "icd_x":"K01.0"
        },
        {
          "id_sebab_sakit":3684,
          "kode_sebab_sakit":"K010",
          "nama_sebab_sakit":"Embedded teeth",
          "icd_x":"K01.0"
        }
      ],
      "diagnosa_pasca_ops":[
        {
          "id_sebab_sakit":32568,
          "kode_sebab_sakit":"Z489",
          "nama_sebab_sakit":"Surgical follow-up care, unspecified",
          "icd_x":"Z48.9"
        }
      ]
    }
],
```

`}`

`}`

---

### HTML File

### Script

```jsx
function configDiagnosaPascaOps(data) {
    return {
        element : '#pasca_ops_auto',
        url: '/api/emr/autocomplete?source_name=diagnosa',
        markup_template: function(repo){
            return `<b>${repo.icd_x}</b> | ${repo.deskripsi}`;
        },
        selection_template: function(repo){
            var res = '';
            if (repo.icd_x != undefined) {
                if(repo.icd_x == "Belum diketahui")
                {
                    DIAGNOSA_TMP2 = [{icd_x: "", nama_sebab_sakit: repo.deskripsi}];
                    res = (repo.icd_x +' - '+repo.deskripsi);
                }
                else
                {
                    DIAGNOSA_TMP2 = [{icd_x: repo.icd_x, nama_sebab_sakit: repo.deskripsi}];
                    res = (repo.icd_x +' - '+repo.deskripsi);
                }
                
            }
            
            return res
        }
    }
} 
```

`function init_doc(doc_id, data, operation){`

```jsx
[setupIndexExpand](../Custom%20Functions/setupIndexExpand%20c96ad865ccce8356b2a8816e373ae4c0.md)(data, 'index_expand_pasca_ops', 'operation_data', 'diagnosa_pasca_ops');
```

`var app = new Vue({`

`…`

`methods : {`

`init : {`

```jsx
autocomplete(configDiagnosaPascaOps(data));
```

}

`saveDoc: function () {`

```jsx
this.diagnosa_pasca_ops_group = [combineDiagnoses](../Custom%20Functions/combineDiagnoses%20ac6ad865ccce8200b6e981804f380ffc.md)(this.diagnosa_pasca_ops_freetext, this.diagnosa_pasca_ops_list);
```

`}`

```jsx
savePascaOps: function () {
    this.diagnosa_pasca_ops_freetext = "";
    let no = 1;
    this.external_link.operation_data.forEach((x, i) => {
        x.diagnosa_pasca_ops.forEach((v, j) => {
            if (this.index_expand_pasca_ops[i][j].selected) {
                const pasca_ops = this.external_link.operation_data[i].diagnosa_pasca_ops[j];
                this.diagnosa_pasca_ops_freetext += `${no}. ${pasca_ops.kode_sebab_sakit} - ${pasca_ops.nama_sebab_sakit}\n`;
                no++;
            }
        });
    });
    this.diagnosa_pasca_ops_freetext = this.diagnosa_pasca_ops_freetext.trim();
    $("#hasilPascaOpsModal").modal("toggle");
},
add_diagnosa_pasca_ops: function(){
    this.diagnosa_pasca_ops_list.push(...DIAGNOSA_TMP2)
},
del_diagnosa_pasca_ops: function(i){
    if(i > -1){
        this.diagnosa_pasca_ops_list.splice(i,1);
    }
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
bridgingPascaOps(data);
```

`}`

`function init_doc_edit(data) {`

```jsx
bridgingPascaOps(data);
```

`}`

```jsx
function bridgingPascaOps(data) {
    // Jika hanya ada satu data diagnosa pasca ops
    if (data.external_link.operation_data.length === 1) {
        let hasil_pasca_ops = "";
        data.external_link.operation_data.forEach((v, i) => {
            v.diagnosa_pasca_ops.forEach((x, j) => {
                hasil_pasca_ops += `${j + 1}. ${x.kode_sebab_sakit} - ${x.nama_sebab_sakit}\n`;
            });
        });

        // Simpan hasil pasca operasi
        if (!data.diagnosa_pasca_ops_freetext.trim() && hasil_pasca_ops.trim()) {
            data.diagnosa_pasca_ops_freetext = hasil_pasca_ops.trim();
        }
     }
}
```

### HTML

`<form>`

```html
<!--START PASCA OPS MODAL-->
    <div class="modal fade" id="hasilPascaOpsModal" tabindex="-1" role="dialog" aria-labelledby="hasilPascaOpsModalTitle" aria-hidden="true">
        <div class="modal-dialog modal-lg" role="document">
            <div class="modal-content">
                <div class="modal-header">
                    <h5 class="modal-title">Hasil Diagnosa Pasca Bedah</h5>
                    <button type="button" class="close" data-dismiss="modal" aria-label="Close">
                        <span aria-hidden="true">&times;</span>
                    </button>
                </div>
                <div class="modal-body">
                    <div>
                        <div class="mb-3" v-for="(jenisLayanan, i) in external_link.operation_data" :key="i">
                            <h6 v-if="jenisLayanan.diagnosa_pasca_ops.length > 0"><u>{{jenisLayanan.mulai_operasi}} - {{jenisLayanan.selesai_operasi}}</u></h6>
                            <div v-for="(OperationItem,j) in jenisLayanan.diagnosa_pasca_ops" :key="j" class="mb-1 mx-2">
                                <div
                                    class="col-12 row justify-content-between px-3 rounded border-bottom font-weight-bold"
                                    :class="{'bg-primary':index_expand_pasca_ops[i][j].expand, 'bg-light': !index_expand_pasca_ops[i][j].expand }"
                                >
                                    <label
                                        style="cursor: pointer"
                                        :for="'customCheckPascaOps'+i+j"
                                        class="nav-link col mb-0"
                                        :class="{'text-white':index_expand_pasca_ops[i][j].expand}"
                                        @click="navCollapse(i, j, 'index_expand_pasca_ops')"
                                    >
                                        {{ OperationItem.kode_sebab_sakit }} - {{ OperationItem.nama_sebab_sakit }}
                                    </label>
                                    <div class="nav-link">
                                        <div class="custom-control custom-checkbox">
                                            <input
                                                type="checkbox"
                                                @change="checkAllBridgingList('index_expand_pasca_ops', true)"
                                                class="custom-control-input"
                                                :id="'customCheckPascaOps'+i+j"
                                                v-model="index_expand_pasca_ops[i][j].selected"
                                            />
                                            <label class="custom-control-label" :for="'customCheckPascaOps'+i+j"></label>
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
                                    id="checkAllButtonPascaOps"
                                    type="checkbox"
                                    @change="checkAllBridgingList('index_expand_pasca_ops')"
                                    v-model="index_expand_pasca_ops_check_all"
                                />
                            </div>
                        </div>
                        <label
                            for="checkAllButtonPascaOps"
                            class="form-check-label font-weight-bold rounded-right"
                            style="padding: 0.375rem 0.75rem; border: 1px solid #ced4da; display: flex; align-items: center; font-size: 16px"
                        >
                            Pilih semua
                        </label>
                    </div>
                    <button type="button" class="btn btn-primary" @click="savePascaOps">Simpan</button>
                    <button type="button" class="btn btn-secondary" data-dismiss="modal">Tutup</button>
                </div>
            </div>
        </div>
    </div>
<!--END PRA OPS MODAL-->
```

```html
<!-- Diagnosa Pasca Ops / Pasca Bedah -->
	<div class="row">
        <div class="col-md-12 mb-2">
            <label for="diagnosa_pasca_ops" class="mb-0">
                Diagnosa Pasca Bedah
                <button
                    v-if="external_link?.operation_data?.length > 1 &&
                          external_link?.operation_data?.some(op => op.diagnosa_pasca_ops && op.diagnosa_pasca_ops.length > 0)"
                    type="button"
                    title="Pasca Ops"
                    data-toggle="modal"
                    data-target="#hasilPascaOpsModal"
                    class="btn btn-info btn-sm"
                >
                    Hasil Diagnosa Pasca Bedah
                </button>
            </label>
            <textarea type="text" style="white-space: pre-wrap" class="form-control" v-model="diagnosa_pasca_ops_freetext" id="diagnosa_pasca_ops" rows="4"></textarea>
        </div>
        <div class="col-md-12">
            <div class="row mb-2 justify-content-center">
                <div class="col-md-8 pr-0">
                    <select class="form-control" id="pasca_ops_auto" name="pasca_ops_tmp"  style="width: 100%"></select>
                </div>
                <div class="col-md-4 text-right">
                    <button type="button" style="width: 100%; height: 100%" @click="add_diagnosa_pasca_ops()"
                        class="btn btn-sm btn-success">
                        <i class="fa fa-plus"></i>
                        Tambah Diagnosa
                    </button>
                </div>
            </div>
        </div>
        <div class="col-md-12" v-for="(item, key) in diagnosa_pasca_ops_list" :key="key">
            <div class="row mb-2">
                <div class="col-md-10">
                    <div class="">
                        {{key+1}}. {{item.icd_x}} - {{item.nama_sebab_sakit}}
                    </div>
                </div>
                <div class="col-md-2 text-right">
                    <button type="button" @click="del_diagnosa_pasca_ops(key)" class="btn btn-sm btn-danger"><i
                            class="fa fa-trash"></i></button>
                </div>
            </div>
        </div>
</div>
<!-- Diagnosa Pasca Ops / Pasca Bedah -->
```

`</form>`

### Jasper Field

```xml
<field name="diagnosa_pasca_ops_group" class="java.lang.String">
	<property name="net.sf.jasperreports.json.field.expression" value="diagnosa_pasca_ops_group"/>
	<fieldDescription><![CDATA[diagnosa_pasca_ops_group]]></fieldDescription>
</field>
```

### Update Issue

- Dokumentasi baru bridging list diagnosa pasca ops |  November 21, 2025