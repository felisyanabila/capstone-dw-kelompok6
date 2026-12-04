# Capstone Data Wrangling — Kelompok 6 (Kasus 06: Melek Aksara)

Repositori proyek **Capstone Data Wrangling: Indikator SDG Indonesia dari Banyak Sumber** (Program Studi Sains Data ITERA, Data Science Workbench). Proyek ini mengintegrasikan, membersihkan, memvalidasi, dan merekonsiliasi indikator **Angka Melek Huruf (AMH) / Melek Aksara** tingkat provinsi dan nasional di Indonesia dari lapisan mentah (*Bronze*) hingga panel siap analisis (*Gold*) dan basis data SQL.

## Pertanyaan Utama yang Dijawab
1. Bagaimana tren dan distribusi Angka Melek Huruf (AMH) antarprovinsi di Indonesia pada susunan 38 provinsi serta perbandingan antara wilayah perkotaan, perdesaan, dan jenis kelamin?
2. Bagaimana menyelaraskan perbedaan cakupan tahun, definisi, dan metode antar sumber data (BPS rinci, BPS ringkas `var1458`, dan World Development Indicators / WDI) menjadi satu tabel panel Gold yang tervalidasi dan terdokumentasi jejak sumbernya (*lineage*)?

## Sumber Data & Alur Pipeline
`Bronze (data/raw/)` → `Silver (data/silver/silver.parquet)` → `Gold Panel & Nasional (data/gold/)` → `SQLite Warehouse (data/warehouse.db)` → `Validasi & Rekonsiliasi (reports/)`

- **Sumber Data (Bronze):** Snapshot dataset resmi pada `data/raw/` (diunduh melalui `unduh_data.py --kasus 6` dengan verifikasi SHA-256 terhadap `data/raw/MANIFEST.csv`), meliputi data Badan Pusat Statistik (BPS tabel SDG4 AMH rinci dan seri ringkas `var1458`) serta World Bank (WDI).
- **Lapisan Silver (`data/silver/silver.parquet` — `5.762 baris`):** Penyeragaman ke skema standar (`sumber`, `seri_kode`, `wilayah_kode`, `nama_wilayah`, `periode`, `jenis_periode`, `rincian`, `nilai`, `satuan`, `_berkas_raw`, `_sha256_raw`), pemetaan wilayah 38 provinsi, serta penandaan anomali (`463 baris`).
- **Lapisan Gold (`data/gold/`):**
  - `panel_provinsi.parquet` (`5.814 baris`): Panel provinsi terintegrasi dengan satu nilai kanonik per sel dan jejak lengkap ke berkas mentah (`5.169/5.169` sel terisi).
  - `panel_lebar.parquet` (`580 baris`): Bentuk panel lebar siap analisis lintas indikator/dimensi.
  - `nasional_periode_seri.parquet` (`42 baris`): Agregasi dan pembanding tingkat nasional (`wilayah_kode = 9999`).
- **Penyimpanan SQL (`data/warehouse.db`):** Basis data SQLite yang dibangun ulang otomatis oleh pipeline berisi 9 tabel lapisan Silver, Gold, dan rekonsiliasi untuk kebutuhan kueri analitik.
- **Validasi & Rekonsiliasi (`617 baris`):** Seluruh `9/9` aturan validasi otomatis lolos (5 aturan Silver + 4 aturan Gold & rekonsiliasi) dan seluruh selisih antar sumber dijelaskan menurut kategorinya (`metode berbeda`, `cakupan berbeda`, `belum terjelaskan`, dan `definisi berbeda`).

## Temuan Utama
- Angka Melek Huruf nasional dan mayoritas provinsi menunjukkan tren peningkatan yang konsisten, dengan capaian wilayah perkotaan umumnya lebih tinggi dibandingkan wilayah perdesaan.
- Rekonsiliasi lintas sumber mengidentifikasi `617` pasangan perbandingan, di mana perbedaan nilai terbesar bersumber dari perbedaan metode survei/estimasi (`393` baris) dan perbedaan cakupan tahun/wilayah (`185` baris), bukan kesalahan pemrosesan pipeline.

## Struktur Folder
```text
├── unduh_data.py              # Unduh paket Kasus 06 dari Release dan periksa SHA-256
├── pipeline.py                # Satu perintah reproduksi: ekstraksi -> silver -> gold -> SQL -> validasi
├── src/
│   ├── common/                # Modul standar starter: manifest (lineage sha256), skema Silver, metrik hasil
│   ├── ekstraksi/             # Tahap 1: pembaca berkas mentah berbagai format
│   ├── silver/                # Tahap 2–4: profil, pembersihan anomali, dan penyeragaman skema
│   ├── gold/                  # Tahap 4–6: reshape panel, integrasi pembanding, penyimpanan SQL
│   ├── skala/                 # Tahap 7: pemrosesan skala / arsip WDI
│   └── validasi/              # Tahap 8: aturan validasi otomatis Silver, Gold, dan rekonsiliasi
├── data/
│   ├── raw/                   # Data mentah hasil unduhan (diabaikan oleh Git)
│   ├── silver/                # Keluaran lapisan Silver (silver.parquet)
│   └── gold/                  # Keluaran panel provinsi, panel lebar, nasional, & rekonsiliasi
├── docs/
│   └── data-dictionary.md     # Kamus data lapisan Silver dan Gold
├── reports/
│   ├── tim.md                 # Laporan integrasi tim
│   ├── individu/              # Laporan komponen masing-masing anggota tim
│   └── gold/                  # Rincian rekonsiliasi lengkap
├── results/                   # Artefak metrik hasil per anggota (results/<nim>/metrics.json)
├── log-keputusan.csv          # Catatan keputusan wrangling: alternatif, alasan, dan dampak baris
├── AI_LOG.md                  # Catatan penggunaan AI selama pengerjaan proyek
└── README.md                  # Dokumentasi utama proyek
```

## Tautan Laporan & Dokumentasi
* [Laporan Integrasi Tim](reports/tim.md)
* [Kamus Data Silver & Gold](docs/data-dictionary.md)
* [Log Keputusan Wrangling](log-keputusan.csv)
* [Log Penggunaan AI](AI_LOG.md)

## Cara menjalankan ulang
Jalankan perintah berikut pada klon bersih repositori untuk mengunduh ulang data mentah Kasus 06 dan membangun seluruh keluaran Silver, Gold, basis data SQL, dan validasi dari nol:

```bash
git clone https://github.com/felisyanabila/capstone-dw-kelompok6.git
cd capstone-dw-kelompok6
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python unduh_data.py --kasus 6
python pipeline.py
```

*(Catatan untuk pengguna Windows PowerShell: aktifkan virtual environment dengan `.venv\Scripts\Activate.ps1` sebelum menjalankan `pip install` dan `python`.)*

## Anggota Tim & Pembagian Komponen (Kelompok 6)
1. **Gathfan Nadif Ali** (`124450001`) — Ekstraksi dan lineage (`src/ekstraksi/`)
2. **Aqila Zayyan Salsabil** (`124450014`) — Validasi dan dokumentasi (`src/validasi/`, `README.md`)
3. **Felisya Nabila Putri Nugroho** (`124450104`) — Pembersihan dan profil anomali (`src/silver/`)
4. **Afriza Azmi** (`124450110`) — Transformasi dan pembentukan panel (`src/gold/`)
5. **Jona Timothy Ogatse Panjaitan** (`124450121`) — Integrasi, penyimpanan SQL, dan skala (`src/gold/`, `src/skala/`)

## Lisensi
Kode starter: MIT. Data mentah: lihat `data/LISENSI.md` setelah mengunduh melalui `unduh_data.py`; basis data turunan yang diterbitkan memakai lisensi ODbL 1.0 dengan atribusi BPS, BNPB, World Bank, WHO, dan ILO.
