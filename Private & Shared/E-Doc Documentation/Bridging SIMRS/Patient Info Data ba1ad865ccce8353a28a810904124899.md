# Patient Info Data

Owner: fuadnur12
Tags: cara bayar, klinik, nama pasangan, no rujukan, no sep, nopolish / nik, pasangan, penanggungjawab, penjamin, rujukan, tanggal kaluar, tanggal masuk, waktu daftar, waktu keluar

## Configuration

`{`

`"external_link" : {`

`….`

```json
"patient_info_data": {
    "source_type": "ws",
    "source": "[simrs]/e_doc_api/visitation/patient_information/<reg_number>",
    "data_usage": [
        "copy"
    ]
},
```

`}`

`}`

## Data Sample

`{`

`“sample” : {`

`…` `,`

`“external_link” : {`

`…` `,`

```json
"patient_info_data": {
	"no_register":"2001080007",
  "id_pasien":"00000092",
  "id_pendaftaran":1823,
  "id_layanan_pendaftaran":2080,
  "waktu_daftar":"2020-01-08 10:28:09",
  "waktu_keluar":"2020-01-08 18:15:41",
  "jenis":"Poliklinik",
  "tindak_lanjut":"Pulang",
  "kondisi_keluar":"Hidup",
  "nama_pjwb":"",
  "telp_pjwb":"",
  "alamat_pjwb":"",
  "nama_pjwb_finansial":"",
  "telp_pjwb_finansial":"",
  "alamat_pjwb_finansial":"",
  "nama_ayah":"Abdullah",
  "nama_ibu":"Aminah",
  "nama_pasangan":"Khaleed",
  "cara_bayar":"Tunai",
  "nama_penjamin":"",
  "klinik":"Umum",
  "nopolish":"",
  "no_sep":"0144R0010923V000645",
  "no_rujukan":"111502020923Y000193",
  "bpjs_information":[
    {
      "id_bpjs_surat_kontrol":485,
      "waktu_terbit":"2022-06-29 08:24:14",
      "tanggal_kontrol":"2022-07-13",
      "jenis":"Kontrol",
      "nomor_surat":"0144R0010622K001044",
      "dipakai":1
    },
    {
      "id_bpjs_surat_kontrol":958,
      "waktu_terbit":"2022-07-13 07:43:20",
      "tanggal_kontrol":"2022-07-27",
      "jenis":"Kontrol",
      "nomor_surat":"0144R0010722K000456",
      "dipakai":1
    },
    {
      "id_bpjs_surat_kontrol":1435,
      "waktu_terbit":"2022-07-27 08:26:58",
      "tanggal_kontrol":"2022-08-10",
      "jenis":"Kontrol",
      "nomor_surat":"0144R0010722K000969",
      "dipakai":1
    }
  ],
  "sep_information":{
    "noSep":"0144R0010923V000645",
    "tglSep":"2023-09-12",
    "jnsPelayanan":"Rawat Jalan",
    "kelasRawat":"Kelas 3",
    "diagnosa":"Malignant neoplasm of sigmoid colon",
    "noRujukan":"111502020923Y000193",
    "poli":"BEDAH",
    "poliEksekutif":"0",
    "catatan":"MINTA RUJUKAN",
    "penjamin":null,
    "peserta":{
      "noKartu":"0000535133755",
      "nama":"WARTI",
      "tglLahir":"1980-12-23",
      "noMr":"00031424",
      "kelamin":"P",
      "jnsPeserta":"PBI (APBN)",
      "hakKelas":"Kelas 3",
      "asuransi":null
    },
    "klsRawat":{
      "klsRawatHak":"3",
      "klsRawatNaik":null,
      "pembiayaan":null,
      "penanggungJawab":null
    },
    "informasi":null,
    "kdStatusKecelakaan":"0",
    "nmstatusKecelakaan":"Bukan Kecelakaan",
    "dpjp":{
      "kdDPJP":"9571",
      "nmDPJP":"DR  WAHYU PRIYATNO Sp.B"
    },
    "kontrol":{
      "noSurat":null,
      "kdDokter":null,
      "nmDokter":null
    },
    "lokasiKejadian":{
      "tglKejadian":null,
      "kdProp":null,
      "kdKab":null,
      "kdKec":null,
      "ketKejadian":null,
      "lokasi":null
    },
    "cob":"0",
    "katarak":"0",
    "tujuanKunj":{
      "kode":"0",
      "nama":"Normal"
    },
    "flagProcedure":{
      "kode":"0",
      "nama":"Prosedur tidak berkelanjutan"
    },
    "kdPenunjang":{
      "kode":"0",
      "nama":""
    },
    "assestmenPel":{
      "kode":"0",
      "nama":""
    },
    "eSEP":"True"
  },
  "rujukan_information":{
    "asalFaskes":"1",
    "rujukan":{
      "noKunjungan":"111502020923Y000193",
      "tglKunjungan":"2023-09-09",
      "provPerujuk":{
        "kode":"11150202",
        "nama":"Purwareja Klampok 2"
      },
      "peserta":{
        "noKartu":"0000535133755",
        "nik":"3304026312800003",
        "nama":"WARTI",
        "pisa":"3",
        "sex":"P",
        "mr":{
          "noMR":"00031424",
          "noTelepon":"088220061023"
        },
        "tglLahir":"1980-12-23",
        "tglCetakKartu":"2015-10-30",
        "tglTAT":"2080-12-01",
        "tglTMT":"2013-01-01",
        "statusPeserta":{
          "kode":"0",
          "keterangan":"AKTIF"
        },
        "provUmum":{
          "kdProvider":"11150202",
          "nmProvider":"Purwareja Klampok 2"
        },
        "jenisPeserta":{
          "kode":"21",
          "keterangan":"PBI (APBN)"
        },
        "hakKelas":{
          "kode":"3",
          "keterangan":"KELAS III"
        },
        "umur":{
          "umurSekarang":"42 tahun ,9 bulan ,11 hari",
          "umurSaatPelayanan":"42 tahun ,9 bulan ,14 hari"
        },
        "informasi":{
          "dinsos":null,
          "prolanisPRB":null,
          "noSKTM":null,
          "eSEP":null
        },
        "cob":{
          "noAsuransi":null,
          "nmAsuransi":null,
          "tglTMT":null,
          "tglTAT":null
        }
      },
      "diagnosa":{
        "kode":"C18.7",
        "nama":"Malignant neoplasm of sigmoid colon"
      },
      "keluhan":"MINTA RUJUKAN",
      "poliRujukan":{
        "kode":"BED",
        "nama":"BEDAH"
      },
      "pelayanan":{
        "kode":"2",
        "nama":"Rawat Jalan"
      }
    }
  }
}
```

`}`

`}`

---

## HTML File

### Script

`function init_doc(doc_id, data, operation){`

`…`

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
                res = repo.nama || data.pasien.klinik;
                data.pasien.klinik = res;
            }

            return res;
        }
    }
}
```

`var app = new Vue({`

`…`

`methods : {`

`…`

`init: function() {`

```jsx
autocomplete(configKlinik(data));
```

`}`

`}`

`})`

`}`

`function init_doc_add(data) {`

```jsx
bridgingPatientInfoData(data);
```

`}`

function init_doc_edit(data) {

```jsx
bridgingPatientInfoData(data, 'edit');
```

}

```jsx
function bridgingPatientInfoData(data, operation = 'add') {
  const ext_patient_info_data = data.external_link.patient_info_data;	
	
	if (operation === 'add') {
		// Klinik
		if (ext_patient_info_data?.jenis === 'Poliklinik') {
			// Sesuaikan dengan data sample klinik
	    data.<sesuaikan_objek> = ext_patient_info_data?.klinik || "";
	    // Tampilkan pada komponen select / autocomplete
	    setSelect2($('#klinik_auto'), ext_patient_info_data.klinik, ext_patient_info_data.klinik);
	  }
	  
		// Sesuaikan dengan kebutuhan dokumen
		data.<sesuaikan_objek> = ext_patient_info_data.cara_bayar || "";
		data.<sesuaikan_objek> = ext_patient_info_data.nama_penjamin || "";
		data.<sesuaikan_objek> = ext_patient_info_data.kondisi_keluar || "";
		data.<sesuaikan_objek> = ext_patient_info_data.nama_pasangan || "";
		data.<sesuaikan_objek> = ext_patient_info_data.no_sep || "";
		
		data.<sesuaikan_objek> = [dateTimeParse](../Custom%20Functions/Custom%20Functions%20And%20HTML%2010fad865ccce824d9ced8117a0e10b5b.md)(ext_patient_info_data.waktu_daftar).date || "";
		data.<sesuaikan_objek> = [dateTimeParse](../Custom%20Functions/Custom%20Functions%20And%20HTML%2010fad865ccce824d9ced8117a0e10b5b.md)(ext_patient_info_data.waktu_daftar).time || "";
		data.<sesuaikan_objek> = [dateTimeParse](../Custom%20Functions/Custom%20Functions%20And%20HTML%2010fad865ccce824d9ced8117a0e10b5b.md)(ext_patient_info_data.waktu_daftar).dateWithMonthName || "";
		
		data.<sesuaikan_objek> = [dateTimeParse](../Custom%20Functions/Custom%20Functions%20And%20HTML%2010fad865ccce824d9ced8117a0e10b5b.md)(ext_patient_info_data.waktu_keluar).date || "";
		data.<sesuaikan_objek> = [dateTimeParse](../Custom%20Functions/Custom%20Functions%20And%20HTML%2010fad865ccce824d9ced8117a0e10b5b.md)(ext_patient_info_data.waktu_keluar).time || "";
		data.<sesuaikan_objek> = [dateTimeParse](../Custom%20Functions/Custom%20Functions%20And%20HTML%2010fad865ccce824d9ced8117a0e10b5b.md)(ext_patient_info_data.waktu_keluar).dateWithMonthName || "";
	}	else if (operation === 'edit') {
		setSelect2($('#klinik_auto'), data.pasien.klinik, data.pasien.klinik);
	}
}
```

### HTML

```html
<select class="" id="klinik_auto" name="klinik_auto" style="width: 100%"></select>
```