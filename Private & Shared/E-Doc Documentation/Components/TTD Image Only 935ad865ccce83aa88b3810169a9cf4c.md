# TTD Image Only

Owner: fuadnur12
Tags: image, ttd, ttd image

### Dummy Stroke

```bash
http://192.168.20.10:1201/000002_682b2a74c336d.png
```

### Data Sample

`{`

`“sample” : {`

```json
"ttd_image": {
    "ttd_1_name": "Hartono",
    "ttd_1_url": "http://192.168.20.10:1201/000002_682b2a74c336d.png"
},
```

`“external_link” : {`

```json
"dokter_dpjp_data": {
    "no_register": "2212120001",
    "id_pasien": "00000006",
    "id_pendaftaran": 11,
    "id_layanan_pendaftaran": 16,
    "id_dokter_dpjp": 37,
    "nama_dokter_dpjp": "dr. Efraim Petrick",
    "id_spesialis": 2,
    "nama_spesialis": "Umum",
    "id_profesi": 1,
    "nama_profesi": "Dokter",
    "ttd_image" : "000002_682b2a74c336d.png"
},
```

`}`

`},`

`“default” : {`

```json
"ttd_image": {
    "ttd_1_name": "",
    "ttd_1_url": ""
}
```

`}`

`}`

---

### HTML File

### Script

```jsx
const IP_CONFIG_LOCAL = "http://192.168.20.10:1201/";
const IP_CONFIG_WG = "http://11.11.17.2:1201/";

function getUrlHandler(){
    return window.location.hostname === "11.11.17.4"
        ? IP_CONFIG_WG
        : IP_CONFIG_LOCAL;
}
```

```jsx
function configDokterTTD1(data) {
  return {
      element: '#dokter_ttd_auto1',
      url: '/api/emr/autocomplete?source_name=dokter',
      allowClear: true,
      query_params: {
          status: '',
          spesialisasi: ''
      },
      markup_template: function (repo) {
          return `<b>${repo.nama}</b>`;
      },
      selection_template: function (repo) {
          // tulis format string untuk label autocomplete
          if (repo.id != '') {
              // Newest code
              data.ttd_image.ttd_1_name = repo.nama || data.ttd_image.ttd_1_name;
          }

          return data.ttd_image.ttd_1_name || "";
      }
  }
}
```

`function init_doc(doc_id, data, operation){`

`var app = new Vue({`

`…`

`methods : {`

init: function () {

```jsx
autocomplete(configDokterTTD1(data));

this.setupSignature(data);
```

}

},

```jsx
setupSignature: function(data){
    $('#dokter_ttd_auto1').on('select2:select', (e) => {
        const selected = e.params.data;

        if (selected) {
            const url = selected.ttd_image ? getUrlHandler() + selected.ttd_image : '';
	          data.ttd_image.ttd_1_url = url;
        }
    });
        
    $('#dokter_ttd_auto1').on('select2:clearing', function (e) {
        data.ttd_image.ttd_1_name = "";
        data.ttd_image.ttd_1_url = "";
    });
},
handlerUrl: function(url){
		return getUrlHandler() + url.split('/').pop();
}
```

`}`

`})`

`}`

`function init_doc_add(data) {`

```jsx
const dpjp = data.external_link.dokter_dpjp_data.nama_dokter_dpjp || "";
data.ttd_image.ttd_1_name = dpjp;
setSelect2($('#dokter_ttd_auto1'), data.ttd_image.ttd_1_name, data.ttd_image.ttd_1_name);
  
// Set Tanda Tangan Dokter (jika ada)
const ttd_image = data.external_link.dokter_dpjp_data.ttd_image;
data.ttd_image.ttd_1_url = ttd_image ? getUrlHandler() + ttd_image : "";
```

`}`

`function init_doc_edit(data) {`

```jsx
setSelect2($('#dokter_ttd_auto1'), data.ttd_image.ttd_1_name, data.ttd_image.ttd_1_name);
```

`}`

### STYLE

`<style>`

```jsx
.ttd-img {
        width: 200px;
        height: 120px;
        object-fit: contain; /* atau contain tergantung kebutuhan */
        border: 1px solid #ccc; /* opsional, agar terlihat jelas */
    }
```

`</style>`

### HTML

`<form>`

```html
<img :src="handlerUrl(ttd_image.ttd_1_url)" alt="TTD Image" class="ttd-img" onerror="this.src='/images/blank.png';" />
```

```html
<select id="dokter_ttd_auto1" class="form-control" style="width: 300px;"></select>
```

`</form>`

### PDF

`<style>`

```jsx
.ttd-img {
		width: 200px;
	  height: 120px;
	  object-fit: contain; /* atau contain tergantung kebutuhan */
}
```

`</style>`

`<body>`

```html
<img src="<?= $params -> ttd_image -> ttd_1_url  ?>" alt="" class="ttd-img" onerror="this.src='/images/blank.png';">
```

```php
<?= $params -> ttd_image -> ttd_1_name  ?>
```

`</body>`

### Jasper

```xml
<field name="ttd_1_image_name" class="java.lang.String">
	<property name="net.sf.jasperreports.json.field.expression" value="ttd_image.ttd_1_name"/>
	<fieldDescription><![CDATA[ttd_image.ttd_1_name]]></fieldDescription>
</field>
<field name="ttd_1_image_url" class="java.lang.String">
	<property name="net.sf.jasperreports.json.field.expression" value="ttd_image.ttd_1_url"/>
	<fieldDescription><![CDATA[ttd_image.ttd_1_url]]></fieldDescription>
</field>
```

```xml
$F{ttd_1_image_url} != null && $F{ttd_1_image_url}.startsWith("http") ? new java.net.URL($F{ttd_1_image_url}) : new java.net.URL($P{server_address}+ "/images/blank.png" )
```