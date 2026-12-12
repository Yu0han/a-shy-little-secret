# A shy little secret

Halaman confess imut: kelinci pemalu memeluk hati yang berdetak, kata-kata manis muncul seperti gelembung chat, lalu pertanyaan "Will you be mine?" dengan tombol **No** yang kabur setiap mau diklik.

- Penerima mengisi namanya sendiri sebelum masuk.
- Musik latar dari `lagu.mp3` (ganti file ini untuk mengganti lagu). Kalau gagal dimuat, musik buatan Web Audio dipakai sebagai cadangan.
- Satu file `index.html`, tidak perlu build. Bisa dibuka di HP maupun laptop.

## Mengubah kata-kata

Buka `index.html`, cari `const lines=[` lalu ganti kalimatnya. Petunjuk saat tombol No dikejar ada di baris `runaway(`.

## Menjalankan di komputer

```
python3 -m http.server 8000
```

lalu buka http://localhost:8000.

## Online-kan dengan GitHub Pages

Settings → Pages → Source: *Deploy from a branch*, pilih `main` dan folder `/ (root)`.
