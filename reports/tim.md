# Laporan tim, Kelompok 6 Aksara Data, kasus 06 melek aksara (SDG 4.6.1)

Satu dokumen bersama, enam bagian. Angka harus dapat ditarik ulang dari `data/silver`, `data/gold`,
dan `log-keputusan.csv` yang sudah di-*commit*.

## Ringkasan

Kasus 06 membahas angka melek aksara penduduk usia 15 tahun ke atas (SDG 4.6.1) dari tiga seri:
`var1458` (total per provinsi, BPS), `tabel:sdg4_amh_rinci` (sembilan rincian daerah dan jenis kelamin,
BPS), dan `SE.ADT.LITR.ZS` (pembanding nasional, World Development Indicators). Pipeline menghasilkan
Silver 5.762 baris dan panel Gold provinsi x periode x indikator 5.814 baris (38 provinsi x 17 tahun x
9 indikator), 5.169 di antaranya terisi dan 0 missing sejati. Temuan utama tentang kualitas data: dari 427
pasangan sel total, 34 berbeda antara `var1458` dan tabel rinci, semuanya pada tahun 2017, sehingga
`var1458` dipilih sebagai sumber kanonik dan selisihnya dilaporkan, tidak disamakan paksa (K-003, K-029).
Sebanyak 463 baris Silver diberi tanda anomali, namun tidak ada yang terbukti sebagai galat input
sehingga tidak ada nilai yang diubah (K-006, K-007).

## Data dan lineage

Data mentah Kasus 06 berjumlah 9 berkas di `data/raw/MANIFEST.csv`, masing-masing dengan ukuran byte dan
SHA-256. Lima berkas berasal dari BPS (snapshot 2026-10-17): `bps/2026-10-17/sdg4_amh.csv`,
`sdg4_amh_rinci.csv`, `json/sdg4_amh.json`, `json/sdg4_amh_rinci.json`, dan `manifest_asal.json`. Empat
berkas berasal dari WDI (snapshot 2026-10-20): `wdi/2026-10-20/data/kelompok-03-hal-01.json` dan tiga
berkas metadata. Pembaca ekstraksi membaca 8 berkas data dan menghasilkan 13.110 baris mentah dalam dua
format (CSV dan JSON).

Setiap baris Silver dapat ditelusuri ke berkas asalnya lewat dua kolom: `_berkas_raw` (jalur relatif berkas
di dalam `data/raw/`) dan `_sha256_raw` (64 karakter heksadesimal dari fungsi `sha256_raw()` di
`src/common/manifest.py`, cocok dengan `MANIFEST.csv`). Keduanya menjadi bagian dari kunci unik Silver.

Sumber Silver untuk dua seri BPS adalah CSV pratampil, sedangkan JSON BPS dipakai untuk uji silang (K-017). JSON var1458 identik dengan CSV pada 427 dari 427 sel.
Pembaca JSON tabel rinci semula gagal uji silang (6.150 baris, header ikut terbaca), lalu diperbaiki
(K-022) dan kini identik dengan CSV pada 5.967 dari 5.967 sel. Belum dilakukan tarik ulang API setelah
snapshot 17 sampai 20 Oktober 2026, sehingga seluruh angka mengacu pada snapshot itu.

Silver dan seluruh tabel Gold juga dimuat ke SQLite (`data/warehouse.db`) lewat DDL berkunci primer
(`sql/silver_schema.sql`, `sql/gold_schema.sql`) saat `python pipeline.py` dijalankan; berkas `.db` tidak
di-*commit*. SQLite dipilih karena tanpa peladen, ada di pustaka standar Python, mendukung tipe kolom tegas
serta kunci primer komposit yang mencegah baris ganda, dan memudahkan kueri relasional lintas tabel.
Format dokumen JSON tetap cocok untuk lapisan Bronze karena menjaga struktur asli API, sedangkan tabel
relasional berkunci primer dan Parquet lebih tepat untuk Silver dan Gold yang butuh skema tegas dan kueri
analitik.

## Masalah data dan penanganannya

| Masalah | Baris terdampak | Keputusan | Alternatif yang ditolak | Id log |
|---|---|---|---|---|
| Wilayah: ejaan nama beda antartabel, pemekaran provinsi | 306 baris tabel rinci dipetakan lewat kamus | Kode BPS 2 digit x 100 pada tata 38 provinsi 2025; nama tak dikenal menghentikan proses | Pemetaan lewat nama bebas, fuzzy, atau manual per baris | K-001, K-002 |
| Wilayah: baris nasional Indonesia (9999) | 178 baris Silver (165 BPS, 13 WDI) | Tetap di Silver, dipisah dari grid provinsi di Gold, dipakai tabel nasional dan rekonsiliasi | Menjadikan 9999 wilayah ke-39 di grid provinsi | K-005, K-018, K-026, K-032 |
| Sel kosong (missing) | 686 sel grid; 698 baris tanpa nilai tidak masuk Silver | Dibagi empat jenis: belum ada wilayah, belum terbit, tidak berlaku, missing sejati (0); tanpa imputasi | Interpolasi, nilai provinsi induk, rata-rata nasional, menghapus provinsi baru | K-004, K-016, K-030 |
| Outlier | 463 baris bertanda; 441 outlier asli, 0 galat input | Ditandai di kolom `kategori_anomali`, nilai tidak diubah; hanya galat input yang boleh diperbaiki | Menghapus atau mengganti dengan interpolasi atau winsorizing | K-006, K-007, K-019, K-034 |
| Patahan seri | 20 baris patahan (13 metode, 7 wilayah) | Dijelaskan dan dipertahankan | Membuang atau memperhalus lonjakan | K-006 |
| Duplikat dan revisi antar dua tabel | 34 dari 427 sel total berbeda (2017); 593 baris Silver tidak terpilih di Gold | Angka sama dianggap konfirmasi, angka beda disimpan beserta sumbernya; Gold memuat tepat satu nilai per sel dengan `var1458` untuk 2014 sampai 2025 | Membuang salah satu baris atau merata-ratakan keduanya | K-003, K-008, K-023, K-024, K-029 |
| Format dan satuan | 427 + 5.322 + 13 baris diberi satuan baku persen; 5.322 baris rincian dienkode | Satuan baku `persen`, kode SDG 4.6.1, periode tahunan; rincian dari daerah x jenis kelamin jadi 9 nilai | Satuan kosong atau disalin tanpa bukti; menyimpan label asli BPS | K-009, K-010, K-011, K-014, K-015 |

Pada penetapan seri kanonik, penanganan sel kosong, dan anomali, var1458 ditetapkan sebagai sumber kanonik angka total 2014 sampai 2025 sedangkan tabel rinci dipakai untuk rincian daerah dan jenis kelamin serta total 2009 sampai 2013 dengan pencatatan selisih tanpa menghapus baris (K-003), disertai aturan deduplikasi dua snapshot tanpa membuang atau merata-ratakan pasangan yang berbeda (K-008). Sel kosong pada grid 38 provinsi dipilah menjadi empat jenis (belum ada wilayah, belum terbit, tidak berlaku, dan missing sejati) tanpa imputasi (K-004), baris tanpa nilai seperti 645 sel tabel rinci bertanda tanda hubung di HTML dan 53 tahun WDI tanpa pengamatan tidak masuk ke Silver (K-016), serta 463 baris diberi label kategori_anomali (441 outlier_asli, 13 patahan_metode, 7 patahan_wilayah, dan 2 revisi_snapshot) tanpa mengubah nilai asli maupun melakukan perbaikan atau imputasi lonjakan (K-006, K-007, K-019).

Pada standarisasi metadata, periode, rincian, dan validasi dasar, satuan baku ditetapkan menjadi persen (huruf kecil) dengan kode SDG 4.6.1 dan jenis_periode tahunan tanpa agregasi periode di Silver (K-009 sampai K-014, K-021), menolak penggunaan %, Persen, nilai kosong/tidak_ada, kode 4.6.2, atau pemaksaan agregasi periode lain. Kolom rincian pada tabel rinci dienkode dari kombinasi daerah dan jenis kelamin menjadi sembilan nilai (serta kolom tambahan daerah dan jenis_kelamin), sedangkan var1458 dan WDI menggunakan total (K-015), dan seluruhnya dikawal validasi dasar Pandera pada lapisan Silver (K-020) dengan menolak penundaan validasi maupun penyamaan paksa selisih.

## Integrasi dan rekonsiliasi

Rekonsiliasi membandingkan seri BPS dengan seri WDI memakai selisih seri A dikurangi seri B (persen, dua
desimal), tanpa menghapus atau memaksakan kesamaan nilai. Hasilnya ada di `reports/pasangan_rekonsiliasi.md`
dan `data/gold/`:

| Pasangan | Irisan | Cocok | Berbeda | Selisih mutlak maksimum |
|---|---|---|---|---|
| p1: tabel rinci vs `var1458` (total, semua provinsi) | 12 tahun (2014 sampai 2025) | 427 | 34 (semuanya 2017) | 1,91 (median 0,2) |
| p2: `var1458` vs WDI (Indonesia, 9999) | 5 tahun (2014, 2015, 2016, 2018, 2020) | 5 | 0 | 0,0 |
| p3: tabel rinci vs WDI (Indonesia, 9999) | 8 tahun (2009 sampai 2011, 2014 sampai 2016, 2018, 2020) | 8 | 1 (2010) | 0,59 |

Tabel rekonsiliasi Gold memuat 617 baris yang diberi kategori selisih: metode berbeda (393), cakupan
berbeda (185), definisi berbeda (5), dan belum terjelaskan (34). Yang belum terjelaskan adalah 34 sel
tahun 2017 pada p1. Selisih ini terjadi antar dua tabel dari satu tanggal unduh BPS (2026-10-17), jadi
ini bukan revisi antar-tanggal unduh; penyebab pastinya belum dikonfirmasi ke dokumentasi BPS.

Rekonsiliasi Kasus 06 pada lapisan Gold membandingkan seri BPS (tabel:sdg4_amh_rinci dari bps/2026-10-17/sdg4_amh_rinci.csv dan var1458 dari bps/2026-10-17/sdg4_amh.csv) dengan seri WDI (SE.ADT.LITR.ZS dari wdi/2026-10-20/data/kelompok-03-hal-01.json) menggunakan selisih seri A dikurangi seri B dalam persen (dua desimal) tanpa menghapus atau memaksakan kesamaan nilai. Pada pasangan p1_rinci_vs_var1458 (rincian total, seluruh wilayah, 12 tahun beririsan 2014 sampai 2025), terdapat 427 pasangan cocok dan 34 pasangan berbeda dengan selisih mutlak maksimum 1,91 serta median 0,2 (tahun berselisih tercatat 2017), yang mencerminkan perbedaan antar-tabel dalam satu tanggal unduhan BPS (2026-10-17) dan selaras dengan istilah revisi_snapshot pada log (K-006 dan K-008) alih-alih revisi antar-tanggal unduh. Pada pasangan p2_var1458_vs_wdi (wilayah Indonesia kode 9999, rincian total, 5 tahun beririsan 2014, 2015, 2016, 2018, dan 2020), seluruh 5 pasangan cocok tanpa selisih (maksimum dan median 0,0), sedangkan pada pasangan tambahan p3_rinci_vs_wdi (wilayah Indonesia kode 9999, rincian total, 8 tahun beririsan 2009 sampai 2011, 2014 sampai 2016, 2018, dan 2020) tercatat 8 pasangan cocok dan 1 perbedaan sebesar 0,59 pada tahun 2010, sementara bukti lanjutan seperti manifest_asal.json, metadata WDI, dan analisis revisi arsip WDI disiapkan untuk tahap lanjutan.

## Validasi dan reproduksibilitas

`python pipeline.py` menjalankan ekstraksi, Silver, Gold, validasi, lalu pemuatan ke SQLite. Validasi
terdiri dari 9 aturan dan semuanya lolos pada `main` (`reports/validasi.md`):

| Aturan | Hasil |
|---|---|
| `skema_dan_rentang_0_100` | 5.762 baris, rentang 43,12 sampai 99,98 |
| `keunikan_kunci_silver` | 0 duplikat kunci |
| `konsistensi_satuan_seri` | 3 seri bersatuan tunggal |
| `satu_total_kanonik_prov_tahun` | 580 sel kanonik, 0 ganda |
| `laporan_selisih_rinci_ringkas` | 34 dari 427 sel berselisih (tahun 2017) |
| `gold_kunci_panel_unik` | 0 duplikat kunci |
| `gold_satuan_satu_per_indikator` | 9 indikator bersatuan tunggal |
| `gold_setiap_sel_punya_pasangan_silver` | 580 sel terisi diperiksa, 0 tanpa pasangan Silver |
| `rekonsiliasi_kategori_baris_berpasangan` | 432 baris berpasangan diperiksa, 0 kategori tidak sah |

Waktu dari nol: unduh data ditambah `python pipeline.py` selesai dalam 4,94 detik pada rekaman demo
Sprint 2 (laptop anggota, Windows, Python 3.13), jauh di bawah batas 15 menit. Rincian per tahap pada
`main`: ekstraksi 0,1 detik, Silver 1,7 detik, Gold 0,4 detik, validasi 0,2 detik, SQL 0,3 detik.
Seed 0 dan `data_hash` tercatat di setiap `results/<nim>/metrics.json`.

Perintah reproduksi (sama dengan README):

```bash
git clone <url-repo-tim> && cd <nama-repo>
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python unduh_data.py --kasus 6
python pipeline.py
python -m src.common.skema data/silver/silver.parquet
```

Keterbatasan yang tersisa:

- Analisis revisi arsip WDI antar rilis dan perbandingan pandas dengan DuckDB atau Dask belum dikerjakan.
- Alasan memilih SQLite dijelaskan di laporan ini, tetapi belum tercatat sebagai entri tersendiri di
  `log-keputusan.csv`.
- Validasi kategori hanya memeriksa `rekonsiliasi.parquet`; tiga tabel pasangan p1 sampai p3 belum
  diperiksa dengan aturan yang sama.
- Penyebab patahan seri sekitar 2013 dan 2014 serta 34 sel tahun 2017 belum diverifikasi ke
  dokumentasi BPS.
- Seluruh angka mengacu pada snapshot 2026-10-17 (BPS) dan 2026-10-20 (WDI); belum ada tarik ulang API.

## Pembagian kerja

| Anggota | NIM | Komponen | Tugas sampingan dan Sprint 2 | Bagian laporan yang ditulis |
|---|---|---|---|---|
| Gathfan Nadif Ali | 124450001 | Profil dan pembersihan, Koordinator | Klasifikasi anomali dan deduplikasi (K-006 sampai K-008); aturan satu nilai per sel Gold (#27, K-023 sampai K-029); pemulihan panggilan Gold (PR #35); Sprint Goal, Log, dan demo | Ringkasan; Masalah data; Pembagian kerja |
| Aqila Zayyan Salsabil | 124450014 | Validasi dan dokumentasi (Reproduksi dan Demo) | Validasi dasar Silver (K-020), data dictionary, aturan validasi Gold dan rekonsiliasi (#32), uji reproduksi dan demo (#36) | Validasi dan reproduksibilitas |
| Felisya Nabila Putri Nugroho | 124450104 | Ekstraksi | Pembaca BPS dan WDI dengan lineage, tabel nasional Gold (#29), pemuatan SQL (#30) | Data dan lineage |
| Afriza Azmi | 124450110 | Integrasi, penyimpanan, skala | Rekonsiliasi Gold p1 sampai p3, penyiapan basis data, merge ke main (#34) | Integrasi dan rekonsiliasi |
| Jona Timothy Ogatse Panjaitan | 124450121 | Transformasi dan panel | Standardisasi satuan dan rincian (K-009 sampai K-019), perbaikan pembaca JSON (K-022), panel Gold (#28, K-030 sampai K-036) | Masalah data (format dan panel) |

Catatan: baris tiap anggota diperiksa oleh anggota yang bersangkutan sebelum laporan ini difinalkan.
