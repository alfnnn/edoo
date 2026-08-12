# List Diagnosis Gizi

Owner: fuadnur12
Tags: diagnosa, diagnosa baru, diagnosa gizi, diagnosis, diagnosis gizi, fix_format, gizi, list, pilih semua

### Preview

![image.png](List%20Diagnosis%20Gizi/image.png)

![image.png](List%20Diagnosis%20Gizi/image%201.png)

REFERENSI DOKUMEN : → RS DINDA : **FRM.242 ~ Formulir Asuhan Gizi**  **v2**

### Configuration

`"external_link" : {`

`…`

```json
"diet_data": {
            "source_type": "ws",
            "source": "[simrs]/e_doc_api/visitation/diet/<reg_number>",
            "data_usage": ["copy"]
        }
```

`}`

`}`

### Data Sample

`{`

`“sample” : {`

```jsx
"diagnosa_gizi_group": "",
"diagnosa_gizi_freetext": "", 
"diagnosa_gizi_list_autocomplete": [],
```

`“external_link” : {`

```json
"diet_data": [
                {
                    "no_register": "2507190489",
                    "id_pasien": "301754",
                    "id_pendaftaran": 979254,
                    "id_layanan_pendaftaran": 1075145,
                    "diet": [
                        {
                            "id_lp_diet": 24673,
                            "nama_makanan_pokok": "ML",
                            "ket_diet": "",
                            "waktu_pemberian": "Siang",
                            "jam_pemberian": "14:00"
                        },
                        {
                            "id_lp_diet": 24673,
                            "nama_makanan_pokok": "ML",
                            "ket_diet": "",
                            "waktu_pemberian": "Sore",
                            "jam_pemberian": "19:00"
                        }
                    ],
                    "diagnosa_gizi": [
                        {
                            "id_diet_diagnosa_gizi": 70,
                            "nama_diet_diagnosa_gizi": "Perilaku dan Kepercayaan yang Tidak Mendukung Terkait dengan Makanan dan Zat Gizi (Gunakan dengan Hati-hati)",
                            "kode_nama": "NB.1.2 - Perilaku dan Kepercayaan yang Tidak Mendukung Terkait dengan Makanan dan Zat Gizi (Gunakan dengan Hati-hati)",
                            "deskripsi_diet_diagnosa_gizi": "testingggg"
                        },
                        {
                            "id_diet_diagnosa_gizi": 13,
                            "nama_diet_diagnosa_gizi": "Kurang dalam mengontrol diri",
                            "kode_nama": "NB.1.4 - Kurang dalam mengontrol diri",
                            "deskripsi_diet_diagnosa_gizi": "testing 1"
                        },
                        {
                            "id_diet_diagnosa_gizi": 77,
                            "nama_diet_diagnosa_gizi": "Asupan Makanan yang Tidak Aman",
                            "kode_nama": "NB.3.1 - Asupan Makanan yang Tidak Aman",
                            "deskripsi_diet_diagnosa_gizi": "testing 2"
                        },
                        {
                            "id_diet_diagnosa_gizi": 3,
                            "nama_diet_diagnosa_gizi": "Kekurangan intake oral",
                            "kode_nama": "NI.2.1 - Kekurangan intake oral",
                            "deskripsi_diet_diagnosa_gizi": "Asupan oral inadekuat berkaitan dengan nafsu makan kurang baik ditandai dengan intake makan 50%."
                        },
                        {
                            "id_diet_diagnosa_gizi": 4,
                            "nama_diet_diagnosa_gizi": "Peningkatan kebutuhan zat gizi tertentu",
                            "kode_nama": "NI.5.1 - Peningkatan kebutuhan zat gizi tertentu",
                            "deskripsi_diet_diagnosa_gizi": "Peningkatan kebutuhan energi dan protein berkaitan dengan adanya penyakit infeksi ditandai dengan kadar trombosit di bawah normal"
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
function configDiagnosaGizi(data) {
        return {
            element: "#diagnosa_gizi",
            url: "/api/emr/autocomplete?source_name=diet",
            markup_template: function (repo) {
                return `<b>${repo.icd_x}</b> | ${repo.deskripsi}`;
            },
            selection_template: function (repo) {
                // tulis format string untuk label autocomplete
                var res = "";
                if (repo.icd_x != undefined) {
                    DIAGNOSA_GIZI_TMP = [{ kode_nama: repo.kode_nama, deskripsi_diet_diagnosa_gizi: repo.deskripsi_diet_diagnosa_gizi }];
                    res = repo.kode_nama + " - " + repo.deskripsi_diet_diagnosa_gizi;
                }

                return res;
            },
        };
    }
```

`function init_doc(doc_id, data, operation){`

```jsx
[setupIndexExpand](../Custom%20Functions/setupIndexExpand%20c96ad865ccce8356b2a8816e373ae4c0.md)(data, 'index_expand_diagnosa_gizi', 'diet_data', 'diagnosa_gizi');
```

`var app = new Vue({`

`…`

`methods : {`

`init : {`

```jsx
autocomplete(configDiagnosaGizi(data));
```

`}`,

saveDoc: function () {

```jsx
this.diagnosa_gizi_group = [combineDiagnoses](../Custom%20Functions/combineDiagnoses%20ac6ad865ccce8200b6e981804f380ffc.md)(this.diagnosa_gizi_freetext, this.diagnosa_gizi_list_autocomplete);
```

},

```jsx
saveDiagUtamaGizi: function () {
                // Modified to use diet_data and populate diagnosa_gizi_freetext
                this.diagnosa_gizi_freetext = "";
                let no = 1;

                this.index_expand_diagnosa_gizi.forEach((v, i) => {
                    v.forEach((x, j) => {
                        if (x.selected) {
                            const diag = this.external_link.diet_data[i].diagnosa_gizi[j];
                            // Format: kode_nama - deskripsi_diet_diagnosa_gizi
                            this.diagnosa_gizi_freetext += `${no}. ${diag.kode_nama} - ${diag.deskripsi_diet_diagnosa_gizi}\n`;
                            no++;
                        }
                    })
                })

                $('#hasilDiagUtamaGiziModal').modal('toggle');
            },
            addDiagnosaGizi: function () {
                // Modified to push to diagnosa_gizi_list_autocomplete
                this.diagnosa_gizi_list_autocomplete.push(...DIAGNOSA_GIZI_TMP)
            },
            delDiagnosaGizi: function (i) {
                // Modified to splice from diagnosa_gizi_list_autocomplete
                if (i > -1) this.diagnosa_gizi_list_autocomplete.splice(i, 1);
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
checkAllBridgingList: function (indexExpand, isSingleCheck = false, primerFilter = null, sourceName = 'diagnosa_list', childName = 'layanan') {
                // Modified to accept sourceName and childName for generic usage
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
                                // Use dynamic source access
                                const diag = this.external_link[sourceName][parentIndex][childName][childIndex];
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
bridgingListDiagnosisGizi(data);
```

`}`

`function init_doc_edit(data) {`

```jsx
bridgingListDiagnosisGizi(data);
```

`}`

```jsx
function bridgingListDiagnosisGizi(data) {
        // Check if diet_data exists and has exactly one entry
        if (Array.isArray(data.external_link.diet_data) && data.external_link.diet_data.length === 1) {
            let hasilDiagnosa = "";
            const dietEntry = data.external_link.diet_data[0];

            // Check if diagnosa_gizi exists AND has exactly one entry
            if (Array.isArray(dietEntry.diagnosa_gizi) && dietEntry.diagnosa_gizi.length === 1) {
                dietEntry.diagnosa_gizi.forEach((v, i) => {
                    // Format: No. kode_nama - deskripsi_diet_diagnosa_gizi
                    hasilDiagnosa += `${i + 1}. ${v.kode_nama} - ${v.deskripsi_diet_diagnosa_gizi}\n`;
                });
                data.diagnosa_gizi_freetext = hasilDiagnosa;
            }
        }
    }
```

### HTML

`<form>`

```html
<!--START DIAGNOSA GIZI MODAL-->
    <div class="modal fade" id="hasilDiagUtamaGiziModal" tabindex="-1" role="dialog"
        aria-labelledby="hasilDiagUtamaGiziModalTitle" aria-hidden="true">
        <div class="modal-dialog modal-lg" role="document">
            <div class="modal-content">
                <div class="modal-header">
                    <h5 class="modal-title">Hasil Diagnosa Gizi</h5>
                    <button type="button" class="close" data-dismiss="modal" aria-label="Close">
                        <span aria-hidden="true">&times;</span>
                    </button>
                </div>
                <div class="modal-body">
                    <div>
                        <!--Looping based on diet_data-->
                        <div class="mb-3" v-for="(visitData, i) in external_link.diet_data" :key="i">
                            <!-- <h6><u>No Register: {{visitData.no_register}}</u></h6> -->
                            <!--Looping diagnosa_gizi-->
                            <div v-for="(dietItem, j) in visitData.diagnosa_gizi" :key="j"
                                class="mb-1 mx-2 pl-4">
                                <div class="col-12 row justify-content-between px-3 rounded border-bottom font-weight-bold"
                                    :class="{'bg-primary':index_expand_diagnosa_gizi[i][j].expand, 'bg-light': !index_expand_diagnosa_gizi[i][j].expand }">
                                    <a class="nav-link col"
                                        :class="{'text-white':index_expand_diagnosa_gizi[i][j].expand}"
                                        href="javascript:;" data-toggle="collapse" role="button"
                                        :aria-expanded="index_expand_diagnosa_gizi[i][j].expand"
                                        @click.prevent="navCollapse(i, j, 'index_expand_diagnosa_gizi')">
                                        <!--Display kode_nama only-->
                                        <span class="nav-link-text">{{dietItem.kode_nama}}</span>
                                    </a>
                                    <div class="nav-link">
                                        <div class="custom-control custom-checkbox">
                                            <input type="checkbox" class="custom-control-input"
                                                :id="'customCheckDiagUtama'+i+j"
                                                @change="checkAllBridgingList('index_expand_diagnosa_gizi', true, null, 'diet_data', 'diagnosa_gizi')"
                                                v-model="index_expand_diagnosa_gizi[i][j].selected" />
                                            <label class="custom-control-label"
                                                :for="'customCheckDiagUtama'+i+j"></label>
                                        </div>
                                    </div>
                                </div>
                                <div class="col-12 border rounded row collapse"
                                    :class="{ show : index_expand_diagnosa_gizi[i][j].expand }">
                                    <p class="nav-link mb-0">
                                        <!--Display deskripsi_diet_diagnosa_gizi on expand-->
                                        {{dietItem.deskripsi_diet_diagnosa_gizi}}
                                    </p>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
                <div class="modal-footer">
                    <div class="input-group mb-0"
                        style="display: flex; flex-wrap: nowrap; align-items: stretch; width: fit-content; height: 38px">
                        <div class="input-group-prepend">
                            <div class="input-group-text">
                                <input id="checkAllButtonDiagnosis" type="checkbox"
                                    @change="checkAllBridgingList('index_expand_diagnosa_gizi', false, null, 'diet_data', 'diagnosa_gizi')"
                                    v-model="index_expand_diagnosa_gizi_check_all" />
                            </div>
                        </div>
                        <label for="checkAllButtonDiagnosis"
                            class="form-check-label font-weight-bold rounded-right"
                            style="padding: 0.375rem 0.75rem; border: 1px solid #ced4da; display: flex; align-items: center; font-size: 16px">
                            Pilih semua
                        </label>
                    </div>
                    <button type="button" class="btn btn-primary mb-0" @click="saveDiagUtamaGizi">Simpan</button>
                    <button type="button" class="btn btn-secondary mb-0" data-dismiss="modal">Tutup</button>
                </div>
            </div>
        </div>
    </div>
    <!--END DIAGNOSA GIZI MODAL-->
```

```html
<div class="row">
        <div class="col-md-12">
            <label for="diagnosa_gizi" class="col-form-label">
                <b>Diagnosis Gizi</b>
                <button 
                    v-if="
                        Array.isArray(external_link?.diet_data) &&
                        external_link.diet_data.length > 0 &&
                        Array.isArray(external_link.diet_data[0].diagnosa_gizi) &&
                        external_link.diet_data[0].diagnosa_gizi.length > 1
                    "
                    type="button" title="Riwayat diagnosa" data-toggle="modal"
                    data-target="#hasilDiagUtamaGiziModal" class="btn btn-info btn-sm">
                    Pilih Diagnosis Gizi 
                </button>
            </label>
        </div>
        <div class="col-md-12">
            <textarea type="text" style="white-space: pre-wrap" class="form-control"
                v-model="diagnosa_gizi_freetext" id="diagnosis"></textarea>
            <div class="row">
                <div class="col-md-12">
                    <div class="row mb-2 justify-content-center">
                        <div class="col-md-8 pr-0">
                            <select class="form-control" id="diagnosa_gizi" name="icdx_tmp"
                                style="width: 100%"></select>
                        </div>
                        <div class="col-md-4 text-right">
                            <button type="button" style="width: 100%; height: 100%" @click="addDiagnosaGizi()"
                                class="btn btn-sm btn-success">
                                <i class="fa fa-plus"></i>
                                Tambah Data
                            </button>
                        </div>
                    </div>
                </div>
                <div class="col-md-12" v-for="(item, key) in diagnosa_gizi_list_autocomplete" :key="key">
                    <div class="row mb-2">
                        <div class="col-md-10">
                            <div class="">
                                {{key+1}}. {{item.kode_nama}} - {{item.deskripsi_diet_diagnosa_gizi}}
                            </div>
                        </div>
                        <div class="col-md-2 text-right">
                            <button type="button" @click="delDiagnosaGizi(key)" class="btn btn-sm btn-danger"><i
                                    class="fa fa-trash"></i></button>
                        </div>
                    </div>
                </div>
            </div>

        </div>
    </div>
```

`</form>`

### Jasper Field

```xml
<field name="diagnosa_gizi_group" class="java.lang.String">
		<property name="net.sf.jasperreports.json.field.expression" value="diagnosa_gizi_group"/>
		<fieldDescription><![CDATA[diagnosa_gizi_group]]></fieldDescription>
	</field
```

### Update Issue

- Diagnosa gizi list terbaru |  January 27, 2026