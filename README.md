# NO₂ over Almaty: satellite vs. ground stations

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25236059.svg)](https://doi.org/10.5281/zenodo.25236059)

Almaty sits in a basin at the foot of the Ile-Alatau mountains. In winter, temperature inversions trap air near the ground, and pollution builds up. The TROPOMI satellite (Sentinel-5P) measures the tropospheric NO₂ column (from the ground up to about 10 km). A ground station measures it only at the surface. I wanted to know why the two do not agree.

**Question:** Does adding the height of the boundary layer help to explain ground-level NO₂ from the satellite NO₂ column in Almaty, a city at the foot of the mountains?

**Status:** In winter 2021/22, the boundary layer height raises the share of day-to-day change at the stations that I can explain from 12% (satellite alone) to 37%. When I predict weeks that were left out of the fit, it is 1% with the satellite alone and 30% with the boundary layer height. On days with a shallow boundary layer the stations read more NO₂ in both winters, but the satellite column does not follow. In summer I found no clear effect of the layer on the stations. The results are for clear days only (the satellite needs a clear sky), and winter 2023/24 is much less certain than winter 2021/22. I also tested if the link between the satellite and the stations gets weaker on shallow days. The result is not clear: the range of the effect includes zero in both winters ([docs/04](docs/04_combine_and_analyse.md)).

## Main results

![Shallow and deep boundary layer days](figures/blh_comparison.png)

![Stations and satellite on shallow and deep days](figures/05_shallow_vs_deep_three_seasons.png)

The short version and the captions are in [docs/06_portfolio_text.md](docs/06_portfolio_text.md).

## What is in this repository

| Path | What it is |
|---|---|
| `notebooks/01_station_qc.ipynb` | quality check of the stations, marks broken sensors |
| `notebooks/02_tropomi_at_stations.ipynb` | satellite NO₂ around each station (Earth Engine) |
| `notebooks/03_era5_boundary_layer.ipynb` | ERA5 weather at 08 UTC (Copernicus Climate Data Store) |
| `notebooks/04_combine_and_analyse.ipynb` | joins everything, models, figures and checks |
| `notebooks/05a_blh_composites.ipynb` | satellite maps for shallow and deep days (Earth Engine) |
| `notebooks/05b_buffer_sensitivity.ipynb` | 1, 3 and 5 km circles around the stations (Earth Engine) |
| `docs/` | a short note for each step: what I did, results, limits |
| `data/processed/` | small tables made by the notebooks |
| `data/raw/` | four satellite GeoTIFFs used in QGIS. Other raw files are not here, the notebooks download them |
| `figures/` | plots and maps |
| `qgis/` | QGIS project and styles |
| `portfolio/` | project web page |
| `environment.yml` | Python packages, with the exact versions I used (conda-forge, macOS) |

## Data

| Data | Where it comes from | Used in |
|---|---|---|
| Ground NO₂, hourly, 11 Kazhydromet stations | [AirDatakz-OpenData](https://github.com/qazybekb/AirDatakz-OpenData), `almaty/no2.csv.gz`, fixed version of 8 December 2026 (commit `113235c`) | 01, 04 |
| Satellite NO₂ | Sentinel-5P TROPOMI, Google Earth Engine `COPERNICUS/S5P/OFFL/L3_NO2`, band `tropospheric_NO2_column_number_density` | 02, 05a, 05b |
| Weather | ERA5 from the Copernicus Climate Data Store: `reanalysis-era5-single-levels` and `reanalysis-era5-pressure-levels`, 08 UTC, 2021–2024 | 03 |
| Terrain | Copernicus GLO-30 elevation model (only for the QGIS maps, not in the repo) | QGIS |
| City and district borders | © OpenStreetMap contributors | QGIS |
| Daily air quality bulletins | Kazhydromet, 2023–2025 (collected by author) | cross-check only |

Seasons: summer 2021 (June to August), winter 2021/22 (November to February) and winter 2023/24 (December to February).

## How to reproduce

**Quick way, no accounts needed.** The tables from steps 1 to 3 are in `data/processed/` in the [GitHub repository](https://github.com/TophBeifong8/almaty-no2-satellite-vs-stations). The Zenodo archive has the code only, without `data/` and `portfolio/`. Notebook 04 runs from them and gives all numbers and figures of the analysis. Only check E in section 11 needs the ERA5 file from step 3.

**Full way, from the raw data.**

1. Install conda and make the environment:
   ```
   conda env create -f environment.yml
   conda activate no2
   ```
2. For steps 2, 5a and 5b: a Google Earth Engine account and a Google Cloud project registered for Earth Engine. Put the project name in the terminal before you start Jupyter:
   ```
   export EE_PROJECT=name-of-your-project
   ```
   The first time, uncomment `ee.Authenticate()` in notebook 02.
3. For step 3: a Copernicus Climate Data Store account. Notebook 03 says how to save the key.
4. Start Jupyter with `jupyter lab` and run the notebooks in order: 01, 02, 03, 04, 05a, 05b.

Things to know:

- Step 3 waits in the Copernicus queue, which can take hours. Run the download cell again later.
- Steps 2, 5a and 5b send the maps to Google Drive. Download them into `data/raw/` for QGIS.
- The QGIS project needs the terrain model `data/raw/dem_almaty.tif` (48 MB, too big for GitHub). Download Copernicus GLO-30 for the area (for example with the OpenTopography plugin in QGIS). The hillshade made from it is in `data/processed/hillshade_almaty.tif`, settings in [docs/05](docs/05_qgis_maps.md).
- Earth Engine stores the original TROPOMI processing, so the processor version changes between seasons (see [docs/02](docs/02_tropomi_at_stations.md)).

## How to cite

The code is archived on Zenodo: https://doi.org/10.5281/zenodo.25236059 (this DOI always points to the latest version).

Tashibayeva, G. (2026). *NO2 over Almaty: TROPOMI satellite and ground stations (code)* (v1.0.2). Zenodo. https://doi.org/10.5281/zenodo.25236059

## License

The code (notebooks) is under the MIT license, see `LICENSE`. The data is not mine and keeps the license of its source. The files in `data/`, `figures/` and `portfolio/` contain data from these sources:

| Data | License | Credit |
|---|---|---|
| Ground NO₂ (AirDatakz-OpenData, from Kazhydromet) | [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/): non-commercial use only | AirData.kz. Open Air Quality Dataset for Kazakhstan. Global Shapers Almaty Hub, 2019–present. https://airdata.kz |
| Sentinel-5P TROPOMI | [Copernicus Sentinel data licence](https://ads.atmosphere.copernicus.eu/licences/ec-sentinel): free use, credit required | Contains modified Copernicus Sentinel data (2021–2024), processed by ESA/KNMI, accessed through Google Earth Engine |
| ERA5 | [CC BY 4.0](https://cds.climate.copernicus.eu/datasets/reanalysis-era5-single-levels) | Contains modified Copernicus Climate Change Service information (2021–2024). Hersbach et al. (2023), ERA5 hourly data on single levels ([doi:10.24381/cds.adbb2d47](https://doi.org/10.24381/cds.adbb2d47)) and on pressure levels ([doi:10.24381/cds.bd0915c6](https://doi.org/10.24381/cds.bd0915c6)) |
| Copernicus GLO-30 DEM (hillshade) | [Copernicus DEM license](https://documentation.dataspace.copernicus.eu/APIs/SentinelHub/Data/DEM/resources/license/License-COPDEM-30.pdf) | Produced using Copernicus WorldDEM-30 © DLR e.V. 2010-2014 and © Airbus Defence and Space GmbH 2014-2018 provided under COPERNICUS by the European Union and ESA; all rights reserved |
| City and district borders | [ODbL](https://opendatacommons.org/licenses/odbl/) | © OpenStreetMap contributors |
| Basemap in the maps | Esri terms of use | Esri, HERE, Garmin, © OpenStreetMap contributors |

The European Commission, ESA and ECMWF are not responsible for any use of this information. The daily Kazhydromet bulletins I used as a cross-check are not in this repository.

## Use of AI tools

Claude was used as a programming assistant for code review, debugging, and improving documentation. All methodological decisions and interpretation of results remain the author's responsibility.
