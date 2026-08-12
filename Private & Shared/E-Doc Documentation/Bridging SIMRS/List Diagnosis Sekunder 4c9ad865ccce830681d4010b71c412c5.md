# List Diagnosis Sekunder

Owner: fuadnur12
Tags: diagnosa, diagnosis, list, pilih semua, sekunder

> Penyesuaian diagnosa September 18, 2025
> 
- Diagnosa Sekunder / Tambahan : Bridging List auto muncul hanya diagnosa sekunder di Text area+ autocomplete tambah data

### Preview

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
// DIAGNOSA SEKUNDER / TAMBAHAN
"diagnosa_sekunder_group" : "",
"diagnosa_sekunder_freetext": "",
"diagnosa_sekunder_autocomplete": [],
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
// DIAGNOSA SEKUNDER / TAMBAHAN
function configDiagnosaSekunder(data){
    return  {
        element : '#icdx_auto_sekunder',
        url: '/api/emr/autocomplete?source_name=diagnosa',
        markup_template: function(repo){
            return `<b>${repo.icd_x}</b> | ${repo.deskripsi}`;
        },
        selection_template: function(repo){
            // tulis format string untuk label autocomplete
            var res = '';
            if (repo.icd_x != undefined) {
                DIAGNOSA_SEKUNDER_TMP = [{icd_x: repo.icd_x, nama_sebab_sakit: repo.deskripsi}];
                res = (repo.icd_x +' - '+repo.deskripsi);
            }
            
            return res;
        }
    }
}
```

`function init_doc(doc_id, data, operation){`

```jsx
// DIAGNOSA SEKUNDER / TAMBAHAN
setupIndexExpand(data, 'index_expand_diagnosa_sekunder', 'diagnosa_list');
```

`var app = new Vue({`

`computed : {`

```jsx
countDiagnosa() {
    return (type) => {
        return this.external_link?.diagnosa_list?.reduce((count, diagnosa) => {
            // cek apakah ada item dengan tipe 'type' di layanan ini
            const hasType = diagnosa.layanan.some(item => item.primer === type);
            return count + (hasType ? 1 : 0);
        }, 0);
    }
}
```

`}`

`methods : {`

`init : {`

```jsx
// DIAGNOSA SEKUNDER / TAMBAHAN
autocomplete(configDiagnosaSekunder(data));
if(operation === 'add'){
		// DIAGNOSA SEKUNDER / TAMBAHAN
		this.bridgingListDiagnosis("Sekunder")
    init_doc_add(data);
}
```

`}`

`saveDoc: function () {`

```jsx
this.diagnosa_sekunder_group = [combineDiagnoses](../Custom%20Functions/combineDiagnoses%20ac6ad865ccce8200b6e981804f380ffc.md)(this.diagnosa_sekunder_freetext, this.diagnosa_sekunder_autocomplete);
```

`}`

```jsx
// DIAGNOSA SEKUNDER / TAMBAHAN
saveDiagSekunder: function(s){
    this.diagnosa_sekunder_freetext = "";
    let no = 1;
    // Proses data yang terpilih
    this.index_expand_diagnosa_sekunder.forEach((v,i) => {
        v.forEach((x,j) => {
            if(x.selected){
                const diag = this.external_link.diagnosa_list[i].layanan[j];
                
                if(diag.primer === "Sekunder"){
	                this.diagnosa_sekunder_freetext += `${no}. ${diag.icd_x} - ${diag.nama_sebab_sakit} ${diag.deskripsi ? "- " + diag.deskripsi : ""}\n`;
	                no++;
                }

            }
        });
    });

    $('#hasilDiagSekunderModal').modal('toggle');
},
add_diagnosa_sekunder: function () {
    this.diagnosa_sekunder_autocomplete.push(...DIAGNOSA_SEKUNDER_TMP)
},
del_diagnosa_sekunder: function (i) {
    if (i > -1) this.diagnosa_sekunder_autocomplete.splice(i, 1);
}

```

```jsx
bridgingListDiagnosis(tipe = null) {
    if (!tipe) {
        // Kalau tipe tidak diisi, lakukan pengecekan panjang diagnosa_list
        if (data.external_link.diagnosa_list.length === 1) {
            let hasilDiagnosa = "";
            let counter = 1; // Counter global untuk numbering
            
            data.external_link.diagnosa_list[0].layanan.forEach((v) => {
                hasilDiagnosa += `${counter}. ${v.icd_x} - ${v.nama_sebab_sakit} ${v.deskripsi ? "- " + v.deskripsi : ""}\n`;
                counter++;
            });
            data.diagnosa_masuk_freetext = hasilDiagnosa;
        }
    } else {
        // Kalau tipe diisi (Primer / Sekunder)
        const total = this.countDiagnosa(tipe);
        if (total == 1) { // Ubah dari === 1 menjadi >= 1 agar bisa mengambil semua data
            let hasilDiagnosa = "";
            let counter = 1; // Counter global untuk numbering
            
            data.external_link.diagnosa_list.forEach(diagnosa => {
                diagnosa.layanan.forEach((v) => {
                    if (v.primer === tipe) {
                        hasilDiagnosa += `${counter}. ${v.icd_x} - ${v.nama_sebab_sakit} ${v.deskripsi ? "- " + v.deskripsi : ""}\n`;
                        counter++;
                    }
                });
            });
            
            if (tipe === "Primer") {
                data.diagnosa_primer_freetext = hasilDiagnosa;
            } else {
                data.diagnosa_sekunder_freetext = hasilDiagnosa;
            }
        }
    }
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

### HTML

`<form>`

```html
<!--START DIAGNOSA SEKUNDER MODAL-->
<div class="modal fade" id="hasilDiagSekunderModal" tabindex="-1" role="dialog" aria-labelledby="hasilDiagSekunderModalTitle" aria-hidden="true">
    <div class="modal-dialog modal-lg" role="document">
        <div class="modal-content">
            <div class="modal-header">
                <h5 class="modal-title">Hasil Diagnosa Sekunder</h5>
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
                        <div v-for="(DiagSekunderItem, j) in jenisLayanan.layanan" :key="j" class="mb-1 mx-2" v-if="DiagSekunderItem.primer === 'Sekunder'">
                            <div
                                class="col-12 row justify-content-between px-3 rounded border-bottom font-weight-bold"
                                :class="{'bg-primary':index_expand_diagnosa_sekunder[i][j].expand, 'bg-light': !index_expand_diagnosa_sekunder[i][j].expand }"
                            >
                                <a
                                    class="nav-link col"
                                    :class="{'text-white':index_expand_diagnosa_sekunder[i][j].expand}"
                                    href="javascript:;"
                                    data-toggle="collapse"
                                    role="button"
                                    :aria-expanded="index_expand_diagnosa_sekunder[i][j].expand"
                                    @click.prevent="navCollapse(i, j, 'index_expand_diagnosa_sekunder')"
                                >
                                    <!--<i class="ni ni-single-copy-04 text-primary"></i>-->
                                    <span class="nav-link-text">{{DiagSekunderItem.icd_x}} - {{DiagSekunderItem.nama_sebab_sakit}} - {{DiagSekunderItem.deskripsi}}</span>
                                </a>
                                <div class="nav-link">
                                    <div class="custom-control custom-checkbox">
                                        <input
                                            type="checkbox"
                                            class="custom-control-input"
                                            :id="'customCheckDiagSekunder'+i+j"
                                            @change="checkAllBridgingList('index_expand_diagnosa_sekunder', true)"
                                            v-model="index_expand_diagnosa_sekunder[i][j].selected"
                                        />
                                        <label class="custom-control-label" :for="'customCheckDiagSekunder'+i+j"></label>
                                    </div>
                                </div>
                            </div>
                            <div v-if="DiagSekunderItem.icd_x" class="col-12 border rounded row collapse" :class="{ show : index_expand_diagnosa_sekunder[i][j].expand }">
                                <p class="nav-link mb-0">
                                    Hasil:
                                    <span v-html="DiagSekunderItem.icd_x"></span>
                                    <br />
                                    {{DiagSekunderItem.icd_x}} - {{DiagSekunderItem.nama_sebab_sakit}} - {{DiagSekunderItem.deskripsi}}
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
                                id="checkAllButtonDiagnosisSekunder"
                                type="checkbox"
                                @change="checkAllBridgingList('index_expand_diagnosa_sekunder')"
                                v-model="index_expand_diagnosa_sekunder_check_all"
                            />
                        </div>
                    </div>
                    <label
                        for="checkAllButtonDiagnosisSekunder"
                        class="form-check-label font-weight-bold rounded-right"
                        style="padding: 0.375rem 0.75rem; border: 1px solid #ced4da; display: flex; align-items: center; font-size: 16px"
                    >
                        Pilih semua
                    </label>
                </div>
                <button type="button" class="btn btn-primary mb-0" @click="saveDiagSekunder">Simpan</button>
                <button type="button" class="btn btn-secondary mb-0" data-dismiss="modal">Tutup</button>
            </div>
        </div>
    </div>
</div>
<!--END DIAGNOSA SEKUNDER MODAL-->
```

```html
<!--FORM DIAGNOSA SEKUNDER / TAMBAHAN-->
<div class="row">
    <div class="col-md-12 row mt-1">
        <label for="text_diag_sekunder" class="col-md-12 col-form-label pb-0">
            <span class="pt-2" ><b>DIAGNOSIS SEKUNDER</b></span>
            <button type="button" title="Diagnosa Sekunder" data-toggle="modal" data-target="#hasilDiagSekunderModal"
                class="btn btn-info btn-sm" v-if="countDiagnosa('Sekunder') > 1">Hasil Diagnosa Sekunder</button>
        </label>
    </div>
    <div class="col-md-12 mt-2">
        <div class="row">
            <div class="col-md-12">
                <textarea type="text" id="text_diag_sekunder" class="form-control"
                    v-model="diagnosa_sekunder_freetext"></textarea>
            </div>
        </div>
        <div class="row">
            <div class="col-md-9">
                <select id="icdx_auto_sekunder" class="form-control" style="width:100%;"></select>
            </div>
            <div class="col-md-3">
                <p class="text-left" style="margin-top: 3px">
                    <button type="button" @click="add_diagnosa_sekunder()" class="btn btn-sm btn-success w-100"><i
                            class="fa fa-plus"></i> Tambah Diagnosa Sekunder</button>&ensp;
                </p>
            </div>
        </div>
    </div>
    <div class="col-md-12 mt-2">
        <div class="row" v-for="(item, key) in diagnosa_sekunder_autocomplete" :key="key">
            <div class="col-sm-1 text-left mt-2">{{ key + 1 }}</div>
            <div class="col-sm-10 mt-2">
                {{ item.icd_x }} - {{ item.nama_sebab_sakit }} | {{ item.deskripsi }}
            </div>
            <div class="col-sm-1 mt-2 text-end">
                <button type="button" @click="del_diagnosa_sekunder(key)" class="btn btn-sm btn-danger">
                    <i class="fa fa-trash"></i>
                </button>
            </div>
        </div>
    </div>
</div>
```

`</form>`

### Jasper Field

```xml
<field name="diagnosa_freetext" class="java.lang.String">
	<property name="net.sf.jasperreports.json.field.expression" value="diagnosa_sekunder_group"/>
	<fieldDescription><![CDATA[diagnosa_sekunder_group]]></fieldDescription>
</field>
```

### Update Issue

- update icon button delete autocomplete menjadi fa-trash   | February 27, 2026
- update warna button modal dan tambah data diagnosa   | February 23, 2026
- Menambah filter untuk save hanya diagnosa yang bertanda sekunder pada saveDiagSekunder | February 9, 2026
- Perbaikan layout form html | September 26, 2025
- Fixing bug bridging diagnosis primer / sekunder | September 29, 2025