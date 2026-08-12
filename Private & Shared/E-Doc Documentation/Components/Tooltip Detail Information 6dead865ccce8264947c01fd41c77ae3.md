# Tooltip Detail Information

Owner: fuadnur12
Tags: detail information, fix format, tooltip

## Preview

![image.png](Tooltip%20Detail%20Information/image.png)

---

## HTML File

### script

`<script type="text/javascript">`

`function init_doc(doc_id, data, operation){`

…

`var app = new Vue({`

`…`

} `methods : {`

`init: function () {` 

```jsx
// setup tooltip
this.setupTooltip();
                    

if (operation === "add") {
    init_doc_add(data);
}
if (operation === "edit") {
    init_doc_edit(data);
}
```

`}`

```jsx
setupTooltip: function () {
										// hanya perlu ini
                    $('[data-toggle="tooltip"]').tooltip();

                    // Prevent icon click from triggering label action
                    // $('#info_alergi').on('click', function (e) {
                    //     e.preventDefault();
                    //     e.stopPropagation();
                    //     return false;
                    // });
                },
```

Note : prevent icon click hanya di gunakan jika ketika klik icon tooltip malah nge-trigger input di bawah nya, bukan menampilkan detail information nya

`}`

`})`

`</script>`

### HTML

```html
<i id="info_alergi" class="fa fa-info-circle" style="color: #17a2b8; cursor: pointer;"
    data-toggle="tooltip" data-placement="top" data-trigger="hover click" 
    title="Riwayat alergi di-bridging dari data alergi pada Hasil Vital Sign terbaru. 
    Jika terdapat nilai, checkbox “Ya” otomatis tercentang dan terisi.">
</i>
```

NOTE (yang perlu di ubah) :
id (sunnah) : bisa di sesuaikan jika menggunakan/mengaktifkan  “Prevent icon click” pada setupTooltip

title (wajib) : detail informasinya

### CONTOH

```html
<div class="col-md-12">
      <div class="mb-3">
          <div
              style="display: flex; justify-content: start; gap: 6px; align-items: center; margin-bottom: 0px;">
              <label for="riwayat_penyakit_sekarang" class="form-check-label"
                  style="margin-bottom: 0;">
                  <b>2. Riwayat Penyakit Sekarang</b>
              </label>
              <i id="info_alergi" class="fa fa-info-circle" style="color: #17a2b8; cursor: pointer;"
                  data-toggle="tooltip" data-placement="top" data-trigger="hover click"
                  title="Riwayat penyakit sekarang dari bridging anamnesis pada vital sign terbaru">
              </i>
          </div>
          <input id="riwayat_penyakit_sekarang" type="text" class="form-control"
              v-model="vital_sign.anamnesis" />
      </div>
  </div>
```

## Update Issue

- Fix bug saat manggil tooltip |  March 7, 2026