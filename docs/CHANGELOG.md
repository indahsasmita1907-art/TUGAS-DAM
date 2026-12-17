# CHANGELOG Dataset Event Budaya

Format mengikuti Keep a Changelog; versi mengikuti Semantic Versioning (MAJOR.MINOR.PATCH).

## [1.0.1] - 2026-12-17
### Diperbaiki (PATCH)
- Nilai kolom `hari` diubah ke Bahasa Indonesia (Senin-Minggu) tanpa mengubah skema kolom.

## [1.0.0] - 2026-12-17
### Ditambahkan
- Rilis awal hasil transformasi Pertemuan 9: 150 record, 26 kolom.
- Dokumentasi `data_dictionary.csv`, `metadata.json`, `mapping_kategori.json`, `scaler_params.json`, dan `catatan_transformasi.json`.

## Skenario Kenaikan Versi
- **PATCH (1.0.1):** Perbaikan nilai (misal: nama hari ke Bahasa Indonesia) tanpa ubah struktur kolom.
- **MINOR (1.1.0):** Menambah kolom turunan baru atau baris transaksi event baru.
- **MAJOR (2.0.0):** Menghapus kolom atau mengganti nama kolom sehingga tidak kompatibel dengan versi lama.
