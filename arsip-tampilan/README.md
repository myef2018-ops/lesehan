# Arsip Tampilan Lesehan

- `index-lama-2026-12-19.html` — salinan utuh beranda Lesehan sebelum tampilan majalah dipasang (19 Desember 2026).

## Cara menampilkan lagi tampilan lama

1. Salin berkas arsip menimpa beranda: `cp arsip-tampilan/index-lama-2026-12-19.html index.html`
2. Perbarui panel Mutiara hari ini dan Kalimat penyemangat di index.html ke edisi hari itu (cron 05.00 akan mengeditnya lagi keesokan paginya).
3. Jalankan generator halaman sendiri: `python3 ~/workspace/lesehan-pages/generate_pages.py`
4. Commit dan push ke main; deploy berjalan otomatis.
