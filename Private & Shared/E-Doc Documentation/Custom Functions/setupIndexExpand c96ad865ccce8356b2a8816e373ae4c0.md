# setupIndexExpand

Owner: fuadnur12
Tags: bridging list, setup, setup index expand

Fungsi ini dirancang untuk menginisialisasi dan memperbarui struktur data yang digunakan untuk mengelola status ekspansi (buka/tutup) dan pilihan dari item-item dalam antarmuka pengguna, khususnya yang terkait dengan tautan eksternal. Fungsi ini memastikan bahwa setiap item memiliki status `expand` dan `selected` yang telah ditentukan, mencegah kesalahan saat mencoba mengakses properti yang tidak ada.

### Fungsi

```jsx
function setupIndexExpand(data, indexExpand, external_link_name, with_layanan = 'layanan') {
    const checkAll = `${indexExpand}_check_all`;
    if (typeof data[checkAll] === "undefined") data[checkAll] = false;
    if (typeof data[indexExpand] === "undefined") data[indexExpand] = [];

    let indexExpandTmp = data.external_link[external_link_name].map((v, i) => {
        if (with_layanan) {
            return v[with_layanan].map((x, j) => ({ expand: false, selected: false }));
        } 
        else{
            return [{ expand: false, selected: false }];
        }
    });

    for (let i = 0; i < indexExpandTmp.length; i++) {
        if (data[indexExpand][i] === undefined || data[indexExpand][i].length === 0) {
            data[indexExpand][i] = indexExpandTmp[i];
        } else {
            for (let j = 0; j < indexExpandTmp[i].length; j++) {
                if (data[indexExpand][i][j] === undefined) {
                    data[indexExpand][i][j] = indexExpandTmp[i][j];
                }
            }
        }
    }
}
```

### **Parameter**

- `data`: (Objek) Objek data utama yang akan dimanipulasi. Objek ini diharapkan memiliki properti `external_link`.
- `indexExpand`: (String) Nama properti yang akan digunakan dalam objek `data` untuk menyimpan status `expand` dan `selected`. Contohnya: `'link_expand'`.
- `external_link_name`: (String) Nama properti dalam `data.external_link` yang berisi data tautan eksternal.
- `with_layanan`: (String, opsional) Nilai default-nya adalah `'layanan’`. Jika `‘<nama objek>’`, fungsi akan menginisialisasi status untuk setiap objek yang ada dalam tautan eksternal. Jika `false`, status hanya diinisialisasi untuk setiap tautan eksternal itu sendiri, bukan untuk setiap `‘<nama objek>'` di dalamnya.

### Contoh Penggunaan

```jsx
// Asumsikan objek data berikut
const appData = {
    external_link: {
        'jenis_link': [
            {
                nama: "Google",
                layanan: [
                    { nama: "Search" },
                    { nama: "Maps" }
                ]
            },
            {
                nama: "Yahoo",
                layanan: [
                    { nama: "Mail" }
                ]
            }
        ]
    }
};

// Panggil fungsi untuk menginisialisasi status ekspansi
// untuk setiap 'layanan'
setupIndexExpand(appData, 'link_expand', 'jenis_link');

/*
Setelah eksekusi, objek appData akan terlihat seperti ini:

{
    external_link: { ... },
    link_expand_check_all: false,
    link_expand: [
        [
            { expand: false, selected: false },
            { expand: false, selected: false }
        ],
        [
            { expand: false, selected: false }
        ]
    ]
}
*/
```

### Update Issue

- menambahkan parameter `with_data` untuk diagnosa keperawatan |  October 21, 2025
- mengubah parameter `with_data`, disatukan dalam satu parameter yaitu `with_layanan`  | November 21, 2025