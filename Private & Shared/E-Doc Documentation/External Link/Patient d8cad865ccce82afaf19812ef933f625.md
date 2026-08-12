# Patient

Owner: fuadnur12
Tags: kunjungan, pasien

### URL

```
[simrs_address]/e_doc_api/patient/get/<patient_id>
```

```
[simrs_address]/e_doc_api/patient/get/<patient_id>/full
```

---

### Response

```
// Simple
{
  "no_rm": "00000001",
  "nama": "YATI PURBA NN",
  "kelamin": "P",
  "tanggal_lahir": "1985-10-24",
  "alamat": "Alamat diganti",
  "tempat_lahir": "Kuningan"
}
```

```
// Full
{
  "no_rm": "00000001",
  "nama": "YATI PURBA NN",
  "kelamin": "P",
  "tanggal_lahir": "1985-10-24",
  "alamat": "Alamat diganti",
  "tempat_lahir": "Kuningan",
  "pekerjaan": "Wiraswasta",
  "agama": "Islam",
  "pendidikan": "SMA",
  "status_perkawinan": "Belum Kawin",
  "no_identitas": "1234",
  "kelurahan": "14 ILIR",
  "kecamatan": "ILIR TIMUR",
  "kabupaten": "Palembang",
  "provinsi": "SUMATERA SELATAN",
  "telp": "085647387654",
  "email": "yati@gmail.com",
  "nama_ibu": "Ani",
  "nama_ayah": "Budi",
  "gol_darah": "A"
}
```

---

### Usage

{

"external_link" : {

```
"patient" : {
    "source_type": "ws",
		"source" : "[simrs]/e_doc_api/patient/get/<patient_id>/full",
		"data_usage" : ["copy" , "embeded"]
}
```

}

}