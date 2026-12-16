# Maps

Halaman web sederhana yang menampilkan peta citra satelit dari Google Maps.

## Cara mengganti lokasi

Buka `index.html`, lalu ubah bagian `src` pada `<iframe>`:

```
https://maps.google.com/maps?q=LINTANG,BUJUR&t=k&z=16&output=embed
```

- `q` diisi koordinat lokasi (contoh: `-6.5547,106.7256`)
- `t=k` membuat tampilannya satelit (hapus untuk peta biasa)
- `z` mengatur zoom (1–20)

## Melihat hasilnya online

Aktifkan GitHub Pages: **Settings → Pages → Source: Deploy from a branch → Branch: `main` / `(root)` → Save**.
Setelah 1–2 menit, halaman bisa dibuka di `https://palong-url.github.io/Maps/`.
