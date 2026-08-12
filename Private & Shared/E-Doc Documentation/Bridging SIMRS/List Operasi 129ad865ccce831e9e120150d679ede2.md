# List Operasi

Owner: fuadnur12
Tags: fix format, list, operasi, pilih semua

### Preview

![image.png](List%20Operasi/image.png)

![image.png](List%20Operasi/image%201.png)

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
"operasi_freetext" : "",
"operasi_group" : "",
"operasi_list" : [],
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
function configOperasi(data){
    return {
        element: '#operasi_auto',
        url: '/api/emr/autocomplete?source_name=tindakan',
        query_params: {
            kelas: '',
            jenis_tindakan: '',
            jenis: 'Pelayanan Pembedahan',
            id_penjamin: ''
        },
        markup_template: function(repo){
            return `<b>${repo.layanan}<b>`;
        },
        selection_template: function(repo){
            // tulis format string untuk label autocomplete
            var res = '';
            if (repo.layanan != undefined) {
                TINDAKAN_TMP = [{nama_layanan: repo.layanan}];
                res = repo.layanan;
            }
            
            return res;
        }
    }
}
```

`function init_doc(doc_id, data, operation){`

```jsx
[setupIndexExpand](../Custom%20Functions/setupIndexExpand%20c96ad865ccce8356b2a8816e373ae4c0.md)(data, 'index_expand_operasi', 'operation_data', 'operasi');
```

`var app = new Vue({`

`…`

`methods : {`

`init : {`

```jsx
autocomplete(configOperasi(data));
```

}

`saveDoc: function () {`

```jsx
this.operasi_group = [combineActions](../Custom%20Functions/combineDiagnoses%20ac6ad865ccce8200b6e981804f380ffc.md)(this.operasi_freetext, this.operasi_list);
```

`}`

```jsx
saveOperation: function () {
    this.operasi_freetext = "";
    let no = 1;
    this.external_link.operation_data.forEach((x, i) => {
        x.operasi.forEach((v, j) => {
            if (this.index_expand_operasi[i][j].selected) {
                const operasi = this.external_link.operation_data[i].operasi[j];
                this.operasi_freetext += `${no}. ${operasi.nama_layanan}\n`;
                no++;
            }
        });
    });
    this.operasi_freetext = this.operasi_freetext.trim();
    $("#hasilOperasiModal").modal("toggle");
},
add_operasi: function(){
    this.operasi_list.push(...TINDAKAN_TMP)
},
del_operasi: function(i){
    if(i > -1){
        this.operasi_list.splice(i, 1);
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
bridgingOperasi(data);
```

`}`

`function init_doc_edit(data) {`

```jsx
bridgingOperasi(data);
```

`}`

```jsx
function bridgingOperasi(data) {
    // Jika hanya ada satu data operasi
    if (data.external_link.operation_data.length === 1) {
        let hasil_operasi = "";
        data.external_link.operation_data.forEach((v, i) => {
            v.operasi.forEach((x, j) => {
                hasil_operasi += `${j + 1}. ${x.nama_layanan}\n`;
            });
        });

        // Simpan hasil operasi
        if (!data.operasi_freetext.trim() && hasil_operasi.trim()) {
            data.operasi_freetext = hasil_operasi.trim();
        }
     }
}
```

### HTML

`<form>`

```html
<!--START OPERATION MODAL-->
    <div class="modal fade" id="hasilOperasiModal" tabindex="-1" role="dialog" aria-labelledby="hasilOperasiModalTitle" aria-hidden="true">
        <div class="modal-dialog modal-lg" role="document">
            <div class="modal-content">
                <div class="modal-header">
                    <h5 class="modal-title">Hasil Operasi</h5>
                    <button type="button" class="close" data-dismiss="modal" aria-label="Close">
                        <span aria-hidden="true">&times;</span>
                    </button>
                </div>
                <div class="modal-body">
                    <div>
                        <div class="mb-3" v-for="(jenisLayanan,i) in external_link.operation_data" :key="i">
                            <h6 v-if="jenisLayanan.operasi.length > 0"><u>{{jenisLayanan.mulai_operasi}} - {{jenisLayanan.selesai_operasi}}</u></h6>
                            <div v-for="(OperationItem,j) in jenisLayanan.operasi" :key="j" class="mb-1 mx-2">
                                <div
                                    class="col-12 row justify-content-between px-3 rounded border-bottom font-weight-bold"
                                    :class="{'bg-primary':index_expand_operasi[i][j].expand, 'bg-light': !index_expand_operasi[i][j].expand }"
                                >
                                    <label
                                        style="cursor: pointer"
                                        :for="'customCheckOperasi'+i+j"
                                        class="nav-link col mb-0"
                                        :class="{'text-white':index_expand_operasi[i][j].expand}"
                                        @click="navCollapse(i, j, 'index_expand_operasi')"
                                    >
                                        {{ OperationItem.nama_layanan }}
                                    </label>
                                    <div class="nav-link">
                                        <div class="custom-control custom-checkbox">
                                            <input
                                                type="checkbox"
                                                @change="checkAllBridgingList('index_expand_operasi', true)"
                                                class="custom-control-input"
                                                :id="'customCheckOperasi'+i+j"
                                                v-model="index_expand_operasi[i][j].selected"
                                            />
                                            <label class="custom-control-label" :for="'customCheckOperasi'+i+j"></label>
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
                                    id="checkAllButtonOperasi"
                                    type="checkbox"
                                    @change="checkAllBridgingList('index_expand_operasi')"
                                    v-model="index_expand_operasi_check_all"
                                />
                            </div>
                        </div>
                        <label
                            for="checkAllButtonOperasi"
                            class="form-check-label font-weight-bold rounded-right"
                            style="padding: 0.375rem 0.75rem; border: 1px solid #ced4da; display: flex; align-items: center; font-size: 16px"
                        >
                            Pilih semua
                        </label>
                    </div>
                    <button type="button" class="btn btn-primary" @click="saveOperation">Simpan</button>
                    <button type="button" class="btn btn-secondary" data-dismiss="modal">Tutup</button>
                </div>
            </div>
        </div>
    </div>
<!--END OPERATION MODAL-->
```

```html
<!-- Operasi -->
    <div class="row">
        <div class="col-md-12 mb-2">
            <label for="operasi" class="mb-0">
                Operasi
                <button
                    v-if="external_link.operation_data.length > 1 &&
                          external_link.operation_data.some(op => op.operasi && op.operasi.length > 0)"
                    type="button"
                    title="Operation"
                    data-toggle="modal"
                    data-target="#hasilOperasiModal"
                    class="btn btn-info btn-sm"
                >
                    Hasil Operasi
                </button>
            </label>
            <textarea type="text" style="white-space: pre-wrap" class="form-control" v-model="operasi_freetext" id="operasi" rows="4"></textarea>
        </div>
        <div class="col-md-12">
            <div class="row mb-2 justify-content-center">
                <div class="col-md-8 pr-0">
                    <select class="form-control" id="operasi_auto" name="operasi_tmp"  style="width: 100%"></select>
                </div>
                <div class="col-md-4 text-right">
                    <button type="button" style="width: 100%; height: 100%" @click="add_operasi()"
                        class="btn btn-sm btn-success">
                        <i class="fa fa-plus"></i>
                        Tambah Operasi
                    </button>
                </div>
            </div>
        </div>
        <div class="col-md-12" v-for="(item, key) in operasi_list" :key="key">
            <div class="row mb-2">
                <div class="col-md-10">
                    <div>
                        {{key+1}}. <span v-html="item.nama_layanan"></span>
                    </div>
                </div>
                <div class="col-md-2 text-right">
                    <button type="button" @click="del_operasi(key)" class="btn btn-sm btn-danger"><i
                            class="fa fa-trash"></i></button>
                </div>
            </div>
        </div>
</div>
<!-- Operasi -->
```

`</form>`

### Jasper Field

```xml
<field name="operasi_group" class="java.lang.String">
	<property name="net.sf.jasperreports.json.field.expression" value="operasi_group"/>
	<fieldDescription><![CDATA[operasi_group]]></fieldDescription>
</field>
```

### Update Issue

- Dokumentasi baru bridging list diagnosa pasca ops |  November 21, 2025