# Nomor Surat

Owner: fuadnur12
Tags: nomor surat

Pastikan konfigurasi sumber e-doc sudah ada:

![image.png](Nomor%20Surat/image.png)

### Configuration

`{`

`"external_link" : {`

```json
"nomor_surat" : {
    "source_type": "ws",
		"source" : "[edoc]/api/ext_link/count_doc?doc_code=<doc_code>&reset_by=year",
		"data_usage" : ["copy"]
}
```

`}`

`}`

### Data Sample

`{`

`“sample” : {`

```json
"nomor_surat": ""
```

`“external_link” : {`

```json
"nomor_surat" : {
		"no_surat": "0002"
}
```

`}`

`}`

---

### HTML File

### Script

`function init_doc(doc_id, data, operation){`

`…`

`var app = new Vue({`

`…`

`methods : {`

`…`

`}`

`})`

`}`

`function init_doc_add(data) {`

```jsx
bridgingNomorSurat(data);
```

`}`

`function init_doc_edit(data) {`

```jsx

```

`}`

```jsx
function bridgingNomorSurat(data) {    
    const nomor = data.external_link.nomor_surat.no_surat || "0000";
        
    data.nomor_surat = `${nomor}`;
}
```