# List Vital Sign

Owner: fuadnur12
Tags: keluhan utama, list, vital sign

REFERENSI :
1. Implementasi Alergi List : **RS53_REV4.20 ~ RAJAL - ASESMEN AWAL MEDIS GIGI DAN MULUT** (RS Soelastri)

### Configuration

`{`

`"external_link" : {`

`…` `,`

```json
"vital_sign_data_list": {
		"source_type": "ws",
		"source": "[simrs]/e_doc_api/visitation/patient_vital_sign_list/<reg_number>",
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

```json
"vital_sign":{
    "tinggi_badan": 0.0,
    "berat_badan": 0.0,
    "buta_warna": "",
    "keadaan_umum": "",
    "alergi": "",
    "gcs_e": "",
    "gcs_v": "",
    "gcs_m": "",
    "skala_nyeri": 0.0,
    "kesadaran": "",
    "tensi_sistole": 0.0,
    "tensi_diastole": 0.0,
    "nadi": 0.0,
    "suhu": 0.0,
    "nafas": 0.0,
    "anamnesis": "",
    "riwayat_penyakit_keluarga": "",
    "anamnesis_lalu": "",
    "keluhan_utama": "",
    "pemeriksaan_fisik": "",
    "pemeriksaan_penunjang": "",
    "plan": "",
    "spo2": ""
}
```

`“external_link” : {`

`…` `,`

```json
"vital_sign_data_list": [
    {
        "no_register": "2202230010",
        "id_pasien": "00206957",
        "id_pendaftaran": "10",
        "id_layanan_pendaftaran": "11",
        "jenis_layanan": "IGD",
        "jenis_igd": "Umum",
        "alergi": "asdf",
        "nama": "M ZAIDAN AQMAL AN",
        "tanggal_lahir": "2019-11-27",
        "tinggi_badan": "",
        "berat_badan": "123",
        "buta_warna": "",
        "instansi_perujuk": "Pribadi",
        "layanan": [
            {
                "id_layanan_pendaftaran": 11,
                "dokter": "dr. RM. Lasmana R. Dj.",
                "id_dokter": "000184",
                "jenis_layanan": "IGD",
                "jenis_igd": "Umum",
                "waktu_visitasi": "2022-02-23 10:28:21",
                "tensi": {
                    "sistole": 0,
                    "diastole": 0
                },
                "nadi": 178,
                "suhu": 38,
                "nafas": 60,
                "anamnesis": "demam sejak 5 hari sebelum masuk RS, keluhan disertai pusing cekot-cekot, mual+, muntah-, nyeri ulu hati+, badan linu+, lemas+, mimisan-, gusi berdarah-, batuk+",
                "riwayat_penyakit_keluarga": "",
                "anamnesis_lalu": "",
                "keluhan_utama": "demam",
                "keluhan_utama_perawat": "SAKIT BIASA AJA",
                "pemeriksaan_fisik": "mata: ca-/-, si-/-\nmulut: faring hiperemis+\nthorax: sdv+/+, rh-/-, wh-/-\nabd: bu+, NT+ epigastrium\neks; ad-/-",
                "pemeriksaan_penunjang": "",
                "diagnosis": "",
                "plan": "rawat inap\ninf RL 20tpm\ninj PCT 1gram\ninj ranitidin 1amp\ninj ondancetron 4mg",
                "spo2": "92",
                "id_pendaftaran": 0,
                "tinggi_badan": 0,
                "berat_badan": 0
            }
        ],
        "assesmen_igd": {
				  "disability_keadaan_umum": "Tampak sakit berat, pasien tidak responsif terhadap panggilan",
				  "gcs_e": "3",
				  "gcs_v": "2",
				  "gcs_m": "1",
				  "skala_nyeri": 7,
				  "wajah": 2,
				  "kaki": 2,
				  "aktivitas": 1,
				  "menangis": 1,
				  "bersuara": 1,
				  "disability_kesadaran": "Somnolen",
				  "refleks_cahaya": "+/+",
				  "pulang_pukul": "14:30",
				  "pulang_gcs_e": "4",
				  "pulang_gcs_v": "4",
				  "pulang_gcs_m": "5",
				  "pulang_nadi": 88,
				  "pulang_nafas": 20,
				  "pulang_tensi": {
				    "sistole": 120,
				    "diastole": 80
				  },
				  "pulang_suhu": 36.8,
				  "pulang_spo2": 99,
				  "transportasi_pulang": "Kursi roda didampingi keluarga",
				  "pendidikan_pasien": "Edukasi tanda bahaya seperti penurunan kesadaran, muntah berulang, dan sesak napas",
				  "mke": "Cedera kepala ringan dengan penurunan kesadaran sementara",
				  "mke_assesment": "Pasien datang dengan riwayat trauma kepala. GCS awal 6, kondisi membaik setelah observasi dan terapi suportif.",
				  "mke_objective": "Tekanan darah 130/85 mmHg, nadi 92x/menit, RR 22x/menit, SpO2 98%. Pupil isokor dengan refleks cahaya positif.",
				  "mke_plan": "Observasi neurologis, pemberian analgesik, edukasi keluarga, kontrol ulang bila ada perburukan.",
				  "mke_subjective": "Keluarga mengatakan pasien sempat tidak sadar setelah terjatuh.",
				  "triase": "Kuning (Urgent)",
				  "data_tindakan_kolaboratif": [
				    {
				      "tindakan": "Pemasangan infus RL",
				      "pelaksana": "Perawat IGD",
				      "keterangan": "Untuk terapi cairan"
				    },
				    {
				      "tindakan": "CT Scan Kepala",
				      "pelaksana": "Dokter Spesialis Radiologi",
				      "keterangan": "Evaluasi kemungkinan perdarahan intrakranial"
				    }
				  ],
				  "spo2": 98
				}
    },
    {
        "no_register": "2202230010",
        "id_pasien": "00206957",
        "id_pendaftaran": "10",
        "id_layanan_pendaftaran": "154",
        "jenis_layanan": "Rawat Inap",
        "jenis_igd": "Umum",
        "alergi": "asdf",
        "nama": "M ZAIDAN AQMAL AN",
        "tanggal_lahir": "2019-11-27",
        "tinggi_badan": "",
        "berat_badan": "0",
        "buta_warna": "",
        "instansi_perujuk": "Pribadi",
        "layanan": [
            {
                "id_layanan_pendaftaran": 154,
                "dokter": "Reizkiana Feva K.D. dr.Hj.,SpA",
                "id_dokter": "000177",
                "jenis_layanan": "Rawat Inap",
                "jenis_igd": "Umum",
                "waktu_visitasi": "2022-03-01 09:24:55",
                "tensi": {
                    "sistole": 0,
                    "diastole": 0
                },
                "gcs":{
                    "e":7,  
                    "v":8,  
                    "m":9,
                    "total":24  
                 },
                "nadi": 0,
                "suhu": 0,
                "nafas": 0,
                "anamnesis": "",
                "riwayat_penyakit_keluarga": "",
                "anamnesis_lalu": "",
                "keluhan_utama": "",
                "keluhan_utama_perawat": "",
                "pemeriksaan_fisik": "",
                "pemeriksaan_penunjang": "",
                "diagnosis": "",
                "plan": "",
                "spo2": "",
                "id_pendaftaran": 0,
                "tinggi_badan": 0,
                "berat_badan": 0
            }
        ],
        "assesmen_igd": []
    },
    {
        "no_register": "2202230010",
        "id_pasien": "00206957",
        "id_pendaftaran": "10",
        "id_layanan_pendaftaran": "1652",
        "jenis_layanan": "Rawat Inap",
        "jenis_igd": "Umum",
        "alergi": "asdf",
        "nama": "M ZAIDAN AQMAL AN",
        "tanggal_lahir": "2019-11-27",
        "tinggi_badan": "",
        "berat_badan": "0",
        "buta_warna": "",
        "instansi_perujuk": "Pribadi",
        "layanan": [
            {
		            "id_layanan_pendaftaran": 154,
		            "dokter": "Reizkiana Feva K.D. dr.Hj., Sp.A",
		            "id_dokter": "000177",
		            "jenis_layanan": "Rawat Inap",
		            "jenis_igd": "Umum",
		            "waktu_visitasi": "2025-08-09 09:24:55",
		            "tensi": {
		                "sistole": 110,
		                "diastole": 70
		            },
		            "gcs": {
		                "e": 9,
		                "v": 10,
		                "m": 11,
		                "total": 30
		            },
		            "nadi": 88,
		            "suhu": 38.2,
		            "nafas": 22,
		            "anamnesis": "Pasien anak laki-laki 6 tahun dengan keluhan demam sejak 2 hari disertai batuk pilek. Tidak ada riwayat alergi obat.",
		            "riwayat_penyakit_keluarga": "Ibu dengan riwayat asma.",
		            "anamnesis_lalu": "Tidak ada riwayat penyakit kronis. Imunisasi lengkap.",
		            "keluhan_utama": "Demam tinggi disertai batuk pilek.",
		            "keluhan_utama_perawat": "SAKIT LUAR BIASA",
		            "pemeriksaan_fisik": "Kesadaran: Compos mentis\nTekanan darah: 110/70 mmHg\nNadi: 88 x/menit\nSuhu: 38.2°C\nRR: 22 x/menit\nSpO₂: 96%\nBB: 22 kg\nTB: 115 cm",
		            "pemeriksaan_penunjang": "Hitung darah lengkap: Leukosit 11.000 /µL (sedikit meningkat). Rapid test influenza: negatif.",
		            "diagnosis": "Infeksi Saluran Pernapasan Atas (ISPA)",
		            "plan": "Observasi suhu, terapi simptomatik dengan Paracetamol 250 mg/8 jam bila demam, cairan cukup, edukasi orang tua.",
		            "spo2": "96%",
		            "id_pendaftaran": 4521,
		            "tinggi_badan": 115,
		            "berat_badan": 22
		        }
        ],
        "assesmen_igd": [],
        "alergi_list": [
				    {
				      "id_alergi_pasien": "34",
				      "id_snomed_allergy": null,
				      "id_pasien": "00007659",
				      "kategori_alergi": "medication",
				      "status_verifikasi": "confirmed",
				      "deskripsi": "testing 3",
				      "kode_kfa": "93021992",
				      "nama_kfa": "Ekstrak Phyllanthus niruri Herba 50 mg Kapsul (STIMUNO FORTE)",
				      "is_delete": "0",
				      "id_allergy_satusehat": null,
				      "display_indo": null,
				      "code_snomed": null,
				      "display_snomed": null,
				      "code_system_snomed": null,
				      "status_allergy": null,
				      "category": null
				    },
				    {
				      "id_alergi_pasien": "33",
				      "id_snomed_allergy": "3",
				      "id_pasien": "00007659",
				      "kategori_alergi": "environment",
				      "status_verifikasi": "confirmed",
				      "deskripsi": "testing 2",
				      "kode_kfa": "",
				      "nama_kfa": "",
				      "is_delete": "0",
				      "id_allergy_satusehat": null,
				      "display_indo": "Akasia",
				      "code_snomed": "43987000",
				      "display_snomed": "Acacia",
				      "code_system_snomed": "http://snomed.info/sct",
				      "status_allergy": "1",
				      "category": "environment"
				    },
				    {
				      "id_alergi_pasien": "32",
				      "id_snomed_allergy": "19",
				      "id_pasien": "00007659",
				      "kategori_alergi": "food",
				      "status_verifikasi": "confirmed",
				      "deskripsi": "testing",
				      "kode_kfa": "",
				      "nama_kfa": "",
				      "is_delete": "0",
				      "id_allergy_satusehat": null,
				      "display_indo": "Daging ayam",
				      "code_snomed": "226955001",
				      "display_snomed": "Chicken - meat",
				      "code_system_snomed": "http://snomed.info/sct",
				      "status_allergy": "1",
				      "category": "food"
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

`…`

```jsx
// Mengurutkan list vital sign berdasarkan waktu kunjungan terbaru paling atas
if (data.external_link?.vital_sign_data_list && Array.isArray(data.external_link.vital_sign_data_list)) {
    data.external_link.vital_sign_data_list.sort((a, b) => {
        const getLatestVisit = (item) => {
            if (!Array.isArray(item.layanan) || item.layanan?.length === 0) {
                return 0; // fallback: paling lama
            }

            const times = item.layanan
                .map(x => new Date(x.waktu_visitasi).getTime())
                .filter(t => !isNaN(t));

            return times?.length ? Math.max(...times) : 0;
        };

        const latestA = getLatestVisit(a);
        const latestB = getLatestVisit(b);

        return latestB - latestA; // terbaru di atas
    });
}
```

`var app = new Vue({`

`…`

`methods : {`

`…`

```jsx
setVitalSign: function (vital_data, layanan, collapse_id) {
		// menggunakan id collapse untuk expand data yang sudah terpilih di modal
		if (collapse_id) {
        $('#' + collapse_id).collapse('show');
    }
    
    // menampilkan gcs sesuai jenis layanan
		const gcsFix = vital_data.jenis_layanan === "IGD" ? vital_data?.assesmen_igd : layanan?.gcs;
		
    // Sesuaikan data dibawah ini
    this.vital_sign.tinggi_badan = parseFloat(vital_data?.tinggi_badan) || 0.0;
    this.vital_sign.berat_badan = parseFloat(vital_data?.berat_badan) || 0.0;
    this.vital_sign.buta_warna = vital_data?.buta_warna || "";
    this.vital_sign.keadaan_umum = vital_data?.assesmen_igd?.disability_keadaan_umum || "";
    this.vital_sign.skala_nyeri = parseFloat(vital_data?.assesmen_igd?.skala_nyeri) || 0.0;
    this.vital_sign.kesadaran = vital_data?.assesmen_igd?.disability_kesadaran || "";
    this.vital_sign.alergi = vital_data?.alergi || "";
    this.vital_sign.tensi_sistole = parseFloat(layanan?.tensi?.sistole) || 0.0;
    this.vital_sign.tensi_diastole = parseFloat(layanan?.tensi?.diastole) || 0.0;
    this.vital_sign.nadi = parseFloat(layanan?.nadi) || 0.0;
    this.vital_sign.suhu = parseFloat(layanan?.suhu) || 0.0;
    this.vital_sign.nafas = parseFloat(layanan?.nafas) || 0.0;
    this.vital_sign.anamnesis = layanan?.anamnesis || "";
    this.vital_sign.riwayat_penyakit_keluarga = layanan?.riwayat_penyakit_keluarga || "";
    this.vital_sign.anamnesis_lalu = layanan?.anamnesis_lalu || "";
    this.vital_sign.keluhan_utama = layanan?.keluhan_utama || "";
    this.vital_sign.keluhan_utama_perawat = layanan?.keluhan_utama_perawat|| "";
    this.vital_sign.pemeriksaan_fisik = layanan?.pemeriksaan_fisik || "";
    this.vital_sign.pemeriksaan_penunjang = layanan?.pemeriksaan_penunjang || "";
    this.vital_sign.plan = layanan?.plan || "";
    this.vital_sign.spo2 = layanan?.spo2 || "";
    
    // GCS Baru
    this.vital_sign.gcs_e = parseFloat(gcsFix?.gcs_e ?? gcsFix?.e) || 0.0;
    this.vital_sign.gcs_v = parseFloat(gcsFix?.gcs_v ?? gcsFix?.v) || 0.0;
    this.vital_sign.gcs_m = parseFloat(gcsFix?.gcs_m ?? gcsFix?.m) || 0.0;
    this.vital_sign.gcs_total = parseFloat(gcsFix?.gcs_total ?? gcsFix?.total) || this.vital_sign.gcs_e + this.vital_sign.gcs_v + this.vital_sign.gcs_m;
    
    // GCS Lama
    // this.vital_sign.gcs_e = vital_data?.assesmen_igd?.gcs_e || "";
    // this.vital_sign.gcs_v = vital_data?.assesmen_igd?.gcs_v || "";
    // this.vital_sign.gcs_m = vital_data?.assesmen_igd?.gcs_m || "";
    
    // tutup modal setelah pilih data
    $('#patient_vital_sign_modal').modal('hide');
},
```

`}`

`})`

`}`

`function init_doc_add(data) {`

```jsx
bridgingVitalSign(data);
```

`}`

function init_doc_edit(data) {

```jsx
bridgingVitalSign(data);
```

}

```jsx
function bridgingVitalSign(data) {
    if (data.external_link?.vital_sign_data_list?.length) {
		    // Mengambil nilai dari visitasi terbaru
        const vital_data = data.external_link.vital_sign_data_list[0];
        const layanan = data.external_link.vital_sign_data_list[0].layanan[0];
        
        // Mengambil gcs sesuai jenis layanan
        const gcsFix = vital_data.jenis_layanan === "IGD" ? vital_data?.assesmen_igd : layanan?.gcs;
        
        // auto expand di modal untuk data yang udah ke bridging
        setTimeout(() => {
            const collapseId = 'collapse_' + vital_data.id_layanan_pendaftaran + '_0';
            $('#' + collapseId).collapse('show');
        }, 500);

        // Sesuaikan data dibawah ini
        [assignIfEmpty](../Custom%20Functions/assignIfEmpty%20ef9ad865ccce829ea1c50159d6e897f3.md)(data, {
            "vital_sign.tinggi_badan": parseFloat(vital_data?.tinggi_badan) || 0.0,
            "vital_sign.berat_badan": parseFloat(vital_data?.berat_badan) || 0.0,
            "vital_sign.buta_warna": vital_data?.buta_warna || "",
            "vital_sign.keadaan_umum": vital_data?.assesmen_igd?.disability_keadaan_umum || "",
            "vital_sign.skala_nyeri": parseFloat(vital_data?.assesmen_igd?.skala_nyeri) || 0.0,
            "vital_sign.kesadaran": vital_data?.assesmen_igd?.disability_kesadaran || "",
            "vital_sign.alergi": vital_data?.alergi || "",

            "vital_sign.tensi_sistole": parseFloat(layanan?.tensi?.sistole) || 0.0,
            "vital_sign.tensi_diastole": parseFloat(layanan?.tensi?.diastole) || 0.0,
            "vital_sign.nadi": parseFloat(layanan?.nadi) || 0.0,
            "vital_sign.suhu": parseFloat(layanan?.suhu) || 0.0,
            "vital_sign.nafas": parseFloat(layanan?.nafas) || 0.0,
            "vital_sign.anamnesis": layanan?.anamnesis || "",
            "vital_sign.riwayat_penyakit_keluarga": layanan?.riwayat_penyakit_keluarga || "",
            "vital_sign.anamnesis_lalu": layanan?.anamnesis_lalu || "",
            "vital_sign.keluhan_utama": layanan?.keluhan_utama || "",
            "vital_sign.keluhan_utama_perawat": layanan?.keluhan_utama_perawat|| "",
            "vital_sign.pemeriksaan_fisik": layanan?.pemeriksaan_fisik || "",
            "vital_sign.pemeriksaan_penunjang": layanan?.pemeriksaan_penunjang || "",
            "vital_sign.plan": layanan?.plan || "",
            "vital_sign.spo2": layanan?.spo2 || "",
            
            "vital_sign.gcs_e": parseFloat(gcsFix?.gcs_e ?? gcsFix?.e) || 0.0,
            "vital_sign.gcs_v": parseFloat(gcsFix?.gcs_v ?? gcsFix?.v) || 0.0,
            "vital_sign.gcs_m": parseFloat(gcsFix?.gcs_m ?? gcsFix?.m) || 0.0,
            "vital_sign.gcs_total": parseFloat(gcsFix?.gcs_total ?? gcsFix?.total) || parseFloat(gcsFix?.gcs_e ?? gcsFix?.e) + parseFloat(gcsFix?.gcs_v ?? gcsFix?.v) + parseFloat(gcsFix?.gcs_m ?? gcsFix?.m),
            
            // "vital_sign.gcs_e": vital_data?.assesmen_igd?.gcs_e || "",
            // "vital_sign.gcs_v": vital_data?.assesmen_igd?.gcs_v || "",
            // "vital_sign.gcs_m": vital_data?.assesmen_igd?.gcs_m || "",
        });
    }
}
```

### HTML

`<form>`

```html
<button
      v-if="external_link?.vital_sign_data_list && external_link.vital_sign_data_list.length > 0 
      && (external_link.vital_sign_data_list.length > 1 || external_link.vital_sign_data_list[0].layanan?.length > 1)"
      type="button" title="Vital sign" data-toggle="modal"
      data-target="#patient_vital_sign_modal" class="btn btn-info btn-sm">
      Hasil Vital Sign
  </button>
```

- Modal V-1
    
    ![image.png](List%20Vital%20Sign/image.png)
    
    ```html
    <!-- VITAL SIGN MODAL -->
    <div style="overflow-y: scroll;" class="modal fade" id="patient_vital_sign_modal" tabindex="-1" role="dialog" aria-labelledby="patient_vital_sign_modalModalTitle" aria-hidden="true">
        <div class="modal-dialog" style="max-width: 1080px;" role="document">
            <div class="modal-content">
                <div class="modal-header">
                    <h5 class="modal-title">Vital Sign</h5>
                    <button type="button" class="close" data-dismiss="modal" aria-label="Close">
                        <span aria-hidden="true">&times;</span>
                    </button>
                </div>
                <div class="modal-body">
                    <div class="tab-content border" style="border-color: #eeeeee; padding: 5px 5px 0px 5px">
                        <div class="accordion" id="accordionExample">
                            <div v-for="(vital_data,i) in external_link.vital_sign_data_list">
                                <div
                                    class="card"
                                    v-for="(layanan_data,j) in vital_data.layanan"
                                    :key="vital_data.id_layanan_pendaftaran+'_'+j"
                                    style="position: relative"
                                >
                                    <div
                                        style="cursor: pointer"
                                        class="card-header"
                                        :id="'heading'+'_'+vital_data.id_layanan_pendaftaran+'_'+j"
                                        data-toggle="collapse"
                                        :data-target="'#collapse'+'_'+vital_data.id_layanan_pendaftaran+'_'+j"
                                        aria-expanded="false"
                                        :aria-controls="'collapseOne'+'_'+vital_data.id_layanan_pendaftaran+'_'+j"
                                    >
                                        <div class="d-flex justify-content-between align-items-center">
                                            <div>
                                                <h2 class="p-0 m-0">{{layanan_data.jenis_layanan}}</h2>
                                                <span class="text-muted">{{layanan_data.waktu_visitasi ? layanan_data.waktu_visitasi : "-"}}</span>
                                            </div>
                                            <div>
                                                <button type="button" class="btn btn-primary btn-sm"
                                                    @click.stop="setVitalSign(vital_data, layanan_data, 'collapse_'+vital_data.id_layanan_pendaftaran+'_'+j)">
                                                    Pilih
                                                </button>
                                            </div>
                                        </div>
                                    </div>
    
                                    <div
                                        :id="'collapse'+'_'+vital_data.id_layanan_pendaftaran+'_'+j"
                                        class="collapse"
                                        :aria-labelledby="'heading'+'_'+vital_data.id_layanan_pendaftaran+'_'+j"
                                        data-parent="#accordionExample"
                                    >
                                        <div class="card-body px-2">
                                            <section class="d-flex">
                                                <div style="width: 50%" class="">
                                                    <section class="d-flex align-items-start border-bottom">
                                                        <div style="width: 35%" class="d-flex justify-content-between">
                                                            <p class="d-block mb-0">Jenis kunjungan</p>
                                                            <p class="d-block mb-0">:</p>
                                                        </div>
                                                        <div style="width: 65%" class="d-flex text-left align-items-center pl-1">
                                                            <span>{{vital_data.jenis_igd}}</span>
                                                        </div>
                                                    </section>
                                                    <section class="d-flex align-items-start border-bottom">
                                                        <div style="width: 35%" class="d-flex justify-content-between">
                                                            <p class="d-block mb-0">Dokter</p>
                                                            <p class="d-block mb-0">:</p>
                                                        </div>
                                                        <div style="width: 65%" class="d-flex text-left align-items-center pl-1">
                                                            <span>{{layanan_data.dokter}}</span>
                                                        </div>
                                                    </section>
                                                    <section class="d-flex align-items-start border-bottom">
                                                        <div style="width: 35%" class="d-flex justify-content-between">
                                                            <p class="d-block mb-0">Keluhan Utama (Dokter)</p>
                                                            <p class="d-block mb-0">:</p>
                                                        </div>
                                                        <div style="width: 65%" class="d-flex text-left align-items-center pl-1">
                                                            <span>{{layanan_data.keluhan_utama}}</span>
                                                        </div>
                                                    </section>
                                                    <section class="d-flex align-items-start border-bottom">
                                                        <div style="width: 35%" class="d-flex justify-content-between">
                                                            <p class="d-block mb-0">Keluhan Utama (Perawat)</p>
                                                            <p class="d-block mb-0">:</p>
                                                        </div>
                                                        <div style="width: 65%" class="d-flex text-left align-items-center pl-1">
                                                            <span>{{layanan_data.keluhan_utama_perawat}}</span>
                                                        </div>
                                                    </section>
                                                    <section class="d-flex align-items-start border-bottom">
                                                        <div style="width: 35%" class="d-flex justify-content-between">
                                                            <p class="d-block mb-0">Anamnesis</p>
                                                            <p class="d-block mb-0">:</p>
                                                        </div>
                                                        <div style="width: 65%" class="d-flex text-left align-items-center pl-1">
                                                            <span>{{layanan_data.anamnesis}}</span>
                                                        </div>
                                                    </section>
                                                    <section class="d-flex align-items-start border-bottom">
                                                        <div style="width: 35%" class="d-flex justify-content-between">
                                                            <p class="d-block mb-0">Anamnesis Lalu</p>
                                                            <p class="d-block mb-0">:</p>
                                                        </div>
                                                        <div style="width: 65%" class="d-flex text-left align-items-center pl-1">
                                                            <span>{{layanan_data.anamnesis_lalu}}</span>
                                                        </div>
                                                    </section>
                                                    <section class="d-flex align-items-start border-bottom">
                                                        <div style="width: 35%" class="d-flex justify-content-between">
                                                            <p class="d-block mb-0">Penyakit Keluarga</p>
                                                            <p class="d-block mb-0">:</p>
                                                        </div>
                                                        <div style="width: 65%" class="d-flex text-left align-items-center pl-1">
                                                            <span>{{layanan_data.riwayat_penyakit_keluarga}}</span>
                                                        </div>
                                                    </section>
                                                    <section class="d-flex align-items-start border-bottom">
                                                        <div style="width: 35%" class="d-flex justify-content-between">
                                                            <p class="d-block mb-0">Plan</p>
                                                            <p class="d-block mb-0">:</p>
                                                        </div>
                                                        <div style="width: 65%" class="d-flex text-left align-items-center pl-1">
                                                            <span>{{layanan_data.plan}}</span>
                                                        </div>
                                                    </section>
                                                    <section class="d-flex align-items-start border-bottom">
                                                        <div style="width: 35%" class="d-flex justify-content-between">
                                                            <p class="d-block mb-0">Alergi</p>
                                                            <p class="d-block mb-0">:</p>
                                                        </div>
                                                        <div style="width: 65%" class="d-flex text-left align-items-center pl-1">
                                                            <span>{{vital_data.alergi}}</span>
                                                        </div>
                                                    </section>
                                                    <section class="d-flex align-items-start border-bottom">
                                                        <div style="width: 35%" class="d-flex justify-content-between">
                                                            <p class="d-block mb-0">Pemeriksaan Fisik</p>
                                                            <p class="d-block mb-0">:</p>
                                                        </div>
                                                        <div style="width: 65%" class="d-flex text-left align-items-center pl-1">
                                                            <span>{{layanan_data.pemeriksaan_fisik}}</span>
                                                        </div>
                                                    </section>
                                                </div>
                                                <div style="width: 50%" class="">
                                                    <section class="d-flex align-items-start border-bottom">
                                                        <div style="width: 30%" class="d-flex justify-content-between">
                                                            <p class="d-block mb-0">Tensi</p>
                                                            <p class="d-block mb-0">:</p>
                                                        </div>
                                                        <div style="width: 70%" class="d-flex text-left align-items-center pl-1">
                                                            <span>{{layanan_data.tensi.sistole}}</span>
                                                            <span>&nbsp;mm/Hg &nbsp;</span>
                                                            <span>&nbsp;/ &nbsp;</span>
                                                            <span>{{layanan_data.tensi.diastole}}</span>
                                                            <span>&nbsp;mm/Hg &nbsp;</span>
                                                        </div>
                                                    </section>
                                                    <section class="d-flex align-items-start border-bottom">
                                                        <div style="width: 30%" class="d-flex justify-content-between">
                                                            <p class="d-block mb-0">Nadi</p>
                                                            <p class="d-block mb-0">:</p>
                                                        </div>
                                                        <div style="width: 70%" class="d-flex text-left align-items-center pl-1">
                                                            <span>{{layanan_data.nadi}}</span>
                                                            <span>&nbsp;x/menit &nbsp;</span>
                                                        </div>
                                                    </section>
                                                    <section class="d-flex align-items-start border-bottom">
                                                        <div style="width: 30%" class="d-flex justify-content-between">
                                                            <p class="d-block mb-0">Suhu</p>
                                                            <p class="d-block mb-0">:</p>
                                                        </div>
                                                        <div style="width: 70%" class="d-flex text-left align-items-center pl-1">
                                                            <span>{{layanan_data.suhu}}</span>
                                                            <span>&nbsp;&deg;C &nbsp;</span>
                                                        </div>
                                                    </section>
                                                    <section class="d-flex align-items-start border-bottom">
                                                        <div style="width: 30%" class="d-flex justify-content-between">
                                                            <p class="d-block mb-0">Napas</p>
                                                            <p class="d-block mb-0">:</p>
                                                        </div>
                                                        <div style="width: 70%" class="d-flex text-left align-items-center pl-1">
                                                            <span>{{layanan_data.nafas}}</span>
                                                            <span>&nbsp;x/menit &nbsp;</span>
                                                        </div>
                                                    </section>
                                                    <section class="d-flex align-items-start border-bottom">
                                                        <div style="width: 30%" class="d-flex justify-content-between">
                                                            <p class="d-block mb-0">Berat Badan</p>
                                                            <p class="d-block mb-0">:</p>
                                                        </div>
                                                        <div style="width: 70%" class="d-flex text-left align-items-center pl-1">
                                                            <span>{{vital_data.berat_badan}}</span>
                                                            <span>&nbsp;Kg&nbsp;</span>
                                                        </div>
                                                    </section>
                                                    <section class="d-flex align-items-start border-bottom">
                                                        <div style="width: 30%" class="d-flex justify-content-between">
                                                            <p class="d-block mb-0">Tinggi Badan</p>
                                                            <p class="d-block mb-0">:</p>
                                                        </div>
                                                        <div style="width: 70%" class="d-flex text-left align-items-center pl-1">
                                                            <span>{{vital_data.tinggi_badan}}</span>
                                                            <span>&nbsp;Cm&nbsp;</span>
                                                        </div>
                                                    </section>
                                                    <section class="d-flex align-items-start border-bottom">
                                                        <div style="width: 30%" class="d-flex justify-content-between">
                                                            <p class="d-block mb-0">spo2</p>
                                                            <p class="d-block mb-0">:</p>
                                                        </div>
                                                        <div style="width: 70%" class="d-flex text-left align-items-center pl-1">
                                                            <span>{{layanan_data.spo2}}</span>
                                                            <span>&nbsp;%&nbsp;</span>
                                                        </div>
                                                    </section>
                                                    <section class="d-flex align-items-start border-bottom">
                                                        <div style="width: 30%" class="d-flex justify-content-between">
                                                            <p class="d-block mb-0">Kesadaran</p>
                                                            <p class="d-block mb-0">:</p>
                                                        </div>
                                                        <div style="width: 70%" class="d-flex text-left align-items-center pl-1">
                                                            <span>{{vital_data.assesmen_igd.disability_kesadaran}}</span>
                                                        </div>
                                                    </section>
                                                    <section class="d-flex align-items-start border-bottom">
                                                        <div style="width: 30%" class="d-flex justify-content-between">
                                                            <p class="d-block mb-0">Keadaan Umun</p>
                                                            <p class="d-block mb-0">:</p>
                                                        </div>
                                                        <div style="width: 70%" class="d-flex text-left align-items-center pl-1">
                                                            <span>{{vital_data.assesmen_igd.disability_keadaan_umum}}</span>
                                                        </div>
                                                    </section>
                                                    <section class="d-flex align-items-start border-bottom">
                                                        <div style="width: 30%" class="d-flex justify-content-between">
                                                            <p class="d-block mb-0">GCS E</p>
                                                            <p class="d-block mb-0">:</p>
                                                        </div>
                                                        <div style="width: 70%" class="d-flex text-left align-items-center pl-1">
                                                            <span v-if="vital_data.jenis_layanan === 'IGD'">
                                                              {{ vital_data.assesmen_igd.gcs_e }}
                                                            </span>
                                                            <span v-else>
                                                              {{ layanan_data?.gcs?.e }}
                                                            </span>
                                                        </div>
                                                    </section>
                                                    <section class="d-flex align-items-start border-bottom">
                                                        <div style="width: 30%" class="d-flex justify-content-between">
                                                            <p class="d-block mb-0">GCS V</p>
                                                            <p class="d-block mb-0">:</p>
                                                        </div>
                                                        <div style="width: 70%" class="d-flex text-left align-items-center pl-1">
                                                            <span v-if="vital_data.jenis_layanan === 'IGD'">
                                                              {{ vital_data.assesmen_igd.gcs_v }}
                                                            </span>
                                                            <span v-else>
                                                              {{ layanan_data?.gcs?.v }}
                                                            </span>
                                                        </div>
                                                    </section>
                                                    <section class="d-flex align-items-start border-bottom">
                                                        <div style="width: 30%" class="d-flex justify-content-between">
                                                            <p class="d-block mb-0">GCS M</p>
                                                            <p class="d-block mb-0">:</p>
                                                        </div>
                                                        <div style="width: 70%" class="d-flex text-left align-items-center pl-1">
                                                            <span v-if="vital_data.jenis_layanan === 'IGD'">
                                                              {{ vital_data.assesmen_igd.gcs_m }}
                                                            </span>
                                                            <span v-else>
                                                              {{ layanan_data?.gcs?.m }}
                                                            </span>
                                                        </div>
                                                    </section>
                                                    <section class="d-flex align-items-start border-bottom">
                                                        <div style="width: 30%" class="d-flex justify-content-between">
                                                            <p class="d-block mb-0">Pemeriksaan Penunjang</p>
                                                            <p class="d-block mb-0">:</p>
                                                        </div>
                                                        <div style="width: 70%" class="d-flex text-left align-items-center pl-1">
                                                            <span>{{layanan_data.pemeriksaan_penunjang}}</span>
                                                        </div>
                                                    </section>
                                                </div>
                                            </section>
                                        </div>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>
    <!-- VITAL SIGN MODAL -->
    ```
    
- Modal V-2
    
    ![image.png](List%20Vital%20Sign/image%201.png)
    
    ```html
    <!-- VITAL SIGN MODAL -->
    <div class="modal fade" id="patient_vital_sign_modal" tabindex="-1" role="dialog" aria-labelledby="patient_vital_sign_modalModalTitle" aria-hidden="true">
        <div class="modal-dialog modal-xl" role="document">
            <div class="modal-content">
                <div class="modal-header">
                    <h5 class="modal-title">Vital Sign</h5>
                    <button type="button" class="close" data-dismiss="modal" aria-label="Close">
                        <span aria-hidden="true">&times;</span>
                    </button>
                </div>
                <div class="modal-body">
                    <div class="tab-content border" style="border-color: #eeeeee; padding: 5px 5px 0px 5px">
                        <div class="accordion" id="accordionExample">
                            <div v-for="(vital_data,i) in external_link.vital_sign_data_list">
                                <div class="card" v-for="(layanan_data,j) in vital_data.layanan" :key="vital_data.id_layanan_pendaftaran+'_'+j" style="position: relative">
                                    <div
                                        style="cursor: pointer"
                                        class="card-header"
                                        :id="'heading'+'_'+vital_data.id_layanan_pendaftaran+'_'+j"
                                        data-toggle="collapse"
                                        :data-target="'#collapse'+'_'+vital_data.id_layanan_pendaftaran+'_'+j"
                                        aria-expanded="false"
                                        :aria-controls="'collapseOne'+'_'+vital_data.id_layanan_pendaftaran+'_'+j"
                                    >
                                        <div class="d-flex justify-content-between align-items-center">
                                            <div>
                                                <h2 class="p-0 m-0">{{layanan_data.jenis_layanan}}</h2>
                                                <span class="text-muted">{{layanan_data.waktu_visitasi ? layanan_data.waktu_visitasi : "-"}}</span>
                                            </div>
                                            <div>
                                                <button type="button" class="btn btn-primary btn-sm" data-dismiss="modal" @click="setVitalSign(vital_data, layanan_data)">
                                                    Pilih
                                                </button>
                                            </div>
                                        </div>
                                    </div>
    
                                    <div
                                        :id="'collapse'+'_'+vital_data.id_layanan_pendaftaran+'_'+j"
                                        class="collapse"
                                        :aria-labelledby="'heading'+'_'+vital_data.id_layanan_pendaftaran+'_'+j"
                                        data-parent="#accordionExample"
                                    >
                                        <div class="card-body px-2">
                                            <section class="d-flex">
                                                <div style="width: 50%" class="pr-3">
                                                    <section class="mb-2">
                                                        <label class="mb-0 font-weight-bold">Jenis kunjungan</label>
                                                        <div class="form-control border px-2">
                                                            <span v-html="vital_data.jenis_igd ? vital_data.jenis_igd : '-'"></span>
                                                        </div>
                                                    </section>
                                                    <section class="mb-2">
                                                        <label class="mb-0 font-weight-bold">Dokter</label>
                                                        <div class="form-control border px-2">
                                                            <span v-html="layanan_data.dokter ? layanan_data.dokter : '-'"></span>
                                                        </div>
                                                    </section>
                                                    <section class="mb-2">
                                                        <label class="mb-0 font-weight-bold">Kesadaran</label>
                                                        <div class="form-control border px-2">
                                                            <span
                                                                v-html="vital_data.assesmen_igd.disability_kesadaran ? vital_data.assesmen_igd.disability_kesadaran : '-'"
                                                            ></span>
                                                        </div>
                                                    </section>
                                                    <section class="mb-2">
                                                        <label class="mb-0 font-weight-bold">Keadaan umum</label>
                                                        <div class="form-control border px-2">
                                                            <span
                                                                v-html="vital_data.assesmen_igd.disability_keadaan_umum ? vital_data.assesmen_igd.disability_keadaan_umum : '-'"
                                                            ></span>
                                                        </div>
                                                    </section>
                                                    <section class="mb-2">
                                                        <label class="mb-0 font-weight-bold">Alergi</label>
                                                        <div class="form-control border px-2" style="height: auto">
                                                            <span v-html="vital_data.alergi ? vital_data.alergi : '-'"></span>
                                                        </div>
                                                    </section>
                                                    <section class="mb-2">
                                                        <label class="mb-0 font-weight-bold">Tensi</label>
                                                        <div class="input-group">
                                                            <input
                                                                type="text"
                                                                class="form-control bg-white"
                                                                :value="layanan_data.tensi.sistole"
                                                                readonly
                                                                style="border: 1px solid #ced4da !important"
                                                            />
                                                            <div class="input-group-prepend">
                                                                <span class="input-group-text">/</span>
                                                            </div>
                                                            <input
                                                                type="text"
                                                                class="form-control bg-white"
                                                                :value="layanan_data.tensi.diastole"
                                                                readonly
                                                                style="border: 1px solid #ced4da !important"
                                                            />
                                                            <div class="input-group-prepend">
                                                                <span class="input-group-text">mmHg</span>
                                                            </div>
                                                        </div>
                                                    </section>
                                                    <section class="mb-2">
                                                        <label class="mb-0 font-weight-bold">GCS</label>
                                                        <div class="input-group">
                                                            <div class="input-group-prepend">
                                                                <span class="input-group-text">E</span>
                                                            </div>
                                                            <input
                                                                type="text"
                                                                class="form-control bg-white"
                                                                :value="vital_data.assesmen_igd.gcs_e"
                                                                readonly
                                                                style="border: 1px solid #ced4da !important"
                                                            />
                                                            <div class="input-group-prepend">
                                                                <span class="input-group-text">V</span>
                                                            </div>
                                                            <input
                                                                type="text"
                                                                class="form-control bg-white"
                                                                :value="vital_data.assesmen_igd.gcs_v"
                                                                readonly
                                                                style="border: 1px solid #ced4da !important"
                                                            />
                                                            <div class="input-group-prepend">
                                                                <span class="input-group-text">M</span>
                                                            </div>
                                                            <input
                                                                type="text"
                                                                class="form-control bg-white"
                                                                :value="vital_data.assesmen_igd.gcs_m"
                                                                readonly
                                                                style="border: 1px solid #ced4da !important"
                                                            />
                                                        </div>
                                                    </section>
                                                    <div class="row">
                                                        <div class="col-md-6 pr-0">
                                                            <section class="mb-2">
                                                                <label class="mb-0 font-weight-bold">Suhu</label>
                                                                <div class="input-group">
                                                                    <input
                                                                        type="text"
                                                                        class="form-control bg-white"
                                                                        :value="layanan_data.suhu"
                                                                        readonly
                                                                        style="border: 1px solid #ced4da !important"
                                                                    />
                                                                    <div class="input-group-prepend" style="width: 35%">
                                                                        <span
                                                                            class="input-group-text"
                                                                            style="
                                                                                width: -webkit-fill-available;
                                                                                display: flex;
                                                                                align-items: center;
                                                                                justify-content: center;
                                                                            "
                                                                        >
                                                                            &deg;C
                                                                        </span>
                                                                    </div>
                                                                </div>
                                                            </section>
                                                        </div>
                                                        <div class="col-md-6">
                                                            <section class="mb-2">
                                                                <label class="mb-0 font-weight-bold">Nadi</label>
                                                                <div class="input-group">
                                                                    <input
                                                                        type="text"
                                                                        class="form-control bg-white"
                                                                        :value="layanan_data.nadi"
                                                                        readonly
                                                                        style="border: 1px solid #ced4da !important"
                                                                    />
                                                                    <div class="input-group-prepend" style="width: 35%">
                                                                        <span
                                                                            class="input-group-text"
                                                                            style="
                                                                                width: -webkit-fill-available;
                                                                                display: flex;
                                                                                align-items: center;
                                                                                justify-content: center;
                                                                            "
                                                                        >
                                                                            x/menit
                                                                        </span>
                                                                    </div>
                                                                </div>
                                                            </section>
                                                        </div>
                                                    </div>
                                                    <div class="row">
                                                        <div class="col-md-6 pr-0">
                                                            <section class="mb-2">
                                                                <label class="mb-0 font-weight-bold">Nafas</label>
                                                                <div class="input-group">
                                                                    <input
                                                                        type="text"
                                                                        class="form-control bg-white"
                                                                        :value="layanan_data.nafas"
                                                                        readonly
                                                                        style="border: 1px solid #ced4da !important"
                                                                    />
                                                                    <div class="input-group-prepend" style="width: 35%">
                                                                        <span
                                                                            class="input-group-text"
                                                                            style="
                                                                                width: -webkit-fill-available;
                                                                                display: flex;
                                                                                align-items: center;
                                                                                justify-content: center;
                                                                            "
                                                                        >
                                                                            x/menit
                                                                        </span>
                                                                    </div>
                                                                </div>
                                                            </section>
                                                        </div>
                                                        <div class="col-md-6">
                                                            <section class="mb-2">
                                                                <label class="mb-0 font-weight-bold">spo2</label>
                                                                <div class="input-group">
                                                                    <input
                                                                        type="text"
                                                                        class="form-control bg-white"
                                                                        :value="layanan_data.spo2"
                                                                        readonly
                                                                        style="border: 1px solid #ced4da !important"
                                                                    />
                                                                    <div class="input-group-prepend" style="width: 35%">
                                                                        <span
                                                                            class="input-group-text"
                                                                            style="
                                                                                width: -webkit-fill-available;
                                                                                display: flex;
                                                                                align-items: center;
                                                                                justify-content: center;
                                                                            "
                                                                        >
                                                                            %
                                                                        </span>
                                                                    </div>
                                                                </div>
                                                            </section>
                                                        </div>
                                                    </div>
                                                    <div class="row">
                                                        <div class="col-md-6 pr-0">
                                                            <section class="mb-2">
                                                                <label class="mb-0 font-weight-bold">Berat badan</label>
                                                                <div class="input-group">
                                                                    <input
                                                                        type="text"
                                                                        class="form-control bg-white"
                                                                        :value="vital_data.berat_badan"
                                                                        readonly
                                                                        style="border: 1px solid #ced4da !important"
                                                                    />
                                                                    <div class="input-group-prepend" style="width: 35%">
                                                                        <span
                                                                            class="input-group-text"
                                                                            style="
                                                                                width: -webkit-fill-available;
                                                                                display: flex;
                                                                                align-items: center;
                                                                                justify-content: center;
                                                                            "
                                                                        >
                                                                            Kg
                                                                        </span>
                                                                    </div>
                                                                </div>
                                                            </section>
                                                        </div>
                                                        <div class="col-md-6">
                                                            <section class="mb-2">
                                                                <label class="mb-0 font-weight-bold">Tinggi badan</label>
                                                                <div class="input-group">
                                                                    <input
                                                                        type="text"
                                                                        class="form-control bg-white"
                                                                        :value="vital_data.tinggi_badan"
                                                                        readonly
                                                                        style="border: 1px solid #ced4da !important"
                                                                    />
                                                                    <div class="input-group-prepend" style="width: 35%">
                                                                        <span
                                                                            class="input-group-text"
                                                                            style="
                                                                                width: -webkit-fill-available;
                                                                                display: flex;
                                                                                align-items: center;
                                                                                justify-content: center;
                                                                            "
                                                                        >
                                                                            Cm
                                                                        </span>
                                                                    </div>
                                                                </div>
                                                            </section>
                                                        </div>
                                                    </div>
                                                </div>
                                                <div style="width: 50%" class="">
                                                    <section class="mb-2">
                                                        <label class="mb-0 font-weight-bold">Keluhan utama</label>
                                                        <div class="form-control border px-2" style="height: auto">
                                                            <span v-html="layanan_data.keluhan_utama ? layanan_data.keluhan_utama : '-'"></span>
                                                        </div>
                                                    </section>
                                                    <section class="mb-2">
                                                        <label class="mb-0 font-weight-bold">Anamnesis</label>
                                                        <div class="form-control border px-2" style="height: auto">
                                                            <span v-html="layanan_data.anamnesis ? layanan_data.anamnesis : '-'"></span>
                                                        </div>
                                                    </section>
                                                    <section class="mb-2">
                                                        <label class="mb-0 font-weight-bold">Anamnesis lalu</label>
                                                        <div class="form-control border px-2" style="height: auto">
                                                            <span v-html="layanan_data.anamnesis_lalu ? layanan_data.anamnesis_lalu : '-'"></span>
                                                        </div>
                                                    </section>
                                                    <section class="mb-2">
                                                        <label class="mb-0 font-weight-bold">Penyakit keluarga</label>
                                                        <div class="form-control border px-2" style="height: auto">
                                                            <span v-html="layanan_data.riwayat_penyakit_keluarga ? layanan_data.riwayat_penyakit_keluarga : '-'"></span>
                                                        </div>
                                                    </section>
                                                    <section class="mb-2">
                                                        <label class="mb-0 font-weight-bold">Pemeriksaan fisik</label>
                                                        <div class="form-control border px-2" style="height: auto">
                                                            <span v-html="layanan_data.pemeriksaan_fisik ? layanan_data.pemeriksaan_fisik : '-'"></span>
                                                        </div>
                                                    </section>
                                                    <section class="mb-2">
                                                        <label class="mb-0 font-weight-bold">Plan</label>
                                                        <div class="form-control border px-2" style="height: auto">
                                                            <span v-html="layanan_data.plan ? layanan_data.plan : '-'"></span>
                                                        </div>
                                                    </section>
                                                </div>
                                            </section>
                                        </div>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>
    <!-- VITAL SIGN MODAL -->
    ```
    

`</form>`

### Update Issue

- fix typo di json | May 22, 2026
- menambahkan keluhan utama perawat dan expand data yang terpilih di modal vital sign | April 24, 2026
- menambahkan bridging total pada gcs | March 7, 2026
- Menambahkan data alergi_list (namun belum ditampilkan/dibridging) 
[referensi ditampilkan bisa dilihat pada dokumen **RS53_RM12 ~ ASSESMEN LANJUTAN GIZI ANAK**  **v3 (local), tapi ini masih pake api vital sign lama ini “**patient_vital_sign**”]** 
[referensi lain : **RS53_RM02.2 - Asesmen Awal Keperawatan Rawat Jalan** (**local)]**   | March 6, 2026
- Menambahkan data json baru untuk external link nya sesuai dengan data yang ada dikunjungan | March 6, 2026
- Menambahkan validasi di sort dan button modal agar jika data external vital sign list ga ada tidak bikin dokumen blank | February 20, 2026
- Perbaiki function sort vital sign | February 5, 2026
- Menambahkan filter sebelum data diurutkan untuk melakukan pengecekan apakah ada data di dalam layanan | January 23, 2026
- Menambahkan nilai default 0 di gcs jika value nya null | January 19, 2026
- Membuat kondisi untuk mengambil dan menampilkan GCS sesuai nama layanan (modal V-2 belum di update) | December 11, 2025
- Mengurutkan daftar vital sign berdasarkan waktu visitasi terbaru | September 16, 2025
- Menambahkan versi modal | September 15, 2025
- Mengatasi pengisian nilai hanya jika nilai yang akan diisi sebelumnya kosong | August 8, 2025
- Merapikan tampilan modal list vital sign, mengganti / menyesuaikan tipe data number menjadi float, auto bridging layanan terakhir | July 31, 2025