# List Laboratorium

Owner: fuadnur12
Tags: isu \n dan isian default, lab, laboratorium, list, pemeriksaan penunjang, pilih semua

### Preview

![image.png](List%20Laboratorium/image.png)

![image.png](List%20Laboratorium/image%201.png)

### Configuration

`{`

`"external_link" : {`

`….`

```json
"laboratorium_data_list": {
    "source_type": "ws",
    "source": "[simrs]/e_doc_api/visitation/laboratorium_list/<reg_number>",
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
"laboratorium_freetext": ""
```

`“external_link” : {`

```json
"laboratorium_data_list": [
  {
    "no_register": "2202230010",
    "id_pasien": "00206957",
    "id_pendaftaran": 10,
    "id_layanan_pendaftaran": 154,
    "id_laboratorium": 486,
    "jenis": "Rawat Inap",
    "tanggal": "2022-02-26",
    "jam": "00:34:07",
    "layanan": [
      {
        "id_detail_laboratorium": 2399,
        "nama_layanan": "Hematologi rutin",
        "hasil_laboratorium": [
          {
            "item_laboratorium": "AFP",
            "id_item_laboratorium": "3",
            "hasil": "120",
            "abnormal": "Tidak",
            "catatan": "testinggggggg",
            "nama_satuan": "",
            "nilai_normal": ""
          },
          {
            "item_laboratorium": "AFP",
            "id_item_laboratorium": "3",
            "hasil": "120",
            "abnormal": "Tidak",
            "catatan": "testinggggggg",
            "nama_satuan": "",
            "nilai_normal": ""
          }
        ]
      },
      {
        "id_detail_laboratorium": 2399,
        "nama_layanan": "Hematologi rutin",
        "hasil_laboratorium": []
      }
    ]
  },
  {
    "no_register": "2202230010",
    "id_pasien": "00206957",
    "id_pendaftaran": 10,
    "id_layanan_pendaftaran": 154,
    "id_laboratorium": 486,
    "jenis": "Rawat Inap",
    "tanggal": "2022-02-26",
    "jam": "00:34:07",
    "layanan": [
      {
        "id_detail_laboratorium": 2399,
        "nama_layanan": "Hematologi rutin",
        "hasil_laboratorium": [
          {
            "item_laboratorium": "AFP",
            "id_item_laboratorium": "3",
            "hasil": "120",
            "abnormal": "Tidak",
            "catatan": "testinggggggg",
            "nama_satuan": "",
            "nilai_normal": ""
          },
          {
            "item_laboratorium": "AFP",
            "id_item_laboratorium": "3",
            "hasil": "120",
            "abnormal": "Tidak",
            "catatan": "testinggggggg",
            "nama_satuan": "",
            "nilai_normal": ""
          }
        ]
      },
      {
        "id_detail_laboratorium": 2399,
        "nama_layanan": "Hematologi rutin",
        "hasil_laboratorium": []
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
[setupIndexExpand](../Custom%20Functions/setupIndexExpand%20c96ad865ccce8356b2a8816e373ae4c0.md)(data, "index_expand_lab", "laboratorium_data_list");
```

`var app = new Vue({`

`…`

`methods : {` 

```jsx
saveLab: function () {
      const selectedData = []; // Array untuk menyimpan setiap blok layanan laboratorium
      
      this.index_expand_lab.forEach((v, i) => {
          v.forEach((x, j) => {
              if (x.selected == true) {
                  const labData = this.external_link.laboratorium_data_list[i].layanan[j];
                  const selectedDataHasil = []; // Array untuk hasil item per layanan laboratorium

                  if (labData.hasil_laboratorium && labData.hasil_laboratorium.length) {
                      labData.hasil_laboratorium.forEach((hasil, k) => {
                          const cleanedNilaiNormal = String(hasil.nilai_normal || "")
                              .replace(/<\/?[^>]+(>|$)/g, "")
                              .replace(/<|>/g, "")
                              .trim();

                          const hasilLaboratoriumFormatted1 = `${k + 1}. ${hasil.item_laboratorium}, Hasil: ${hasil.hasil} ${
                              hasil.abnormal === "Ya" ? "*" : ""
                          } (${cleanedNilaiNormal})`;
                          selectedDataHasil.push(hasilLaboratoriumFormatted1);
                      });
                  } else {
                      selectedDataHasil.push("Data hasil laboratorium tidak ada.");
                  }
                  const formattedData = `- ${labData.nama_layanan}, Hasil Laboratorium :\n` + selectedDataHasil.join("\n");
                  selectedData.push(formattedData);
              }
          });
      });
      
      this.laboratorium_freetext = selectedData.join("\n\n");
      $("#hasilLaboratoriumModal").modal("toggle");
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
bridgingListLaboratorium(data);
```

`}`

function init_doc_edit(data) {

```jsx
bridgingListLaboratorium(data);
```

}

`// Bridging function here`

```jsx
function bridgingListLaboratorium(data) {
    if (data.external_link.laboratorium_data_list.length === 1) {
        let result_lab = "";
        const labData = data.external_link.laboratorium_data_list[0];

        if (labData.layanan.length) {
            labData.layanan.forEach((hasilLayanan, i, array) => {
                const isLast = i === array.length - 1;
                result_lab += `- ${hasilLayanan.nama_layanan}, `;

                if (hasilLayanan.hasil_laboratorium.length) {
                    result_lab += `Hasil Laboratorium : \n`;
                    hasilLayanan.hasil_laboratorium.forEach((hasil, k) => {
		                    const cleanedNilaiNormal = String(hasil.nilai_normal || "")
                              .replace(/<\/?[^>]+(>|$)/g, "")
                              .replace(/<|>/g, "")
                              .trim();
                              
                        result_lab += `${k + 1}. ${hasil.item_laboratorium}, Hasil: ${hasil.hasil} ${hasil.abnormal === "Ya" ? "*" : ""} (${cleanedNilaiNormal})\n`;
                    });
                } else {
                    result_lab += "Hasil Laboratorium : \nData hasil laboratorium tidak ada.";
                }

                result_lab += `${isLast ? "" : "\n"}`;
            });
        }

        if (!data.laboratorium_freetext.trim() && result_lab.trim()) {
            data.laboratorium_freetext = result_lab;
        }
    }
}
```

### HTML

`<form>`

```html
<!--  START LABORATORIUM MODAL -->
<div class="modal fade" id="hasilLaboratoriumModal" tabindex="-1" role="dialog" aria-labelledby="hasilLaboratoriumModalTitle" aria-hidden="true">
    <div class="modal-dialog modal-lg" role="document">
        <div class="modal-content">
            <div class="modal-header">
                <h5 class="modal-title">Hasil Laboratorium</h5>
                <button type="button" class="close" data-dismiss="modal" aria-label="Close">
                    <span aria-hidden="true">&times;</span>
                </button>
            </div>
            <div class="modal-body">
                <div>
                    <!--Looping Jenis kunjungan-->
                    <div class="mb-3" v-for="(jenisLayanan, i) in external_link.laboratorium_data_list" :key="i">
                        <h6>
                            <u>{{jenisLayanan.jenis}} {{jenisLayanan.tanggal}} {{jenisLayanan.jam}}</u>
                        </h6>
                        <!--Looping nama layanan Lab-->
                        <div v-for="(labItem,j) in jenisLayanan.layanan" :key="j" class="mb-1 mx-2">
                            <div
                                class="col-12 row justify-content-between px-3 rounded border-bottom font-weight-bold"
                                :class="{'bg-primary':index_expand_lab[i][j].expand, 'bg-light': !index_expand_lab[i][j].expand }"
                            >
                                <a
                                    class="nav-link col"
                                    :class="{'text-white':index_expand_lab[i][j].expand}"
                                    href="javascript:;"
                                    data-toggle="collapse"
                                    role="button"
                                    :aria-expanded="index_expand_lab[i][j].expand"
                                    @click.prevent="navCollapse(i, j, 'index_expand_lab')"
                                >
                                    <span class="nav-link-text">{{labItem.nama_layanan}}</span>
                                </a>
                                <div class="nav-link">
                                    <div class="custom-control custom-checkbox">
                                        <input
                                            type="checkbox"
                                            class="custom-control-input"
                                            :id="'customCheckLab'+i+j"
                                            @change="checkAllBridgingList('index_expand_lab', true)"
                                            v-model="index_expand_lab[i][j].selected"
                                        />
                                        <label class="custom-control-label" :for="'customCheckLab'+i+j"></label>
                                    </div>
                                </div>
                            </div>
                            <div class="col-12 border rounded row collapse" :class="{ show : index_expand_lab[i][j].expand }">
                                <ul class="nav nav-sm flex-column">
                                    <li v-for="(subItem, k) in labItem.hasil_laboratorium" :key="k" class="nav-item">
                                        <span class="nav-link">
                                            {{k+1}}. {{subItem.item_laboratorium}}, hasil: {{subItem.hasil}} {{subItem.nama_satuan}} {{subItem.abnormal == "Ya"
                                            ?"*":"" }}
                                            <span v-html="subItem.nilai_normal"></span>
                                        </span>
                                    </li>
                                </ul>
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
                                id="checkAllButtonLaboratorium"
                                type="checkbox"
                                @change="checkAllBridgingList('index_expand_lab')"
                                v-model="index_expand_lab_check_all"
                            />
                        </div>
                    </div>
                    <label
                        for="checkAllButtonLaboratorium"
                        class="form-check-label font-weight-bold rounded-right"
                        style="padding: 0.375rem 0.75rem; border: 1px solid #ced4da; display: flex; align-items: center; font-size: 16px"
                    >
                        Pilih semua
                    </label>
                </div>
                <button type="button" class="btn btn-primary mb-0" @click="saveLab">Simpan</button>
                <button type="button" class="btn btn-secondary mb-0" data-dismiss="modal">Tutup</button>
            </div>
        </div>
    </div>
</div>
<!--  END LABORATORIUM MODAL -->
```

```html
<div>
    <label for="hasil_laboratorium" class="">
        Laboratorium
        <button
            v-if="external_link?.laboratorium_data_list?.length > 1"
            type="button"
            title="Laboratorium"
            data-toggle="modal"
            data-target="#hasilLaboratoriumModal"
            class="btn btn-info btn-sm"
        >
            Pilih Hasil Laboratorium
        </button>
    </label>
    <textarea class="form-control" id="hasil_laboratorium" rows="3" v-model="laboratorium_freetext"></textarea>
</div>
```

`</form>`

### Update Issue

- Menambahkan operator chaining pada kondisi button modal laboratorium | February 23, 2026