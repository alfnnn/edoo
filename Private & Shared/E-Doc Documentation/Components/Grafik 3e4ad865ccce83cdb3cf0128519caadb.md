# Grafik

Owner: fuadnur12
Tags: grafik

### PREVIEW

![image.png](Grafik/image.png)

---

### REFERENSI DOKUMEN

Local / Datuberu : **RS34_RMK46 ~ PEMERIKSAAN NEONATUS**  **v1**

### SCRIPT TAMBAHAN

NOTE : Disimpan dipaling atas

```jsx
<script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
<script src="https://cdn.jsdelivr.net/npm/chartjs-plugin-annotation"></script>
```

---

### DATA SAMPLE

`{`

`“sample” : {`

```json
"grafik_data": [],
"grafik_base64": "",
```

`},`

`“default” : {`

```json
"grafik_data": [],
"grafik_base64": "",
```

`}`

`}`

---

### SCRIPT

`function init_doc(doc_id, data, operation){`

….

….

`var app = new Vue({`

…

`methods : {`

`init: function () {`

…

> NOTE : bisa disimpan di bawah `this.setupSignature(data);`
> 

```jsx
this.$nextTick(() => {
  this.renderGrafikChart();
})
```

…

`}`

`saveDoc: function () {`

> NOTE : bisa disimpan dipaling atas function ini
> 

```jsx
const getChartBase64 = (canvasId) => {
  const canvas = document.getElementById(canvasId);
  if (!canvas) return "";
  // compress ukuran agar base64 tidak terlalu panjang (menghindari error argument list too long)
  const maxWidth = 500;
  let scale = 1;
  if (canvas.width > maxWidth) {
    scale = maxWidth / canvas.width;
  }
  const tempCanvas = document.createElement("canvas");
  tempCanvas.width = canvas.width * scale;
  tempCanvas.height = canvas.height * scale;
  const ctx = tempCanvas.getContext("2d");
  ctx.fillStyle = "#ffffff";
  ctx.fillRect(0, 0, tempCanvas.width, tempCanvas.height);
  ctx.drawImage(canvas, 0, 0, tempCanvas.width, tempCanvas.height);
  return tempCanvas.toDataURL("image/jpeg", 0.4);
};

this.grafik_base64 = getChartBase64("idCanvasChart");
```

…

`}`

```jsx
renderGrafikChart: function() {
    if (this.ChartInstance) {
        this.ChartInstance.destroy();
    }
    const canvasEl = document.getElementById('idCanvasChart');
    if (!canvasEl) return;
    const ctx = canvasEl.getContext('2d');

    const dataPoints = this.grafik_data.map(item => ({
        x: item.x, // Sesuaikan dengan key di json
        y: item.y  // Sesuaikan dengan key di json
    }));

    // Sesuaikan garis referensi sesuai kebutuhan
    // ini kalau perlu default garis yang langsung tampil
    // const ds90 = [{x: 24, y: 100}, {x: 45, y: 200}];
    // const ds50 = [{x: 24, y: 50}, {x: 45, y: 150}];
    // const ds10 = [{x: 24, y: 10}, {x: 45, y: 100}];

    this.ChartInstance = new Chart(ctx, {
        type: 'scatter',
        data: {
            // ini untuk keterangan nya
            datasets: [
                {
                    label: 'Data Pasien',
                    data: dataPoints,
                    borderColor: 'green',
                    backgroundColor: 'green',
                    showLine: true,
                    pointRadius: 5
                },
                // {
                //     label: '90%',
                //     data: ds90,
                //     borderColor: 'black',
                //     borderWidth: 2,
                //     showLine: true,
                //     pointRadius: 0
                // },
                // {
                //     label: '50%',
                //     data: ds50,
                //     borderColor: 'black',
                //     borderWidth: 3,
                //     borderDash: [5, 5],
                //     showLine: true,
                //     pointRadius: 0
                // },
                // {
                //     label: '10%',
                //     data: ds10,
                //     borderColor: 'black',
                //     borderWidth: 4,
                //     showLine: true,
                //     pointRadius: 0
                // }
            ]
        },
        options: {
            animation: false,
            scales: {
                x: {
                    type: 'linear',
                    position: 'bottom',
                    title: { display: true, text: 'Label Sumbu X' },
                    min: 24, // Sesuaikan
                    ticks: { stepSize: 1 }
                },
                y: {
                    title: { display: true, text: 'Label Sumbu Y' },
                    min: 0, // Sesuaikan
                    ticks: { stepSize: 10 }
                }
            }
            // Tambahkan plugin annotations di sini jika dibutuhkan (opsional)
        }
    });
},
tambahGrafikChart: function() {
    const x_val = parseFloat(this.objek_penyimpan.nilai_x);
    const y_val = parseFloat(this.objek_penyimpan.nilai_y);
    if (x_val && y_val) {
        this.grafik_data.push({ x: x_val, y: y_val }); // Sesuaikan nama key object
        // Urutkan berdasarkan sumbu X agar garisnya menyambung dengan benar
        this.grafik_data.sort((a, b) => a.x - b.x); // Sesuaikan nama key object
        this.renderGrafikChart();
    } else {
        Swal.fire('Perhatian', 'Input Sumbu X dan Y harus diisi!', 'warning');
    }
},
resetGrafikChart: function() {
    this.grafik_data = [];
    this.renderGrafikChart();
},
hapusGrafikChart: function(index) {
    Swal.fire({
        title: "Apa anda yakin?",
        text: "Data yang dihapus tidak dapat dikembalikan!",
        icon: "warning",
        showCancelButton: true,
        confirmButtonColor: "red",
        cancelButtonColor: "grey",
        confirmButtonText: "Ya, hapus!"
    }).then((result) => {
        if (result.isConfirmed || result.value) {
            if (index > -1) {
                this.grafik_data.splice(index, 1);
                this.renderGrafikChart();
            }
            Swal.fire({
                icon: "success",
                title: "Berhasil menghapus data",
                showConfirmButton: false,
                timer: 1000
            });
        }
    });
},
```

`}`

`})`

`}`

### HTML

> Simpan di bagian yang mau nampilin grafiknya
> 

```html
<!-- Start Card Grafik -->
<div class="card patient-card shadow-sm mt-5" id="id-card-grafik">
    <div class="card-header bg-light">
        <h5 class="mb-0 text-dark">Judul Grafik</h5>
    </div>
    <div class="card-body">
        <div class="row">
            <div class="col-md-12">
                <canvas id="idCanvasChart" style="width: 100%; max-width: 800px; margin-bottom: 20px;"></canvas>
            </div>
        </div>
        <div class="row">
            <div class="col-md-3 form-group">
                <label><b>Sumbu X (cth: Minggu)</b></label>
                <div class="input-group">
                    <input type="number" class="form-control"
                        v-model.number="objek_penyimpan.nilai_x" />
                    <div class="input-group-prepend"><span class="input-group-text">Satuan X</span></div>
                </div>
            </div>
            <div class="col-md-3 form-group">
                <label><b>Sumbu Y (cth: Ukuran)</b></label>
                <div class="input-group">
                    <input type="number" class="form-control"
                        v-model.number="objek_penyimpan.nilai_y" />
                    <div class="input-group-prepend"><span class="input-group-text">Satuan Y</span></div>
                </div>
            </div>
            <div class="col-md-12 mt-2">
                <button class="btn btn-primary" type="button" @click="tambahGrafikChart">Tambah ke Grafik</button>
                <button class="btn btn-danger ml-2" type="button" @click="resetGrafikChart" v-if="grafik_data.length > 0">Reset Grafik</button>
            </div>

            <!-- tampilkan data sumbu x dan sumbu y nya di bawah ini dalam bentuk tabel dan bisa di edit serta hapus -->
            <div class="col-md-12 mt-3" v-if="grafik_data.length > 0">
                <table class="table table-bordered table-sm text-center">
                    <thead class="bg-light">
                        <tr>
                            <th>Sumbu X</th>
                            <th>Sumbu Y</th>
                            <th style="width: 150px;">Aksi</th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr v-for="(item, index) in grafik_data" :key="index">
                            <td>
                                <input type="number" class="form-control form-control-sm text-center"
                                    min=0 v-model.number="item.x" @change="renderGrafikChart" />
                            </td>
                            <td>
                                <input type="number" class="form-control form-control-sm text-center"
                                    min=0 v-model.number="item.y" @change="renderGrafikChart" />
                            </td>
                            <td>
                                <button class="btn btn-danger btn-sm" type="button"
                                    @click="hapusGrafikChart(index)">
                                    <i class="fa fa-trash"></i> Hapus
                                </button>
                            </td>
                        </tr>
                    </tbody>
                </table>
            </div>
        </div>
    </div>
</div>
<!-- End Card Grafik -->
```

## UPDATE ISSUE

…