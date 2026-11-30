# Fragrans

Toko parfum online sederhana, dibuat dengan HTML, CSS, dan JavaScript tanpa
framework.

![Halaman utama](docs/screenshot.png)

## Fitur

- Halaman Home, Shop (pria dan wanita), About, Contact, dan Cart.
- Isi tiap halaman dimuat dengan `fetch`, jadi header dan navigasi tidak ikut
  dimuat ulang saat pindah halaman.
- Keranjang belanja: tambah produk, ubah jumlah, dan hapus item.
- Tampilan responsif dengan menu yang bisa dibuka-tutup di layar kecil.

## Menjalankan

Karena halaman dimuat dengan `fetch`, proyek ini perlu dibuka lewat server lokal,
bukan langsung dari file. Contohnya:

```bash
npx http-server .
```

Lalu buka http://localhost:8080/html/index.html.

## Struktur

```
html/    halaman-halaman (index.html sebagai kerangka)
css/     style.css
js/      script.js (navigasi dan keranjang) dan skrip per halaman
images/  foto produk
```

Lisensi MIT.
