# AI_LOG — Aksara Data (Kelompok 6)

Satu baris per pemakaian AI yang bermakna (ChatGPT, Claude, Copilot, Bravais, dan sejenisnya).
Ringkas dan jujur; transkrip penuh tidak diminta. Yang dinilai bukan "pakai AI atau tidak",
melainkan "mengerti atau tidak" — isi kolom terakhir dengan apa yang Anda ubah dari keluarannya.

| Tanggal | Siapa (NIM) | Alat | Untuk apa | Apa yang diubah dari keluarannya |
|---|---|---|---|---|
| 2026-11-03 | 12345678 | Copilot | kerangka DataLoader | ganti normalisasi, tambah seed worker |
| 2026-11-15 | 124450001 | Claude | membantu memahami tugas "Profil dan calon anomali seri utama tabel:sdg4_amh_rinci, var1458" | penjelasan profil_amh.md |
| 2026-11-15 | 124450001 | Claude | membantu memahami dan membuat skrip profil WDI dan draf catatan temuan | mencocokkan angka kunci dengan CSV dan menulis ulang kalimat catatan temuan |
| 2026-11-16 | 124450001 | Claude | grid, kelengkapan panel, kamus wilayah, draf log keputusan | mencocokkan angka kunci dengan CSV, memahami alasan K-002 sampai K-005, mengubah kalimat catatan yang tidak sesuai |
| 2026-11-16 | 124450001 | Claude | kategori anomali dan deduplikasi | mencocokkan angka kunci dengan CSV, memahami alasan K-006 sampai K-008 |
| 2026-11-18 | 124450014 | Gemini | menyusun skema validasi Pandera Silver di src/validasi/__init__.py dan laporan validasi | menyesuaikan pengecekan total kanonik dengan aturan K-003 dan melewati sementara NotImplementedError gold di pipeline.py |
| 2026-11-19 | 124450014 | Gemini | membuat generator kamus data Silver di src/validasi/kamus_data.py dan mengisi docs/data-dictionary.md | mengintegrasikan pembaruan otomatis kamus data ke tahap validasi dan menambahkan contoh penelusuran ke MANIFEST.csv |
| 2026-11-20 | 124450110 | Claude | kerangka skrip tabel nasional dan pasangan rekonsiliasi (src/gold/nasional.py), langkah git dan PowerShell | menjalankan skrip dan mencocokkan angka (p1 427/34, p2 5/0, p3 8/1) dengan profil Gathfan, menambah pembulatan 2 desimal pada nilai WDI, memahami mengapa selisih memakai A minus B, menulis log K-020 sampai K-022 dengan kalimat sendiri |
| 2026-11-20 | 124450110 | Gemini | draf bagian Ringkasan, Integrasi dan rekonsiliasi, serta Validasi dan reproduksibilitas di reports/tim.md | mengecek isi tim.md, menyesuaikan angka rekonsiliasi dengan pasangan_rekonsiliasi.md dan rujukan log-keputusan.csv, serta menandai bagian yang perlu dilengkapi lanjutan |
| 2026-11-23 | 124450001 | Claude | skrip aturan satu nilai per sel Gold (#27), draf baris log tahap gold, draf catatan temuan | Saya menjalankan skrip, memeriksa angkanya terhadap Silver dan laporan validasi, dan menulis ulang catatan temuan. Saya mengoreksi angka 33 menjadi 34 setelah menemukan selisih 0,01 DKI Jakarta 2017. |
| 2026-11-24 | 124450001 | Claude | memahami Sprint 2 dan menjawab latihan di wizard Buka Sprint 2 (Transformasi, Integrasi, Validasi) | mencocokkan jawaban dengan kode repo (bangun.py, ekstraksi) dan menulis ulang umpan balik dengan kata-kata saya |
| 2026-11-26 | 124450001 | Claude | memulihkan panggilan aturan Gold yang tertimpa di src/gold/__init__.py (PR #35) | menjalankan pipeline, memeriksa diff hanya menambah baris, dan memastikan validasi 9 dari 9 lolos |
| 2026-11-29 | 124450001 | Claude | menyunting video demo Sprint 2 (suara, subtitle, backsound) dan menyusun Log Sprint dan Sprint Goal | menonton hasilnya, mencocokkan angka di subtitle dengan layar, dan merekam suara sendiri |
| 2026-12-04 | 124450001 | Claude | draf reports/tim.md dan reports/individu/124450001.md | mencocokkan angka dengan log-keputusan.csv dan keluaran pipeline dan memeriksa pembagian kerja |
| 2026-12-05 | 124450014 | Gemini | merapikan berkas sementara repo, menyusun README.md lengkap Kelompok 6, dan menyusun draf reports/individu/124450014.md | memverifikasi seluruh angka keluaran (5.762 baris Silver, 580 sel kanonik, 34/427 selisih, 9/9 aturan validasi lolos, 13 detik uji klon bersih) dan id log (K-020, K-029, K-036) langsung terhadap kode dan keluaran pipeline lokal |
| 2026-12-05 | 124450104 | Gemini | memperbaiki sinkronisasi `tabel_nasional.parquet` dan `data/warehouse.db` di branch `main` (#29, #30) serta menyusun draf `reports/individu/124450104.md` | menjalankan ulang `python pipeline.py` secara lokal, memverifikasi 9/9 aturan validasi dan kecocokan jumlah baris SQLite dengan Parquet, lalu menyesuaikan seluruh angka dan rujukan id log di laporan individu dengan `reports/tim.md` |
| 2026-11-17 | 124450121 | Claude | memeriksa katalog tiga seri terhadap metadata mentah, menulis katalog.py dan periksa_katalog.py (K-009 s.d. K-014) | menjalankan skrip dan mencocokkan satuan dan kode SDG dengan berkas mentah, menempel dan menomori ulang baris log secara manual setelah melihat K-008 di main |
| 2026-11-18 | 124450121 | Claude | menyusun Silver (src/silver/bangun.py) dari hasil ekstraksi dan mencatat K-015 s.d. K-019 | menjalankan pipeline dan pemeriksa skema, mencocokkan 5.762 baris dengan keluaran pipeline, menulis metrics.json dengan perintah hasil.py |
| 2026-11-20 | 124450121 | Claude | memverifikasi klaim PR rekan terhadap data mentah dan merancang perbaikan pembaca JSON tabel rinci | menjalankan verifikasi_klaim_pr.py di laptop sendiri, mencocokkan hasilnya, dan menempel komentar review di PR rekan |
