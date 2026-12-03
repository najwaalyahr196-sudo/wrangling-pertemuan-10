# Data Wrangling — Pertemuan 10

Notebook Pertemuan 10 (Najwa Alyah R — 25200022) yang sudah diperbaiki dan
dilanjutkan ke Part 10: Evaluasi Kuantitatif Kualitas Data.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/najwaalyahr196-sudo/wrangling-pertemuan-10/blob/main/Pertemuan_10_DIPERBAIKI.ipynb)

## Cara pakai (untuk semua anggota kelompok)

1. Klik badge **Open in Colab** di atas.
2. Jalankan semua sel dari atas ke bawah (**Runtime → Run all**).
   Data dimuat otomatis dari folder `data/` di repo ini, jadi **tidak perlu
   upload file manual** lagi.
3. Kalau ada file yang diperbarui di repo, cukup **Runtime → Restart and run all**.

## Isi repo

| File | Keterangan |
|---|---|
| `Pertemuan_10_DIPERBAIKI.ipynb` | Notebook utama (Bagian A–J). Sel 1–11 lama diperbaiki + Part 10. |
| `LAPORAN_PERBAIKAN.md` | Laporan perbaikan per sel + skor nyata + 4 temuan dari file asli. |
| `data/transaksi_bersih.csv` | Data bersih (612 baris). |
| `data/produk_bersih.csv` | Katalog produk (13 baris). |
| `data/pelanggan_bersih.csv` | Master pelanggan (150 baris). |
| `data/toko.db` | SQLite, tabel `cabang` (4 baris). |
| `data/cabang.csv` | Isi tabel `cabang`, cadangan bila `toko.db` tidak terbaca. |

## Yang masih kurang — tolong dilengkapi

- **`data/data_transaksi_2025.csv` (file mentah) belum ada di repo.**
  Tanpa file ini, perbandingan sebelum–sesudah di Bagian J.2 tidak bisa
  dijalankan. Tambahkan file mentah dari Colab ke folder `data/`.
- **Keputusan kelompok (lihat `LAPORAN_PERBAIKAN.md`):**
  1. Produk transaksi (7 sembako) tidak ada yang cocok dengan katalog produk
     (13 produk lain) — apakah file produknya salah?
  2. Kode cabang Brebes: BRB (di transaksi, 94 baris) atau BBS (di master)?
  3. File "bersih" masih berisi jumlah/harga negatif dan 22 `id_trx` duplikat.

## Catatan

Angka contoh di PPT Part 10 (misalnya DQI sesudah 99,87) **bukan** hasil dari
file-file ini — skor nyata dari file asli adalah **DQI sesudah 87,36**
(lihat `LAPORAN_PERBAIKAN.md`). Jalankan notebook dan pakai angka hasil
hitungnya, jangan salin angka PPT.
