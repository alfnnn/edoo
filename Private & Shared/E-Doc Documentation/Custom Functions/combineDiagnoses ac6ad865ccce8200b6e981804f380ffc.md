# combineDiagnoses

Owner: fuadnur12
Tags: diagnosa, diagnosis, gabung diagnosa freetext dan list, kombinasi diagnosa

Fungsi `combineDiagnoses` memproses dan menggabungkan dua sumber data diagnosis yang berbeda: *string* teks bebas (mungkin dengan penomoran yang sudah ada) dan array objek diagnosis. Fungsi ini menstandardisasi formatnya dan mengkonsolidasikannya menjadi satu *string* bernomor urut, cocok untuk ditampilkan atau pelaporan.

parameter `isKeperawatan` dapat diubah menjadi `true` jika fungsi ini digunakan untuk diagnosa keperawatan. Nilai default `false` jika tidak dipanggil/diubah di parameter

### Fungsi

```jsx
function combineDiagnoses(diagnosisFreetext, diagnosisList, isKeperawatan = false) {
    // === Tahap 1: Memproses nilai pertama (string) ===
    // Hapus nomor urut awal dari setiap baris, lalu trim dan filter yang kosong.
    const textDiagnosaArray = diagnosisFreetext
        .split("\n")
        .map(item => {
            // Regex untuk menghapus nomor urut dan titik di awal, diikuti spasi.
            // Contoh: "1. " atau "2. " akan dihapus.
            const cleanedItem = item.replace(/^\d+\.\s*/, '').trim();
            return cleanedItem;
        })
        .filter(item => item !== ""); // Filter baris kosong setelah pembersihan

    // === Tahap 2: Memproses nilai kedua (array objek) ===
    // Gabungkan diagnosa_kerja_list ke dalam format string yang diinginkan
    const listDiagnosaArray = diagnosisList.map(item => {
        if (isKeperawatan) {
            // khusus untuk diagnosa keperawatan
            return `${item.code} - ${item.nama}`;
        } else if (item.kode_nama) {
            // untuk diagnosa gizi 
            return `${item.kode_nama} - ${item.deskripsi_diet_diagnosa_gizi || ""}`;
        } else {
            // Asumsi item.deskripsi tidak ada di sini, jika ada bisa ditambahkan
            return `${item.icd_x} - ${item.nama_sebab_sakit}`;
        }
    });

    // === Tahap 3: Gabungkan kedua array dan berikan nomor urut baru ===
    const combinedDiagnoses = [...textDiagnosaArray, ...listDiagnosaArray];

    // Berikan nomor urut baru ke setiap item dalam array gabungan
    if (combinedDiagnoses && combinedDiagnoses.length > 0) {
        return combinedDiagnoses
            .map((item, index) => `${index + 1}. ${item}`)
            .join("\n");
    } else {
        return "-";
    }
}
```

### Contoh Penggunaan

```jsx
const freeText1 = `1. - Belum diketahui - p4a0 post sc mow
2. O63.0 - Prolonged first stage (of labour) - g4p3a0 hamil 38 minggu inpartu kala 1 fase laten
3. O00.0 - Abdominal abdominal -
`;

const listData1 = [
  {
    "icd_x": "A20.0",
    "nama_sebab_sakit": "Bubonic plague"
  },
  {
    "icd_x": "A01.0",
    "nama_sebab_sakit": "Typhoid fever"
  }
];

const combinedResult1 = combineDiagnoses(freeText1, listData1);
console.log("Combined Result 1:\n", combinedResult1);
/*
Output:
1. - Belum diketahui - p4a0 post sc mow
2. O63.0 - Prolonged first stage (of labour) - g4p3a0 hamil 38 minggu inpartu kala 1 fase laten
3. O00.0 - Abdominal abdominal -
4. A20.0 - Bubonic plague
5. A01.0 - Typhoid fever
*/

const freeText2 = "1. Hanya satu diagnosa manual";
const listData2 = [];
const combinedResult2 = combineDiagnoses(freeText2, listData2);
console.log("\nCombined Result 2:\n", combinedResult2);
/*
Output:
1. Hanya satu diagnosa manual
*/

const freeText3 = "";
const listData3 = [];
const combinedResult3 = combineDiagnoses(freeText3, listData3);
console.log("\nCombined Result 3:\n", combinedResult3);
/*
Output:
-
*/
```

### Update Issue

- menambahkan kondisi untuk diagnosa gizi di  listDiagnosaArray  |  January 27, 2026
- menambahkan parameter isKeperawatan untuk diagnosa keperawatan |  October 21, 2025