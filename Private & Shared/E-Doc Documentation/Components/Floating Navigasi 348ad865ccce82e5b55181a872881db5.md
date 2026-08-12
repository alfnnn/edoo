# Floating Navigasi

Owner: fuadnur12
Tags: fix format, floating, floating navigation, navigasi, sidebar

## Preview

![image.png](Floating%20Navigasi/image.png)

---

## HTML File

### script

`<script type="text/javascript">`

`// Vue components here`

```jsx
Vue.component("floating-nav", {
        props: {
            sections: {
                type: Array,
                required: true,
            },
        },
        data: function () {
            return {
                isHovered: false,
            };
        },
        methods: {
            scrollToSection: function (id) {
                const element = document.getElementById(id);
                if (element) {
                    // Mencegah perilaku default dan melakukan smooth scroll
                    event.preventDefault();
                    element.scrollIntoView({ behavior: "smooth" });
                }
            },
        },
        template: `
                    <div 
                        class="floating-nav-container" 
                        @mouseenter="isHovered = true" 
                        @mouseleave="isHovered = false"
                    >
                    <ul class="nav-list" :class="{ 'show': isHovered }">
                        <li v-for="section in sections" :key="section.id">
                            <a :href="'#' + section.id" @click="scrollToSection(section.id)">
                                {{ section.title }}
                            </a>
                        </li>
                    </ul>
                    </div>
                `,
    });
```

`function init_doc(doc_id, data, operation){`

`// Temporary state or variable here`

```jsx
data.navSections = [
            { id: "pasien-info", title: "Informasi Pasien" },
            { id: "form-observasi", title: "Form Observasi Pasien" },
            { id: "form-observasi2", title: "Form Observasi Pasien 2" },
            { id: "respon-klinis", title: "Respon Klinis" },
            { id: "save-doc", title: "Simpan" },
        ];
```

`var app = new Vue({`

`…`

`methods : {`

`…`

`}`

`})`

`}`

`</script>`

### style

`<style>`

```jsx
/* CSS untuk Floating Navigation */
    .floating-nav-container {
        position: fixed;
        top: 50%;
        right: 0;
        transform: translateY(-50%);
        z-index: 1000;
        cursor: pointer;
        padding: 16px 10px;
        background-color: #37353e;
        border-top-left-radius: 8px;
        border-bottom-left-radius: 8px;
        transition: all 0.3s ease-in-out;
        display: flex;
        align-items: center;
        min-height: 100px;
    }

    .floating-nav-container::before {
        content: "NAVIGASI"; /* Teks yang akan ditampilkan */
        color: white;
        font-weight: bold;
        font-size: 12px;
        letter-spacing: 2px;

        /* Membuat teks menjadi vertikal */
        writing-mode: vertical-rl;
        text-orientation: mixed;

        /* Posisi di tengah container */
        position: absolute;
        left: 3px;

        /* Efek transisi saat hilang */
        transition: opacity 0.2s ease-out;
    }

    /* --- SEMBUNYIKAN TEKS VERTIKAL SAAT HOVER --- */
    .floating-nav-container:hover::before {
        opacity: 0;
    }

    .nav-list {
        list-style: none;
        padding: 0;
        margin: 0;
        max-width: 0;
        overflow: hidden;
        white-space: nowrap;
        transition: max-width 0.4s ease-in-out;
    }

    .floating-nav-container:hover .nav-list,
    .nav-list.show {
        max-width: 300px; /* Lebar menu saat muncul */
        padding: 0 15px 0 10px;
    }

    .nav-list li a {
        font-size: small;
        display: block;
        padding: 8px;
        color: #faf8f1;
        text-decoration: none;
        font-weight: 500;
        transition: color 0.2s;
    }

    .nav-list li a:hover {
        color: #faeab1;
        background-color: #47464d;
        border-radius: 4px;
    }
```

`</style>`

### HTML

`<form id="formadd">`

```html
<floating-nav :sections="navSections"></floating-nav>
```

`</form>`

## Update Issue

-