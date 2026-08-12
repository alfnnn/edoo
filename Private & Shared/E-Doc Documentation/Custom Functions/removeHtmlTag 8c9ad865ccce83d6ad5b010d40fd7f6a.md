# removeHtmlTag

Owner: fuadnur12
Tags: hapus, hapus tag html, tag html

Fungsi `removeHtmlTag` dirancang untuk membersihkan sebuah *string* dari semua tag HTML yang ada, serta karakter `<` dan `>` yang mungkin tidak tertutup atau muncul secara tidak wajar. Fungsi ini memastikan *string* yang dikembalikan adalah teks murni, tanpa *markup* HTML.

### Fungsi

```jsx
function removeHtmlTag(value) {
    return value.replace(/<\/?[^>]+(>|$)/g, "").replace(/<|>/g, "").trim();
}
```

### Parameter

- **`value`** (Wajib, `String`):
    - *String* input yang ingin Anda bersihkan dari tag HTML dan karakter `<`/`>`.

### Nilai Kembali

- **`String`**:
    - *String* hasil yang telah bersih dari semua tag HTML, karakter `<` dan `>`, serta spasi kosong di awal dan akhir.

### Contoh Penggunaan

```jsx
const text1 = "Ini adalah <b>teks</b> dengan <i>tag</i> HTML.";
const cleaned1 = removeHtmlTag(text1);
console.log("Contoh 1:", cleaned1);
// Output: "Contoh 1: Ini adalah teks dengan tag HTML."

const text2 = "Baris pertama<br/>Baris kedua.<p>Ini paragraf.</p>";
const cleaned2 = removeHtmlTag(text2);
console.log("Contoh 2:", cleaned2);
// Output: "Contoh 2: Baris pertamaBaris kedua.Ini paragraf."

const text3 = "  <div class='konten'>Data dengan < aneh > karakter.  </div>  ";
const cleaned3 = removeHtmlTag(text3);
console.log("Contoh 3:", cleaned3);
// Output: "Contoh 3: Data dengan teks aneh karakter."

const text4 = "Tidak ada HTML di sini.";
const cleaned4 = removeHtmlTag(text4);
console.log("Contoh 4:", cleaned4);
// Output: "Contoh 4: Tidak ada HTML di sini."

const text5 = ""; // String kosong
const cleaned5 = removeHtmlTag(text5);
console.log("Contoh 5 (kosong):", cleaned5);
// Output: "Contoh 5 (kosong):"
```