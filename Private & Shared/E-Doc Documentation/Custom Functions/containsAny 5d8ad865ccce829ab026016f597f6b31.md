# containsAny

Owner: fuadnur12
Tags: apakah mengandung string, memeriksa, pencarian string

Fungsi `containsAny` dirancang untuk memeriksa apakah sebuah string utama (`sourceString`) mengandung setidaknya satu dari beberapa string yang dicari (`searchTerms`). Fungsi ini melakukan pencarian secara tidak peka huruf besar-kecil (*case-insensitive*) dan dirancang untuk efisiensi.

### Fungsi

```jsx
function containsAny(sourceString, searchTerms) {
    if (typeof sourceString !== 'string' || !Array.isArray(searchTerms)) {
        console.error('Input tidak valid. sourceString harus string dan searchTerms harus array.');
        return false;
    }

    const lowerSource = sourceString.toLowerCase();

    return searchTerms.some(term => {
        // Lakukan trim() pada setiap istilah pencarian untuk menghindari spasi tak terlihat
        const lowerTerm = term.toLowerCase().trim();
        // Gunakan includes() untuk mengecek apakah sumber mengandung istilah
        return lowerSource.includes(lowerTerm);
    });
}
```

### Parameter

- **`sourceString`** (Wajib, `String`):
    - String utama yang akan diperiksa.
- **`searchTerms`** (Wajib, `Array<String>`):
    - Sebuah array yang berisi satu atau lebih string yang akan dicari di dalam `sourceString`.

### Contoh Penggunaan

```jsx
const text = "Ini adalah contoh string yang mengandung kata-kata penting.";
const keywords1 = ["penting", "string"];
const keywords2 = ["non-existing", "not-found"];
const keywords3 = ["CONTOH", "kata-kata", "PENTING "]; // Mengandung huruf besar dan spasi

console.log(`Pencarian dengan keywords1: ${containsAny(text, keywords1)}`);
// Output: Pencarian dengan keywords1: true

console.log(`Pencarian dengan keywords2: ${containsAny(text, keywords2)}`);
// Output: Pencarian dengan keywords2: false

console.log(`Pencarian dengan keywords3: ${containsAny(text, keywords3)}`);
// Output: Pencarian dengan keywords3: true
```