# Initial Template

Owner: fuadnur12
Tags: template, template ttd

# Config

```json
{
    "external_link": {
        
    }
}
```

# Data Sample

```json
{
    "sample": {
        
    },
    "default": {

    }
}
```

# Schema

```json
{
	"$schema": "http://json-schema.org/draft-04/schema#",
	"type": "object",
	"properties": {
		"sample": {
			"type": "object"
		},
		"default": {
			"type": "object"
		}
	}
}
```

# HTML

```html
<script type="text/javascript" charset="utf-8">
		// Global variable here
		
		
		// Vue Components here
		

    // Config function here

    function init_doc(doc_id, data, operation) {
        // Temporary state or variable here

        var app = new Vue({
            el: '#formadd',
            data: data,
            mounted: function () {
                this.init()
            },
            methods: {
                init: function () {
                    if (operation === 'add') {
                        init_doc_add(data);
                    }
                    if (operation === 'edit') {
                        init_doc_edit(data);
                    }
                },
                saveDoc: function () {
                    var json = {
                        'document_history_list_id': doc_id, /* built in variable from edoc */
                        'patient_id': EMRDATA.patient_id,
                        'reg_number': EMRDATA.reg_number,
                        'document': EMRDATA.document_code,
                        'document_title': EMRDATA.document_name,
                        'label': 'Poliklinik',
                        'note': '',
                        'data': data
                    };

                    /* built in function from edoc */
                    save_emr_data(json);
                },
                checkData: function () {
                    /* built in function from edoc */
                    preview_emr_data(data);
                },
                onChDateDynamic: function (dateData, jsonPath) {
		                // @change="onChDateDynamic($event, 'penatalaksanaan.tanggal_indo')">
                    let obj = this
                    jsonPathSplit = jsonPath.split('.');
                    for (i = 0; i < jsonPathSplit.length - 1; i++) {
                        obj = obj[jsonPathSplit[i]];
                    }
                    if (dateData.target.value != "") {
                        obj[jsonPathSplit[i]] = dateParse(new Date(dateData.target.value));
                    } else {
                        obj[jsonPathSplit[i]] = "";
                    }
                }
            }
        });
    }

    function init_doc_add(data) {
        // Call bridging function here

    }

    function init_doc_edit(data) {
        // Call bridging function here

    }

    // Bridging function here

    // Custom and another function here
    function dateParse(date) {
		    const monthNames = ["Januari", "Februari", "Maret", "April", "Mei", "Juni",
		        "Juli", "Agustus", "September", "Oktober", "November", "Desember"];
		    let dateInput = date;
		    const yyyy = dateInput.getFullYear();
		    let mm = dateInput.getMonth() + 1; // Months start at 0!
		    let dd = dateInput.getDate();
		    let month = monthNames[mm - 1];
		
		    if (dd < 10) dd = '0' + dd;
		    if (mm < 10) mm = '0' + mm;
		
		    // dateInput = `${yyyy}-${mm}-${dd}`;
		    let dateDisplay = `${dd} ${month} ${yyyy}`;
		    // return {dateInput, dateDisplay}
		    return dateDisplay;
		}

</script>
<style>
    /* Custom style here */
    .garis {
        height: 1px;
        border-width: 0;
        color: gray;
        background-color: gray;
        margin-block: 1.5rem;
    }

    .garis-tebal {
        height: 1px;
        border-width: 2px;
        color: black;
        background-color: gray;
        margin-block: 1.5rem;
    }
</style>
<form id="formadd" class="form-label-left input_mask col-md-12">
    <div class="row my-4">
        <div class="col-12 d-flex align-items-center justify-content-center">
            <h4 class="text-center "><b>Document Title</b></h4>
        </div>
    </div>
    <!-- Code here -->

    <div class="form-group row mt-5 text-center">
        <div class="col-md-12">
            <button type="button" v-on:click="saveDoc" class="btn btn-primary"><i class="fa fa-save"></i>
                Simpan</button>
            <button type="button" v-on:click="checkData" class="btn btn-success prod_hidden"><i
                    class="fa fa-check-square-o"></i>Check Data</button>
        </div>
    </div>
</form>
```

# PHP

```php
<?php
// EMR Data
$params = json_decode($argv[1]);

$base_url = $argv[2]; // Base_url
$title = "Title";
$static_label = json_decode($argv[3]);
?>

<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title><?= $title; ?></title>
</head>
<style>
    body,
    h1,
    h2,
    h3,
    h4,
    h5,
    h6,
    p,
    ol,
    ul {
        margin: 0;
        padding: 0;
        font-weight: normal;
    }

    body {
        font: 14pt times new roman;
        size: f4;
        padding-bottom: 10px;
    }

    table {
        width: 100%;
        border-collapse: collapse;
    }

    th td {
        width: 30px;
    }

    td {
        height: 25px;
    }

    .table-bordered,
    .table-bordered th,
    .table-bordered td {
        border: 1px solid black;
        border-collapse: collapse;
        padding: .2em;
    }

    .table-borderless,
    .table-borderless th,
    .table-borderless td {
        border: none;
        border-collapse: collapse;
    }

    .img-logo {
        width: 250px;
        height: 70px;
    }

    .vertical-text {
        padding: 0;
        margin: 0;
        writing-mode: tb-rl;
        filter: flipv fliph;
        -webkit-transform: rotate(90deg);
        white-space: nowrap;
        text-orientation: mixed;
        font-weight: bold;
        text-align: center;
        vertical-align: middle;
    }
    
    .txt-vertical-1 {
				transform: translate(-40%, -50%) rotate(-90deg);
				-webkit-transform: translate(-40%, -50%) rotate(-90deg);
				position: absolute;
		}

		.txt-vertical-2 {
				transform: translate(-50%, -50%) rotate(-90deg);
				-webkit-transform: translate(-50%, -50%) rotate(-90deg);
				position: absolute;
		}

		.textbottomup {
				transform: rotate(180deg);
				writing-mode: vertical-rl;
				text-align: center;
		}

    .tanda-tangan {
        width: 100px;
        height: 100px;
    }

    .text {
        padding: 4px 0px;
    }

    .td-default {
        border: 1px solid black;
        padding: 0.5em 1em;
    }

    .td-borderless {
        border: 1px solid none;
        padding: 1em 1em;
    }

    .flex {
        display: table;
        width: 100%;
        box-sizing: border-box;
    }

    .flex-text-start {
        display: table-cell;
        ;
        text-align: right;
        text-wrap: nowrap;
        white-space: nowrap;
    }

    .flex-text-end {
        display: table-cell;
        ;
        text-align: left;
        text-wrap: nowrap;
        white-space: nowrap;
        white-space: nowrap;
    }

    .flex-text {
        display: table-cell;
        ;
        text-align: center;
        text-wrap: nowrap;
    }

    .flex-blank {
        display: table-cell;
        text-align: center;
    }

    .flex-dotted {
        display: table-cell;
        border-bottom: 2px dotted black;
        text-align: center;
    }

    .flex-solid {
        display: table-cell;
        border-bottom: 2px solid black;
        text-align: center;
    }

    .rectangle {
        display: inline-block;
        margin-right: 1em;
        border: 1px solid black;
        width: 11px;
        height: 11px;
    }

    .flex-container {
        padding: 0;
        margin: 0;
        width: 100%;
        list-style: none;
        -ms-box-orient: horizontal;
        -webkit-box-pack: left;
        display: -webkit-box;
        display: -moz-box;
        display: -ms-flexbox;
        display: -moz-flex;
        display: -webkit-flex;
        display: flex;
        flex-flow: row wrap;
        justify-content: space-between;
        align-items: stretch;
    }

    .flex-item {
        -webkit-flex-wrap: nowrap;
        flex-wrap: nowrap;
    }

    .flex-solid {
        display: -webkit-box;
        -webkit-box-pack: justify;
        flex: 1;
        -webkit-box-flex: 1;
        -webkit-flex: 1;
        border-bottom: 1px solid black;
    }

    .flex-dotted {
        display: -webkit-box;
        -webkit-box-pack: justify;
        flex: 1;
        -webkit-box-flex: 1;
        -webkit-flex: 1;
        border-bottom: 2px dotted black;
    }

    .flex-blank {
        display: -webkit-box;
        -webkit-box-pack: justify;
        flex: 1;
        -webkit-box-flex: 1;
        -webkit-flex: 1;
    }

    .w100 {
        width: 100%;
    }

    .w80 {
        width: 80%;
    }

    .w70 {
        width: 70%;
    }

    .w65 {
        width: 65%;
    }

    .w60 {
        width: 60%;
    }

    .w55 {
        width: 55%;
    }

    .w50 {
        width: 50%;
    }

    .w45 {
        width: 45%;
    }

    .w40 {
        width: 40%;
    }

    .w35 {
        width: 35%;
    }

    .w30 {
        width: 30%;
    }

    .w25 {
        width: 25%;
    }

    .w20 {
        width: 20%;
    }

    .w15 {
        width: 15%;
    }

    .w10 {
        width: 10%
    }

    .w5 {
        width: 5%
    }

    .w3 {
        width: 3%
    }

    .w1 {
        width: 1%
    }

    .circle {
        display: inline-block;
        border: 2px solid black;
        border-radius: 50%;
        text-align: center;
        font-weight: bold;
        padding: 5px;
    }
    
    .pagebreak {
        min-height: 1px;
        page-break-before: always;
    }
</style>

<body>

</body>

</html>
```