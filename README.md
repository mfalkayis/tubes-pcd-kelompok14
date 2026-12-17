# Tugas Besar Pengolahan Citra Digital (PCD) — Kelompok 14

**Topik 2:** Banjir Sumatra Utara (Studi Kasus Kabupaten Deli Serdang, 27–30 Oktober 2026)  
**Mata Kuliah:** Pengolahan Citra Digital (Gasal 2026/2027) — Program Studi Informatika, ITK  
**Deadline Brief:** 7 Desember 2026

---

## Anggota Kelompok 14 & Pembagian Peran

| Nama | NIM | Peran | Tanggung Jawab |
|---|---|---|---|
| **Muhammad Farel Alkayis** | `11241053` | Koordinator, Repo & EDA | Manajemen GitHub & Google Drive, konteks berita/rumusan masalah, `notebooks/01_eda_dataset.ipynb` |
| **Rhadyt Insan Faryabie** | `11241077` | Akuisisi Data & AOI | Pemilihan scene Sentinel-1 (orbit sama), pembuatan `data/raw/aoi.geojson`, ekspor GeoTIFF VV asli, metadata scene & referensi Sentinel-2 |
| **Muhammad Nabil Ihyalfikra** | `11241058` | Pra-pemrosesan & Segmentasi | Konversi ke dB, perbandingan filter speckle (Lee, Median, Bilateral), thresholding air, morfologi, deteksi perubahan (`notebooks/02_preprocessing_segmentation.ipynb`) |
| **Muhammad Fauzan Akmal** | `11241054` | Baseline, Fitur & Evaluasi | Digitasi 150–200 titik/poligon baseline, perhitungan luas ($\text{km}^2$), fitur tekstur GLCM & bentuk, evaluasi metrik (`notebooks/03_features_evaluation.ipynb`) |

---

## Rumusan Masalah Terukur

> *"Berapa $\text{km}^2$ luas genangan banjir baru di AOI Kabupaten Deli Serdang (Kecamatan Percut Sei Tuan, Batang Kuis, sekitar Bandara Kualanamu hingga sebagian Medan Timur/Tembung) pada citra Sentinel-1C tanggal 31 Oktober 2026 dibandingkan dengan kondisi kering pada tanggal 19 Oktober 2026?"*

---

## Konteks Kejadian & Sumber Resmi

- **BNPB (30 Oktober 2026, Jawa Pos):** Mencatat 7.327 rumah terendam di Kabupaten Deli Serdang dan 2.405 KK terdampak di Kota Medan.
- **BPBD Kabupaten Deli Serdang (29 Oktober 2026, KlikMetro.com):** Banjir terjadi sejak 27 Oktober 2026 dan bertambah akibat banjir kiriman pada 29 Oktober 2026, merendam 5.403 rumah di 16 desa dan 8 kecamatan (terluas di Kecamatan Tanjung Morawa dan Hamparan Perak; terparah di Desa Dalu X A/B Tanjung Morawa dan Desa Tumpatan Nibung Batang Kuis).

---

## Tautan Dataset (Google Drive)

File GeoTIFF mentah berukuran besar (atau $>100\text{ MB}$) disimpan di Google Drive bersama dan **tidak** diunggah ke GitHub:

- **Link Google Drive Dataset:** `https://drive.google.com/drive/folders/1Itrl9D8-ONT6HQ6ifydVyy5kBSNedCqw?usp=drive_link`
- Letakkan file unduhan dari Drive ke folder lokal `data/raw/` (atau akses via Google Drive di Colab):
  - `S1_Kering_20261019_VV.tif` (Sentinel-1C VV sebelum banjir / kondisi kering, `float32`, `EPSG:32647`, `1889 × 1770 px`)
  - `S1_Banjir_20261031_VV.tif` (Sentinel-1C VV saat/sesudah banjir, `float32`, `EPSG:32647`, `1889 × 1770 px`)
  - `S2_Kering_20260823_RGB.tif` *(referensi visual, Sentinel-2B L2A RGB `uint16`, `EPSG:32647`, `1889 × 1770 px`)*

---

## Tabel Metadata Scene

*(Diisi berdasarkan scene final yang diekspor dari Copernicus Browser / GEE. Data detail juga disimpan di `data/metadata_scenes.csv`.)*

| Peran Scene | Misi | ID Produk | Tanggal & Jam (UTC) | Orbit | Level Pemrosesan | % Awan di AOI | Kanal | Ukuran Piksel | CRS |
|---|---|---|---|---|---|---|---|---|---|
| Sebelum (Kering) | Sentinel-1C | `S1C_IW_GRDH_1SDV_20261019T231106_20261019T231135_009960_013DBC_7123.SAFE` | `2026-10-19 23:11:06 UTC` | `DESCENDING` | `IW GRD` | `N/A` (Radar) | `VV` | `10 m × 10 m` | `EPSG:32647` |
| Saat/Sesudah Banjir | Sentinel-1C | `S1C_IW_GRDH_1SDV_20261031T231106_20261031T231135_010135_0143B1_2045.SAFE` | `2026-10-31 23:11:06 UTC` | `DESCENDING` | `IW GRD` | `N/A` (Radar) | `VV` | `10 m × 10 m` | `EPSG:32647` |
| Referensi Visual *(opsional)* | Sentinel-2B | `S2B_MSIL2A_20260823T033529_N0512_R061_T47NME_20260823T072632.SAFE` | `2026-08-23 03:35:29 UTC` | `-` | `L2A` | `3,90%` | `RGB (B4,B3,B2)` | `10 m × 10 m` | `EPSG:32647` |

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
