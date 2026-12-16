# Maps

Halaman web peta citra satelit yang bisa dipakai untuk mencari tempat dan menandai titik (titik merah).

Buka online: https://palong-url.github.io/Maps/ (setelah GitHub Pages dinyalakan)

## Fitur

- **Cari lokasi**: ketik nama tempat, alamat, atau koordinat (mis. `-6.5547, 106.7256`), lalu tekan **Cari**.
- **Tandai titik**: klik di peta untuk menaruh titik merah. Klik titiknya untuk memberi nama atau menghapusnya.
- **Daftar titik**: semua titik muncul di panel samping. Klik salah satunya untuk langsung menuju ke sana.
- **Mode tandai ON/OFF**: matikan kalau hanya ingin menggeser peta tanpa menambah titik.
- **Unduh (GeoJSON)**: simpan semua titik sebagai file `.geojson` yang bisa dibuka di QGIS, Google Earth Pro, atau geojson.io.
- **Pilihan tampilan**: Satelit atau Peta biasa, dengan label nama tempat yang bisa dinyalakan.

Titik tersimpan otomatis di browser yang dipakai. Kalau membuka di browser/perangkat lain, atau riwayat browser dihapus, titiknya tidak ikut. Pakai **Unduh (GeoJSON)** untuk menyimpan cadangannya.

## Mengganti lokasi awal peta

Di `index.html`, ubah baris:

```js
const AWAL = [-6.5547, 106.7256]; // IPB Dramaga
```

## Sumber data

- Library peta: [Leaflet](https://leafletjs.com/)
- Citra satelit & label: Esri World Imagery
- Peta biasa & pencarian: © kontributor OpenStreetMap (Nominatim)

## Menyalakan GitHub Pages

**Settings → Pages → Source: Deploy from a branch → Branch: `main` / `(root)` → Save**.
