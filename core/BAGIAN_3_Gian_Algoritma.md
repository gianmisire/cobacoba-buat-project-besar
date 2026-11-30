# Bagian 3: Gian Evan Misire

Peran: Algoritma & struktur data

Fitur: Fitur 3 (rekomendasi berskor), fitur 5 (filter/urut/cari), logika fitur 6 (playlist + Undo) dan 7 (antrean)

Total: 90 fungsi di 6 file Python.

File di zip ini adalah salinan dari proyek utama dengan struktur folder yang sama.
Untuk menjalankan aplikasi tetap pakai proyek utama (semua bagian digabung).

## Tes yang jadi tanggung jawab

- tests/test_algorithms.py
- tests/test_data_structures.py
- tests/test_recommender.py

## Daftar fungsi

### `core/algorithms.py` (261 baris)

| Baris | Fungsi / kelas | Keterangan |
|---|---|---|
| 29 | `_resolve_key()` |  |
| 44 | `_comparable()` | Ubah nilai menjadi tuple yang aman dibandingkan antar tipe. |
| 63 | `merge_sort()` | Urutkan ``items`` dengan merge sort rekursif yang STABIL. |
| 79 | `_merge_sort_decorated()` |  |
| 88 | `_merge()` |  |
| 113 | `_search_key()` |  |
| 117 | `_lower_bound()` | Indeks pertama dengan kunci >= target. O(log n). |
| 129 | `binary_search()` | Cari judul yang sama persis (case-insensitive) pada list TERURUT menurut ``key``. |
| 145 | `binary_search_all()` | Semua elemen dengan judul sama persis (bisa >1 bila beda artis). O(log n + k). |
| 159 | `binary_search_prefix()` | Semua elemen yang judulnya diawali ``prefix`` (case-insensitive). |
| 180 | `jaccard()` | Kemiripan Jaccard /A ∩ B/ / /A ∪ B/ (tag dinormalisasi). 0.0 bila keduanya kosong. |
| 193 | `normalize()` | Min-max scaling ke rentang [0, 1]. Semua nilai sama -> semuanya 1.0. O(n). |
| 204 | `popularity_scores()` | Popularitas ternormalisasi: min-max dari ``log1p(listeners)``. O(n). |
| 212 | `combine_score()` | Skor = 0.5×S_similar + 0.3×S_tag + 0.2×S_pop (bobot tetap). |
| 217 | `similarity_score()` | S_similar = (jumlah favorit yang memuat kandidat ÷ jumlah favorit) × rata-rata match. |
| 226 | `score_candidates()` | Hitung s_similar, s_tag, s_pop, dan score untuk tiap kandidat (in-place + return). |
| 256 | `count_frequencies()` | Hitung frekuensi (dict) lalu urutkan menurun dengan merge_sort. O(n + u log u). |

### `core/data_structures.py` (177 baris)

| Baris | Fungsi / kelas | Keterangan |
|---|---|---|
| 17 | `class SongCache` | Cache lagu berbasis dictionary. |
| 28 | `SongCache.__init__()` |  |
| 34 | `SongCache._norm()` |  |
| 37 | `SongCache.get()` | Ambil dict lagu; hit bila ada, miss bila tidak. O(1). |
| 46 | `SongCache.put()` | Simpan/ganti dict lagu. O(1). |
| 50 | `SongCache.has()` | Cek keberadaan kunci tanpa mengubah statistik - dipakai cek duplikat. O(1). |
| 54 | `SongCache.get_field()` | Ambil satu field dari entri. Hit hanya bila field sudah pernah diisi. O(1). |
| 63 | `SongCache.set_field()` | Isi satu field; entri dibuat bila belum ada. O(1). |
| 69 | `SongCache.stats()` |  |
| 78 | `SongCache.clear()` |  |
| 83 | `SongCache.__len__()` |  |
| 86 | `SongCache.__contains__()` |  |
| 90 | `class Stack` | Stack (LIFO) buatan sendiri di atas list Python. |
| 100 | `Stack.__init__()` |  |
| 106 | `Stack.push()` |  |
| 111 | `Stack.pop()` |  |
| 116 | `Stack.peek()` |  |
| 121 | `Stack.is_empty()` |  |
| 124 | `Stack.size()` |  |
| 127 | `Stack.to_list()` | Isi stack dari TOP ke bawah (terbaru dulu). |
| 131 | `Stack.clear()` |  |
| 134 | `Stack.__len__()` |  |
| 138 | `class PlayQueue` | Antrean putar (FIFO) berbasis ``collections.deque``. |
| 145 | `PlayQueue.__init__()` |  |
| 148 | `PlayQueue.enqueue()` |  |
| 151 | `PlayQueue.dequeue()` |  |
| 156 | `PlayQueue.peek()` |  |
| 161 | `PlayQueue.is_empty()` |  |
| 164 | `PlayQueue.size()` |  |
| 167 | `PlayQueue.to_list()` |  |
| 170 | `PlayQueue.clear()` |  |
| 173 | `PlayQueue.__len__()` |  |
| 176 | `PlayQueue.__iter__()` |  |

### `core/models.py` (117 baris)

| Baris | Fungsi / kelas | Keterangan |
|---|---|---|
| 9 | `normalize_text()` | Huruf kecil (casefold), buang spasi di ujung, spasi ganda menjadi tunggal. |
| 14 | `make_key()` | Kunci unik lagu: ``"artis / judul"`` ternormalisasi. |
| 28 | `loose_key()` | Kunci longgar untuk deteksi duplikat versi lain dari lagu yang sama. |
| 43 | `normalize_key()` | Normalisasi kunci yang mungkin ditulis ``"Artis/Judul"`` (mis. dari Gemini). |
| 52 | `clean_display()` | Teks tampilan: trim + spasi tunggal, tanpa mengubah huruf besar/kecil. |
| 57 | `normalize_tags()` | Daftar tag huruf kecil, unik, urutan dipertahankan. |
| 74 | `class Song` | Representasi satu lagu beserta komponen skornya. |
| 93 | `Song.__post_init__()` |  |
| 103 | `Song.key()` |  |
| 106 | `Song.to_dict()` |  |
| 112 | `Song.from_dict()` |  |

### `core/recommender.py` (287 baris)

| Baris | Fungsi / kelas | Keterangan |
|---|---|---|
| 35 | `class RecommendationError` | Pipeline tidak dapat menghasilkan rekomendasi; pesan aman untuk pengguna. |
| 39 | `class Recommender` |  |
| 40 | `Recommender.__init__()` |  |
| 50 | `Recommender._notice()` |  |
| 54 | `Recommender._safe()` | Jalankan panggilan provider; error non-fatal -> default + catatan. |
| 70 | `Recommender._cached()` | Cache-first: ambil dari SongCache; bila belum ada, panggil API lalu simpan. |
| 83 | `Recommender._report()` |  |
| 94 | `Recommender.recommend()` |  |
| 273 | `recommend()` | Fungsi pembungkus sesuai spesifikasi: ``recommend(description, favorites, top_n, providers, progress_cb)``. |
| 279 | `build_taste_summary()` | Ringkasan profil selera lewat AI (Gemini, cadangan aturan). |

### `core/browse.py` (44 baris)

| Baris | Fungsi / kelas | Keterangan |
|---|---|---|
| 11 | `collect_tags()` | Tag yang muncul di hasil, urut dari yang paling sering. |
| 20 | `filter_by_tags()` | Pertahankan lagu yang memiliki minimal satu tag terpilih (operasi set). |
| 28 | `search_title()` | Urutkan menurut judul (merge sort) lalu cari dengan binary search. |
| 38 | `browse()` | Gabungan: filter tag -> cari judul (binary search) -> urutkan (merge sort). |

### `core/playlist.py` (141 baris)

| Baris | Fungsi / kelas | Keterangan |
|---|---|---|
| 16 | `_key_of()` |  |
| 20 | `class FavoriteList` | Daftar lagu favorit (maks 20) dengan pencegahan duplikat via set. |
| 23 | `FavoriteList.__init__()` |  |
| 28 | `FavoriteList.add()` |  |
| 39 | `FavoriteList.remove()` |  |
| 46 | `FavoriteList.keys()` |  |
| 49 | `FavoriteList.clear()` |  |
| 53 | `FavoriteList.__len__()` |  |
| 57 | `class Playlist` | Playlist dengan Undo (Stack) dan pencarian binary search. |
| 60 | `Playlist.__init__()` |  |
| 65 | `Playlist.contains()` |  |
| 68 | `Playlist.add()` |  |
| 76 | `Playlist.remove()` | Hapus lagu di ``index`` dan simpan (lagu, posisi) ke stack Undo. O(n) untuk pop list. |
| 85 | `Playlist.undo()` | Kembalikan lagu terakhir yang dihapus ke posisi semula (LIFO). |
| 98 | `Playlist.can_undo()` |  |
| 101 | `Playlist.search()` | Urutkan judul dengan merge_sort, lalu binary search (prefix atau exact). |
| 108 | `Playlist.clear()` |  |
| 113 | `Playlist.__len__()` |  |
| 117 | `class Player` | Antrean putar + lagu yang sedang diputar. |
| 120 | `Player.__init__()` |  |
| 124 | `Player.enqueue()` |  |
| 127 | `Player.enqueue_many()` |  |
| 132 | `Player.play_next()` |  |
| 139 | `Player.clear()` |  |
