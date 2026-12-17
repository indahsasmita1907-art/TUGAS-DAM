# Proyek Event Budaya Bali — dari Data Mentah sampai Dataset Final

BIFP-243 Akuisisi dan Manajemen Data · Program Studi Informatika INSTIKI  
Dosen: Dr. I Gede Totok Suryawan, S.Kom., M.T. · @igets.suryawan  

## Identitas Mahasiswa
- **Nama:** Ni Putu Indahning Sasmita
- **NIM:** 2501010104
- **Email:** indahsasmita1907@gmail.com
- **Program Studi:** Informatika (Konsentrasi Artificial Intelligence) — INSTIKI

> Seluruh data dalam proyek ini adalah **data contoh fiktif** untuk keperluan praktikum (tidak memuat data pribadi).

## Struktur Proyek
Folder dan berkas berikut dihasilkan secara berurutan dari proses transformasi (Pertemuan 9) hingga penyusunan dataset final dan dokumentasi (Pertemuan 10).

```text
Proyek_Event_Budaya_Bali/
|-- data/
|   |-- interim/
|   |   `-- event_budaya_bersih.csv          [input awal]
|   `-- processed/
|       |-- event_budaya_transformed.csv     [hasil pertemuan 9]
|       |-- dataset_event_budaya_v1.0.0.csv  [versi awal v1.0.0]
|       `-- dataset_event_budaya_v1.0.1.csv  [versi patch v1.0.1]
|-- docs/
|   |-- mapping_kategori.json                [normalisasi kategori]
|   |-- scaler_params.json                   [scaling numerik]
|   |-- catatan_transformasi.json            [catatan transformasi]
|   |-- data_dictionary.csv                  [kamus data]
|   |-- metadata.json                        [metadata & checksum]
|   `-- CHANGELOG.md                         [riwayat versi]
`-- README.md                                [panduan proyek]
```

## Urutan Proses

| No | Tahap | Masukan | Keluaran utama |
|---|---|---|---|
| 1 | Pertemuan 9 — Transformasi Data | `data/interim/event_budaya_bersih.csv` | `data/processed/event_budaya_transformed.csv` (26 kolom), wide/long, `docs/mapping_kategori.json`, `docs/scaler_params.json`, `docs/catatan_transformasi.json` |
| 2 | Pertemuan 10 — Dataset Final | `data/processed/event_budaya_transformed.csv` | `data/processed/dataset_event_budaya_v1.0.0.csv` & `v1.0.1.csv`, `docs/data_dictionary.csv`, `docs/metadata.json`, `docs/CHANGELOG.md` |

## Menjalankan di Google Colab
1. Buka [Google Colab](https://colab.research.google.com/) dan buat notebook baru.
2. Unggah berkas `event_budaya_bersih.csv` atau `event_budaya_bersih.xlsx` ke panel **Files**.
3. Jalankan sel kode secara berurutan mulai dari persiapan folder, transformasi (Pertemuan 9), hingga dokumentasi dan verifikasi (Pertemuan 10).
4. Pastikan hasil verifikasi menampilkan **13 dari 13 butir OK**.

## Aturan
- Data sumber asli (`data/raw/` atau `data/interim/`) **tidak boleh diedit atau ditimpa**.
- Jangan menulis API key atau password di notebook maupun repository GitHub.
- Nama berkas mengikuti format huruf kecil dengan garis bawah (*snake_case*) dan nomor versi `vX.Y.Z` untuk dataset final.
