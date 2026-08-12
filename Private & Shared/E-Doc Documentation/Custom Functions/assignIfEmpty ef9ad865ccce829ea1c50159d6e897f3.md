# assignIfEmpty

Owner: fuadnur12
Tags: bridging, isi jika kosong

Fungsi ini digunakan untuk **mengisi properti yang kosong** (undefined, null, atau string kosong) pada sebuah objek target berdasarkan jalur (path) properti yang diberikan dalam bentuk string bertitik (`"a.b.c"`). Nilai hanya akan diisi jika belum ada atau kosong, sehingga tidak akan menimpa nilai yang sudah ada.

### Fungsi

```jsx
function assignIfEmpty(target, assignments) {
  Object.entries(assignments).forEach(([path, value]) => {
    const keys = path.split(".");
    let obj = target;

    // Navigasi ke level terakhir
    for (let i = 0; i < keys.length - 1; i++) {
      if (!(keys[i] in obj)) obj[keys[i]] = {};
      obj = obj[keys[i]];
    }

    const lastKey = keys[keys.length - 1];
    const currentValue = obj[lastKey];

    // Cek apakah kosong, kalau iya set dengan nilai baru
    if (
      currentValue === undefined ||
      currentValue === null ||
      currentValue === 0 ||
      currentValue === 0.0 ||
      (typeof currentValue === "string" && currentValue.trim() === "")
    ) {
      obj[lastKey] = value;
    }
  });
}
```

### Parameter

| Nama | Tipe | Deskripsi |
| --- | --- | --- |
| `target` | `Object` | Objek utama yang akan diisi nilainya bila properti tertentu masih kosong. |
| `assignments` | `Object` | Objek berisi pasangan `path: value` yang akan diisi ke `target`. |

### Contoh Penggunaan

```jsx
const data = {
  user: {
    name: "",
    address: {
      city: null
    }
  }
};

assignIfEmpty(data, {
  "user.name": "John Doe",
  "user.address.city": "Jakarta",
  "user.address.country": "Indonesia",
  "user.phone": "08123456789"
});

console.log(data);
```

### Contoh Output

```yaml
{
  user: {
    name: "John Doe",
    address: {
      city: "Jakarta",
      country: "Indonesia"
    },
    phone: "08123456789"
  }
}
```