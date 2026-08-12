# Preview PHP

Owner: fuadnur12
Tags: IDE, pdf, preview

#### Struktur Project

```jsx
project-root/
├── RS_UMS/
│   └── Form_Resep/
│       ├── print.php
│       └── sample.json
└── tools/
    └── preview-html-print/
        ├── output/         (auto-dibuat)
        ├── build-pdf.sh
        ├── render.php       
        ├── watch.php        
        ├── check.php
        └── viewer.php
```

#### build-pdf.sh

```jsx
#!/usr/bin/env bashset -e
TEMPLATE_CODE="${1:-Form_Resep}"
SCRIPT_DIR="$(cd "$(dirname "$0")" && pwd)"
OUTPUT_DIR="$SCRIPT_DIR/output"

mkdir -p "$OUTPUT_DIR"

php "$SCRIPT_DIR/render.php" "$TEMPLATE_CODE"

wkhtmltopdf \  
	--page-size Legal \  
	--orientation Portrait \  
	--margin-top 0.5in \  
	--margin-bottom 0.5in \  
	--margin-left 0.5in \  
	--margin-right 0.5in \  
	--quiet \  "$OUTPUT_DIR/preview.html" \  
	"$OUTPUT_DIR/preview.pdf"

echo "Generated output/preview.pdf"
```

#### check.php

```jsx
<?php/** * check.php * * Endpoint kecil yang dipanggil viewer.php secara berkala (polling). * Mengembalikan isi file output/.reload (berupa timestamp/teks). * Kalau nilainya berubah dibanding sebelumnya, viewer.php akan reload iframe PDF. */
header("Content-Type: text/plain");
header("Cache-Control: no-store, no-cache, must-revalidate");

$reloadFile = __DIR__ . "/output/.reload";

if (file_exists($reloadFile)) {    
	echo file_get_contents($reloadFile);
} else {    
	echo "0";
}
```

#### preview.php

```jsx
<?php
$templateDir = __DIR__ . "/../../RS_UMS/Form_Resep";

$samplePath = $templateDir . "/sample.json";
$printPath = $templateDir . "/print.php";

$sample = json_decode(file_get_contents($samplePath), true);

$patient = $sample["patient"] ?? [];
$visitation = $sample["visitation"] ?? [];
$form = $sample["form"] ?? [];
$data = $sample;

include $printPath;
```

#### render.php

```jsx
<?php
/** 
	* render.php 
	* 
	* Menjalankan RS_UMS/Form_Resep/print.php dengan data dari sample.json, 
	* lalu menyimpan hasil HTML-nya ke output/preview.html. 
	* 
	* Bisa dipanggil manual: 
	*   php render.php [TemplateCode] 
	* Default TemplateCode = "Form_Resep" 
	*/

$templateCode = $argv[1] ?? "Form_Resep";

$toolDir   = __DIR__; // .../tools/preview-html-print
$baseDir   = realpath($toolDir . "/../.."); // naik 2 level -> root (sejajar RS_UMS dan tools)
$templateDir = $baseDir . "/RS_UMS/" . $templateCode;
$samplePath  = $templateDir . "/sample.json";
$printPath   = $templateDir . "/print.php";
$outputDir   = $toolDir . "/output";

if (!is_dir($outputDir)) {    
	mkdir($outputDir, 0777, true);
}

if (!file_exists($samplePath)) {    
	fwrite(STDERR, "sample.json tidak ditemukan: {$samplePath}\n");    
	exit(1);
}

if (!file_exists($printPath)) {    
	fwrite(STDERR, "print.php tidak ditemukan: {$printPath}\n");    
	exit(1);
}

$rawJson = file_get_contents($samplePath);
$sampleJson = json_decode($rawJson, true);

if ($sampleJson === null) {    
	fwrite(STDERR, "sample.json tidak valid JSON: " . json_last_error_msg() . "\n");    
	exit(1);
}

// Jika ada key "sample" gunakan itu, kalau tidak gunakan seluruh isi json
$dataPayload = json_encode($sampleJson["sample"] ?? $sampleJson);

$serverAddress = "http://localhost:9100";
$staticLabel   = json_encode([]);

$command = sprintf(    
	'php %s %s %s %s',    
	escapeshellarg($printPath),    
	escapeshellarg($dataPayload),    
	escapeshellarg($serverAddress),    
	escapeshellarg($staticLabel)
);
	
$html = shell_exec($command . ' 2>' . escapeshellarg($outputDir . '/render-error.log'));

if ($html === null || trim($html) === "") {    
	fwrite(STDERR, "Gagal render HTML dari print.php. Cek output/render-error.log\n");    
	exit(1);
}

file_put_contents($outputDir . "/preview.html", $html);

fwrite(STDOUT, "Generated output/preview.html\n");
```

#### viewer.php

```php
<!doctype html>
<html lang="id">
<head>
<meta charset="utf-8">
<title>Live PDF Preview</title>
<style>
  html, body {
    margin: 0;
    height: 100%;
    background: #333;
  }
  #status {
    position: fixed;
    top: 8px;
    right: 12px;
    font-family: monospace;
    font-size: 12px;
    color: #ccc;
    background: rgba(0,0,0,0.5);
    padding: 4px 8px;
    border-radius: 4px;
    z-index: 10;
  }
  iframe {
    width: 100vw;
    height: 100vh;
    border: 0;
    display: block;
  }
</style>
</head>
<body>
  <div id="status">menunggu perubahan...</div>
  <iframe id="pdf" src="output/preview.pdf"></iframe>

<script>
  let last = null;
  const statusEl = document.getElementById("status");
  const pdfEl = document.getElementById("pdf");

  async function poll() {
    try {
      const res = await fetch("check.php?t=" + Date.now());
      const t = await res.text();

      if (last === null) {
        last = t; // baseline saat load pertama
      } else if (t !== last) {
        last = t;
        pdfEl.src = "output/preview.pdf?t=" + Date.now();
        statusEl.textContent = "diperbarui: " + new Date().toLocaleTimeString();
      }
    } catch (e) {
      statusEl.textContent = "gagal cek update";
    }
  }

  setInterval(poll, 1500);
</script>
</body>
</html>
```

#### watch.php

```php
<?php/** 
* watch.php 
* 
* Jalankan script ini di terminal terpisah (background), biarkan terus hidup: 
*   php watch.php [TemplateCode] * * Script ini akan terus memantau perubahan pada: 
*   - RS_UMS/{TemplateCode}/print.php 
*   - RS_UMS/{TemplateCode}/sample.json 
* 
* Setiap ada perubahan (berdasarkan mtime file), otomatis: 
*   1. Jalankan render.php  -> regenerate output/preview.html 
*   2. Jalankan wkhtmltopdf -> regenerate output/preview.pdf 
*   3. Update output/.reload (timestamp) agar viewer.php tahu harus refresh 
*/

$templateCode = $argv[1] ?? "Form_Resep";

$toolDir     = __DIR__; // .../tools/preview-html-print
$baseDir     = realpath($toolDir . "/../.."); // naik 2 level -> root (sejajar RS_UMS dan tools)
$templateDir = $baseDir . "/RS_UMS/" . $templateCode;
$printPath   = $templateDir . "/print.php";
$samplePath  = $templateDir . "/sample.json";
$outputDir   = $toolDir . "/output";
$reloadFile  = $outputDir . "/.reload";

if (!is_dir($outputDir)) {    
	mkdir($outputDir, 0777, true);
}

function getMtimes(string $printPath, string $samplePath): array
{    
	return [        
		file_exists($printPath) ? filemtime($printPath) : 0,        
		file_exists($samplePath) ? filemtime($samplePath) : 0,    
		];
}

function rebuild(string $toolDir, string $templateCode, string $reloadFile): void
{    
	$cmd = sprintf(        
	'bash %s %s 2>&1',        
	escapeshellarg($toolDir . '/build-pdf.sh'),        
	escapeshellarg($templateCode)    
	);
    
  echo "[" . date("H:i:s") . "] Perubahan terdeteksi, rebuilding...\n";    
  $output = shell_exec($cmd);    
  echo $output . "\n";
    
  // Update file .reload supaya viewer.php tahu ada update baru    file_put_contents($reloadFile, (string) time());
  echo "[" . date("H:i:s") . "] Rebuild selesai.\n";
}

echo "Watching:\n  - {$printPath}\n  - {$samplePath}\n";echo "Tekan Ctrl+C untuk berhenti.\n\n";

// Build pertama kali saat watcher startrebuild($toolDir, $templateCode, $reloadFile);
[$lastPrintMtime, $lastSampleMtime] = getMtimes($printPath, $samplePath);

while (true) {    
	clearstatcache();    
		[$printMtime, $sampleMtime] = getMtimes($printPath, $samplePath);
    
    if ($printMtime !== $lastPrintMtime || $sampleMtime !== $lastSampleMtime) {        
	    $lastPrintMtime  = $printMtime;        
	    $lastSampleMtime = $sampleMtime;        
	    rebuild($toolDir, $templateCode, $reloadFile);    
    }
    
    sleep(1);
}
```

#### How to use

```bash
php -S localhost:9100
```

```bash
php watch.php
```