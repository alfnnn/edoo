# List Radiologi

Owner: fuadnur12
Tags: list, pemeriksaan penunjang, pilih semua, radiologi

### Preview

![image.png](List%20Radiologi/image.png)

![image.png](List%20Radiologi/image%201.png)

### Configuration

`{`

`"external_link" : {`

`….`

```json
"radiologi_list_data": {
    "source_type": "ws",
    "source": "[simrs]/e_doc_api/visitation/radiologi_list/<reg_number>",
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
"radiologi_freetext": ""
```

`“external_link” : {`

```json
"radiologi_list_data": [
  {
    "no_register": "2506260457",
    "id_pasien": "360150",
    "id_pendaftaran": 967013,
    "id_layanan_pendaftaran": 1061690,
    "id_radiologi": 38917,
    "jenis": "IGD",
    "tanggal": "2025-06-26",
    "jam": "12:10:32",
    "status_expertise": "ACCEPTED",
    "final": "FINAL",
    "layanan": [
      {
        "id_detail_radiologi": 39669,
        "hasil": "Foto Wrist joint kanan PA/Lateral:&nbsp;\u003Cdiv\u003EAlignment baik\n\u003C/div\u003E\u003Cdiv\u003ETrabekulasi tulang normal\n\u003C/div\u003E\u003Cdiv\u003ECelah dan permukaan sendi dalam batas normal\n\u003C/div\u003E\u003Cdiv\u003ETak tampak kalsifikasi abnormal\n\u003C/div\u003E\u003Cdiv\u003ETak tampak erosi/destruksi tulang\n\u003C/div\u003E\u003Cdiv\u003ETampak soft tissue swelling minimal di regio wrist kanan sisi volar\n\u003C/div\u003E\u003Cdiv\u003EPergeseran sendi (-)\u003C/div\u003E",
        "kesan": " \n\u003Cdiv\u003E- Tak tampak fraktur maupun dislokasi\u003C/div\u003E\u003Cdiv\u003E- Soft tissue swelling minimal di regio wrist kanan sisi volar\u003C/div\u003E",
        "anjuran": "",
        "status_expertise": "ACCEPTED",
        "final": "FINAL",
        "nama_layanan": "Wrist Joint"
      }
    ]
  },
  {
    "no_register": "2506260457",
    "id_pasien": "360150",
    "id_pendaftaran": 967013,
    "id_layanan_pendaftaran": 1061690,
    "id_radiologi": 38920,
    "jenis": "IGD",
    "tanggal": "2025-06-26",
    "jam": "12:42:31",
    "status_expertise": "ACCEPTED",
    "final": "FINAL",
    "layanan": [
      {
        "id_detail_radiologi": 39672,
        "hasil": "Foto Toraks PA (asimetris):&nbsp;\u003Cdiv\u003ECor : Ukuran dan bentuk normal, CTR &lt;0,5\n\u003C/div\u003E\u003Cdiv\u003EPulmo : Tak tampak infiltrat&nbsp;di kedua lapang pulmo, corakan bronkovaskuler normal \n\u003C/div\u003E\u003Cdiv\u003ESinus costophrenicus kanan kiri tajam\n\u003C/div\u003E\u003Cdiv\u003EHemidiaphragma kanan kiri normal\n\u003C/div\u003E\u003Cdiv\u003ETrakhea di tengah\n\u003C/div\u003E\u003Cdiv\u003ESistema tulang baik\u003C/div\u003E",
        "kesan": " \n\u003Cdiv\u003E- Tak tampak fraktur maupun dislokasi\u003C/div\u003E\u003Cdiv\u003E- Cor tak tampak kelainan\n\u003C/div\u003E\u003Cdiv\u003E- Tak tampak gambaran pneumonia maupun proses spesifik\u003C/div\u003E",
        "anjuran": "",
        "status_expertise": "ACCEPTED",
        "final": "FINAL",
        "nama_layanan": "Thorax PA / AP"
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
[setupIndexExpand](../Custom%20Functions/setupIndexExpand%20c96ad865ccce8356b2a8816e373ae4c0.md)(data, 'index_expand_rad', 'radiologi_list_data');
```

`var app = new Vue({`

`…`

`methods : {`

```jsx
saveRad: function () {
    this.radiologi_freetext = "";
    let number = 1;
		this.index_expand_rad.map((v, i) => {
		    v.map((x, j) => {
						if (x.selected == true) {
		            const rad = this.external_link.radiologi_list_data[i].layanan[j]                
                const rasult = `${number}. ${rad.nama_layanan}\n Hasil : ${rad.hasil.replace(/<\/?[^>]+(>|$)/g, "")}\n\n`;
                this.radiologi_freetext += rasult.trim();
                number++
            }
		    })
    })
		$('#hasilRadiologiModal').modal('toggle');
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
checkAllBridgingList: function (indexExpand, isSingleCheck = false) {
    const hasAnyUnselected = this[indexExpand].some(subArray => {
        return subArray.some(item => !item.selected);
    })
    
    const areAllSelected = this[indexExpand].every(subArray => {
        return subArray.every(item => item.selected);
    });
    
    if (!isSingleCheck) {
        // Iterasi array lapis pertama
        this[indexExpand].forEach((subArray, parentIndex) => {
            // Iterasi array lapis kedua
            subArray.forEach((item, childIndex) => {
                // Gunakan this.$set untuk memperbarui properti 'selected' secara reaktif
                this.$set(item, "selected", this[`${indexExpand}_check_all`]);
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
bridgingListRadiologi(data);
```

`}`

function init_doc_edit(data) {

```jsx
bridgingListRadiologi(data);
```

}

```jsx
function bridgingListRadiologi(data) {
		if (data.external_link.radiologi_list_data.length === 1) {
        let hasil_rad = "";
        data.external_link.radiologi_list_data[0].layanan.map((v, i) => {
            hasil_rad += `${i+1}. ${v.nama_layanan}, Hasil : ${v.hasil.replace(/<\/?[^>]+(>|$)/g, "")}\n`;            
        });

        data.radiologi_freetext = hasil_rad;
    }
}
```

### HTML

`<form>`

```html
<!--  START RADIOLOGI MODAL -->
<div class="modal fade" id="hasilRadiologiModal" tabindex="-1" role="dialog" aria-labelledby="hasilRadiologiModalTitle" aria-hidden="true">
    <div class="modal-dialog modal-lg" role="document">
        <div class="modal-content">
            <div class="modal-header">
                <h5 class="modal-title">Hasil Radiologi</h5>
                <button type="button" class="close" data-dismiss="modal" aria-label="Close">
                    <span aria-hidden="true">&times;</span>
                </button>
            </div>
            <div class="modal-body">
                <div>
                    <!--Looping Jenis kunjungan-->
                    <div class="mb-3" v-for="(jenisLayanan, i) in external_link.radiologi_list_data" :key="i">
                        <h6>
                            <u>{{jenisLayanan.jenis}} {{jenisLayanan.tanggal}} {{jenisLayanan.jam}}</u>
                        </h6>
                        <!--Looping nama layanan Lab-->
                        <div v-for="(radItem,j) in jenisLayanan.layanan" :key="j" class="mb-1 mx-2">
                            <div
                                class="col-12 row justify-content-between px-3 rounded border-bottom font-weight-bold"
                                :class="{'bg-primary':index_expand_rad[i][j].expand, 'bg-light': !index_expand_rad[i][j].expand }"
                            >
                                <a
                                    class="nav-link col"
                                    :class="{'text-white':index_expand_rad[i][j].expand}"
                                    href="javascript:;"
                                    data-toggle="collapse"
                                    role="button"
                                    :aria-expanded="index_expand_rad[i][j].expand"
                                    @click.prevent="navCollapse(i, j, 'index_expand_rad')"
                                >
                                    <span class="nav-link-text">{{radItem.nama_layanan}}</span>
                                </a>
                                <div class="nav-link">
                                    <div class="custom-control custom-checkbox">
                                        <input
                                            type="checkbox"
                                            class="custom-control-input"
                                            :id="'customCheckRad'+i+j"
                                            @change="checkAllBridgingList('index_expand_rad', true)"
                                            v-model="index_expand_rad[i][j].selected"
                                        />
                                        <label class="custom-control-label" :for="'customCheckRad'+i+j"></label>
                                    </div>
                                </div>
                            </div>
                            <div class="col-12 border rounded row collapse" :class="{ show : index_expand_rad[i][j].expand }">
                                <p class="nav-link mb-0">
                                    Hasil:
                                    <span v-html="radItem.hasil"></span>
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
                                id="checkAllButtonRadiologi"
                                type="checkbox"
                                @change="checkAllBridgingList('index_expand_rad')"
                                v-model="index_expand_rad_check_all"
                            />
                        </div>
                    </div>
                    <label
                        for="checkAllButtonRadiologi"
                        class="form-check-label font-weight-bold rounded-right"
                        style="padding: 0.375rem 0.75rem; border: 1px solid #ced4da; display: flex; align-items: center; font-size: 16px"
                    >
                        Pilih semua
                    </label>
                </div>
                <button type="button" class="btn btn-primary mb-0" @click="saveRad">Simpan</button>
                <button type="button" class="btn btn-secondary mb-0" data-dismiss="modal">Tutup</button>
            </div>
        </div>
    </div>
</div>
<!--  END RADIOLOGI MODAL -->
```

```html
<div>
    <label for="aspek_medis_diagnosa_medis" class="">
        Radiologi
        <button
            v-if="external_link?.radiologi_list_data?.length > 1"
            type="button"
            title="Radiologi"
            data-toggle="modal"
            data-target="#hasilRadiologiModal"
            class="btn btn-info btn-sm"
        >
            Pilih Hasil Radiologi
        </button>
    </label>
    <textarea
        class="form-control"
        id="exampleFormControlTextarea1"
        rows="3"
        v-model="radiologi_freetext"
    ></textarea>
</div>
```

`</form>`

### Update Issue

- Menambahkan operator chaining pada kondisi button modal| February 23, 2026