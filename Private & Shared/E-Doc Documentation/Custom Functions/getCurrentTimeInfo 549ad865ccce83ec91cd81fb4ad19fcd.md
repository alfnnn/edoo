# getCurrentTimeInfo

Owner: fuadnur12
Tags: bulan, detik, hari, jam, menit, nama bulan, nama hari, tahun

Berikut adalah fungsi JavaScript untuk mendapatkan **informasi waktu sekarang** yang mencakup:

- Jam (dengan nol di depan)
- Menit
- Detik
- Tanggal
- Bulan (angka dan nama)
- Tahun

### Fungsi

```jsx
function getCurrentTimeInfo() {
    const now = new Date();    

    const hariIndo = [
        "Minggu",
        "Senin",
        "Selasa",
        "Rabu",
        "Kamis",
        "Jumat",
        "Sabtu",
    ];

    const bulanNama = [
        "Januari",
        "Februari",
        "Maret",
        "April",
        "Mei",
        "Juni",
        "Juli",
        "Agustus",
        "September",
        "Oktober",
        "November",
        "Desember",
    ];

    return {
        hour: String(now.getHours()).padStart(2, "0"),
        minute: String(now.getMinutes()).padStart(2, "0"),
        second: String(now.getSeconds()).padStart(2, "0"),
        day: String(now.getDate()).padStart(2, "0"),
        month: String(now.getMonth() + 1).padStart(2, "0"),
        monthName: bulanNama[now.getMonth()],
        year: now.getFullYear(),
        weekday: hariIndo[now.getDay()],
    };
}
```

### Contoh Penggunaan

```jsx
const now = getCurrentTimeInfo();
console.log(`${now.weekday}, ${now.day} ${now.monthName} ${now.year}`);
// Output: "Monday, 09 June 2025"
console.log(`Time: ${now.hour}:${now.minute}:${now.second}`);
// Output: "Time: 13:47:22"
```