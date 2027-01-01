# PIXDELTA — Earth Diff.

> **Catching illegal concrete over Uttar Pradesh's disappearing ponds and green cover—pixel by pixel.**  
> `#PixelsDontLie` · **Track:** Spatial Web & Smart Civic Infrastructure · **Team:** Unmedicated & Unsupervised (Utkarsh & Ashita)

PixDelta is a geospatial forensics platform that detects urban encroachment, disappearing water bodies (*talabs*), and vegetation loss across Uttar Pradesh using open satellite imagery. Drop a pin anywhere in UP, swipe across same-season historical epochs (`2019` vs. `2026`), inspect exact square meters lost, and export a timestamped NGT / RTI evidence report.

---

## How It Works

1. **Pull:** Queries free, keyless 10m **Sentinel-2 L2A** satellite imagery via Microsoft Planetary Computer & Element84 Earth Search STAC APIs—zero government APIs required.
2. **Match:** Selects cloud-free captures from the **same post-monsoon season** (Oct–Nov) so natural summer drying is never misclassified as concrete encroachment.
3. **Diff:** Computes multi-spectral band indices pixel by pixel:
   - **Water Loss (`MNDWI`):** $(\text{Green} - \text{SWIR1}) / (\text{Green} + \text{SWIR1})$
   - **Green Loss (`NDVI`):** $(\text{NIR} - \text{Red}) / (\text{NIR} + \text{Red})$
   - **Concrete Gain (`NDBI`):** $(\text{SWIR1} - \text{NIR}) / (\text{SWIR1} + \text{NIR})$
   - **Encroachment Rule:** `(Water_Before OR Green_Before) AND Concrete_After`
4. **Prove:** Renders an interactive Before/After swipe map, clickable flagged polygons with spectral deltas, and a 1-click NGT / RTI Evidence Report.

---

## Architecture

```text
User Pin / AOI Selection (UP)
        │
        ▼
Vercel Serverless API (/api)
  ├── Planetary Computer STAC & TiTiler Crop API (Sentinel-2 L2A)
  └── Spectral Diff Engine (NumPy / Pillow) -> GeoJSON + Area Lost (m²)
        │
        ▼
Interactive Monochrome Workstation
  ├── Before / After Satellite Swipe Canvas
  ├── Clickable Red Encroachment Polygons & 10m Pixel Grid
  └── 1-Click NGT / RTI Forensic Report Export
```

---

## Tech Stack

- **Frontend:** HTML5 / CSS3 / Vanilla JS (or Next.js + MapLibre GL), `IBM Plex Mono` & `Plus Jakarta Sans`
- **Backend / Spectral Engine:** Python (`requests`, `numpy`, `Pillow`) on Vercel Serverless Functions
- **Satellite Data:** Sentinel-2 Level-2A (10m) via Microsoft Planetary Computer STAC & Element84 Earth Search

---

## Open-Source & Data Citations

In accordance with **Hack Uttar Pradesh 2026** originality guidelines, all external datasets and open-source tools used are cited below:

- **Copernicus Sentinel-2 L2A Data:** European Space Agency (ESA) / Copernicus Programme (open access).
- **Microsoft Planetary Computer STAC & Data API:** [`planetarycomputer.microsoft.com`](https://planetarycomputer.microsoft.com/) (anonymous public STAC access).
- **Element84 Earth Search STAC API:** [`earth-search.aws.element84.com/v1`](https://earth-search.aws.element84.com/v1) (open AWS Sentinel-2 L2A archive).
- **Spectral Indices Methodology:**
  - *MNDWI:* Xu, H. (2006), Modification of normalised difference water index (NDWI) to enhance open water features.
  - *NDBI:* Zha, Y., Gao, J., & Ni, S. (2003), Use of normalized difference built-up index in automatically mapping urban areas.
  - *NDVI:* Rouse, J. W. et al. (1974), Monitoring vegetation systems in the Great Plains with ERTS.
- **Open-Source Libraries:** Python `NumPy`, `Pillow`, `Requests`.

---

## License

See [LICENSE](LICENSE).
