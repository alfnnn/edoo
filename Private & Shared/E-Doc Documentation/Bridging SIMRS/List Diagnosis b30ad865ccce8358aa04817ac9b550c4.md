# List Diagnosis

Owner: fuadnur12
Tags: diagnosa, diagnosis, list, pilih semua

### Preview

![image.png](List%20Diagnosis/image.png)

![image.png](List%20Diagnosis/image%201.png)

### Configuration

`{`

`"external_link" : {`

`…`

```json
"diagnosa_list": {
    "source_type": "ws",
    "source": "[simrs]/e_doc_api/visitation/diagnosa_list/<reg_number>",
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
"diagnosa_group": "",
"diagnosa_freetext": "",
"diagnosa_list_autocomplete": []
```

`“external_link” : {`

```json
"diagnosa_list": [
	{
      "no_register": "2202230010",
      "id_pasien": "00206957",
      "id_pendaftaran": 10,
      "id_layanan_pendaftaran": 1652,
      "jenis": "Rawat Inap",
      "tanggal": "2022-03-01",
      "jam": "09:27:15",
      "layanan": [{
          "id_diagnosa": 823,
          "id_dokter": 177,
          "nama_dokter": "Reizkiana Feva K.D. dr.Hj.,SpA                    ",
          "id_spesialis": 1,
          "nama_spesialis": "Anak",
          "id_profesi": 2,
          "nama_profesi": "Dokter Spesialis",
          "id_sebab_sakit": 3504,
          "kode_sebab_sakit": "J180",
          "nama_sebab_sakit": "Bronchopneumonia, unspecified",
          "icd_x": "J18.0",
          "deskripsi": "",
          "kasus": "Baru",
          "post": "Diagnosa Sementara",
          "primer": "Primer"
      },
      {
          "id_diagnosa": 826,
          "id_dokter": 177,
          "nama_dokter": "Reizkiana Feva K.D. dr.Hj.,SpA                    ",
          "id_spesialis": 1,
          "nama_spesialis": "Anak",
          "id_profesi": 2,
          "nama_profesi": "Dokter Spesialis",
          "id_sebab_sakit": 3504,
          "kode_sebab_sakit": "J180",
          "nama_sebab_sakit": "Bronchopneumonia, unspecified",
          "icd_x": "J18.0",
          "deskripsi": "BP",
          "kasus": "Baru",
          "post": "Diagnosa Akhir",
          "primer": "Primer"
      }]
  },
  {
      "no_register": "2202230010",
      "id_pasien": "00206957",
      "id_pendaftaran": 10,
      "id_layanan_pendaftaran": 1652,
      "jenis": "Rawat Inap",
      "tanggal": "2022-03-01",
      "jam": "09:27:15",
      "layanan": [{
          "id_diagnosa": 823,
          "id_dokter": 177,
          "nama_dokter": "Reizkiana Feva K.D. dr.Hj.,SpA                    ",
          "id_spesialis": 1,
          "nama_spesialis": "Anak",
          "id_profesi": 2,
          "nama_profesi": "Dokter Spesialis",
          "id_sebab_sakit": 3504,
          "kode_sebab_sakit": "J180",
          "nama_sebab_sakit": "Bronchopneumonia, unspecified",
          "icd_x": "J18.0",
          "deskripsi": "",
          "kasus": "Baru",
          "post": "Diagnosa Sementara",
          "primer": "Primer"
      },
      {
          "id_diagnosa": 826,
          "id_dokter": 177,
          "nama_dokter": "Reizkiana Feva K.D. dr.Hj.,SpA                    ",
          "id_spesialis": 1,
          "nama_spesialis": "Anak",
          "id_profesi": 2,
          "nama_profesi": "Dokter Spesialis",
          "id_sebab_sakit": 3504,
          "kode_sebab_sakit": "J180",
          "nama_sebab_sakit": "Bronchopneumonia, unspecified",
          "icd_x": "J18.0",
          "deskripsi": "BP",
          "kasus": "Baru",
          "post": "Diagnosa Akhir",
          "primer": "Primer"
      }]
  }
],
```

`}`

`}`

---

### HTML File

### Script

```jsx
function configDiagnosa(data) {
        return {
            element: "#icdx_auto1",
            url: "/api/emr/autocomplete?source_name=diagnosa",
            markup_template: function (repo) {
                return `<b>${repo.icd_x}</b> | ${repo.deskripsi}`;
            },
            selection_template: function (repo) {
                // tulis format string untuk label autocomplete
                var res = "";
                if (repo.icd_x != undefined) {
                    DIAGNOSA_TMP = [{ icd_x: repo.icd_x, nama_sebab_sakit: repo.deskripsi }];
                    res = repo.icd_x + " - " + repo.deskripsi;
                }

                return res;
            },
        };
    }
```

`function init_doc(doc_id, data, operation){`

```jsx
[setupIndexExpand](../Custom%20Functions/setupIndexExpand%20c96ad865ccce8356b2a8816e373ae4c0.md)(data, 'index_expand_diagnosa', 'diagnosa_list');
data.backup_diagnosa = [];
data.backup_diagnosa_check_all = false;
data.is_saving_diag = false;
```

`var app = new Vue({`

`…`

`mounted : {`

`this.init();`

```jsx
$('#hasilDiagUtamaModal').on('hidden.bs.modal', () => {
    if (!this.is_saving_diag && this.backup_diagnosa.length > 0) {
        this.index_expand_diagnosa = JSON.parse(JSON.stringify(this.backup_diagnosa));
        this.index_expand_diagnosa_check_all = this.backup_diagnosa_check_all;
    }
    this.is_saving_diag = false;
});
```

`methods : {`

`init : {`

```jsx
autocomplete(configDiagnosa(data));
```

`}`,

saveDoc: function () {

```jsx
this.diagnosa_group = [combineDiagnoses](../Custom%20Functions/combineDiagnoses%20ac6ad865ccce8200b6e981804f380ffc.md)(this.diagnosa_freetext, this.diagnosa_list_autocomplete);
```

},

```jsx
backupDiagUtamaData: function () {
    this.backup_diagnosa = JSON.parse(JSON.stringify(this.index_expand_diagnosa));
    this.backup_diagnosa_check_all = this.index_expand_diagnosa_check_all;
    this.is_saving_diag = false;
},
saveDiagUtama: function(){
		this.is_saving_diag = true; // Flag aksi simpan
    this.diagnosa_freetext = "";
    let no = 1;
    
    this.index_expand_diagnosa.forEach((v,i) => {
        v.forEach((x,j) => {
            if(x.selected){
                const diag = this.external_link.diagnosa_list[i].layanan[j];
                this.diagnosa_freetext += `${no}. ${diag.icd_x} - ${diag.nama_sebab_sakit} ${diag.deskripsi ? "- " + diag.deskripsi : ""}\n`;
                no++;
            }
        })
    })
    
    $('#hasilDiagUtamaModal').modal('hide'); // Gunakan hide
},
addDiagnosa: function () {
    this.diagnosa_list_autocomplete.push(...DIAGNOSA_TMP)
},
delDiagnosa: function (i) {
    if (i > -1) this.diagnosa_list_autocomplete.splice(i, 1);
}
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
bridgingListDiagnosis(data);
```

`}`

`function init_doc_edit(data) {`

```jsx
bridgingListDiagnosis(data);
```

`}`

```jsx
function bridgingListDiagnosis(data) {
    if (data.external_link.diagnosa_list.length === 1) {
        let hasilDiagnosa = "";
        data.external_link.diagnosa_list[0].layanan.forEach((v, i) => {
            hasilDiagnosa += `${i+1}. ${v.icd_x} - ${v.nama_sebab_sakit} ${v.deskripsi ? "- " + v.deskripsi : ""}\n`;       
        });

        data.diagnosa_freetext = hasilDiagnosa;
    }
}
```

### HTML

`<form>`

```html
<!--START DIAGNOSA MODAL-->
<div class="modal fade" id="hasilDiagUtamaModal" tabindex="-1" role="dialog" aria-labelledby="hasilDiagUtamaModalTitle" aria-hidden="true">
    <div class="modal-dialog modal-lg" role="document">
        <div class="modal-content">
            <div class="modal-header">
                <h5 class="modal-title">Hasil Diagnosa Utama</h5>
                <button type="button" class="close" data-dismiss="modal" aria-label="Close">
                    <span aria-hidden="true">&times;</span>
                </button>
            </div>
            <div class="modal-body">
                <div>
                    <!--Looping Jenis kunjungan-->
                    <div class="mb-3" v-for="(jenisLayanan, i) in external_link.diagnosa_list" :key="i">
                        <h6><u>{{jenisLayanan.jenis}} {{jenisLayanan.tanggal}} {{jenisLayanan.jam}}</u></h6>
                        <!--Looping nama layanan Lab-->
                        <div v-for="(DiagUtamaItem, j) in jenisLayanan.layanan" :key="j" class="mb-1 mx-2">
                            <div
                                class="col-12 row justify-content-between px-3 rounded border-bottom font-weight-bold"
                                :class="{'bg-primary':index_expand_diagnosa[i][j].expand, 'bg-light': !index_expand_diagnosa[i][j].expand }"
                            >
                                <a
                                    class="nav-link col"
                                    :class="{'text-white':index_expand_diagnosa[i][j].expand}"
                                    href="javascript:;"
                                    data-toggle="collapse"
                                    role="button"
                                    :aria-expanded="index_expand_diagnosa[i][j].expand"
                                    @click.prevent="navCollapse(i, j, 'index_expand_diagnosa')"
                                >
                                    <!--<i class="ni ni-single-copy-04 text-primary"></i>-->
                                    <span class="nav-link-text">{{DiagUtamaItem.icd_x}} - {{DiagUtamaItem.nama_sebab_sakit}} - {{DiagUtamaItem.deskripsi}}</span>
                                </a>
                                <div class="nav-link">
                                    <div class="custom-control custom-checkbox">
                                        <input
                                            type="checkbox"
                                            class="custom-control-input"
                                            :id="'customCheckDiagUtama'+i+j"
                                            @change="checkAllBridgingList('index_expand_diagnosa', true)"
                                            v-model="index_expand_diagnosa[i][j].selected"
                                        />
                                        <label class="custom-control-label" :for="'customCheckDiagUtama'+i+j"></label>
                                    </div>
                                </div>
                            </div>
                            <div v-if="DiagUtamaItem.icd_x" class="col-12 border rounded row collapse" :class="{ show : index_expand_diagnosa[i][j].expand }">
                                <p class="nav-link mb-0">
                                    Hasil:
                                    <span v-html="DiagUtamaItem.icd_x"></span>
                                    <br />
                                    {{DiagUtamaItem.icd_x}} - {{DiagUtamaItem.nama_sebab_sakit}} - {{DiagUtamaItem.deskripsi}}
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
                                id="checkAllButtonDiagnosis"
                                type="checkbox"
                                @change="checkAllBridgingList('index_expand_diagnosa')"
                                v-model="index_expand_diagnosa_check_all"
                            />
                        </div>
                    </div>
                    <label
                        for="checkAllButtonDiagnosis"
                        class="form-check-label font-weight-bold rounded-right"
                        style="padding: 0.375rem 0.75rem; border: 1px solid #ced4da; display: flex; align-items: center; font-size: 16px"
                    >
                        Pilih semua
                    </label>
                </div>
                <button type="button" class="btn btn-primary mb-0" @click="saveDiagUtama">Simpan</button>
                <button type="button" class="btn btn-secondary mb-0" data-dismiss="modal">Tutup</button>
            </div>
        </div>
    </div>
</div>
<!--END DIAGNOSA MODAL-->
```

```html
<div class="row">
    <div class="col-md-12 mb-2">
        <label for="diagnosis" class="mb-0">
            Diagnosis
            <button
                v-if="external_link?.diagnosa_list?.length > 1"
                type="button"
                title="Riwayat diagnosa"
                data-toggle="modal"
                data-target="#hasilDiagUtamaModal"
                class="btn btn-info btn-sm"
                @click="backupDiagUtamaData"
            >
                Pilih hasil diagnosis
            </button>
        </label>
        <textarea type="text" style="white-space: pre-wrap" class="form-control" v-model="diagnosa_freetext" id="diagnosis"></textarea>
    </div>
    <div class="col-md-12">
        <div class="row mb-2 justify-content-center">
            <div class="col-md-8 pr-0">
                <select class="form-control" id="icdx_auto1" name="icdx_tmp" style="width: 100%"></select>
            </div>
            <div class="col-md-4 text-right">
                <button type="button" style="width: 100%; height: 100%" @click="addDiagnosa()" class="btn btn-sm btn-success">
                    <i class="fa fa-plus"></i>
                    Tambah Data
                </button>
            </div>
        </div>
    </div>
    <div class="col-md-12" v-for="(item, key) in diagnosa_list_autocomplete" :key="key">
        <div class="row mb-2">
            <div class="col-md-10">
                <div class="">
                    {{key+1}}. {{item.icd_x}} - {{item.nama_sebab_sakit}}
                    <span v-if='item.nama_sebab_sakit == "Belum diketahui"'> - {{item.deskripsi}}</span>
                </div>
            </div>
            <div class="col-md-2 text-right">
                <button type="button" @click="delDiagnosa(key)" class="btn btn-sm btn-danger"><i class="fa fa-trash"></i></button>
            </div>
        </div>
    </div>
</div>
```

`</form>`

### Jasper Field

```xml
<field name="diagnosa_group" class="java.lang.String">
	<property name="net.sf.jasperreports.json.field.expression" value="diagnosa_group"/>
	<fieldDescription><![CDATA[diagnosa_group]]></fieldDescription>
</field>
```

### Update Issue

- menambahkan handle untuk save checked checkbox | July 5, 2026
- menambahkan optional chainging operator (?) pada kondisi button modal | February 13, 2026
- Pembaruan fungsi checkAllBridgingList |  October 3, 2025
- Menambahkan pemanggilan fungsi combineDiagnoses | December 11, 2025