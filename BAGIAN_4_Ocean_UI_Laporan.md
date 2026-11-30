# Bagian 4: Ocean G. Wuru

Peran: UI & laporan

Fitur: Fitur 8 (dashboard 3 grafik), fitur 9 (PDF & Excel), semua halaman

Total: 81 fungsi di 11 file Python.

File di zip ini adalah salinan dari proyek utama dengan struktur folder yang sama.
Untuk menjalankan aplikasi tetap pakai proyek utama (semua bagian digabung).

## Tes yang jadi tanggung jawab

- tests/test_reports.py

## Daftar fungsi

### `app.py` (202 baris)

| Baris | Fungsi / kelas | Keterangan |
|---|---|---|
| 26 | `_sync_description()` |  |
| 30 | `_sync_top_n()` |  |
| 34 | `_run_search()` |  |
| 42 | `_submit_search()` |  |
| 46 | `_add_manual()` |  |
| 60 | `_section_mood()` |  |
| 71 | `_section_top_n()` |  |
| 79 | `_section_search()` |  |
| 100 | `_section_manual()` |  |
| 108 | `_section_csv()` |  |
| 138 | `_section_favorites()` |  |
| 150 | `_run_recommendation()` |  |
| 176 | `main()` |  |

### `pages/1_Rekomendasi.py` (76 baris)

| Baris | Fungsi / kelas | Keterangan |
|---|---|---|
| 13 | `_table_rows()` |  |
| 23 | `main()` |  |

### `pages/2_Playlist.py` (74 baris)

| Baris | Fungsi / kelas | Keterangan |
|---|---|---|
| 12 | `_playlist_section()` |  |
| 37 | `_queue_section()` |  |
| 61 | `main()` |  |

### `pages/3_Dashboard.py` (116 baris)

| Baris | Fungsi / kelas | Keterangan |
|---|---|---|
| 21 | `_summary()` |  |
| 31 | `_report_data()` |  |
| 40 | `_build_reports()` |  |
| 63 | `main()` |  |

### `ui/state.py` (151 baris)

| Baris | Fungsi / kelas | Keterangan |
|---|---|---|
| 21 | `init_state()` | Buat semua objek sesi sekali saja. |
| 48 | `flash()` |  |
| 52 | `show_flash()` | Tampilkan pesan kilat (toast) yang dikumpulkan callback pada rerun sebelumnya. |
| 59 | `reset_session()` |  |
| 65 | `add_favorite()` |  |
| 75 | `remove_favorite()` |  |
| 81 | `push_history()` |  |
| 92 | `add_to_playlist()` |  |
| 98 | `remove_from_playlist()` |  |
| 108 | `undo_playlist()` |  |
| 118 | `enqueue()` |  |
| 123 | `enqueue_playlist()` |  |
| 129 | `play_next()` |  |
| 135 | `clear_queue()` |  |
| 141 | `store_results()` |  |

### `ui/components.py` (122 baris)

| Baris | Fungsi / kelas | Keterangan |
|---|---|---|
| 28 | `inject_css()` |  |
| 32 | `run_page()` | Jalankan isi halaman; error tak terduga tampil sebagai pesan singkat, tanpa stack trace. |
| 41 | `plotly()` |  |
| 48 | `dataframe()` |  |
| 55 | `tag_badges()` |  |
| 62 | `show_notices()` |  |
| 67 | `empty_state()` |  |
| 72 | `cover()` |  |
| 79 | `score_breakdown()` |  |
| 92 | `song_card()` | Kartu lagu: sampul, judul, artis, tag, skor, rincian skor, penjelasan, audio, link, tombol. |

### `ui/sidebar.py` (49 baris)

| Baris | Fungsi / kelas | Keterangan |
|---|---|---|
| 18 | `render_sidebar()` |  |

### `reports/charts.py` (127 baris)

| Baris | Fungsi / kelas | Keterangan |
|---|---|---|
| 21 | `_short()` |  |
| 27 | `top_scores_data()` | Label "Judul - Artis" dan skor (%) untuk n lagu teratas, urut skor menurun. |
| 34 | `tag_distribution_data()` | Frekuensi tag: ``top`` tag teratas + "lainnya". |
| 49 | `scatter_data()` |  |
| 59 | `_layout()` |  |
| 66 | `top_scores_bar()` | Visualisasi 1 - bar horizontal skor Top-10. |
| 83 | `tag_distribution_donut()` | Visualisasi 2 - donat distribusi tag (top 8 + lainnya). |
| 99 | `listeners_vs_score_scatter()` | Visualisasi 3 - scatter listeners (log) vs skor; ukuran titik = S_tag. |
| 117 | `fig_to_png()` | Render figur ke PNG via kaleido. Gagal (kaleido/Chrome tidak ada) -> None. |

### `reports/pdf_report.py` (346 baris)

| Baris | Fungsi / kelas | Keterangan |
|---|---|---|
| 44 | `_font_files()` |  |
| 55 | `_coverage()` |  |
| 69 | `class _Doc` | Pembungkus FPDF agar semua teks melewati sanitasi font. |
| 72 | `_Doc.__init__()` |  |
| 95 | `_Doc._setup_fonts()` |  |
| 130 | `_Doc.clean()` |  |
| 148 | `_Doc.font()` |  |
| 153 | `_Doc.fit()` |  |
| 162 | `_Doc.line()` |  |
| 170 | `_Doc.heading()` |  |
| 180 | `_Doc.ensure_space()` |  |
| 184 | `_Doc.output()` |  |
| 189 | `_cover()` |  |
| 209 | `_preferences()` |  |
| 234 | `_table()` |  |
| 269 | `_explanations()` |  |
| 282 | `_summary()` |  |
| 292 | `_native_bars()` |  |
| 313 | `_charts()` |  |
| 337 | `build_pdf_report()` | Bangun laporan PDF dan kembalikan bytes-nya. |

### `reports/excel_report.py` (143 baris)

| Baris | Fungsi / kelas | Keterangan |
|---|---|---|
| 26 | `_safe()` | Buang karakter kontrol yang ditolak openpyxl. |
| 33 | `_write_table()` |  |
| 56 | `_auto_width()` |  |
| 73 | `build_excel_report()` | Bangun workbook Excel dan kembalikan bytes-nya. |

### `reports/context.py` (22 baris)

| Baris | Fungsi / kelas | Keterangan |
|---|---|---|
| 9 | `class ReportData` |  |
| 21 | `ReportData.file_stem()` |  |

### `.streamlit/config.toml`

File data/konfigurasi.

### `README.md`

File data/konfigurasi.
