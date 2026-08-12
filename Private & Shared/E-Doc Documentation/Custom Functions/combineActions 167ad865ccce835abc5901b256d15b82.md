# combineActions

Owner: fuadnur12
Tags: gabung diagnosa freetext dan list, kombinasi tindakan, tindakan freetext, tindakan list

Fungsi `combineActions` memproses dan menggabungkan dua sumber data tindakan yang berbeda: *string* teks bebas (mungkin dengan penomoran yang sudah ada) dan array objek tindakan. Fungsi ini menstandardisasi formatnya dan mengkonsolidasikannya menjadi satu *string* bernomor urut, cocok untuk ditampilkan atau pelaporan.

### Fungsi

```jsx
function combineActions(freetextInput, serviceList) {
    const textItemsArray = freetextInput
        .split("\n")
        .map(item => item.replace(/^\d+\.\s*/, '').trim())
        .filter(item => item !== "");

    const serviceItemsArray = serviceList.map(item => {
        // Logika pemformatan KHUSUS untuk objek layanan/tindakan
        // Perhatikan penggunaan String() dan replace HTML untuk membersihkan output
        return String(item.nama_layanan || '').replace(/<\/?[^>]+(>|$)/g, '').trim();
    }).filter(item => item !== '');

    const combinedItems = [...textItemsArray, ...serviceItemsArray];

    if (combinedItems && combinedItems.length > 0) {
        return combinedItems
            .map((item, index) => `${index + 1}. ${item}`)
            .join("\n");
    } else {
        return "-";
    }
}
```

### Contoh Penggunaan

```jsx
// Contoh penggunaan fungsi tindakan/layanan
const freeTextActions = "1. 192 - Jasa Paramedis Perawatan\n2. 192 - Visite Dokter Spesialis\n";
const listServices = [
  { "icd_9_code": "", "nama_layanan": "Adiponektin - Prodia, <i>Pelayanan Laboratorium Prodia</i>, " },
  { "icd_9_code": "", "nama_layanan": "Ganti verban sedang" }
];

const combinedActionResult = combineActions(freeTextActions, listServices);
console.log("\nHasil Gabungan Tindakan/Layanan:\n", combinedActionResult);
/*
Output:
1. 192 - Jasa Paramedis Perawatan
2. 192 - Visite Dokter Spesialis
3. Adiponektin - Prodia, Pelayanan Laboratorium Prodia,
4. Ganti verban sedang
*/
```