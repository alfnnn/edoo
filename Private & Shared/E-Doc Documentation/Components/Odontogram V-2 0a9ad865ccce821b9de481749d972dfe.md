# Odontogram V-2

Owner: fuadnur12
Tags: fix format, odontogram terbaru

## Preview

![image.png](Odontogram%20V-2/image.png)

---

Referensi Dokumen : **RS53_REV4.20 ~ ASESMEN AWAL MEDIS GIGI DAN MULUT RAWAT JALAN** (local/soelastri)

### Data Sample

`{`

`“sample” : {`

```json
"temp_keterangan_odontogram": [],
        "legacy_keterangan": [],
        "odontogram_json_state":"",
        "odontogram_keterangan_list":[],
        "odontogram_keterangan_freetext":"",
        "isRestoringOdontogram":false,
```

`},`

`“default” : {`

```json
"temp_keterangan_odontogram": [],
        "legacy_keterangan": [],
        "odontogram_json_state":"",
        "odontogram_keterangan_list":[],
        "odontogram_keterangan_freetext":"",
        "isRestoringOdontogram":false,
```

`}`

`}`

## HTML File

### script

`<script type="text/javascript">`

`function init_doc(doc_id, data, operation){`

…

`var app = new Vue({`

`…`

`mounted: function () {` 

`this.init();` 

```jsx
// Handler khusus untuk Odontogram
                window.addEventListener('storage', this.handleStorageChange);

                const iframe = document.getElementById('odontogram_frame');
            
                iframe.onload = () => {
                    if (operation === "edit" && this.odontogram_json_state) {
                        this.restoreOdontogramGeometry(this.odontogram_json_state);
                    }
                };
            
                //  bootstrap odontogram sekali saja
                this.bootstrapOdontogram();
```

} `methods : {`

`saveDoc: function () {` 

```jsx
const odontoResult = this.getOdontogramData();
                
                        if (odontoResult) {
                            data.odontogram_json_state = odontoResult.json; 
                            data.odontogram_stroke = odontoResult.image; 
                        }
                        
                        // hapus local storage odonto setiap save
                        localStorage.removeItem('odontogramData');
```

`}`

```jsx
// start method odontogram
                bootstrapOdontogram() {
                    if (operation === "edit") {
                        this.loadOdontogramForEdit();
                    } else {
                        this.readDataFromStorage();
                        this.buildOdontogramFreetext();
                    }
                },
                restoreOdontogramGeometry(jsonState) {
                    try {
                        const iframe = document.getElementById('odontogram_frame');
                        const iframeWindow = iframe.contentWindow;
                        const savedGeometry = JSON.parse(jsonState);
                
                        if (iframeWindow && iframeWindow.$) {
                            this.isRestoringOdontogram = true;
                
                            setTimeout(() => {
                                iframeWindow.$("#odontogram")
                                    .odontogram('setGeometry', savedGeometry);
                
                                setTimeout(() => {
                                    this.isRestoringOdontogram = false;
                                    console.log("[Odontogram] Restore mode selesai");
                                }, 700);
                
                            }, 500);
                        }
                    } catch (e) {
                        console.error("Gagal restore data odontogram", e);
                    }
                },
                readDataFromStorage() {
                    const ls = localStorage.getItem('odontogramData');
                    if (ls) {
                        this.odontogram_keterangan_list = JSON.parse(ls);
                    }
                },
                handleStorageChange(event) {
                    if (event.key !== 'odontogramData') return;
                
                    if (this.isRestoringOdontogram) {
                        console.log("[Odontogram] Ignore storage event (restoring mode)");
                        return;
                    }
                
                    if (!event.newValue) {
                        this.odontogram_keterangan_list = [];
                        this.odontogram_keterangan_freetext = "";
                        return;
                    }
                
                    const parsed = JSON.parse(event.newValue);
                    const dataBaru = Array.isArray(parsed) ? parsed : [];
                
                    // LANGSUNG TIMPA datanya dengan kiriman terbaru dari Iframe
                    this.mergeOdontogramData(dataBaru);
                },
                loadOdontogramForEdit() {
                    let sumberData = [];
                
                    if (Array.isArray(this.odontogram_keterangan_list) && this.odontogram_keterangan_list.length > 0) {
                        sumberData = this.odontogram_keterangan_list;
                    } else {
                        const ls = localStorage.getItem("odontogramData");
                        if (ls) sumberData = JSON.parse(ls);
                    }
                
                    if (sumberData.length) {
                        // KUNCI data lama agar tidak tersentuh/berubah oleh generate ulang iframe
                        this.legacy_keterangan = [...sumberData]; 
                        this.odontogram_keterangan_list = [...sumberData];
                
                        this.buildOdontogramFreetext();
                        this.syncOdontogramStorage();
                    }
                },
                mergeOdontogramData(dataBaruDariIframe) {
                    // Karena Iframe sudah kita perbaiki, data yang dikirim Iframe 
                    // sudah sangat akurat. Kita cukup menjadikannya sumber utama.
                    
                    // Hapus duplikat teks persis sama (jika ada)
                    const bersihkanDuplikat = dataBaruDariIframe.filter((item, i, arr) => item && arr.indexOf(item) === i);
                
                    // Timpa data list di Vue dengan data segar dari Iframe
                    this.odontogram_keterangan_list = bersihkanDuplikat;
                
                    // Update Textarea
                    this.buildOdontogramFreetext();
                    
                    // Simpan kembali ke storage sebagai backup
                    this.syncOdontogramStorage();
                },
                buildOdontogramFreetext() {
                    if (!Array.isArray(this.odontogram_keterangan_list)) {
                        this.odontogram_keterangan_freetext = "";
                        return;
                    }
                
                    // Otomatis bikin format 1. 2. 3. di Textarea
                    this.odontogram_keterangan_freetext = this.odontogram_keterangan_list
                            .filter(Boolean)
                            .map((item, i) => `${i + 1}. ${item}`)
                            .join("\n");
                },
                syncOdontogramStorage() {
                    try {
                        if (!Array.isArray(this.odontogram_keterangan_list)) return;
                
                        localStorage.setItem(
                            "odontogramData",
                            JSON.stringify(this.odontogram_keterangan_list)
                        );
                
                        console.info("[Odontogram] Storage synced");
                    } catch (err) {
                        console.error("[Odontogram] Gagal sync storage:", err);
                    }
                },
                // end method odontogram
```

`}`

`})`

`</script>`

### HTML

`<form id="formadd">`

```html
<div class="col-md-12">
                    <div class="mb-3">
                        <!-- <iframe id="odontogram_frame" style="height:1000px; width:100%; border: 1px solid gray;  "
                        src="page/odontogram_v2.html"></iframe> -->
                        <iframe id="odontogram_frame" style="height:1000px; width:100%; border: 1px solid gray;  "
                            src="/page/odontogram_v2"></iframe>
                    </div>
                </div>
                <div class="col-md-12">
                    <div class="mb-3">
                        <label for="odontogram_keterangan_freetext" class="form-check-label">
                            <b>Keterangan : </b>
                        </label>
                        <textarea name="odontogram_keterangan_freetext" id="odontogram_keterangan_freetext" class="form-control"
                            rows="10" v-model="odontogram_keterangan_freetext"></textarea>
                    </div>
                </div>
```

`</form>`

### PHP

```html
<table class="table-border-no-top-bottom" >
        <tr>
            <td style="padding:10px"  >
                <img 
                    src="<?= $base_url; ?>/images/keterangan_odontogram_1.png"
                    style="width:100%; height:auto; object-fit:contain;"
                >
                <img 
                    src="<?= $base_url; ?>/images/keterangan_odontogram_3.png"
                    style="width:100%; height:auto; object-fit:contain;"
                >
                <img 
                    src="<?= $base_url; ?>/images/keterangan_odontogram_2.png"
                    style="width:100%; height:auto; object-fit:contain;"
                >
                <hr />
                <?php if (!empty($params->odontogram_stroke)) : ?>
                    <img 
                        src="<?= $params->odontogram_stroke ?? "" ?>" 
                        style="width:100%; height:auto; object-fit:contain; padding-left:10px"
                    >
                <?php endif; ?>
                <div style="padding:4px;">
                    <b>Keterangan :</b><br>
                    <p><?= nl2br(htmlspecialchars($params->odontogram_keterangan_freetext ?? '')) ?></p>
                </div>
            </td>
        </tr>
    </table>
```

## Update Issue

- Menambahkan contoh manggil hasil odontogram di php | March 3, 2026
- Update method, update functional fitur, dan menambahkan keterangan | March 2, 2026