# Tugas Besar Pengolahan Citra Digital (PCD) — Kelompok 14

**Topik 2:** Banjir Sumatra Utara (Studi Kasus Kabupaten Deli Serdang, 27–30 Oktober 2026)  
**Mata Kuliah:** Pengolahan Citra Digital (Gasal 2026/2027) — Program Studi Informatika, ITK  
**Deadline Brief:** 7 Desember 2026

---

## Anggota Kelompok 14 & Pembagian Peran

| Nama | Peran | Tanggung Jawab |
|---|---|---|
| **Kayis** | Koordinator, Repo & EDA | Manajemen GitHub & Google Drive, konteks berita/rumusan masalah, `notebooks/01_eda_dataset.ipynb` |
| **Radit** | Akuisisi Data & AOI | Pemilihan scene Sentinel-1 (orbit sama), pembuatan `data/aoi.geojson`, ekspor GeoTIFF VV asli, metadata scene & referensi Sentinel-2 |
| **Nabil** | Pra-pemrosesan & Segmentasi | Konversi ke dB, perbandingan filter speckle (Lee, Median, Bilateral), thresholding air, morfologi, deteksi perubahan (`notebooks/02_preprocessing_segmentation.ipynb`) |
| **Fauzan** | Baseline, Fitur & Evaluasi | Digitasi 100–200 titik/poligon baseline, perhitungan luas ($\text{km}^2$), fitur tekstur GLCM & bentuk, evaluasi metrik (`notebooks/03_features_evaluation.ipynb`) |

---

## Rumusan Masalah Terukur

> *"Berapa $\text{km}^2$ luas genangan banjir di Kecamatan [Nama Kecamatan], Kabupaten Deli Serdang pada citra Sentinel-1 tanggal [Tanggal Banjir] dibandingkan dengan kondisi kering pada tanggal [Tanggal Kering]?"*

*(Lengkapi `[Nama Kecamatan]`, `[Tanggal Banjir]`, dan `[Tanggal Kering]` setelah `data/aoi.geojson` dan pasangan scene terkunci.)*

---

## Konteks Kejadian & Sumber Resmi

- **BNPB (30 Oktober 2026, Jawa Pos):** Mencatat 7.327 rumah terendam di Kabupaten Deli Serdang dan 2.405 KK terdampak di Kota Medan.
- **BPBD Kabupaten Deli Serdang (29 Oktober 2026, KlikMetro.com):** Banjir terjadi sejak 27 Oktober 2026 dan bertambah akibat banjir kiriman pada 29 Oktober 2026, merendam 5.403 rumah di 16 desa dan 8 kecamatan (terluas di Kecamatan Tanjung Morawa dan Hamparan Perak; terparah di Desa Dalu X A/B Tanjung Morawa dan Desa Tumpatan Nibung Batang Kuis).

---

## Tautan Dataset (Google Drive)

File GeoTIFF mentah berukuran besar (atau $>100\text{ MB}$) disimpan di Google Drive bersama dan **tidak** diunggah ke GitHub:

- **Link Google Drive Dataset:** `https://drive.google.com/drive/folders/1Itrl9D8-ONT6HQ6ifydVyy5kBSNedCqw?usp=drive_link`
- Letakkan file unduhan dari Drive ke folder lokal `data/raw/` dengan nama standar:
  - `data/raw/s1_before.tif` (Sentinel-1 VV sebelum banjir / kondisi kering)
  - `data/raw/s1_after.tif` (Sentinel-1 VV saat atau sesudah banjir)
  - `data/raw/s2_reference.tif` *(opsional, referensi visual)*

---

## Tabel Metadata Scene

*(Diisi berdasarkan scene final yang diekspor dari Copernicus Browser / GEE. Data detail juga disimpan di `data/metadata_scenes.csv`.)*

| Peran Scene | Misi | ID Produk | Tanggal & Jam (UTC) | Orbit | Level Pemrosesan | % Awan di AOI | Kanal | Ukuran Piksel | CRS |
|---|---|---|---|---|---|---|---|---|---|
| Sebelum (Kering) | Sentinel-1 | `[isi ID lengkap]` | `YYYY-MM-DD HH:MM UTC` | `[Asc/Desc]` | `GRD` | `N/A` (Radar) | `VV` | `10 m × 10 m` | `[mis. EPSG:32647]` |
| Saat/Sesudah Banjir | Sentinel-1 | `[isi ID lengkap]` | `YYYY-MM-DD HH:MM UTC` | `[Asc/Desc]` | `GRD` | `N/A` (Radar) | `VV` | `10 m × 10 m` | `[mis. EPSG:32647]` |
| Referensi Visual *(opsional)* | Sentinel-2 | `[isi ID lengkap]` | `YYYY-MM-DD HH:MM UTC` | `-` | `L2A` | `[xx %]` | `RGB (B4,B3,B2)` | `10 m × 10 m` | `[mis. EPSG:32647]` |

---

## Struktur Folder Repository

```text
tubes-pcd-kelompok14/
├── README.md
├── requirements.txt
├── .gitignore
├── data/
│   ├── raw/                               # GeoTIFF mentah dari Drive (diabaikan git)
│   ├── aoi.geojson                        # Batas AOI georeferensi (maks ~20x20 km)
│   ├── metadata_scenes.csv                # Tabel metadata scene
│   └── baseline_points.geojson            # 100-200 titik/poligon berlabel (atau .csv)
├── notebooks/
│   ├── 01_eda_dataset.ipynb               # Kayis: EDA & visualisasi awal
│   ├── 02_preprocessing_segmentation.ipynb # Nabil: dB, speckle filter, segmentasi & change detection
│   └── 03_features_evaluation.ipynb       # Fauzan: Luas km², GLCM, regionprops, evaluasi baseline
├── src/                                   # Modul helper Python (opsional)
└── outputs/
    └── figures/                           # Grafik & peta PNG (wajib beri atribusi)
```

---

## Cara Menjalankan (Lokal / Google Colab)

### 1. Lingkungan Lokal
```bash
git clone <URL_REPO_GITHUB>
cd tubes-pcd-kelompok14
python -m venv .venv
# Windows PowerShell:
.venv\Scripts\Activate.ps1
# Linux/macOS:
# source .venv/bin/activate

pip install -r requirements.txt
jupyter notebook
```

### 2. Google Colab
1. Upload/mount Google Drive yang berisi `s1_before.tif` dan `s1_after.tif`.
2. Clone repository ini di Colab atau buka notebook dari GitHub.
3. Install `rasterio` jika belum tersedia (`!pip install rasterio scikit-image geopandas`).
4. Sesuaikan variabel `BEFORE_TIF` dan `AFTER_TIF` di sel konfigurasi awal masing-masing notebook.

---

## Atribusi Data

Setiap gambar, peta, dan figur yang dihasilkan dari citra Sentinel wajib mencantumkan atribusi berikut:

> *"Contains modified Copernicus Sentinel data 2026"*
