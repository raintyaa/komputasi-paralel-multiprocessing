# Analisis Kinerja dan Skalabilitas pada Operasi Filter Citra Digital Menggunakan Komputasi Paralel Berbasis Multiprocessing

Repositori proyek akhir mata kuliah **Praktikum Komputasi Paralel** (Semester 5, Program Studi Rekayasa Sistem Komputer, Jurusan Sistem Komputer, Fakultas MIPA, Universitas Tanjungpura).

---

## Tim Peneliti & Pengembang (Kelompok 4)

| No | Nama | NIM | Peran & Modul Utama |
| :-: | :--- | :--- | :--- |
| 1 | **Muhammad Zaki Rakha Bahy** | `H1051241066` | *Lead Architect & Concurrency Engine* (`src/parallel_engine.py`, `run_benchmark.py`, `web/`) |
| 2 | **Ahmad Dzaky Buhairil Ma'arif** | `H1051241074` | *Filter Algorithm Specialist* (`src/filters.py`) |
| 3 | **Farrel Nathannael** | `H1051241094` | *Hardware Profiling & Quality Assurance* (`src/monitor.py`, `src/validator.py`) |
| 4 | **Guido Marco Silvio** | `H1051241006` | *Data Engineering & Visualization* (`src/image_generator.py`, `src/visualizer.py`) |

**Dosen Pengampu:** Kartika Sari, S.Kom., M.Cs

---

## Struktur Direktori

```text
komputasi-paralel-multiprocessing/
├── data/
│   ├── dataset_30/                # Citra acuan master 4K & dataset multiresolusi
│   ├── input/                     # Citra masukan uji
│   └── output/                    # Citra keluaran hasil filter
├── results/
│   ├── benchmark_results.csv      # Data telemetri mentah (810 iterasi)
│   ├── benchmark_results_latest.csv # Salinan aktif yang dibaca dashboard web
│   ├── benchmark_results_summary.csv # Ringkasan statistik 49 kolom × 27 kondisi
│   └── plots/                     # Grafik analitis resolusi tinggi (300 DPI)
├── src/
│   ├── filters.py                 # Implementasi filter spasial (Grayscale, Gaussian, Sobel)
│   ├── generate_diagrams.py       # Generator diagram arsitektur & alir penelitian
│   ├── image_generator.py         # Generator citra uji sintetis
│   ├── monitor.py                 # Pemantauan utilisasi CPU (psutil) & metrik kinerja
│   ├── parallel_engine.py         # Dekomposisi baris horizontal + boundary halo (k=1)
│   ├── serial_engine.py           # Eksekusi sekuensial acuan (single-core baseline)
│   ├── validator.py               # Verifikasi kesetaraan bit-identik (Δmax = 0)
│   └── visualizer.py              # Generator kurva komparatif & Hukum Amdahl
├── tests/                         # Unit test otomatis (pytest)
├── tools/                         # Skrip utilitas verifikasi endpoint web & dataset
├── web/                           # Parallel Vision Workbench (FastAPI + Tailwind CSS + Chart.js)
│   ├── backend/                   # Service layer, routing API, & bridge komputasi
│   ├── static/                    # Stylesheet, modul JavaScript, & aset offline
│   ├── templates/                 # Antarmuka HTML5 berbasis sidebar rail
│   └── run_server.py              # Runner server web lokal (FastAPI + Uvicorn)
├── citra.bat                      # Peluncur otomatis dashboard web untuk Windows
├── requirements.txt               # Daftar pustaka dependensi Python
├── run_benchmark.py               # Runner CLI pengujian Skenario A, B, dan C
├── Dokumentasi Presentasi.png     # Dokumentasi sesi presentasi akhir Kelompok 4
├── Proposal Komputasi Paralel.docx
├── Laporan Akhir Komputasi Paralel_Kelompok 4_Softfile.docx
└── Laporan Akhir Komputasi Paralel_Kelompok 4_Hardfile.docx
```

---

## Panduan Instalasi & Eksekusi

### 1. Kloning Repositori & Pasang Dependensi

```bash
git clone https://github.com/raintyaa/komputasi-paralel-multiprocessing.git
cd komputasi-paralel-multiprocessing
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

### 2. Menjalankan Dashboard Web Interaktif (Parallel Vision Workbench)

Pada Windows, cukup klik dua kali **`citra.bat`**, atau jalankan secara manual melalui terminal:

```bash
python web/run_server.py
```

Dashboard dapat diakses melalui peramban pada:
- **Dashboard Web:** `http://127.0.0.1:8000`
- **Dokumentasi API (Swagger):** `http://127.0.0.1:8000/docs`

**Fitur Utama Dashboard:**
- **Tab 1 — Uji Interaktif (Live):** Eksekusi langsung perbandingan serial vs paralel dengan *persistent pre-warmed pool* dan inspeksi matriks selisih piksel ($\Delta_{\max} = 0.000000$).
- **Tab 2 — Orkestrator Benchmark:** Mode pengujian bertahap (*guided*) dan otomatis penuh untuk 3 skenario × 27 kondisi × 30 repetisi (810 iterasi) dengan jeda pendinginan CPU 2 detik (*thermal cool-down*).
- **Tab 3 — Analisis & Batas Amdahl:** Simulator kurva Hukum Amdahl interaktif dan visualisasi empiris Skenario A, B, dan C dengan ekspor plot 300 DPI.
- **Tab 4 — Arsitektur Sistem:** Monitor telemetri utilisasi CPU per utas logis secara *real-time* (P-Core & E-Core) serta dokumentasi skema *Boundary Halo Insertion* ($k = 1$).

### 3. Eksekusi Pengujian CLI Mandiri (Headless Benchmark)

```bash
# Pengujian penuh 30x repetisi (810 iterasi - standar ilmiah)
python run_benchmark.py --repetitions 30

# Pengujian kilat (3 repetisi untuk verifikasi cepat)
python run_benchmark.py --quick
```

---

## Dokumen Laporan Akhir

- **Softfile:** `Laporan Akhir Komputasi Paralel_Kelompok 4_Softfile.docx` — versi lengkap mencakup seluruh lampiran kode program dan dokumentasi presentasi (Lampiran A–F).
- **Hardfile:** `Laporan Akhir Komputasi Paralel_Kelompok 4_Hardfile.docx` — versi cetak ringkas tanpa duplikasi kode program pada lampiran (Lampiran A–D).
