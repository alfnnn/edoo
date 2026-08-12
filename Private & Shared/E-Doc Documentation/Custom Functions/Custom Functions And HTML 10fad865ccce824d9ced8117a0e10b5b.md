# Custom Functions And HTML

Owner: fuadnur12
Tags: custom, function, html, vue

### Filter Diagnosa Non Primer

```jsx
function filterNonPrimerDiagnoses(data) {
  return data.map(entry => {
    return {
      ...entry,
      layanan: (entry.layanan || []).filter(diagnosa => diagnosa.primer !== "Primer")
    };
  });
}
```

### Show Kelamin

```jsx
function showKelamin(code) {
    return code === 'P' ? 'Perempuan' : (code === 'L' ? 'Laki-laki' : 'Jenis kelamin tidak dikenal');
}

// Penggunaan
console.log(showKelamin('P'));  // Output: Perempuan
console.log(showKelamin('L'));  // Output: Laki-laki
console.log(showKelamin('X'));  // Output: Jenis kelamin tidak dikenal
```

### GCS To String

```jsx
function gcsString({ gcs_e, gcs_v, gcs_m }) {
    if (!gcs_e) gcs_e = 0;
    if (!gcs_v) gcs_v = 0;
    if (!gcs_m) gcs_m = 0;
    return `E : ${gcs_e}    V : ${gcs_v}    M : ${gcs_m}`;
}
```

### Tensi To String

```jsx
function tensiString(sistole, diastole) {
    return `${sistole}/${diastole}`;
}
```

### Generate QR Code

```jsx
<script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.js" integrity="sha512-is1ls2rgwpFZyixqKFEExPHVUUL+pPkBEPw47s/6NDQ4n1m6T/ySeDW3p54jp45z2EJ0RSOgilqee1WhtelXfA==" crossorigin="anonymous" referrerpolicy="no-referrer"></script>

function generatorQr(textInput) {
            let elgenerateqr = document.createElement("div");
            elgenerateqr.style.display = "none"; // Sembunyikan
            document.body.appendChild(elgenerateqr);
        
            let objqrcode = new QRCode(elgenerateqr, {
                text: textInput,                                
                width: 75, 
                height: 75,
                correctLevel: QRCode.CorrectLevel.L 
            });
        
            let canvas = elgenerateqr.querySelector("canvas");
            let base64 = canvas.toDataURL("image/png"); 
        
            document.body.removeChild(elgenerateqr);
            return base64;
        }
```

### Generate QR Code Compress

```jsx
function generatorQrCompress(el) {
  let elgenerateqr = document.createElement("div");
  elgenerateqr.id = "elgenerateqr";

  // Generate QRCode
  let objqrcode = new QRCode(elgenerateqr, el);

  // Ambil hasil QRCode dalam bentuk canvas dan dapatkan base64 dari canvas
  let canvas = elgenerateqr.querySelector("canvas");
  let originalBase64 = canvas.toDataURL(); // Asli base64 PNG

  // Kompresi base64 menggunakan WebP dengan kualitas 0.8 (80%)
  let compressedBase64 = compressBase64(canvas);

  return compressedBase64;
}

// Fungsi untuk mengompresi base64
function compressBase64(canvas) {
  // Gunakan WebP untuk hasil lebih kecil dengan transparansi yang tetap terjaga
  return canvas.toDataURL("image/webp", 0.8); // Kompresi dengan format WebP, kualitas 80%
}
```

### Clean Array

```jsx
function cleanArray(dataList) {
    return dataList.filter(item => item !== null && item !== "" && item !== undefined);
}

// Contoh penggunaan
let dataList = [null, "", undefined, { id: 1, name: "John" }, { id: 2, name: "" }, null];

console.log(cleanArray(dataList));
```

### Date Parse

```jsx
function dateParse(date) {
    const monthNames = ["Januari", "Februari", "Maret", "April", "Mei", "Juni",
        "Juli", "Agustus", "September", "Oktober", "November", "Desember"];
    let dateInput = date;
    const yyyy = dateInput.getFullYear();
    let mm = dateInput.getMonth() + 1; // Months start at 0!
    let dd = dateInput.getDate();
    let month = monthNames[mm - 1];

    if (dd < 10) dd = '0' + dd;
    if (mm < 10) mm = '0' + mm;

    // dateInput = `${yyyy}-${mm}-${dd}`;
    let dateDisplay = `${dd} ${month} ${yyyy}`;
    // return {dateInput, dateDisplay}
    return dateDisplay;
}
```

### Date Parse Number

```jsx
function dateParseNumber(date) {
  let dateInput = date;
  const yyyy = dateInput.getFullYear();
  let mm = dateInput.getMonth() + 1; // Months start at 0!
  let dd = dateInput.getDate();

  if (dd < 10) dd = "0" + dd;
  if (mm < 10) mm = "0" + mm;

  // dateInput = `${yyyy}-${mm}-${dd}`;
  let dateDisplay = `${dd}-${mm}-${yyyy}`;
  // return {dateInput, dateDisplay}
  return dateDisplay;
}
```

### Date Time Parse

```jsx
function dateTimeParse(dateString) {
    // Mengubah string menjadi objek Date
    let dateInput = new Date(dateString);

    // Mendapatkan bagian tanggal
    const yyyy = dateInput.getFullYear();
    let mm = dateInput.getMonth() + 1; // Bulan dimulai dari 0, jadi tambahkan 1
    let dd = dateInput.getDate();

    // Daftar nama bulan
    const monthNames = [
        'Januari', 'Februari', 'Maret', 'April', 'Mei', 'Juni',
        'Juli', 'Agustus', 'September', 'Oktober', 'November', 'Desember'
    ];

    // Menambahkan leading zero jika diperlukan
    if (dd < 10) dd = '0' + dd;
    if (mm < 10) mm = '0' + mm; // Menambahkan leading zero untuk bulan jika kurang dari 10

    // Format tanggal biasa (yyyy-mm-dd)
    let dateDisplay = `${yyyy}-${mm}-${dd}`;

    // Format tanggal dengan nama bulan (dd NamaBulan yyyy)
    let dateWithMonthName = `${dd} ${monthNames[mm - 1]} ${yyyy}`; // Indeks bulan di array dimulai dari 0

    // Mendapatkan bagian waktu
    let hours = dateInput.getHours();
    let minutes = dateInput.getMinutes();

    // Menambahkan leading zero jika diperlukan untuk waktu
    if (hours < 10) hours = '0' + hours;
    if (minutes < 10) minutes = '0' + minutes;

    // Format waktu dalam format 24 jam (hh:mm)
    let timeDisplay = `${hours}:${minutes}`;

    // Mengembalikan objek dengan tanggal, waktu, dan tanggal dengan nama bulan
    return { date: dateDisplay, time: timeDisplay, dateWithMonthName: dateWithMonthName };
}

// Penggunaan
let result = dateTimeParse('2020-01-08 10:28:09');

console.log(result.date);              // Output: "2020-01-08"
console.log(result.time);              // Output: "10:28"
console.log(result.dateWithMonthName); // Output: "08 Januari 2020"

```

### Parse To String

```jsx
function parseToString(data, showAsZero = false) {
    if (data === null) {
        return showAsZero ? "0" : "";
    }
    if (data === undefined) {
        return showAsZero ? "0" : "";
    }
    if (typeof data === "object") {
        try {
            return JSON.stringify(data);
        } catch (error) {
            return "[Object cannot be stringified]";
        }
    }
    if (typeof data === "symbol") {
        return data.toString();
    }

    if (typeof data === "string") {
        if (!data && showAsZero) return "0";
    }

    return String(data);
}
```

### Parse To Number

```jsx
function parseToNumber(data) {
    if (data === null || data === undefined) {
        return 0; // null dan undefined tidak dapat dikonversi ke angka
    }
    if (typeof data === "boolean") {
        return data ? 1 : 0; // true menjadi 1, false menjadi 0
    }
    if (typeof data === "symbol" || typeof data === "function") {
        return 0; // Symbol dan fungsi tidak dapat dikonversi ke angka
    }
    if (typeof data === "object") {
        try {
            const value = JSON.stringify(data);
            return isNaN(Number(value)) ? 0 : Number(value); // Jika objek memiliki representasi numerik
        } catch (error) {
            return 0;
        }
    }
    // Untuk string dan tipe lainnya
    const num = Number(data);
    return isNaN(num) ? 0 : num;
}
```

### PHP For

```php
<?php for ($i = 0; $i < 4; $i++): ?>
    <td><?= $params->data_pengkajian[$i]->tanggal_indo ?></td>
<?php endfor; ?>
```

### PHP Diagnosa List

```php
<?php if (!empty($params->diagnosis_pra_operasi_list)) : ?>
<tr>
    <td>
        <ul style="list-style: none;">
            <?php for ($i = 0; $i < count($params->diagnosis_pra_operasi_list); $i++): ?>
                <li><?= ($i+1).'. '.$params->diagnosis_pra_operasi_list[$i]->icd_x.' - '.$params->diagnosis_pra_operasi_list[$i]->nama_sebab_sakit ?> <?= $params->diagnosis_pra_operasi_list[$i]->nama_sebab_sakit === 'Belum diketahui' ? ' - '.$params->diagnosis_pra_operasi_list[$i]->deskripsi : '' ?></li>
            <?php endfor; ?>
        </ul>
    </td>
</tr>
<?php endif; ?>
```

### PHP DPJP

```php
<?php 
     $dpjp = '';
     foreach ($layanan as $key => $value) {
         $dpjp = $value->dokter;
     }
?>
```

### Vue Component

```jsx
Vue.component('cus-checkbox', {
    props: {
        value: Boolean,
        idcheck: String,
        label: String
    },
    mounted() {
        console.log("Received idData:", this.idcheck);
    },
    template: `
    <div class="input-group" style="display: flex; flex-wrap: nowrap; align-items: stretch;">
        <div class="input-group-prepend">
            <div class="input-group-text">
                <input :id="idcheck" type="checkbox" v-model="localValue">
            </div>
        </div>
        <label :for="idcheck" class="form-check-label"
            style="flex-grow: 1; padding: .375rem .75rem; border: 1px solid #ced4da; display: flex; align-items: center; cursor: pointer;">
            {{ label }}
        </label>
    </div>
    `,
    computed: {
        localValue: {
            get() {
                return this.value;
            },
            set(value) {
                this.$emit('input', value);
            }
        }
    }
});
```

```jsx
<cus-checkbox v-model="penatalaksanaan.persiapan_alat" idcheck="penatalaksanaan_persiapan_alat" label="Persiapan alat, obet, petugas"> </cus-checkbox>
```

### Ruang Tulis

```php
<?= $layanan[(count($layanan) - 1)]->bangsal . ' - Ruang ' . $layanan[(count($layanan) - 1)]->no_ruang . ' - Kelas ' . $layanan[(count($layanan) - 1)]->nama_kelas ?>
```

### Fetch

```jsx
async function getDokterData(query, page = 1) {
  // Bangun URL dengan parameter yang dinamis
  const url = new URL("http://11.11.17.4:81/api/emr/autocomplete");
  url.searchParams.append("source_name", "dokter");
  url.searchParams.append("page", page);
  url.searchParams.append("q", query);
  url.searchParams.append("status", "");
  url.searchParams.append("spesialisasi", "");

  console.log(url);

  try {
    const response = await fetch(url);

    if (!response.ok) {
      throw new Error(`HTTP error! status: ${response.status}`);
    }

    const data = await response.json();
    console.log("Data yang diterima:", data);
    return data;
  } catch (error) {
    console.error("Terjadi kesalahan saat melakukan request:", error);
    throw error; // Re-throw the error to be handled by the caller
  }
}

/////
try {
    const hasilPencarian = await getDokterData("Akhmadnaashir, A.Md, Kep");
    console.log('Hasil untuk', ':', hasilPencarian);
    // Lakukan sesuatu dengan hasilPencarian, misalnya perbarui UI
} catch (error) {
    // Tampilkan pesan error ke pengguna
    console.error('Gagal mendapatkan data dokter.', error);
}
```

---

```html
<div class="col-md-12 mt-2">
    <label class="col-md-12 col-form-label"><b>&emsp;e. Riwayat Pembedahan</b></label>
    <div class="col-md-2 d-flex">
        <label class="col-form-label col-md-2">&nbsp;</label>
        <input class="form-input" type="checkbox" id="pembedahan_tdk" v-model="kesehatan.pembedahan.status" true-value="Tidak" false-value="" @change="(kesehatan.pembedahan.waktu = '', kesehatan.pembedahan.tempat = '', kesehatan.pembedahan.jenis_op = '')">
        <label class="col-form-label ml-2" for="pembedahan_tdk">Tidak</label>
    </div>
    <div class="col-md-10 d-flex">
        <input class="form-input" type="checkbox" id="pembedahan_wkt" v-model="kesehatan.pembedahan.status" true-value="Ya" false-value="">
        <label class="col-form-label mx-2" for="pembedahan_wkt">Ya,&nbsp;waktu</label>
        <input type="text" class="form-control" id="pembedahan_wkt" v-model="kesehatan.pembedahan.waktu" :disabled='kesehatan.pembedahan.status != "Ya"'>
        <label class="col-form-label mx-2" for="pembedahan_tempat">Tempat</label>
        <input type="text" class="form-control" id="pembedahan_tempat" v-model="kesehatan.pembedahan.tempat" :disabled='kesehatan.pembedahan.status != "Ya"'>
        <label class="col-form-label mx-2" for="pembedahan_diag">Keluhan/Diagnosa</label>
        <input type="text" class="form-control" id="pembedahan_diag" v-model="kesehatan.pembedahan.jenis_op" :disabled='kesehatan.pembedahan.status != "Ya"'>
    </div>
</div>
```

```html
<div class="col-md-12 mt-3">
    <label for="bahasa" class="col-md-2 col-form-label">Cara bayar</label>
    <div class="col-md-1 d-flex">
        <input class="form-input" type="checkbox" id="bayar_umum" v-model="cara_bayar.pilihan" true-value="Umum" false-value="" @change='cara_bayar.lain_isi = ""'>
        <label class="col-form-label ml-2" for="bayar_umum">Umum</label>
    </div>
    <div class="col-md-1 d-flex">
        <input class="form-input" type="checkbox" id="bayar_bpjs" v-model="cara_bayar.pilihan" true-value="BPJS" false-value="" @change='cara_bayar.lain_isi = ""'>
        <label class="col-form-label ml-2" for="bayar_bpjs">BPJS</label>
    </div>
    <div class="col-md-1 d-flex">
        <input class="form-input" type="checkbox" id="bayar_yakes" v-model="cara_bayar.pilihan" true-value="Yakes" false-value="" @change='cara_bayar.lain_isi = ""'>
        <label class="col-form-label ml-2" for="bayar_yakes">Yakes</label>
    </div>
    <div class="col-md-1 d-flex">
        <input class="form-input" type="checkbox" id="bayar_yppcbl" v-model="cara_bayar.pilihan" true-value="YPPCBL" false-value="" @change='cara_bayar.lain_isi = ""'>
        <label class="col-form-label ml-2" for="bayar_yppcbl">YPPCBL</label>
    </div>
    <div class="col-md-6 d-flex">
        <input class="form_input" type="checkbox" id="bayar_lain" v-model="cara_bayar.pilihan" true-value="Lainnya" false-value="" @change='cara_bayar.lain_isi = ""'>
        <label class="col-form-label mx-2" for="bayar_lain">Lainnya</label>
        <input type="text" class="form-control" id="bayar_lain_isi" v-model="cara_bayar.lain_isi" :disabled='cara_bayar.pilihan != "Lainnya"'>
    </div>
</div>
```

```html
<div class="col-md-12 mt-2">
    <label class="col-md-2 col-form-label">&emsp;Suara</label>
    <div class="col-md-1 d-flex">
        <input class="form-input" type="checkbox" id="suara_vesikuler" v-model="pernafasan.suara" true-value="Vesikuler" false-value="">
        <label class="col-form-label ml-2" for="suara_vesikuler">Vesikuler</label>
    </div>
    <div class="col-md-1 d-flex">
        <input class="form-input" type="checkbox" id="suara_stridor" v-model="pernafasan.suara" true-value="Stridor" false-value="">
        <label class="col-form-label ml-2" for="suara_stridor">Stridor</label>
    </div>
    <div class="col-md-1 d-flex">
        <input class="form-input" type="checkbox" id="suara_ronchi" v-model="pernafasan.suara" true-value="Ronchi" false-value="">
        <label class="col-form-label ml-2" for="suara_ronchi">Ronchi</label>
    </div>
    <div class="col-md-1 d-flex">
        <input class="form-input" type="checkbox" id="suara_wheezing" v-model="pernafasan.suara" true-value="Wheezing" false-value="">
        <label class="col-form-label ml-2" for="suara_wheezing">Wheezing</label>
    </div>
    <div class="col-md-1 d-flex">
        <input class="form-input" type="checkbox" id="suara_grunting" v-model="pernafasan.suara" true-value="Grunting" false-value="">
        <label class="col-form-label ml-2" for="suara_grunting">Grunting</label>
    </div>
</div>
```

```html
<p v-html="objek.total = objek.value1 + objek.value2"></p>
```

[formatDataToString](Custom%20Functions%20And%20HTML/formatDataToString%20804ad865ccce8331a0c081228b9fe694.md)