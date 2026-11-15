# Lab 4: GeoPandas Vector Data Fundamentals

**Course:** GIS Programming, ESI Sidi Bel Abbès
**Semester:** 2026-2027
**Deliverable:** Jupyter Notebook (`.ipynb`)

This lab covers the basics of vector data with GeoPandas, using the governorates of the Gaza Strip and the wilayas of Algeria as datasets.

## Objectives

- Load spatial data and inspect a `GeoDataFrame` (shape, dtypes, CRS, bounds, geometry types)
- Create `GeoDataFrame`s from scratch (points from coordinates)
- Reproject to a UTM CRS for accurate area calculations
- Save spatial data in multiple formats and compare them
- Compute centroids and convex hulls
- Visualize vector layers with matplotlib

## Project Structure

```
.
├── lab4_geopandas_fundamentals.ipynb   # solved lab (code + outputs)
├── lab4_geopandas_fundamentals.html    # HTML export of the notebook
├── gadm41_DZA_1.json                   # Algeria wilayas (GADM 4.1, level 1)
├── gadm41_PSE_1.json                   # Palestine governorates (GADM 4.1, level 1)
├── README.md
└── output/                             # generated when the notebook runs
```

## Requirements

- Python 3.9 or newer
- Jupyter Notebook, JupyterLab or VS Code with the Jupyter extension
- Libraries: `geopandas`, `pandas`, `numpy`, `matplotlib`, `shapely`, `pyproj`, `pyogrio`

```bash
pip install geopandas pandas numpy matplotlib shapely pyproj pyogrio
```

On Windows, if the install fails, use conda instead:

```bash
conda install -c conda-forge geopandas pyogrio
```

## How to Run

1. Put the notebook and the two `.json` data files in the same folder.
2. Open `lab4_geopandas_fundamentals.ipynb`.
3. Choose **Kernel > Restart & Run All**.

The data is read from the local files, so no internet connection is needed. The `output/` folder is created automatically.

## Notebook Contents

| Part | Exercises | What it does |
|------|-----------|--------------|
| **A** | A1 to A8 | Load Palestine data, filter the 5 Gaza governorates, inspect the GeoDataFrame, compute areas in EPSG:32636, find centroids, create the refugee camps layer, plot governorates and camps |
| **B** | B1 to B7 | Load Algeria wilayas, list names, compute areas in EPSG:32631, rank the 5 largest and smallest, create the major cities layer, plot a choropleth with a cities overlay, export to GeoPackage |
| **C** | C1 to C4 | Save Gaza and Algeria data as GeoJSON, Shapefile and GeoPackage, compare file sizes, reload and check consistency |
| **D** | D1 to D3 | Dissolve geometries, compute centroids and convex hulls, compare actual area to hull area, plot both regions side by side |

## Generated Output

All files are written to `output/`:

- **Plots (PNG):** `gaza_governorates`, `gaza_camps_governorates`, `algeria_area_comparison`, `algeria_wilayas_cities`, `convex_hulls_comparison`
- **GeoJSON:** `gaza_governorates`, `gaza_camps`, `algeria_wilayas`, `algeria_cities`
- **Shapefile:** same four layers, each with its `.shp`, `.dbf`, `.shx`, `.prj` and `.cpg` files
- **GeoPackage:** `gaza_governorates.gpkg`, `gaza_camps.gpkg`, `algeria_wilayas.gpkg`, `algeria_cities.gpkg`, and `algeria_data.gpkg` with the `wilayas` and `cities` layers

## Notes

- **CRS:** the source data is in EPSG:4326 (degrees). Areas are computed after reprojecting to UTM (zone 36N for Gaza, zone 31N for Algeria), because areas in degrees are meaningless.
- **Shapefile limitations:** column names are truncated to 10 characters, which is visible in the C4 comparison. GeoJSON is the largest file, and GeoPackage is a single file holding several layers.
- **Wilaya count:** the lab says 58, but the GADM 4.1 file may contain fewer. The notebook prints the actual number.
- **Warnings:** computing centroids on unprojected data triggers a GeoPandas warning. This is expected, since the lab asks for geographic coordinates.
- **Algeria area:** the UTM 31N projection is a single-zone approximation for a very large country, so the total is approximate.

## Troubleshooting

| Problem | Fix |
|---------|-----|
| `DataSourceError` or file not found | Check that the `.json` files are in the same folder as the notebook |
| `ModuleNotFoundError` after `pip install` | Restart the kernel and run Setup again |
| Shapefile export error | Make sure `pyogrio` is installed and no layer has a second geometry column |
| Plots not showing | Run `%matplotlib inline` in a cell before plotting |

## Data Source

Administrative boundaries from [GADM 4.1](https://gadm.org), level 1.
