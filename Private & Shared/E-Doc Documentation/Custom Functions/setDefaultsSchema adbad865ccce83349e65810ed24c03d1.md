# setDefaultsSchema

Owner: fuadnur12
Tags: schema

Fungsi ini digunakan untuk **mendefinisikan schema data yang belum ada pada versi dokumen sebelumnya** (undefined). objek hanya akan diisi jika belum ada. 

### Fungsi

```jsx
function setDefaultsSchema(data, schema) {
  const FIELD_DEFAULTS = {
    boolean: false,
    number: 0.0,
    int: 0,
    string: "",
    array: []
  };

  schema.forEach(({ field, type }) => {
    const parts = field.split(".");
    let obj = data;

    // create parent objects if missing
    for (let i = 0; i < parts.length - 1; i++) {
      const key = parts[i];

      if (obj[key] === undefined) {
        obj[key] = {};
      }

      obj = obj[key];
    }

    const lastKey = parts[parts.length - 1];

    if (obj[lastKey] === undefined) {
      const defaultValue = FIELD_DEFAULTS[type];
      obj[lastKey] = Array.isArray(defaultValue)
        ? []
        : defaultValue;
    }
  });
}
```

### Parameter

| Nama | Tipe | Deskripsi |
| --- | --- | --- |
| `data` | `Object`  | Objek utama yang akan didefinisikan apabila belum ada. |
| `schema`  | `Object` | Objek berisi pasangan `field schema dan type schema` yang akan diisi ke `data`. |

### Contoh Penggunaan

```jsx
const schema = [
		{ field: 'intervensi_keperawatan.konsultasi_diet', type: 'string' },
    { field: 'konsultasi_diet', type: 'boolean' },
    { field: 'nama_wali',       type: 'string'  },
    { field: 'umur',            type: 'int'     },
    { field: 'berat_badan',     type: 'number'  },
    { field: 'data_list',       type: 'array'   },
  ];

  setDefaultsSchema(data, schema);
```

### Contoh Output

```yaml

```

## Update Issue

- Memodifikasi fungsi agar bisa nested object June 26, 2026