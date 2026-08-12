# List Fisioterapi

Owner: fuadnur12
Tags: fisioterapi, list, medik, pemeriksaan penunjang, pilih semua, rehab, rehab medik

### Preview

![image.png](List%20Fisioterapi/image.png)

![image.png](List%20Fisioterapi/image%201.png)

### Configuration

`{`

`"external_link" : {`

`….`

```json
"fisioterapi_list_data": {
    "source_type": "ws",
    "source": "[simrs]/e_doc_api/visitation/fisioterapi_list/<reg_number>",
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
"fisioterapi_freetext": ""
```

`“external_link” : {`

```json
"fisioterapi_list_data": [
    {
        "no_register": "2410250300",
        "id_pasien": "349295",
        "id_pendaftaran": 844838,
        "id_layanan_pendaftaran": 929819,
        "id_fisioterapi": 31335,
        "jenis": "Rawat Inap",
        "tanggal": "2024-10-30",
        "jam": "17:46:59",
        "layanan": [
            {
                "id_detail_fisioterapi": 57287,
                "hasil": "<p>lemah tangan sisi kanan </p>",
                "nama_layanan": "Electricalis Stimulation (ES) / Faradisa"
            }
        ]
    },
    {
        "no_register": "2410250300",
        "id_pasien": "349295",
        "id_pendaftaran": 844838,
        "id_layanan_pendaftaran": 932471,
        "id_fisioterapi": 31370,
        "jenis": "Rawat Inap",
        "tanggal": "2024-10-31",
        "jam": "12:35:52",
        "layanan": [
            {
                "id_detail_fisioterapi": 57352,
                "hasil": "lemah tangan kiri",
                "nama_layanan": "Electricalis Stimulation (ES) / Faradisa"
            },
            {
                "id_detail_fisioterapi": 57353,
                "hasil": "lemah tangan kiri",
                "nama_layanan": "Exercise Intensif (> 60 menit) Fisioterapi"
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

`function init_doc(doc_id, data, operation){`

```jsx
[setupIndexExpand](../Custom%20Functions/setupIndexExpand%20c96ad865ccce8356b2a8816e373ae4c0.md)(data, 'index_expand_fis', 'fisioterapi_list_data');
```

`var app = new Vue({`

`…`

`methods : {`

```jsx
saveFis: function () {
    this.fisioterapi_freetext = "";
    this.index_expand_fis.map((v, i) => {
        v.map((x, j) => {
            // let hasilLaboratorium = ""
            if (x.selected == true) {
                const fis = this.external_link.fisioterapi_list_data[i].layanan[j]                
                const value = `- ${fis.nama_layanan}, Hasil : ` + ` ${fis.hasil.replace(/<\/?[^>]+(>|$)/g, "")}\n`;
                this.fisioterapi_freetext += value;
            }
        })
    })
    $('#hasilFisModal').modal('toggle');
},
```

```jsx
navCollapse: function (parentIndex, childIndex, indexExpand) {
    this[indexExpand] = this[indexExpand].map((item, i) => {
        item.map((subItem, j) => {
            subItem.expand = !subItem.expand;
            if (i != parentIndex || j != childIndex) {
                subItem.expand = false;
            }
            return subItem;
        });
        return item;
    });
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
bridgingListFisioterapi(data);
```

`}`

function init_doc_edit(data) {

```jsx
bridgingListFisioterapi(data);
```

}

```jsx
function bridgingListFisioterapi(data) {
    if (data.external_link.fisioterapi_list_data.length === 1) {
        let hasil_fisioterapi = "";
        data.external_link.fisioterapi_list_data[0].layanan.map((v, i) => {
            hasil_fisioterapi += `${i+1}. ${v.nama_layanan}, Hasil : ${v.hasil.replace(/<\/?[^>]+(>|$)/g, "")}\n`;            
        });

        data.fisioterapi_freetext = hasil_fisioterapi;
    }
}
```

### HTML

`<form>`

```html
<!-- START FIS MODAL -->
<div class="modal fade" id="hasilFisModal" tabindex="-1" role="dialog" aria-labelledby="hasilFisioterapiModalTitle" aria-hidden="true">
    <div class="modal-dialog modal-lg" role="document">
        <div class="modal-content">
            <div class="modal-header">
                <h5 class="modal-title">Hasil Fisioterapi</h5>
                <button type="button" class="close" data-dismiss="modal" aria-label="Close">
                    <span aria-hidden="true">&times;</span>
                </button>
            </div>
            <div class="modal-body">
                <div>
                    <!--Looping Jenis kunjungan-->
                    <div class="mb-3" v-for="(jenisLayanan,i) in external_link.fisioterapi_list_data" :key="i">
                        <h6><u>{{jenisLayanan.jenis}} {{jenisLayanan.tanggal}} {{jenisLayanan.jam}}</u></h6>
                        <!--Looping nama layanan Lab-->
                        <div v-for="(fisItem,j) in jenisLayanan.layanan" :key="j" class="mb-1 mx-2">
                            <div
                                class="col-12 row justify-content-between px-3 rounded border-bottom font-weight-bold"
                                :class="{'bg-primary':index_expand_fis[i][j].expand, 'bg-light': !index_expand_fis[i][j].expand }"
                            >
                                <a
                                    class="nav-link col"
                                    :class="{'text-white':index_expand_fis[i][j].expand}"
                                    href="javascript:;"
                                    data-toggle="collapse"
                                    role="button"
                                    :aria-expanded="index_expand_fis[i][j].expand"
                                    @click.prevent="navCollapse(i, j, 'index_expand_fis')"
                                >
                                    <span class="nav-link-text">{{fisItem.nama_layanan}}</span>
                                </a>
                                <div class="nav-link">
                                    <div class="custom-control custom-checkbox">
                                        <input
                                            type="checkbox"
                                            class="custom-control-input"
                                            :id="'customCheckFis'+i+j"
                                            @change="checkAllBridgingList('index_expand_fis', true)"
                                            v-model="index_expand_fis[i][j].selected"
                                        />
                                        <label class="custom-control-label" :for="'customCheckFis'+i+j"></label>
                                    </div>
                                </div>
                            </div>
                            <div class="col-12 border rounded row collapse" :class="{ show : index_expand_fis[i][j].expand }">
                                <p class="nav-link mb-0">
                                    Hasil:
                                    <span v-html="fisItem.hasil"></span>
                                </p>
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
                                id="checkAllButtonFisioterapi"
                                type="checkbox"
                                @change="checkAllBridgingList('index_expand_fis')"
                                v-model="index_expand_fis_check_all"
                            />
                        </div>
                    </div>
                    <label
                        for="checkAllButtonFisioterapi"
                        class="form-check-label font-weight-bold rounded-right"
                        style="padding: 0.375rem 0.75rem; border: 1px solid #ced4da; display: flex; align-items: center; font-size: 16px"
                    >
                        Pilih semua
                    </label>
                </div>
                <button type="button" class="btn btn-primary mb-0" @click="saveFis">Simpan</button>
                <button type="button" class="btn btn-secondary mb-0" data-dismiss="modal">Tutup</button>
            </div>
        </div>
    </div>
</div>
<!-- END FIS MODAL -->
```

```html
<div>
    <label for="aspek_medis_diagnosa_medis" class="">
        Fisioterapi
        <button
            v-if="external_link?.fisioterapi_list_data?.length > 1"
            type="button"
            title="Fisioterapi"
            data-toggle="modal"
            data-target="#hasilFisModal"
            class="btn btn-info btn-sm"
        >
            Pilih Hasil Fisioterapi
        </button>
    </label>
    <textarea class="form-control" id="exampleFormControlTextarea1" rows="3" v-model="fisioterapi_freetext"></textarea>
</div>
```

`</form>`

### Update Issue

- Menambahkan operator chaining pada kondisi button modal| February 23, 2026
- Pembaruan fungsi checkAllBridgingList | October 3, 2025