# Data Kualitas Udara Terbuka BMKG

Data Kualitas Udara Terbuka BMKG telah tersedia di portal https://www.bmkg.go.id/data/kualitas-udara dengan format JSON. Berikut kode baris pemrograman PHP yang digunakan dalam mengolah data konsentrasi Partikulat PM2.5 tersebut.

Data terkini seluruh stasiun pemantau kualitas udara BMKG tersedia dalam satu endpoint https://www.bmkg.go.id/publik/pm25.

## Mengolah Data JSON Kualitas Udara PM2.5

#### Kode Baris PHP untuk Mengolah Data `kualitas-udara-pm25.php`

```php
<?php
// Get API URL
$api_url = "https://www.bmkg.go.id/publik/pm25";
$response_body = @file_get_contents($api_url);

// Check if fail
if ($response_body === false) {
    die("ERROR: Gagal mengambil data.");
}

// Decode String JSON
$data = json_decode($response_body, true);

if ($data === null && json_last_error() !== JSON_ERROR_NONE) {
    die(
        "ERROR: Data bukan format JSON yang valid. " .
            htmlspecialchars(json_last_error_msg())
    );
}

// Set header
header("Content-Type: text/html; charset=utf-8");
?>
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Kualitas Udara PM2.5 BMKG</title>
    <style>
        body { font-family: sans-serif; line-height: 1.5; padding: 15px; }
        h2, h3 { margin-top: 1.5em; margin-bottom: 0.5em; }
        ul { list-style: none; padding-left: 0; }
        li { margin-bottom: 0.5em; border-bottom: 1px solid #eee; padding-bottom: 0.5em; }
        pre { background-color: #f4f4f4; padding: 10px; border: 1px solid #ddd; overflow-x: auto; }
    </style>
</head>
<body>

<h1>Kualitas Udara PM2.5 BMKG</h1>

<?php
// Latest PM2.5 reading per station
if (is_array($data) && count($data) > 0) {
    echo "<h2>Konsentrasi Partikulat PM2.5 Terkini</h2>";
    echo "<p>Jumlah stasiun: " . count($data) . "</p>";
    echo "<ul>";
    foreach ($data as $stasiun) {
        $lokasi = isset($stasiun["location"])
            ? htmlspecialchars($stasiun["location"])
            : "N/A";
        $lintang = isset($stasiun["lat"])
            ? htmlspecialchars($stasiun["lat"])
            : "N/A";
        $bujur = isset($stasiun["lon"])
            ? htmlspecialchars($stasiun["lon"])
            : "N/A";
        // Station local time (WIB, WITA, or WIT) with its UTC offset
        $waktu_lokal = isset($stasiun["time"])
            ? htmlspecialchars($stasiun["time"])
            : "N/A";
        $pm25 = isset($stasiun["pm25"])
            ? htmlspecialchars($stasiun["pm25"]) . " µg/m³"
            : "N/A";
        $kategori = !empty($stasiun["category"])
            ? htmlspecialchars($stasiun["category"])
            : "N/A";

        echo "<li>";
        echo "<strong>Lokasi:</strong> " . $lokasi . " | ";
        echo "<strong>Koordinat:</strong> " . $lintang . ", " . $bujur . " | ";
        echo "<strong>Waktu:</strong> " . $waktu_lokal . " | ";
        echo "<strong>PM2.5:</strong> " . $pm25 . " | ";
        echo "<strong>Kategori:</strong> " . $kategori;
        echo "</li>";
    }
    echo "</ul>";
} else {
    echo "<p>Data kualitas udara PM2.5 tidak ditemukan.</p>";
}

// Debugging $data
/*
echo "<pre>";
print_r($data);
echo "</pre>";
*/
?>
</body>
</html>
```

## Attribution / Sumber Data

**Perhatian!** Wajib untuk mencantumkan BMKG (Badan Meteorologi, Klimatologi, dan Geofisika) sebagai sumber data dan menampilkannya pada aplikasi atau sistem Anda.
