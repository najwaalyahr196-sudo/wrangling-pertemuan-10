# Laporan Perbaikan — Pertemuan 10.ipynb (Najwa Alyah R, 25200022)

Notebook asli: `Pertemuan_10.ipynb` (Colab, 1 markdown + 11 sel kode).
Notebook hasil perbaikan: `Pertemuan_10_DIPERBAIKI.ipynb` (35 sel, Bagian A–J).
PPT acuan tahap berikutnya: `Wrangling_Part_10.pptx` (Evaluasi Kuantitatif Kualitas Data).

Notebook baru sudah diuji jalan sampai selesai tanpa error (data sintetis
dengan skema yang sama), dan fungsi Part 10-nya sudah dijalankan pada
**file asli yang di-upload** (`transaksi_bersih.csv` dkk.) — hasilnya ada di
bagian "Skor nyata" di bawah. Notebook yang diserahkan berisi kode tanpa
output, supaya dijalankan di Colab pada file yang sebenarnya.

## Ringkasan verdict per sel

| Sel lama | Isi | Verdict | Keterangan singkat |
|---|---|---|---|
| 1 | Muat mentah + bersih, `head()` + `info()` | DIPERBAIKI | `bersih` dimuat tapi tidak dipakai; path `/content/...` dicampur path relatif. Digabung ke Bagian B. |
| 2 | Muat ulang 4 file + konstanta | DIPERBAIKI | Import dan muat data diulang dari Sel 1. Konstanta `KODE_CABANG`, `BAYAR_BAKU`, `WAJIB` didefinisikan tapi **tidak pernah dipakai**. Sekarang dipakai di Bagian G dan J. |
| 3 | Muat `trx`/`plg`/`prd` + cabang SQLite + `nilai` | DIPERBAIKI | `trx` adalah muat ulang file yang sama dengan `bersih`. `dtype={"no_hp": str}` untuk kolom yang tidak ada di file. Sekarang `trx = bersih.copy()`. |
| 4 | Daftar tabel + baca `cabang` | DIPERBAIKI | Koneksi SQLite dibuka tanpa ditutup; `cabang` dibaca ulang. Sekarang memakai `with` dan dibaca sekali di Bagian B. |
| 5 | `jenis_pembeli` + segmen belanja | BENAR | Logika dan angka benar (Utama 98, Reguler 37, Pemula 15 = 150 pelanggan). Catatan: `pelanggan` tidak pernah kosong, jadi Umum = 0 — kolom ini tidak membedakan apa-apa di data ini. |
| 6 | Cohen's kappa (contoh a/b) | BENAR | Hitungan benar: kesepakatan 80%, kappa 0,68. Ini **data contoh 10 item**, bukan data transaksi. Perbaikan kecil: `p_e` memakai `fill_value=0`. |
| 7 | Merge inner/left/outer (contoh) | BENAR | 2 / 3 / 4 baris, benar. |
| 8 | `left_only` (contoh) | BENAR | T3 / P099 benar. |
| 9 | Merge nyata trx–produk–cabang–pelanggan | DIPERBAIKI | Gabungnya benar, **laporannya menyesatkan**: `indicator` hanya di merge terakhir (pelanggan), jadi `both 612` hanya membuktikan pelanggan cocok — produk dan cabang tidak terukur. Sekarang tiap merge punya indicator sendiri. |
| 10 | Concat per cabang, salah vs benar | BENAR (komentar salah) | Demonya benar (salah: 11 kolom, 94 cabang kosong; benar: 10 kolom, 612 baris). Komentarnya keliru: kode tidak "mengubah BBS menjadi BRB" — kodenya jalan **karena** datanya memang BRB. |
| 11 | Validasi merge promo | DIPERBAIKI | Niat benar, contoh cacat: `promo` berkunci kode `P006/P009`, sedangkan `trx["produk"]` berisi **nama** produk — tidak pernah cocok, jadi 612 baris bukan bukti join aman. Ditambah demonstrasi benar dengan kunci nama produk (tanpa validasi baris mengganda). |

## Bug di kode PPT Part 10 (sudah diperbaiki di Bagian J)

1. **Tanggal:** PPT memakai `format="%Y-%m-%d"`, padahal tanggal berisi jam
   (`2025-10-03 19:47:00`). Format itu mengubah semua tanggal berjam menjadi
   `NaT` (diuji). Diperbaiki menjadi `format="mixed"`.
2. **Produk:** PPT memakai `prd.set_index("kode")["harga"]`, padahal
   `produk_bersih.csv` kolomnya `id_produk, nama_produk, harga_satuan`
   (tidak ada `kode`/`harga`) — melempar `KeyError`. Diperbaiki menjadi
   pemetaan `nama_produk → harga_satuan`.
3. **Metode bayar:** PPT memakai `bayar.isin(["Tunai","QRIS","Transfer"])`,
   padahal kolom `bayar` berisi **nominal rupiah (int64)**. Hasilnya selalu
   0%. Di kode baru indikator ini menjadi "Tidak dapat dihitung" bila `bayar`
   numerik — kolom metode bayar memang tidak ada di dataset ini.
4. **Target sebagai list posisi** (`[99, 100, 99, ...]`) diganti pemetaan
   berdasarkan nama indikator, supaya tidak geser diam-diam.
5. **`to_csv` tanpa `mkdir`** — folder tujuan dibuat dulu supaya tidak gagal.
6. **DQI PPT salah bila ada indikator NaN.** Rumus PPT membagi dengan total
   bobot 100 walau suatu dimensi tidak dapat dihitung, sehingga DQI
   terhitung lebih rendah dari seharusnya. Kode baru mengeluarkan bobot
   dimensi NaN dari penyebut (DQI sebelum 84,59 / sesudah 87,36 — bukan
   71,90 / 74,25 seperti rumus PPT mentah).

## Skor nyata — file asli (SEBELUM vs SESUDAH)

Dihitung dengan `ukur_kualitas()` yang sudah diperbaiki, pada
`data_transaksi_2025.csv` (mentah, 612 baris) dan `transaksi_bersih.csv`
(612 baris) + `produk_bersih.csv` + `pelanggan_bersih.csv` + `toko.db`.
Notebook baru sudah dijalankan pada file-file ini dan lulus tanpa error.

| Dimensi | Indikator | Sebelum (%) | Sesudah (%) | Target PPT | Status |
|---|---|---|---|---|---|
| Kelengkapan | Sel kolom wajib terisi | 100,00 | 100,00 | 99 | Tercapai |
| Validitas | Tanggal ISO tahun 2025 | 100,00 | 100,00 | 100 | Tercapai |
| Validitas | Jumlah bulat > 0 | 96,90 | 96,90 | 99 | Belum |
| Validitas | Harga berupa angka > 0 | 97,06 | 97,06 | 99 | Belum |
| Konsistensi | Kode cabang baku | 68,95 | 84,64 | 100 | Belum |
| Konsistensi | Metode bayar baku | Tidak dapat dihitung | Tidak dapat dihitung | 95 | — |
| Keunikan | `id_trx` unik | 96,41 (590/612) | 96,41 (590/612) | 100 | Belum |
| Integritas | Produk ada di katalog | **0,00** | **0,00** | 99 | Belum |
| Integritas | Pelanggan ada di master | 100,00 | 100,00 | 99 | Tercapai |
| Akurasi | Harga = harga katalog | Tidak dapat dihitung | Tidak dapat dihitung | 99 | — |

**DQI sebelum = 84,59 → sesudah = 87,36** (naik 2,77 poin; 2 indikator yang
tidak dapat dihitung dikeluarkan dari penyebut bobot — lihat perbaikan DQI
di bawah). PPT mengklaim DQI sesudah 99,87. Jangan pakai angka PPT sebagai hasil.

**Satu-satunya perbaikan nyata: kode cabang.** Dari mentah ke bersih, hanya
96 sel yang berubah — semuanya di kolom `cabang` (`Tgl` 62 → `TGL`,
`Slw` 34 → `SLW`). Jumlah/harga negatif, `id_trx` duplikat, dan produk yang
tidak ada di katalog **tidak berubah sama sekali**. Retensi baris 100%
(612/612 — tidak ada duplikat baris penuh) dan retensi nilai 100%
(Rp136,08 juta → Rp136,08 juta).

## 4 temuan dari file asli — ini yang harus diputuskan kelompok

1. **Produk tidak ada yang cocok dengan katalog (0/612).** Transaksi berisi
   7 produk sembako (Beras Premium 5kg, Minyak Goreng 2L, Susu UHT 1L,
   Mie Instan Dus, Gula Pasir 1kg, Kopi Bubuk 200g, Teh Celup Pack),
   sedangkan `produk_bersih.csv` berisi 13 produk lain (Blender, Botol Minum,
   Headset, …) dengan `id_produk` PRD-001–PRD-013. Kemungkinan file produknya
   salah / dari dataset lain. Selama ini belum dibetulkan, integritas dan
   akurasi tidak bisa dihitung — bukan salah kodenya.
2. **Cabang BRB vs BBS (94 baris).** Master `toko.db` memakai BBS (Brebes),
   transaksi memakai BRB. Konsistensi cabang sesudah hanya 84,64%.
   Putuskan mana yang benar sebelum laporan ditulis.
3. **File "bersih" masih kotor.** Jumlah negatif 19 baris, harga negatif
   18 baris, bayar negatif 37 baris; `id_trx` duplikat 22 ID (590 unik dari
   612, tanpa duplikat baris penuh). Validitas jumlah/harga ~97%, bukan 100%
   seperti klaim PPT. Retensi baris dari unik = 612/600 = **102%** — di atas
   100% justru menandakan duplikat belum dibuang.
4. **File mentah sudah ditambahkan (2026-12-03).** `data/data_transaksi_2025.csv`
   kini ada di repo, jadi perbandingan sebelum–sesudah di Bagian J.2 sudah
   bisa dijalankan — hasilnya ada di tabel di atas.

## Yang berubah di notebook baru (struktur)

- **A. Setup** — import sekali, path sekali, konstanta sekali; data dimuat
  dari GitHub (`raw.githubusercontent.com/.../data/`) dengan fallback ke
  file lokal `/content` bila unduhan gagal.
- **B. Muat data** — 5 file, koneksi SQLite memakai `with`, `trx = bersih.copy()`.
- **C. Pemeriksaan awal** — duplikat, kode cabang mentah/bersih/master,
  `bayar` vs `jumlah*harga`.
- **D–I.** Sel 5–11 yang lama, diperbaiki sesuai tabel di atas.
- **J. Part 10** — `ke_angka()` + `ukur_kualitas()` (10 indikator),
  skor sebelum–sesudah + target, kelengkapan per kolom, grafik,
  DQI + bobot, retensi baris **dan** retensi nilai, simpan `skor_kualitas.csv`,
  dan panduan menafsirkan hasil (J.8, diisi setelah kode dijalankan).
