# Suyatağı Deresi Alt Havzası – Ön Hidroloji ve Duyarlılık Çalışması

İklim Bilimi ve Meteoroloji Mühendisliği portföyü kapsamında, açık verilerle hazırlanmış 7 günlük çalışmanın **1. gün ön etüt ve CBS adımıdır** (1D/2D hidrolik modelleme veya resmi taşkın raporu değildir)[cite: 1, 10].

- **Durum:** Gün 1 tamamlandı (Havza sınırı, eğim, dere ağı maskelemesi ve ön skor haritası)[cite: 1, 10]
- **Havza / Çıkış Noktası:** Suyatağı Deresi Alt Havzası (`outlet`)[cite: 1, 10]
- **Koordinat / Projeksiyon:** WGS 1984 UTM Zone 37N (`EPSG:32637`)
- **Alan:** ~27,4 km²

## Klasör Yapısı
- `gis/` – `havza.mxd`, `Analiz.gdb` (`havza`, `slope_havza`, `facc_havza`, `streams_havza`, `taskin_skor`)[cite: 1, 3, 4, 6, 10]
- `data_raw/` – Ham veriler (`.gitignore` ile hariç)[cite: 10]
- `outputs/` – Layout View pafta çıktıları (PNG/PDF)[cite: 10]
- `scripts/` – Planlanan (Gün 2–7)[cite: 10]
- `report/` – Planlanan (Gün 2–7)[cite: 10]

## Yapılan Adımlar (Gün 1)
- `Fill` → `Flow Direction` → `Flow Accumulation` → `Watershed` (`havza`)[cite: 1]
- `Extract by Mask` ile `slope_havza`, `facc_havza` ve `streams_havza` üretimi[cite: 1, 6]
- `Reclassify` (5 sınıf) ve `Raster Calculator` ile `taskin_skor` ön indeksi[cite: 1, 3, 4]

## Veri Kaynakları ve Planlanan Adımlar
- **DEM (Kullanılan):** Copernicus DEM GLO-30 (~30 m)[cite: 10]
- **İklim / Yeniden Analiz (Planlanan):** ERA5-Land, CHIRPS[cite: 10]
- **Arazi / Toprak (Planlanan):** CORINE veya ESA WorldCover, SoilGrids/HSG[cite: 10]

## Uyarı / Sınırlar
Bu çalışma portföy amaçlı açık verilerle üretilmiştir; resmi ruhsat, kesin proje veya DSİ/MGM onaylı mühendislik raporu yerine geçmez[cite: 10].

![Suyatağı Stream Sub-Basin Preliminary Flood Susceptibility Index](outputs/havza_son.jpg)