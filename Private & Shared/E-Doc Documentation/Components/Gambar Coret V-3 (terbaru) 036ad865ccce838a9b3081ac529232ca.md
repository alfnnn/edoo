# Gambar Coret V-3 (terbaru)

Owner: fuadnur12
Tags: coret, gambar coretan, gambar kanvas, kanvas, multi gambar

### Data Sample

`{`

`“sample” : {`

Note : jangan lupa hapus comment di json nya

```json
"image_canvas": {
    "canvas1": {
        "stroke": "",          // akan menampung hasil @update-stroke
        "image_base64": "",    // akan menampung hasil @update-base64
        "is_changed": false    // akan menampung flag perubahan (bisa dibind dari @update-change)
    }
    "canvas2": {
        "stroke": "",
        "image_base64": "",
        "is_changed": false
    }
},
```

`},`

`“default” : {`

```json
"image_canvas": {
    "canvas1": {
        "stroke": "",
        "image_base64": "",
        "is_changed": false
    },
    "canvas2": {
        "stroke": "",
        "image_base64": "",
        "is_changed": false
    }
},
```

`}`

`}`

---

### HTML File

### Script

`<script type="text/javascript" charset="utf-8">`

```jsx
Vue.component('image_canvas', {
        props: {
            id: String,
            width: String,
            height: String,
            background_image: String,
            image_base64: String,
            stroke: String,
        },
        mounted() {
            this.addCanvasListeners(this.id, this.$refs[this.id]);
            this.loadBackgroundImage();
            this.loadBase64Image(this.stroke);
        },
        data() {
            return {
                drawings: {
                    brushSize: 2,
                    brushColor: '#000000',
                    isDrawing: false,
                    isErasing: false,
                    lastX: 0,
                    lastY: 0,
                },
            };
        },
        methods: {
            addCanvasListeners(name, canvas) {
                if (!canvas) {
                    console.warn(`[addCanvasListeners] canvas ${name} undefined`);
                    return;
                }
                canvas.addEventListener('mousedown', (e) => this.startDraw(e, name));
                canvas.addEventListener('mousemove', (e) => this.moveDraw(e, name));
                canvas.addEventListener('mouseup', () => this.stopDraw(name));
                canvas.addEventListener('mouseout', () => this.stopDraw(name));
                canvas.addEventListener('touchstart', (e) => this.startDraw(e, name));
                canvas.addEventListener('touchmove', (e) => this.moveDraw(e, name));
                canvas.addEventListener('touchend', () => this.stopDraw(name));
            },
            getCoordinates(event, canvas) {
                const rect = canvas.getBoundingClientRect();
                if (event.touches) {
                    return { x: event.touches[0].clientX - rect.left, y: event.touches[0].clientY - rect.top };
                }
                return { x: event.offsetX, y: event.offsetY };
            },
            startDraw(event, name) {
                event.preventDefault();
                const canvas = this.$refs[name];
                const drawing = this.drawings;
                drawing.isDrawing = true;
                const { x, y } = this.getCoordinates(event, canvas);
                drawing.lastX = x;
                drawing.lastY = y;
            },
            moveDraw(event, name) {
                const canvas = this.$refs[name];
                const drawing = this.drawings;
                if (!drawing.isDrawing) return;
                event.preventDefault();
                const ctx = canvas.getContext('2d');
                ctx.lineWidth = drawing.brushSize;
                ctx.strokeStyle = drawing.isErasing ? 'rgba(255, 255, 255, 1)' : drawing.brushColor;
                ctx.globalCompositeOperation = drawing.isErasing ? 'destination-out' : 'source-over';
                ctx.lineJoin = 'round';
                ctx.lineCap = 'round';

                const { x, y } = this.getCoordinates(event, canvas);
                ctx.beginPath();
                ctx.moveTo(drawing.lastX, drawing.lastY);
                ctx.lineTo(x, y);
                ctx.stroke();
                drawing.lastX = x;
                drawing.lastY = y;
            },
            stopDraw(name) {
                if (this.drawings.isDrawing) {
                    this.drawings.isDrawing = false;
                    this.saveAsImage(name);
                }
            },
            startDrawing(name) {
                this.drawings.isErasing = false;
            },
            startErasing(name) {
                this.drawings.isErasing = true;
            },
            clearCanvas(name) {
                Swal.fire({
                    title: 'Apa kamu yakin?',
                    text: 'Anda tidak akan dapat mengembalikan ini!',
                    icon: 'warning',
                    showCancelButton: true,
                    confirmButtonColor: '#3085d6',
                    cancelButtonColor: '#d33',
                    confirmButtonText: 'Ya, hapus!',
                }).then((result) => {
                    if (result.isConfirmed || result.value) {
                        const canvas = this.$refs[name];
                        const ctx = canvas.getContext('2d');
                        ctx.clearRect(0, 0, canvas.width, canvas.height);
                        Swal.fire({
                            icon: 'success',
                            title: 'Coretan Anda telah dihapus',
                            showConfirmButton: false,
                            timer: 1000,
                        });
                        this.$emit('update-change', true);
                        this.$emit('update-stroke', '');
                        this.$emit('update-base64', '');
                    }
                });
            },
            isCanvasBlank(canvas) {
                if (!canvas) return true;
                const ctx = canvas.getContext('2d');
                const pixelBuffer = new Uint32Array(
                    ctx.getImageData(0, 0, canvas.width, canvas.height).data.buffer
                );
                return !pixelBuffer.some(color => color !== 0);
            },
            saveAsImage(name) {
                const drawingCanvas = this.$refs[name];
                if (!drawingCanvas) return;

                if (this.isCanvasBlank(drawingCanvas)) {
                    this.$emit('update-change', true);
                    this.$emit('update-stroke', '');
                    this.$emit('update-base64', '');
                    return;
                }

                this.$emit('update-change', true);
                const scaleFactor = 0.8;

                const resizedCanvas = document.createElement('canvas');
                resizedCanvas.width = Math.round(drawingCanvas.width * scaleFactor);
                resizedCanvas.height = Math.round(drawingCanvas.height * scaleFactor);

                const resizedCtx = resizedCanvas.getContext('2d');
                resizedCtx.drawImage(drawingCanvas, 0, 0, resizedCanvas.width, resizedCanvas.height);

                // Simpan gambar stroke aja tanpa background (PNG terkompresi skala)
                const strokeBase64 = resizedCanvas.toDataURL('image/png');
                this.$emit('update-stroke', strokeBase64);

                if (this.background_image) {
                    const bgCanvas = document.createElement('canvas');
                    bgCanvas.width = resizedCanvas.width;
                    bgCanvas.height = resizedCanvas.height;
                    const bgCtx = bgCanvas.getContext('2d');

                    const bgImage = new Image();
                    bgImage.crossOrigin = 'Anonymous';
                    bgImage.src = this.background_image;
                    bgImage.onload = () => {
                        bgCtx.drawImage(bgImage, 0, 0, bgCanvas.width, bgCanvas.height);
                        bgCtx.drawImage(drawingCanvas, 0, 0, bgCanvas.width, bgCanvas.height);
                        const resizedBase64 = bgCanvas.toDataURL('image/jpeg', 0.6);
                        this.$emit('update-base64', resizedBase64);
                    };
                } else {
                    const resizedBase64 = resizedCanvas.toDataURL('image/jpeg', 0.6);
                    this.$emit('update-base64', resizedBase64);
                }
            },
            loadBase64Image(base64 = null) {
                if (!base64) return;
                const drawingCanvas = this.$refs[this.id];
                const drawingCtx = drawingCanvas.getContext('2d');

                const drawingImage = new Image();
                drawingImage.src = base64;

                drawingImage.onload = () => {
                    drawingCtx.clearRect(0, 0, drawingCanvas.width, drawingCanvas.height);
                    drawingCtx.drawImage(drawingImage, 0, 0, drawingCanvas.width, drawingCanvas.height);
                };
            },
            loadBackgroundImage() {
                if (this.background_image) {
                    const canvas = this.$refs[this.id];
                    canvas.style.backgroundImage = `url('${this.background_image}')`;
                    canvas.style.backgroundSize = '100% 100%';
                    canvas.style.backgroundRepeat = 'no-repeat';
                    canvas.style.backgroundPosition = 'center';
                }
            }
        },
        template: `
                <div>
                    <div class="row">
                        <div class="col-md-12 p-0 d-flex justify-content-center">
                            <div :style="'width: '+width+'px;'" class="d-flex justify-content-between">
                                <div>
                                    <div style="display: inline; margin-right: 10px">
                                        <input
                                            type="color"
                                            style="width: 30px"
                                            v-model="drawings.brushColor"
                                        />
                                    </div>
                                    <div style="display: inline; margin-right: 10px; margin-top: 5px">
                                        <input
                                            type="range"
                                            min="1"
                                            max="20"
                                            v-model="drawings.brushSize"
                                        />
                                        <span>{{ drawings.brushSize }}</span>
                                    </div>
                                </div>
                                <div style="display: inline">
                                    <button
                                        type="button"
                                        @click="startDrawing(id)"
                                        class="btn btn-outline-info btn-sm"
                                        data-bs-toggle="tooltip"
                                        data-bs-placement="left"
                                        title="Drawing"
                                    >
                                        <i class="fa fa-paint-brush"></i>
                                    </button>
                                    <button
                                        type="button"
                                        title="Erasing"
                                        @click="startErasing(id)"
                                        class="btn btn-outline-secondary btn-sm"
                                        data-bs-toggle="tooltip"
                                        data-bs-placement="left"
                                    >
                                        <i class="fa fa-eraser"></i>
                                    </button>
                                    <button
                                        type="button"
                                        title="Clear All"
                                        @click="clearCanvas(id)"
                                        class="btn btn-outline-danger btn-sm"
                                        data-bs-toggle="tooltip"
                                        data-bs-placement="left"
                                    >
                                        <i class="fa fa-trash"></i>
                                    </button>
                                </div>
                            </div>
                        </div>
                        <div class="col-md-12 d-flex justify-content-center">
                            <canvas
                                :ref="id"
                                :id="id"
                                :width="width"
                                :height="height"
                                style="border: 1px solid black; margin-right: 3px"
                            ></canvas>
                        </div>
                    </div>
                </div>
            `
    });
```

`}`

### HTML

`<form>`

```html
<image_canvas 
    id="canvas1" width="490" height="350"
    :image_base64="image_canvas.canvas1.image_base64" :stroke="image_canvas.canvas1.stroke"
    @update-stroke="image_canvas.canvas1.stroke = $event"
    @update-base64="image_canvas.canvas1.image_base64 = $event"
    @update-change="image_canvas.canvas1.is_changed = $event"
    :background_image="`http://${window.location.host}/images/lokaliss.png`">
</image_canvas>
```

`</form>`

### KETERANGAN :

Komponen ini menerima properti berikut dari *parent*:

- `id` (String): ID unik untuk kanvas. Wajib diisi (contoh: `"canvas1"`).
- `width` (String): Lebar kanvas dalam pixel (contoh: `"600"`).
- `height` (String): Tinggi kanvas dalam pixel (contoh: `"350"`).
- `background_image` (String): URL dari gambar background. Jika dikosongkan, kanvas menjadi putih/transparan.
- `image_base64` (String): Variabel penampung hasil akhir *merge* antara coretan dan background. Biasanya di-bind dengan sintaks `:image_base64="variabel"`.
- `stroke` (String): Variabel penampung hasil coretan murni (transparan) dalam format *base64*. Berguna untuk fitur Edit/Resume drawing.

### **Events yang Di-emit**

Untuk menerapkan *two-way data binding* (karena properti *props* bersifat *read-only*), komponen men-trigger event berikut ke *parent* setiap kali ada perubahan pada kanvas:

- `@update-change`: Mengirim String `'Ya'` ketika terjadi goresan (menandakan bahwa input telah disentuh).
- `@update-stroke`: Mengirim string *base64* dari coretan murni.
- `@update-base64`: Mengirim string *base64* gambar utuh (coretan + background).

### Jasper Config

```java
<field name="image_canvas_1" class="java.lang.String">
	<property name="net.sf.jasperreports.json.field.expression" value="image_canvas.canvas1.image_base64"/>
	<fieldDescription><![CDATA[image_canvas.canvas1.image_base64]]></fieldDescription>
</field>
```

```java
($F{image_canvas_1} == null || $F{image_canvas_1}.trim().isEmpty())
? null
: (
    $F{image_canvas_1}.startsWith("http")
    ? new java.net.URL($F{image_canvas_1})  // kalau URL
    : new java.io.ByteArrayInputStream(    // kalau base64
          java.util.Base64.getDecoder().decode(
              $F{image_canvas_1}.replaceFirst("^data:image/[^;]+;base64,", "")
          )
      )
)
```

### **CONTOH NAMPILIN STROKE DI PDF PHP**

note :
function komponen bisa di simpan di paling atas seperti ini

![image.png](Gambar%20Coret%20V-3%20(terbaru)/image.png)

```php
<?php
if (!function_exists('render_image_canvas')) {
    function render_image_canvas($bg_url, $stroke_base64, $width = 390, $height = 250) {
        ob_start();
        ?>
        <div style="width: <?= $width ?>px; height: <?= $height ?>px; margin: 0 auto; font-size: 0; line-height: 0;
                    background-image: url('<?= $bg_url ?>'); 
                    background-size: <?= $width ?>px <?= $height ?>px; 
                    background-repeat: no-repeat; 
                    background-position: center;">
            <?php if (!empty($stroke_base64)): ?>
                <img src="<?= $stroke_base64 ?>" style="width: <?= $width ?>px; height: <?= $height ?>px; display: block; margin: 0; padding: 0;">
            <?php endif; ?>
        </div>
        <?php
        return ob_get_clean();
    }
}
?>
```

Cara manggil nya gini : 

![image.png](Gambar%20Coret%20V-3%20(terbaru)/image%201.png)

```php
<?= render_image_canvas(
    $base_url . '/images/lokaliss.png', // url image
    $params->image_canvas->canvas1->stroke ?? '', // stroke coretan
    390,  // width atau lebar (wajib sama dengan di html)
    278   // height atau tinggi (wajib sama dengan di html)
) ?>
```

referensi dokumen : 
**RS10_RM.17.A ~ RS10-Asesmen Pra Anestesi**  **v2**  (Local)
**RS49_RM12 ~ Assesmen Awal Medis**  **v1** (Local)

# Update Issue

- fix typo pada function php |  August 5, 2026
- fix typo parameter|  July 23, 2026
- fix bug gambar tidak presisi di pdf nya |  July 14, 2026