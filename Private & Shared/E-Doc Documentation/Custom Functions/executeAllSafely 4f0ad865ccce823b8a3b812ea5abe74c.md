# executeAllSafely

Owner: fuadnur12
Tags: fix format, handling error, try catch

![image.png](executeAllSafely/image.png)

Dokumen Referensi Implementasi : **Update Dokumentasi**  **v1 (local)**

## Tujuan

Function ini digunakan sebagai **error handling umum** untuk menjalankan proses seperti *bridging* atau `setupIndexExpand` secara aman menggunakan `try-catch`.

Jika terjadi error pada salah satu proses:

- Tidak akan menghentikan proses lain
- Tidak menyebabkan halaman blank putih
- Tetap memberikan log **sukses** atau **error** secara detail di console

Cocok digunakan pada:

- bridging pada `init_doc_add`
- bridging pada `init_doc_edit`
- `setupIndexExpand`
- function lain seperti `setupAuto`

### Fungsi

```jsx
function executeSafely({
    	label,                 
    	functionName,        
    	parameters = [],       
    	context = null,       
    	throwError = false   
    }) {
    	try {
    
    		// Validasi: memastikan target benar-benar sebuah function
    		if (typeof functionName !== "function") {
    			throw new Error(`Target bukan function pada label: ${label}`);
    		}
    
    		// Eksekusi function:
    		// Jika ada context → pakai apply() supaya 'this' tetap terikat
    		// Jika tidak ada context → panggil normal dengan spread parameter
    		const result = context
    			? functionName.apply(context, parameters)
    			: functionName(...parameters);
    
    		// Log jika berhasil
    		console.info(`✅[SUCCESS] ${label}`);
    
    		// Kembalikan hasil asli dari function
    		return result;
    
    	} catch (error) {
    
    		// Log error dengan grouping agar rapi di console
    		console.group(`❌ [ERROR] ${label}`);
    		console.error("Message:", error.message);
    		// console.error("Stack:", error.stack);      // Aktifkan jika perlu debug lebih detail
    		// console.error("Arguments:", parameters);   // Aktifkan jika perlu cek parameter
    		console.groupEnd();
    
    		// Jika ingin error tetap dilempar ke luar (opsional)
    		if (throwError) {
    			throw error;
    		}
    
    		// Jika terjadi error, kembalikan null agar tidak memutus alur program
    		return null;
    	}
    }
    
    function executeAllSafely(tasks = []) {
    
    	if (!Array.isArray(tasks)) {
    		console.error("executeAllSafely membutuhkan array.");
    		return;
    	}
    
    	tasks.forEach(task => {
    		executeSafely(task);
    	});
    }
```

### Parameter executeSafely

| Nama | Tipe | Wajib | Deskripsi |
| --- | --- | --- | --- |
|  `label` | `String` | ✅ | Nama proses untuk identifikasi di log console |
| `functionName` | `Function` | ✅ | Function yang akan dijalankan |
| `parameters` | `Array` | ❌ | Daftar parameter yang dikirim ke function (default: `[]`) |
| `context` | `Object` | ❌ | Nilai `this` jika function membutuhkan binding context |
| `throwError` | `Boolean`  | ❌ | Jika `true`, error akan dilempar ulang ke luar function (default: `false`) |

### Kapan Menggunakan `throwError = true`?

Gunakan hanya jika:

- Ingin error tetap ditangkap oleh handler global
- Dibutuhkan untuk debugging khusus

Secara default **tidak perlu diaktifkan** agar dokumen tetap berjalan stabil.

### Parameter executeSafely

| Nama | Tipe | Wajib | Deskripsi |
| --- | --- | --- | --- |
| `tasks` | `Array<object>` | ✅ | Daftar task yang akan dijalankan menggunakan `executeSafely` |

### Struktur Object Task

```jsx
{
  label: String,
  functionName: Function,
  parameters?: Array,
  context?: Object,
  throwError?: Boolean
}
```

### Contoh Penggunaan Pada init_doc_add

```jsx
executeAllSafely([
  {
    label: "Bridging Inpatient Information",
    functionName: bridgingInpatientInformation,
    parameters: [data]
  },
  {
    label: "Setup Auto",
    functionName: setupAuto,
    parameters: [data]
  },
  {
    label: "Bridging Dokter DPJP",
    functionName: bridgingDokterDPJP,
    parameters: [data]
  },
  {
    label: "Bridging Patient Data",
    functionName: bridgingPatientData,
    parameters: [data]
  }
]);
```

### Contoh Penggunaan Pada init_doc_edit

```jsx
executeAllSafely([
  {
    label: "Bridging Dokter DPJP",
    functionName: bridgingDokterDPJP,
    parameters: [data]
  },
  {
    label: "Bridging Patient Data",
    functionName: bridgingPatientData,
    parameters: [data, "edit"]
  }
]);
```

### Contoh Penggunaan Pada Bridging Dengan Context (`this`)

```jsx
executeAllSafely([
  {
    label: "Bridging Diagnosis Primer",
    functionName: this.bridgingListDiagnosis,
    parameters: ["Primer"],
    context: this
  },
  {
    label: "Bridging Diagnosis Masuk",
    functionName: this.bridgingListDiagnosis,
    parameters: [],
    context: this
  }
]);
```

### Contoh Penggunaan Pada SetupIndexExpand

```jsx
executeAllSafely([
  {
    label: "Index Expand Diagnosa Primer",
    functionName: setupIndexExpand,
    parameters: [data, 'index_expand_diagnosa_primer', 'diagnosa_list']
  },
  {
    label: "Index Expand Diagnosa Masuk",
    functionName: setupIndexExpand,
    parameters: [data, 'index_expand_diagnosa_masuk', 'diagnosa_list']
  }
]);
```

### Contoh Output Console

![image.png](executeAllSafely/image%201.png)