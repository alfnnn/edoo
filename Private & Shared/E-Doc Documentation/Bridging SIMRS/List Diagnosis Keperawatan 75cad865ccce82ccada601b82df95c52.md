# List Diagnosis Keperawatan

Owner: fuadnur12
Tags: diagnosa keperawatan, diagnosis keperawatan, fix format, list, pilih semua

### Preview

![image.png](List%20Diagnosis%20Keperawatan/image.png)

![image.png](List%20Diagnosis%20Keperawatan/image%201.png)

### Configuration

`{`

`"external_link" : {`

`…`

```json
"diagnosa_keperawatan_list": {
            "source_type": "ws",
            "source": "[simrs]/e_doc_api/visitation/diagnosa_keperawatan/<reg_number>",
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
"diagnosa_keperawatan_list":[],
        "diagnosa_keperawatan_freetext":"",
        "diagnosa_keperawatan_gabungan":"",
```

`“external_link” : {`

```json
"diagnosa_keperawatan_list": [
                {
                    "id": "79748",
                    "id_pendaftaran": "64121",
                    "jenis": "IGD",
                    "bangsal": "IGD UTAMA",
                    "kelas": "-",
                    "no_ruang": "1",
                    "nomor_bed": "3",
                    "klinik": "Gawat Darurat Umum",
                    "jenis_igd": "Umum",
                    "data": [
                        {
                            "id": "974",
                            "id_diagnosa_keperawatan_lama": null,
                            "id_layanan_pendaftaran": "79748",
                            "waktu": "2025-10-13 12:45:20",
                            "id_nakes": "0",
                            "id_sebab_sakit_keperawatan": "2",
                            "deskripsi": "Pasien datang dengan sesak napas dan tampak gelisah. Diberikan oksigen 3 L/menit melalui nasal kanul, dilakukan posisi semi fowler untuk memudahkan pernapasan.",
                            "primer": "1",
                            "id_user": "1",
                            "nama_user": "fgadmin",
                            "nama_nakes": "Perawat IGD",
                            "code": "D.0001",
                            "diagnosa": "D.0001 | Pola Napas Tidak Efektif.",
                            "diagnosa_keperawatan_lama": []
                        }
                    ]
                },
                {
                    "id": "79750",
                    "id_pendaftaran": "64121",
                    "jenis": "Rawat Inap",
                    "bangsal": "RENGGALI ATAS",
                    "kelas": "III",
                    "no_ruang": "18",
                    "nomor_bed": "2",
                    "klinik": null,
                    "jenis_igd": "Umum",
                    "data": [
                        {
                            "id": "975",
                            "id_diagnosa_keperawatan_lama": null,
                            "id_layanan_pendaftaran": "79750",
                            "waktu": "2025-10-16 15:00:00",
                            "id_nakes": "0",
                            "id_sebab_sakit_keperawatan": "1",
                            "deskripsi": "Pasien mengalami batuk produktif sejak 3 hari, sekret kental dan sulit dikeluarkan. Diberikan edukasi teknik batuk efektif dan hidrasi cukup.",
                            "primer": "1",
                            "id_user": "1",
                            "nama_user": "fgadmin",
                            "nama_nakes": "Perawat Bangsal",
                            "code": "D.0010",
                            "diagnosa": "D.0010 | Bersihan Jalan Napas Tidak Efektif.",
                            "diagnosa_keperawatan_lama": []
                        },
                        {
                            "id": "976",
                            "id_diagnosa_keperawatan_lama": null,
                            "id_layanan_pendaftaran": "79750",
                            "waktu": "2025-10-14 13:00:00",
                            "id_nakes": "0",
                            "id_sebab_sakit_keperawatan": "3",
                            "deskripsi": "Pasien tampak lemah dan sering berbaring. Diberikan latihan mobilisasi pasif dan edukasi keluarga untuk membantu perubahan posisi tiap 2 jam.",
                            "primer": "0",
                            "id_user": "1",
                            "nama_user": "fgadmin",
                            "nama_nakes": "Perawat Bangsal",
                            "code": "D.0002",
                            "diagnosa": "D.0002 | Intoleransi Aktivitas.",
                            "diagnosa_keperawatan_lama": []
                        },
                        {
                            "id": "977",
                            "id_diagnosa_keperawatan_lama": null,
                            "id_layanan_pendaftaran": "79750",
                            "waktu": "2025-10-15 14:00:00",
                            "id_nakes": "0",
                            "id_sebab_sakit_keperawatan": "4",
                            "deskripsi": "Pasien mengeluh sulit tidur di malam hari karena batuk dan ketidaknyamanan. Diberikan edukasi relaksasi pernapasan dan posisi nyaman.",
                            "primer": "0",
                            "id_user": "1",
                            "nama_user": "fgadmin",
                            "nama_nakes": "Perawat Bangsal",
                            "code": "D.0008",
                            "diagnosa": "D.0008 | Gangguan Pola Tidur.",
                            "diagnosa_keperawatan_lama": []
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
function configDiagnosaKeperawatan(data) {
        return {
            element: "#diagnosa_keperawatan_auto",
            url: "/api/emr/autocomplete?source_name=diagnosa_keperawatan",
            markup_template: function (repo) {
                return `<b>${repo.code}</b> - ${repo.nama}`;
            },
            selection_template: function (repo) {
                // tulis format string untuk label autocomplete
                var res = "";
                if (repo.code != undefined) {
                    DIAGNOSA_KEPERAWATAN_TMP = [{ code: repo.code, nama: repo.nama }];
                    res = repo.code + " - " + repo.nama;
                }

                return res;
            },
        };
    }
```

`function init_doc(doc_id, data, operation){`

```jsx
// Memastikan list diagnosa keperawatan ada dan berbentuk array
        if (Array.isArray(data.external_link?.diagnosa_keperawatan_list)) {
            // Sort isi 'data' di dalam setiap item diagnosa_keperawatan_list
            data.external_link.diagnosa_keperawatan_list.forEach(item => {
                if (Array.isArray(item.data)) {
                    item.data.sort((a, b) => {
                        const dateA = new Date(a?.waktu || 0);
                        const dateB = new Date(b?.waktu || 0);
                        return dateA - dateB; // urut terlama dulu
                    });
                }
            });
    
            // Sort antar item di diagnosa_keperawatan_list
            data.external_link.diagnosa_keperawatan_list.sort((a, b) => {
                const dateA = new Date(a?.data?.[0]?.waktu || 0);
                const dateB = new Date(b?.data?.[0]?.waktu || 0);
                console.log("dateA : ", dateA)
                console.log("dateB : ", dateB)
                console.log("dateA - dateB : ", dateA -  dateB)
                return dateA - dateB; // urut terlama dulu
            });
        }
				
				// with_layanan = false; with_data = true 
        [setupIndexExpand](../Custom%20Functions/setupIndexExpand%20c96ad865ccce8356b2a8816e373ae4c0.md)(data, "index_expand_diagnosa_keperawatan", "diagnosa_keperawatan_list", 'data')
```

`var app = new Vue({`

`…`

`methods : {`

`init : {`

```jsx
autocomplete(configDiagnosaKeperawatan(data));
```

}

`saveDoc: function () {`

```jsx
this.diagnosa_keperawatan_gabungan = [combineDiagnoses](../Custom%20Functions/combineDiagnoses%20ac6ad865ccce8200b6e981804f380ffc.md)(this.diagnosa_keperawatan_freetext, this.diagnosa_keperawatan_list, true);
```

`}`

```jsx
// diagnosa keperawatan method
                saveDiagKeperawatan: function () {
                    this.diagnosa_keperawatan_freetext = ""
                    let no = 1;

                    this.index_expand_diagnosa_keperawatan.forEach((v, i) => {
                        v.forEach((x, j) => {
                            if (x.selected) {
                                // const diagnosaKeperawatan = this.external_link.diagnosa_keperawatan_list[i].data[j];
                                // this.diagnosa_keperawatan_freetext += `${no}. ${diagnosaKeperawatan.diagnosa} \n`;
                                const diagnosaKeperawatan = this.external_link.diagnosa_keperawatan_list[i].data[j];
                                const diagnosaText = diagnosaKeperawatan.diagnosa.replace('|', '-').trim();
                                this.diagnosa_keperawatan_freetext += `${no}. ${diagnosaText}\n`;
                                no++;
                            }
                        })
                    })

                    $('#hasilDiagKeperawatanModal').modal('toggle');
                },
                addDiagnosaKeperawatan: function () {
                    this.diagnosa_keperawatan_list.push(...DIAGNOSA_KEPERAWATAN_TMP)
                },
                delDiagnosaKeperawatan: function (i) {
                    if (i > -1) this.diagnosa_keperawatan_list.splice(i, 1);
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
bridgingListDiagnosaKeperawatan(data);
```

`}`

`function init_doc_edit(data) {`

```jsx
bridgingListDiagnosaKeperawatan(data);
```

`}`

```jsx
function bridgingListDiagnosaKeperawatan(data) {
        if (data.external_link.diagnosa_keperawatan_list.length === 1) {
            let hasilDiagnosaKeperawatan = "";
            data.external_link.diagnosa_keperawatan_list[0].data.forEach((v, i) => {
                const diagnosaText = v.diagnosa.replace('|', '-').trim();
                hasilDiagnosaKeperawatan += `${i + 1}. ${diagnosaText}\n`;
            });

            data.diagnosa_keperawatan_freetext = hasilDiagnosaKeperawatan;
        } 
    }
```

### HTML

`<form>`

```html
<!--START DIAGNOSA KEPERAWATAN MODAL-->
    <div class="modal fade" id="hasilDiagKeperawatanModal" tabindex="-1" role="dialog"
        aria-labelledby="hasilDiagKeperawatanModalTitle" aria-hidden="true">
        <div class="modal-dialog modal-lg" role="document">
            <div class="modal-content">
                <div class="modal-header">
                    <h5 class="modal-title">Hasil Diagnosa Keperawatan</h5>
                    <button type="button" class="close" data-dismiss="modal" aria-label="Close">
                        <span aria-hidden="true">&times;</span>
                    </button>
                </div>
                <div class="modal-body">
                    <div>
                        <div v-for="(jenisLayanan, i) in external_link.diagnosa_keperawatan_list" :key="i">
                            <!--kalau di dalam diagnosa_keperawatan_list.data = [] -->
                            <h5 v-if="jenisLayanan?.data?.length" class="mt-0 mb-3 border-bottom pb-2">
                              <strong>{{ jenisLayanan.jenis }}</strong>
                            </h5>

                            <div v-for="(DiagKeperawatanItem, j) in jenisLayanan.data" :key="j" class="mb-2">
                                <div class="card shadow-sm mb-2">
                                    <div class="card-header py-2 px-3 d-flex justify-content-between align-items-center"
                                        @click.prevent="navCollapse(i, j, 'index_expand_diagnosa_keperawatan')"
                                        style="cursor: pointer;"
                                        :class="{'bg-primary text-white': index_expand_diagnosa_keperawatan[i][j].expand, 'bg-light': !index_expand_diagnosa_keperawatan[i][j].expand}">
    
                                        <div class="flex-grow-1">
                                            <span class="font-weight-bold">{{ DiagKeperawatanItem.diagnosa }}</span>
                                            <small class="d-block"
                                                :class="{'text-white-50': index_expand_diagnosa_keperawatan[i][j].expand, 'text-muted': !index_expand_diagnosa_keperawatan[i][j].expand}">
                                                {{ DiagKeperawatanItem.waktu ? DiagKeperawatanItem.waktu.split(' ')[0] : '-'}} - 
                                                {{DiagKeperawatanItem.waktu ? DiagKeperawatanItem.waktu.split(' ')[1].slice(0,5) + ' WIB' : '-' }}
                                            </small>
                                        </div>
    
                                        <div class="custom-control custom-checkbox ml-3" @click.stop>
                                            <input type="checkbox" class="custom-control-input"
                                                :id="'customCheckDiagKeperawatan'+i+j"
                                                @change="checkAllBridgingList('index_expand_diagnosa_keperawatan', true)"
                                                v-model="index_expand_diagnosa_keperawatan[i][j].selected" />
                                            <label class="custom-control-label"
                                                :for="'customCheckDiagKeperawatan'+i+j"></label>
                                        </div>
                                    </div>
    
                                    <div class="collapse"
                                        :class="{ 'show': index_expand_diagnosa_keperawatan[i][j].expand }">
                                        <div v-if="DiagKeperawatanItem.deskripsi" class="card-body">
                                            <strong>Deskripsi:</strong>
                                            <div class="mt-1" v-html="DiagKeperawatanItem.deskripsi"></div>
                                        </div>
                                    </div>
    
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
                                <input id="checkAllButtonDiagnosaKeperawatan" type="checkbox"
                                    @change="checkAllBridgingList('index_expand_diagnosa_keperawatan')"
                                    v-model="index_expand_diagnosa_keperawatan_check_all" />
                            </div>
                        </div>
                        <label for="checkAllButtonDiagnosaKeperawatan"
                            class="form-check-label font-weight-bold rounded-right"
                            style="padding: 0.375rem 0.75rem; border: 1px solid #ced4da; display: flex; align-items: center; font-size: 16px">
                            Pilih semua
                        </label>
                    </div>
                    <button type="button" class="btn btn-primary mb-0" @click="saveDiagKeperawatan()">Simpan</button>
                    <button type="button" class="btn btn-secondary mb-0" data-dismiss="modal">Tutup</button>
                </div>
            </div>
        </div>
    </div>
    <!--END DIAGNOSA KEPERAWATAN MODAL-->
```

```html
<div class="row">
        <div class="col-md-12 mb-2">
            <label for="diagnosa_keperawatan" class="mb-0">
                Diagnosa Keperawatan
                <button v-if="external_link?.diagnosa_keperawatan_list?.some(item => item?.data?.length > 0)" type="button"
                    title="Riwayat diagnosa keperawatan" data-toggle="modal"
                    data-target="#hasilDiagKeperawatanModal" class="btn btn-info btn-sm">
                    Pilih Hasil Diagnosa Keperawatan
                </button>
            </label>
            <textarea type="text" style="white-space: pre-wrap" class="form-control" v-model="diagnosa_keperawatan_freetext"
                id="diagnosa_keperawatan" rows="4"></textarea>
        </div>
        <div class="col-md-12">
            <div class="row mb-2 justify-content-center">
                <div class="col-md-8 pr-0">
                    <select class="form-control" id="diagnosa_keperawatan_auto" name="icdx_tmp" style="width: 100%"></select>
                </div>
                <div class="col-md-4 text-right">
                    <button type="button" style="width: 100%; height: 100%" @click="addDiagnosaKeperawatan()"
                        class="btn btn-sm btn-success">
                        <i class="fa fa-plus"></i>
                        Tambah Diagnosa
                    </button>
                </div>
            </div>
        </div>
        <div class="col-md-12" v-for="(item, key) in diagnosa_keperawatan_list" :key="key">
            <div class="row mb-2">
                <div class="col-md-10">
                    <div class="">
                        {{key+1}}. {{item.code}} - {{item.nama}}
                    </div>
                </div>
                <div class="col-md-2 text-right">
                    <button type="button" @click="delDiagnosaKeperawatan(key)" class="btn btn-sm btn-danger"><i
                            class="fa fa-trash"></i></button>
                </div>
            </div>
        </div>
    </div>
```

`</form>`

### Jasper Field

```xml
<field name="diagnosa_keperawatan_gabungan" class="java.lang.String">
	<property name="net.sf.jasperreports.json.field.expression" value="diagnosa_keperawatan_gabungan"/>
	<fieldDescription><![CDATA[diagnosa_keperawatan_gabungan]]></fieldDescription>
</field>
```

### Update Issue

- update kondisi button modal agar tidak muncul jika array “data” dalam list diagnosa kosong | March 16, 2026
- menambahkan optional chainging operator (?) pada kondisi button modal | February 13, 2026
- Dokumentasi baru bridging list diagnosa keperawatan |  October 21, 2025
- Ganti pemanggilan fungsi setupIndexExpand | November 21, 2025