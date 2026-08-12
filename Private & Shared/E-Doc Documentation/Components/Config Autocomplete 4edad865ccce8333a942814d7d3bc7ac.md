# Config Autocomplete

Owner: fuadnur12
Tags: autocomplete, config, diagnosa, dokter, klinik, nakes, obat, ruang, spesialisasi = klinik, tindakan

### Diagnosa

```jsx
function configDiagnosa(data) {
    return {
        element: '#icdx_auto',
        url: '/api/emr/autocomplete?source_name=diagnosa',
        markup_template: function (repo) {
            return `<b>${repo.icd_x}</b> | ${repo.deskripsi}`;
        },
        selection_template: function (repo) {
            // tulis format string untuk label autocomplete
            var res = '';
            if (repo.icd_x != undefined) {
                DIAGNOSA_TMP = [{ icd_x: repo.icd_x, nama_sebab_sakit: repo.deskripsi }];
                res = (repo.icd_x + ' - ' + repo.deskripsi);
            }

            return res;
        }
    }
}
```

### Dokter

```jsx
function configDokter1(data) {
    return {
        element : '#dokter_auto1',
        url: '/api/emr/autocomplete?source_name=dokter',
        // biar bisa ngetik dan search di modal
        // dropdownParent: '#PelayananTindakanModal',
        allowClear: true,
        query_params: {
            status: '',
            spesialisasi: ''
        },
        markup_template: function(repo){
            return `<b>${repo.nama}</b>`;
        },
        selection_template: function(repo){
            // tulis format string untuk label autocomplete
            var res = '';
            if (repo.id != '') {
                res = repo.nama || data.dokter;
                data.dokter = res;
            }
            
            return res;
        }
    }
}
```

`function init_doc(doc_id, data, operation){`

`…`

`var app = new Vue({`

`…`

`methods : {`

`init : {`

```jsx
autocomplete(configDokter1(data))
```

```jsx
$('#dokter_auto1').on('select2:clearing', function (e) {
  data.dokter = "";
});
```

```jsx
// Saat modal dibuka, panggil semua autocomplete
$('#modal_id').on('shown.bs.modal', () => {
    autocomplete(configDokter1(data));
});
```

`}`

`}`

`})`

`}`

`<form>`

```html
<select class="" id="dokter_auto1" name="dokter_auto1" style="width: 100%"></select>
```

`</form>`

### Dokter Spesialisasi (Soelastri)

```jsx
function configDokter1(data) {
    return {
        element : '#dokter_auto1',
        url: '/api/emr/autocomplete?source_name=dokter_spesialisasi',
        // biar bisa ngetik dan search di modal
        // dropdownParent: '#PelayananTindakanModal',
        allowClear: true,
        query_params: {
            status: '',
            spesialisasi: '',
            show_integrasi:true,
            nama_profesi: "Dokter Spesialis"
        },
        markup_template: function(repo){
            return `<b>${repo.nama}</b>`;
        },
        selection_template: function(repo){
            // tulis format string untuk label autocomplete
            var res = '';
            if (repo.id != '') {
                res = repo.nama || data.dokter;
                data.dokter = res;
            }
            
            return res;
        }
    }
}
```

### **Key Nama Profesi**

![image.png](Config%20Autocomplete/image.png)

`<form>`

```html
<select class="" id="dokter_auto1" name="dokter_auto1" style="width: 100%"></select>
```

`</form>`

### Nakes

```jsx
function configNakes(data) {
    return {
        element: "#nakes_auto",
        url: "/api/emr/autocomplete?source_name=nakes",
        allowClear: true,
        query_params: {
            status: "",
            id_profesi_nakes: "",
        },

        markup_template: function (repo) {
            return `<b>${repo.nama}</b>`;
        },
        selection_template: function (repo) {
            // tulis format string untuk label autocomplete
            var res = "";
            if (repo.id != "") {
                res = repo.nama || data.bidan;
                data.bidan = res;
            }

            return res;
        },
    };
}
```

### Obat

```jsx
function configObat(data) {
    return {
        element: `#obat_auto`,
        url: '/api/emr/autocomplete?source_name=obat',
        markup_template: function (repo) {
            return `<b>${repo.nama_lengkap}</b>`;
        },
        selection_template: function (repo) {
            // tulis format string untuk label autocomplete
            var res = '';
            if (repo.id != undefined) {
                res = repo.nama_lengkap || data.nama_obat;
                data.nama_obat = res
            }

            return res;
        }
    }
}
```

### Klinik

```jsx
function configKlinik(data) {
    return {
        element: '#klinik_auto',
        url: '/api/emr/autocomplete?source_name=klinik',
        query_params: {
            ikw: '',
            filterActive: ''
        },
        markup_template: function (repo) {
            return `<b>${repo.nama}</b>`;
        },
        selection_template: function (repo) {
            // tulis format string untuk label autocomplete
            var res = '';
            if (repo.id != '') {
                // Newest code
                res = repo.nama || data.pasien.poli;
                data.pasien.poli = res
            }

            return res;
        }
    }
}
```

```html
<select class="" id="klinik_auto" name="klinik_auto" style="width: 100%"></select>
```

### Ruang

```jsx
function configRuang(data) {
    return {
        element: "#ruang_auto",
        url: "/api/emr/autocomplete?source_name=ruang_kelas",
        markup_template: function (repo) {
            return `<b>${repo.nama_bangsal}</b> - Ruang ${repo.nama_ruang}  <small>(${repo.nama_kelas})</small>`;
        },
        selection_template: function (repo) {
            // tulis format string untuk label autocomplete

            // Previous Code : Bug when edit doc
            // data.pasien.ruang = repo.nama
            var data_test = {
                nama_bangsal: repo.nama_bangsal || data.pasien.bangsal,
                nama_ruang: repo.nama_ruang || data.pasien.ruang,
                nama_kelas: repo.nama_kelas || data.pasien.kelas,
            }; // res = repo.nama ;

            data.pasien.bangsal = data_test.nama_bangsal;
            data.pasien.ruang = data_test.nama_ruang;
            data.pasien.kelas = data_test.nama_kelas;

            return `${data_test.nama_bangsal} - Ruang ${data_test.nama_ruang}`;
        },
    };
}
```

### Tindakan

```jsx
function configTindakan(data) {
    return {
        element: "#tindakan_auto",
        url: "/api/emr/autocomplete?source_name=tindakan",
        query_params: {
            kelas: "",
            jenis_tindakan: "",
            jenis: "",
            id_penjamin: "",
        },
        markup_template: function (repo) {
            return `<b>${repo.layanan}<b>`;
        },
        selection_template: function (repo) {
            // tulis format string untuk label autocomplete
            var res = "";
            if (repo.layanan != undefined) {
                TINDAKAN_TMP = [{ nama_layanan: repo.layanan }];
                res = repo.layanan;
            }

            return res;
        },
    };
}
```

```jsx
autocomplete(configTindakan(data));
```

```html
<select class="" id="tindakan_auto" name="tindakan_tmp" style="width: 100%"></select>
```

### Terapi Obat

NOTE :
Dosis dapat dipilih setelah obat dipilih, dengan ketentuan obat tersebut memiliki ID sediaan, ID barang, serta daftar dosis yang tersedia.

```jsx
function configTerapiObat(data, id_sediaan_params, id_barang_params) {
        return {
            element : `#terapi_obat_auto`,
            url: '/api/emr/autocomplete?source_name=terapi_obat',
            query_params: {
                id_sediaan: id_sediaan_params,
                id_barang: id_barang_params,
            },
            markup_template: function(repo){
                return `<b>[${repo.signa}] - ${repo.keterangan}</b>`;
            },
            selection_template: function(repo){

                var res = '';
                
                // pengecekan di awal, autocomplete obat udah di pilih atau belum (karena wajib pilih obat terlebih dahulu)
                if (repo.id != undefined && (data.temp_id_sediaan != "" || data.temp_id_barang != "")) {

                    // ngecek autocomplete terapi obat udah dipilih, jika ya maka tampilkan data yang dipilih, jika belum maka tampilkan Pilih Dosis atau sesuai kondisi dibawah
                    if(repo.id == ""){
                        if(
                            data.temp_id_sediaan === null || data.temp_id_sediaan === "" || data.temp_id_sediaan === undefined ||
                            data.temp_id_barang === null || data.temp_id_barang === "" || data.temp_id_barang === undefined 
                        ){
                            if(data.temp_id_sediaan === null || data.temp_id_sediaan === "" || data.temp_id_sediaan === undefined){
                                res = "Id sediaan pada obat yang dipilih undefined / tidak ada"
                            } else if(data.temp_id_barang === null || data.temp_id_barang === "" || data.temp_id_barang === undefined){
                                res = "Id barang pada obat yang dipilih undefined / tidak ada"
                            }
                        }else{
                            res = "Pilih Dosis"
                        }
                        
                    }else{
                        res = `[${repo.signa}] - ${repo.keterangan}` || data.data_tmp.dosis
                        data.data_tmp.dosis = res
                    }
                    
                    
                }else{
                    res = 'Pilih Obat Terlebih Dahulu'
                }
                
                return res;
            }
        }
    }
```

```jsx
// tambahkan di method -> init function
autocomplete(configTerapiObat(data, data.temp_id_sediaan, data.temp_id_barang));
$('[data-toggle="tooltip"]').tooltip();

// wajib ada autocomplete obat dulu
$(`#obat_auto`).on("select2:select", (e) => {
    const selected = e.params.data;

    if (selected) {
        data.temp_id_sediaan = selected.id_sediaan
        data.temp_id_barang = selected.id

        setSelect2($('#terapi_obat_auto'), "", "")
        autocomplete(configTerapiObat(data, data.temp_id_sediaan, data.temp_id_barang));
        
    }
});
```

**CONTOH IMPLEMENTASI**

referensi dokumen : **RS24_04.87.07 ~ Catatan Pemberian Obat (CPO)**  **v1 [LOCAL]**

```html
<label for="obat" class="col-md-2 col-form-label">Obat<small class="text-danger col-form-label"><b> *</b></small></label>
<div class="col-md-4">
    <select class="form-control" id="obat_auto" name="obat_tmp" style="width: 100%;"></select>
</div>

<label for="dosis" class="col-sm-2 col-form-label">
    Dosis<small class="text-danger col-form-label"><b> *</b></small>
    
    <i id="dosis" class="fa fa-info-circle" style="color: #17a2b8; cursor: pointer;"
        data-toggle="tooltip" data-placement="top" data-trigger="hover click" 
        title="Dosis dapat dipilih setelah obat dipilih, dengan ketentuan obat tersebut memiliki ID sediaan, ID barang, serta daftar dosis yang tersedia">
    </i>
</label>

<div class="col-md-4">
    <select class="form-control" id="terapi_obat_auto" name="obat_tmp" style="width: 100%;"></select>
</div>
```

# Update Issue

- Menambahkan config terapi obat| May 20, 2026
- Menambahkan config dokter spesialisasi untuk soelastri | April 9, 2026