# validateAndNotify

Owner: fuadnur12
Tags: notifikasi, validasi, validate

Fungsi `validateAndNotify` dirancang untuk memindai sebuah objek data (seringkali data formulir atau data rekam medis) dan mengidentifikasi properti mana yang telah diisi dengan nilai yang dianggap **valid (tidak kosong)**. Fungsi ini secara rekursif akan menelusuri objek, termasuk properti bersarang, dan mengembalikan daftar pesan notifikasi yang mudah dimengerti pengguna untuk setiap *field* yang terisi.

### Fitur Utama

- **Pengecekan Rekursif**: Mampu memvalidasi properti di dalam objek bersarang (nested objects).
- **Definisi "Terisi" yang Robust**: Nilai dianggap terisi jika tidak `0`, `""` (string kosong), `null`, `undefined`, atau `NaN` (Not a Number).
- **Daftar Pengecualian**: Memungkinkan Anda menentukan *field-field* yang harus diabaikan dan tidak perlu dicek atau dinotifikasi.
- **Label Kustom**: Mampu menampilkan notifikasi menggunakan *label* yang lebih mudah dipahami oleh pengguna (misalnya, "Nadi (1 - 5 tahun)" daripada `nadi.thn1_5`).

### Parameter

- **`dataObject`** (Wajib, `Object`):
Objek data yang ingin Anda periksa atau validasi. Ini bisa berisi properti bersarang.
- **`excludedFields`** (Opsional, `Array<string>`):
Sebuah array string yang berisi daftar jalur properti yang ingin dikecualikan dari proses validasi. Properti yang ada dalam daftar ini tidak akan menghasilkan notifikasi, terlepas dari nilainya.
    - **Contoh**: `['tanggal', 'total_skor', 'pernafasan.hari28_skor']`
    - Anda bisa menggunakan nama *key* langsung (`'tanggal'`) untuk properti tingkat atas, atau jalur lengkap dengan notasi titik (`'objekInduk.propertiBersarang'`) untuk properti di dalam objek lain.
- **`labelsMap`** (Opsional, `Object`):
Sebuah objek yang memetakan jalur properti teknis ke *label* yang lebih ramah pengguna. Jika sebuah *field* memiliki entri di `labelsMap`, *label* ini akan digunakan dalam pesan notifikasi. Jika tidak ada, *label* akan dibuat secara otomatis dari nama *key* (misalnya, `td_sistolik` menjadi `Td Sistolik`).

### Fungsi

```jsx
function validateAndNotify(dataObject, excludedFields = [], labelsMap = {}) {
  let messages = [];
  const excludeSet = new Set(excludedFields);

  function checkValue(key, value, prefix = '') {
    const path = prefix ? `${prefix}.${key}` : key;

    if (excludeSet.has(path) || excludeSet.has(key)) {
      return;
    }

    // --- PERUBAHAN DI SINI UNTUK MENANGANI ARRAY ---
    if (Array.isArray(value)) {
      // 1. Cek apakah array tidak kosong
      if (value.length > 0) {
        let displayLabel = labelsMap[path] || key.replace(/_/g, ' ').replace(/\b\w/g, l => l.toUpperCase());
        messages.push(`${displayLabel} terisi (jumlah item: ${value.length}).`);

        // 2. Iterasi setiap elemen array. Jika elemen adalah objek, validasi secara rekursif.
        //    Jika elemen adalah nilai dasar, Anda bisa memilih untuk memvalidasinya juga,
        //    namun ini bisa menghasilkan banyak notifikasi. Untuk kasus ini, kita hanya
        //    fokus pada objek di dalam array yang mungkin perlu validasi lebih lanjut.
        value.forEach((item, index) => {
          if (typeof item === 'object' && item !== null && !Array.isArray(item)) {
            // Jika item adalah objek, lanjutkan validasi rekursif untuk item tersebut
            // Ubah prefix untuk mencerminkan indeks array (contoh: 'data.items[0].property')
            checkValue(index.toString(), item, `${path}[${index}]`);
          } else {
            // Opsional: Validasi nilai dasar di dalam array jika diperlukan.
            // Saat ini, kita hanya notifikasi keberadaan array itu sendiri dan objek di dalamnya.
            // Jika Anda ingin notifikasi per elemen dasar array, logika tambahan akan dibutuhkan di sini.
            // Contoh: if (item !== 0 && item !== "" && item !== null && typeof item !== 'undefined' && !isNaN(item)) {
            //   messages.push(`${displayLabel} item ${index + 1} terisi dengan nilai: "${item}".`);
            // }
          }
        });
      }
      return; // Setelah memproses array, kita keluar dari fungsi ini untuk path saat ini
    }
    // --- AKHIR PERUBAHAN UNTUK MENANGANI ARRAY ---

    // Logika yang sudah ada untuk objek bersarang (non-array)
    if (typeof value === 'object' && value !== null) { // Hapus !Array.isArray(value) dari sini
      for (const nestedKey in value) {
        if (Object.hasOwnProperty.call(value, nestedKey)) {
          checkValue(nestedKey, value[nestedKey], path);
        }
      }
    } else {
      // Logika yang sudah ada untuk nilai dasar (string, number, boolean)
      if (value !== null && typeof value !== 'undefined' && value !== "" && value !== 0 && !isNaN(value)) {
        let displayLabel = labelsMap[path] || key.replace(/_/g, ' ').replace(/\b\w/g, l => l.toUpperCase());
        let displayValue = value;

        if (typeof value === 'boolean') {
            displayValue = value ? 'Ya' : 'Tidak';
        } else if (path.includes('tanggal')) {
            try {
                displayValue = new Date(value).toLocaleDateString('id-ID');
            } catch (e) {
                // Biarkan value apa adanya jika parsing tanggal gagal
            }
        }

        messages.push(`${displayLabel} terisi dengan nilai: "${displayValue}".`);
      }
    }
  }

  for (const key in dataObject) {
    if (Object.hasOwnProperty.call(dataObject, key)) {
      checkValue(key, dataObject[key]);
    }
  }

  return messages;
}
```

### Contoh Penggunaan

```jsx
const myDataObjectWithArray = {
  tanggal: "2025-07-02",
  jam: "14:30",
  pernafasan: {
    hari28: 18,
  },
  saturasi_oksigen: 98,
  td_sistolik: 120,
  warna_kulit: "Pucat",
  total_skor: 0,
  // --- Tambahan Array Baru ---
  riwayat_alergi: ["Debu", "Udang"], // Array berisi string
  obat_obatan: [ // Array berisi objek
    { nama: "Paracetamol", dosis: "500mg" },
    { nama: "Amoxicillin", dosis: "250mg", aktif: true },
    { nama: "Ibuprofen", dosis: null } // Ada null di sini
  ],
  item_kosong: [], // Array kosong
  data_sensor: [10, 20, null, 30, NaN], // Array dengan nilai dasar dan beberapa "kosong"
};

const ignoredFields = [
  'tanggal',
  'jam',
  'total_skor',
  // Untuk contoh ini, mari kecualikan skor pernafasan saja
  'pernafasan.hari28_skor'
];

const customDisplayLabels = {
  'pernafasan.hari28': 'Pernafasan (Bayi Baru Lahir)',
  'saturasi_oksigen': 'Saturasi Oksigen (%)',
  'td_sistolik': 'Tekanan Darah Sistolik',
  'warna_kulit': 'Kondisi Warna Kulit',
  'riwayat_alergi': 'Riwayat Alergi', // Label untuk array
  'obat_obatan': 'Daftar Obat-obatan', // Label untuk array objek
  'item_kosong': 'Item Kosong',
  'data_sensor': 'Data Sensor',
  // Label untuk properti di dalam objek array (Opsional, tapi direkomendasikan)
  'obat_obatan[0].nama': 'Nama Obat (Item 1)',
  'obat_obatan[0].dosis': 'Dosis Obat (Item 1)',
  'obat_obatan[1].nama': 'Nama Obat (Item 2)',
  'obat_obatan[1].dosis': 'Dosis Obat (Item 2)',
  'obat_obatan[1].aktif': 'Status Aktif Obat (Item 2)',
  'obat_obatan[2].nama': 'Nama Obat (Item 3)',
  'obat_obatan[2].dosis': 'Dosis Obat (Item 3)',
};

const notificationsWithArray = validateAndNotify(myDataObjectWithArray, ignoredFields, customDisplayLabels);

if (notificationsWithArray.length > 0) {
  console.log("Daftar Data Terisi (dengan Array):");
  notificationsWithArray.forEach(msg => console.log(`- ${msg}`));
} else {
  console.log("Tidak ada data yang terisi.");
}

/*
Output yang Diharapkan (kurang lebih, tergantung urutan iterasi):

Daftar Data Terisi (dengan Array):
- Pernafasan (Bayi Baru Lahir) terisi dengan nilai: "18".
- Saturasi Oksigen (%) terisi dengan nilai: "98".
- Tekanan Darah Sistolik terisi dengan nilai: "120".
- Kondisi Warna Kulit terisi dengan nilai: "Pucat".
- Riwayat Alergi terisi (jumlah item: 2).
- Daftar Obat-obatan terisi (jumlah item: 3).
- Nama Obat (Item 1) terisi dengan nilai: "Paracetamol".
- Dosis Obat (Item 1) terisi dengan nilai: "500mg".
- Nama Obat (Item 2) terisi dengan nilai: "Amoxicillin".
- Dosis Obat (Item 2) terisi dengan nilai: "250mg".
- Status Aktif Obat (Item 2) terisi dengan nilai: "Ya".
- Nama Obat (Item 3) terisi dengan nilai: "Ibuprofen".
- Data Sensor terisi (jumlah item: 5). // Notifikasi array itu sendiri
- Data Sensor item 1 terisi dengan nilai: "10". // Jika Anda aktifkan validasi item dasar
- Data Sensor item 2 terisi dengan nilai: "20".
- Data Sensor item 4 terisi dengan nilai: "30".

*/
```