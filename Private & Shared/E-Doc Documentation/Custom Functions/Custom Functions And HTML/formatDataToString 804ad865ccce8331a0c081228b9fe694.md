# formatDataToString

Owner: fuadnur12
Tags: object to string, objek ke string, parse, parsing

Fungsi JavaScript untuk mengubah objek tersebut menjadi satu **string gabungan yang siap ditampilkan**, dengan label yang diformat dan nilai hanya ditampilkan jika **terisi atau bermakna**:

### Fungsi

```jsx
function formatDataToString(data) {
  const lines = [];

  function formatKey(key) {
    return key.replace(/_/g, ' ').replace(/\b\w/g, l => l.toUpperCase());
  }

  function addLine(key, value) {
    const label = formatKey(key);
    lines.push(`${label} : ${value}`);
  }

  for (const key in data) {
    if (!data.hasOwnProperty(key)) continue;

    const value = data[key];

    if (typeof value === 'object' && value !== null && !Array.isArray(value)) {
      // Nested object seperti tensi atau assesmen_igd
      for (const subKey in value) {
        if (!value.hasOwnProperty(subKey)) continue;

        const subValue = value[subKey];

        if (typeof subValue === 'object' && subValue !== null) {
          for (const deepKey in subValue) {
            const deepVal = subValue[deepKey];
            if (deepVal !== '' && deepVal !== 0 && deepVal !== null) {
              addLine(`${key}_${subKey}_${deepKey}`, deepVal);
            }
          }
        } else if (subValue !== '' && subValue !== 0 && subValue !== null) {
          addLine(`${key}_${subKey}`, subValue);
        }
      }
    } else {
      // Nilai langsung
      if (value !== '' && value !== null) {
        addLine(key, value);
      }
    }
  }

  return lines.join('\n');
}
```

### Contoh Penggunaan

```jsx
const data = {
    "no_register": "2303190004",
    "id_pasien": "00014882",
    "id_pendaftaran": 27070,
    "id_layanan_pendaftaran": 49976,
    "jenis_igd": "Umum",
    "alergi": "tidak ada",
    "tinggi_badan": 175,
    "berat_badan": 70,
    "buta_warna": "Tidak",
    "tensi": {
        "sistole": 140,
        "diastole": 77
    },
    "nadi": 98,
    "suhu": 36,
    "nafas": 24,
    "anamnesis": "sesak, pusing mata kunang2 sejak 1 jam smrs",
    "anamnesis_lalu": "mabok",
    "keluhan_utama": "sesak nafas, badan kaku2 linu2, nyeri ulu hati, pusing., mata berkunang2",
    "pemeriksaan_fisik": "k/l dbn pulmo sdv +/+",
    "plan": "pake nanya",
    "instansi_perujuk": "Pribadi",
    "assesmen_igd": {
        "disability_keadaan_umum": "Baik",
        "gcs_e": "4",
        "gcs_v": "5",
        "gcs_m": "6",
        "disability_kesadaran": "Compos Mentis",
        "refleks_cahaya": "/",
        "pulang_pukul": "",
        "pulang_gcs_e": "",
        "pulang_gcs_v": "",
        "pulang_gcs_m": "",
        "pulang_nadi": 0,
        "pulang_nafas": 0,
        "pulang_tensi": {
            "sistole": 0,
            "diastole": 0
        },
        "pulang_suhu": 0,
        "pulang_spo2": 0,
        "transportasi_pulang": "",
        "pendidikan_pasien": ""
    }
}

const resultString = formatDataToString(data);
console.log(resultString);
```

### Contoh Output

```yaml
No Register : 2303190004
Id Pasien : 00014882
Id Pendaftaran : 27070
Id Layanan Pendaftaran : 49976
Jenis Igd : Umum
Alergi : tidak ada
Tinggi Badan : 175
Berat Badan : 70
Buta Warna : Tidak
Tensi_Sistole : 140
Tensi_Diastole : 77
Nadi : 98
Suhu : 36
Nafas : 24
Anamnesis : sesak, pusing mata kunang2 sejak 1 jam smrs
Anamnesis Lalu : mabok
Keluhan Utama : sesak nafas, badan kaku2 linu2, nyeri ulu hati, pusing., mata berkunang2
Pemeriksaan Fisik : k/l dbn pulmo sdv +/+
Plan : pake nanya
Instansi Perujuk : Pribadi
Assesmen Igd_Disability Keadaan Umum : Baik
Assesmen Igd_Gcs E : 4
Assesmen Igd_Gcs V : 5
Assesmen Igd_Gcs M : 6
Assesmen Igd_Disability Kesadaran : Compos Mentis
Assesmen Igd_Refleks Cahaya : /
```