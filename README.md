# Mawarstrip 🌸

Photobooth online sederhana — abadikan momen langsung dari browser, tanpa install apa-apa.

Dibuat oleh **Mutiara Mawar Tsalasah**.

## Fitur

- Akses kamera langsung dari browser
- Pilih jumlah pose (1–4 foto)
- Berbagai pilihan tema warna & frame strip
- Countdown otomatis + efek flash sebelum tiap jepretan
- Unduh hasil strip foto sebagai satu gambar JPG

## Cara Menjalankan

Buka `index.html` langsung di browser, atau jalankan lewat server lokal:

```
python -m http.server 8000
```

lalu buka `http://localhost:8000`.

> Catatan: akses kamera browser hanya berfungsi di alamat `https://` atau `http://localhost` — tidak akan berfungsi jika file dibuka langsung lewat `file://`.

## Teknologi

- HTML, CSS, JavaScript murni (tanpa framework, tanpa build step)
