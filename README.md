# Maps

Halaman web peta citra satelit untuk mencari tempat, menandai titik, dan membuat **usulan titik tanam kelapa sawit** sesuai pedoman budidaya.

Buka online: https://palong-url.github.io/Maps/ (setelah GitHub Pages dinyalakan)

## Cara pakai (untuk orang awam)

Buka halamannya, lalu ikuti **5 langkah** di panel samping. Saat pertama dibuka, ada panduan singkat. Bisa dibuka lagi lewat tombol **Cara pakai**.

1. **Lokasi**: cari nama desa, pakai lokasi HP, atau lihat contoh.
2. **Batas**: tekan *Mulai menggambar*, klik setiap sudut kebun, lalu tekan *Selesai*.
3. **Larangan** (boleh dilewati): sungai dicari otomatis. Bisa juga gambar sungai dan area yang tidak ditanami (rumah, makam, jurang).
4. **Jarak**: pilih Standar (±143 pohon/ha) atau pilihan lain.
5. **Hasil**: jumlah bibit, luas, dan jumlah baris. Titik hijau di peta = satu bibit. Hasilnya bisa diunduh.

Tab **Tandai titik** dipakai untuk menaruh titik merah bebas (gudang, pondok, pintu masuk).

## Rencana Tanam Sawit: detail teknis

1. **Gambar area**: klik sudut-sudut batas kebun di peta, lalu klik **Selesai**.
2. **Pilih jarak tanam** (pola segitiga sama sisi). Pilihan kerapatan mengikuti Tabel 14 Lampiran Permentan No. 131/Permentan/OT.140/12/2013:

   | Kerapatan | Dalam barisan × antar barisan |
   |---|---|
   | ±143 pohon/ha (default) | 9,10 × 7,70 m |
   | ±136 pohon/ha | 9,20 × 7,97 m |
   | ±130 pohon/ha | 9,42 × 8,16 m |
   | ±128 pohon/ha | 9,50 × 8,23 m |
   | ±148–150 pohon/ha (daerah endemik Ganoderma) | 8,77 × 7,60 m |

   Arah barisan default Utara–Selatan (0°), bisa diubah.
3. **Sempadan sungai**: default 100 m (sungai besar) dan 50 m (sungai kecil). Angka ini mengikuti Permen PUPR No. 28/PRT/M/2015 Pasal 6 untuk sungai tidak bertanggul di luar kawasan perkotaan. Sungai bisa digambar manual, atau diambil otomatis dari OpenStreetMap (bersama data jalan).
4. **Zona larangan**: gambar area yang tidak ditanami (rumah, kuburan, jurang, gambut tebal, kawasan lindung, dll.).
5. Klik **Buat titik tanam**. Titik hijau adalah usulan lokasi pokok sawit. Hasilnya bisa diunduh sebagai GeoJSON (titik + area + sungai + zona) untuk dibuka di QGIS atau Google Earth Pro.

> **Batasan**: alat bantu perencanaan, bukan pengganti survei lapangan. Belum memperhitungkan kemiringan lereng, ketebalan gambut, status kawasan (APL/kawasan hutan), dan garis sempadan yang ditetapkan pemerintah daerah. Sempadan dihitung dari garis tengah sungai. Untuk sungai lebar, tambahkan ½ lebar sungai. Jarak dari batas area dan dari jalan adalah asumsi yang bisa diubah, bukan angka dari peraturan.

## Fitur lain

- **Cari lokasi**: nama tempat, alamat, atau koordinat (`-6.5547, 106.7256`).
- **Titik merah**: klik di peta untuk menandai, beri nama, unduh GeoJSON.
- Semua data tersimpan di browser yang dipakai. Unduh GeoJSON sebagai cadangan.

## Sumber

- Permentan No. 131/Permentan/OT.140/12/2013 tentang Pedoman Budidaya Kelapa Sawit yang Baik
- Permen PUPR No. 28/PRT/M/2015 tentang Penetapan Garis Sempadan Sungai dan Garis Sempadan Danau
- Peta: [Leaflet](https://leafletjs.com/), citra Esri World Imagery, © kontributor OpenStreetMap (Nominatim, Overpass), [Turf.js](https://turfjs.org/)
