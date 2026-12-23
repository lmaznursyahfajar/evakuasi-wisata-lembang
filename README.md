# RITAM — Evakuasi Kawasan Cikole–Lembang

Purwarupa aplikasi kesiapsiagaan evakuasi untuk kawasan Cikole–Lembang,
dibangun dengan Streamlit. Dokumen ini menjelaskan struktur hasil
refactoring, cara menjalankan aplikasi, dan rekomendasi arsitektur
untuk skala produksi ke depan.

## 0. Perubahan pada revisi ini

- **Fix kompatibilitas versi (kemungkinan besar penyebab error sebelumnya).**
  `st.iframe`/`st.html` baru resmi ada mulai Streamlit 1.56 dan sintaks
  tipe `str | None` butuh Python ≥3.10. Sekarang aplikasi otomatis
  jatuh ke API lama yang setara (lihat `config.render_html` /
  `render_iframe` / `render_plotly`) kalau versi terpasang belum
  mendukung API baru — tidak lagi bergantung pada versi tertentu.
- **Satu menu utama untuk SEMUA titik.** Wisata, resto, dan penginapan
  bukan lagi dua tampilan terpisah ("titik evakuasi" vs "direktori") —
  semuanya adalah `SPOTS` dengan bentuk data yang identik (koordinat,
  data evakuasi, layanan), tampil dalam satu grid yang sama, dan
  masing-masing punya jalur evakuasi sendiri persis seperti titik
  wisata. Filter jenis (Semua/Wisata/Resto/Penginapan) di atas grid
  cuma menyaring tampilan, bukan memisah datanya.
- **Destinasi & tempat baru:** Hutan Pinus Cikole (Pal 16) — riset
  menunjukkan "Pal 16" dan "Taman Wisata Hutan Pines" adalah nama lain
  untuk tempat yang sama — plus Sindang Reret, Warung Sate Maranggi Hj
  Ita, Bobocabin, Puteri Gunung Hotel, dan Nirwana Hotel & Villa,
  masing-masing dengan data evakuasi (titik kumpul, arah, catatan
  bahaya) sendiri, bukan sekadar entri direktori pasif.
- **CRUD admin lengkap:** tambah/edit/hapus titik apa pun (termasuk
  ganti jenisnya), kelola layanan (resto/mushola/fasilitas) per titik —
  semua lewat panel admin, sudah diuji otomatis (lihat bagian 7).
- **Polish UI:** subtitle misi aplikasi, legenda warna zona risiko,
  dan ringkasan jumlah per jenis titik di atas grid.

## 1. Struktur proyek

```
ritam_app/
├── main.py                      # Entry point — orkestrasi state & navigasi saja
├── config.py                    # Page config, path aset, kredensial admin (dari secrets.toml)
├── data.py                      # Kamus SPOTS & konstanta arah mata angin (murni data)
├── requirements.txt
├── .streamlit/
│   └── secrets.toml.example     # Salin -> secrets.toml, isi kredensial asli, JANGAN di-commit
├── assets/
│   └── README.md                # Instruksi penempatan gambar wisata
├── utils/
│   ├── map_helpers.py           # Peta Folium + panggilan OSRM + fallback rute garis lurus
│   └── asset_helpers.py         # Konversi gambar -> data URI (cached)
└── components/
    └── ui.py                    # CSS global (CSS variables), kompas, kartu, form login, dsb.
```

Prinsip pemisahan:
- **`data.py`** tidak memuat logika sama sekali — aman diaudit atau
  dipindah ke sumber data lain tanpa menyentuh kode aplikasi.
- **`utils/`** memuat logika yang menyentuh dunia luar (disk, HTTP) —
  fungsi murni komputasi/IO, tidak ada `st.markdown`/HTML di sini.
- **`components/ui.py`** murni presentasi — tidak ada `requests.get`
  atau logika bisnis, hanya menerima data sudah jadi dan merendernya.
- **`main.py`** hanya memanggil kedua lapisan di atas dan mengelola
  `st.session_state` + navigasi. Tidak ada CSS/markup panjang di sini.

## 2. Menjalankan aplikasi

```bash
pip install -r requirements.txt
cp .streamlit/secrets.toml.example .streamlit/secrets.toml
# edit .streamlit/secrets.toml, isi username/password admin asli
# letakkan gambar wisata di assets/ (lihat assets/README.md)
streamlit run main.py
```

Jika `.streamlit/secrets.toml` belum dibuat/diisi, aplikasi tetap
berjalan normal untuk pengunjung biasa — tombol "🔒 Admin" akan
menampilkan pesan bahwa login belum dikonfigurasi, **bukan** error
atau traceback.

## 3. Ringkasan penerapan 6 pilar refactoring

| # | Pilar | Implementasi |
|---|-------|---------------|
| 1 | Arsitektur modular | 5 modul terpisah sesuai tanggung jawab (lihat struktur di atas) |
| 2 | Resiliency | `utils/map_helpers.py` menangkap `Timeout`, `ConnectionError`, `RequestException`, dan kegagalan parsing secara terpisah; selalu fallback ke rute garis lurus, tidak pernah crash. `st.cache_data(show_spinner="...")` menampilkan indikator loading; `st.toast()` memberi tahu pengguna saat fallback aktif |
| 3 | Performa & state | `@st.cache_data`/`@st.cache_resource` pada peta, gambar, dan kredensial; navigasi grid↔detail disinkronkan ke `st.query_params` agar tahan refresh dan bisa dibagikan sebagai tautan |
| 4 | UI/UX modern | CSS dibangun di atas CSS custom properties (`--ritam-accent`, dst.) — tema admin ungu cukup meng-override beberapa variabel, otomatis konsisten di semua tombol/tag/border/input form/kompas, tanpa duplikasi aturan |
| 5 | Keamanan | Tidak ada kredensial hardcoded di source code. `config.load_admin_users()` membaca murni dari `st.secrets`, fail-closed (login otomatis nonaktif) jika secrets belum dikonfigurasi |
| 6 | Fitur tambahan | "Gunakan lokasi saya" — arah & rute real-time dari GPS pengguna (lihat bagian 5) |

## 4. Catatan produksi (di luar 6 pilar, untuk diketahui)

Perubahan data lewat tab Admin saat ini disimpan di `st.session_state`,
sehingga **hilang saat sesi browser berakhir atau aplikasi di-restart**
(perilaku ini sengaja dipertahankan sama seperti kode asli — tidak
diubah dalam refactor ini). Untuk penggunaan produksi nyata,
pertimbangkan memindahkan penyimpanan ke database (lihat rekomendasi
FastAPI di bawah).

## 5. Fitur "Gunakan Lokasi Saya" (mode ala Google Maps)

Pada tab **Evakuasi**, pengunjung bisa menekan tombol **"📍 Gunakan
lokasi saya sebagai titik awal"**. Alurnya:

1. Browser meminta izin GPS (`navigator.geolocation`).
2. Setelah didapat, halaman me-refresh dengan koordinat disisipkan ke
   URL (`?lat=..&lon=..`).
3. `main.py` membaca koordinat itu lewat `_get_user_location()` dan
   memakainya sebagai **titik awal rute** (bukan titik acuan statis
   milik lokasi wisata) — baik untuk peta/rute
   (`generate_evac_map_and_instructions`) maupun untuk arah kompas
   (dihitung dinamis lewat `utils.map_helpers.compute_bearing`, rumus
   forward-azimuth, bukan nilai statis yang diisi admin).
4. Pengguna bisa menekan **"↺ Pakai titik acuan bawaan lokasi wisata"**
   kapan saja untuk kembali ke mode ilustratif default.

Implementasi memakai `st.html(..., unsafe_allow_javascript=True)`,
bukan `st.markdown(unsafe_allow_html=True)`, karena dua alasan teknis:

- `st.html` merender ke DOM utama (tidak dibungkus iframe seperti
  `st.components.v1.html`), sehingga Permissions-Policy browser tidak
  memblokir `navigator.geolocation`.
- `st.markdown` men-sanitasi/menghapus tag `<script>` walau
  `unsafe_allow_html=True` diset — JS tidak akan pernah benar-benar
  jalan lewat jalur itu.

**Keterbatasan yang perlu diketahui:**
- Geolocation API browser mensyaratkan *secure context* (HTTPS atau
  `localhost`). Di hosting tanpa HTTPS, tombol akan selalu gagal
  meminta izin — ini keterbatasan platform browser, bukan bug
  aplikasi.
- Karena koordinat GPS pengguna hampir tidak pernah persis sama antar
  permintaan, cache `st.cache_data` pada
  `generate_evac_map_and_instructions` hampir selalu *cache-miss* saat
  mode ini aktif (berbeda dari mode default yang koordinatnya
  tetap/statis per spot). Ini trade-off wajar untuk data yang memang
  dinamis; lihat rekomendasi Redis pada bagian 8 apabila ingin caching
  lintas-request yang lebih canggih (mis. cache per grid ±50m).
- Peta & instruksi yang ditampilkan (`map_html`, `instructions_html`)
  sekarang dirender lewat `st.html()` juga (bukan `st.markdown`),
  supaya markup panjang & terindentasi tidak pernah salah ditafsir
  parser Markdown sebagai blok kode.

## 7. Pengujian yang sudah dijalankan

Sebelum revisi ini diserahkan, seluruh skenario berikut diuji otomatis
lewat `streamlit.testing.v1.AppTest` (bukan cuma dicek render, tapi
interaksi form/tombol sungguhan disimulasikan):

- Render bersih tanpa exception: grid (semua jenis titik tercampur),
  detail tiap jenis (wisata/resto/penginapan), detail dengan lokasi
  live aktif.
- Filter jenis: klik tombol Wisata/Resto/Penginapan benar-benar
  menyaring grid sesuai jumlah yang diharapkan.
- Admin: tambah titik baru dengan jenis tertentu (bearing terhitung
  otomatis dari koordinat), edit info + ganti jenis titik yang sudah
  ada, hapus titik (konfirmasi 2 langkah), tambah & hapus layanan
  (amenity).
- Smoke test `streamlit run` sungguhan (bukan simulasi) — server start
  bersih, HTTP 200, tanpa traceback di log.

## 8. Rekomendasi struktur jika navigasi/backend dipisah ke FastAPI

Ketika kebutuhan berkembang (banyak pengguna bersamaan, perlu caching
lintas-pengguna untuk hasil OSRM, atau penyimpanan edit admin yang
persisten), pola berikut disarankan:

```
ritam-platform/
├── apps/
│   └── streamlit-frontend/         # Isi repo ini — murni presentation layer
│       ├── main.py
│       ├── config.py
│       ├── utils/
│       └── components/
│
├── services/
│   └── navigation-api/             # Layanan FastAPI baru
│       ├── app/
│       │   ├── main.py             # Inisialisasi FastAPI + router
│       │   ├── routers/
│       │   │   └── evacuation.py   # GET /spots/{spot_id}/route
│       │   ├── services/
│       │   │   └── osrm_client.py  # Wrapper OSRM: retry, timeout, fallback, circuit breaker
│       │   ├── schemas/
│       │   │   └── route.py        # Pydantic: RouteResponse, RouteStep
│       │   ├── repositories/
│       │   │   └── spots_repo.py   # CRUD data SPOTS ke database (ganti session_state)
│       │   └── core/
│       │       ├── config.py       # Settings via pydantic-settings
│       │       └── security.py     # JWT/OAuth2 untuk login admin, ganti secrets.toml sederhana
│       ├── tests/
│       └── requirements.txt
│
├── packages/
│   └── shared_schemas/             # Pydantic model SPOTS dipakai bersama FE (mock) & BE
│
└── infra/
    ├── docker-compose.yml          # Streamlit + FastAPI + Redis (cache OSRM lintas-pengguna) + Postgres
    └── nginx.conf
```

Manfaat utama migrasi ini:
- **Cache lintas-pengguna**: hasil rute OSRM disimpan di Redis, bukan
  per-sesi Streamlit — mengurangi beban ke server OSRM publik.
- **Penyimpanan persisten**: edit admin tersimpan di Postgres, tidak
  hilang saat sesi berakhir.
- **Autentikasi layak produksi**: JWT/OAuth2 alih-alih perbandingan
  password polos terhadap `secrets.toml`.
- **Skalabilitas independen**: frontend Streamlit dan service navigasi
  bisa di-scale terpisah sesuai beban masing-masing.
- **Kontrak API terversi**: `services/navigation-api` bisa dipakai
  aplikasi lain di luar Streamlit (mis. aplikasi mobile BPBD) tanpa
  duplikasi logika.
