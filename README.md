# NO₂ over Almaty: satellite vs. ground stations

Almaty sits in a basin at the foot of the Ile-Alatau mountains. In winter, temperature inversions trap air near the ground, and pollution builds up. The TROPOMI satellite (Sentinel-5P) measures NO₂ in the whole air column. A ground station measures it only at the surface. I wanted to know why the two do not agree.

**Question:** Does adding the height of the boundary layer help to explain ground-level NO₂ from the satellite NO₂ column in Almaty, a city at the foot of the mountains?

**Status:** work in progress. In winter 2021/22, the boundary layer height raises the share of day-to-day change at the stations that I can explain from 12% (satellite alone) to 37%. On days with a shallow boundary layer the stations read more NO₂ in both winters, but the satellite column does not follow. In summer I found no clear effect of the layer on the stations. I also tested if the link between the satellite and the stations gets weaker on shallow days. The result is not clear: the range of the effect includes zero in both winters ([docs/04](docs/04_combine_and_analyse.md)).

## Main results

![Shallow and deep boundary layer days](figures/blh_comparison.png)

![Stations and satellite on shallow and deep days](figures/05_shallow_vs_deep_three_seasons.png)

The short version and the captions are in [docs/06_portfolio_text.md](docs/06_portfolio_text.md).

## Data

| Data | Source | What I use |
|---|---|---|
| Ground NO₂, hourly | [AirDatakz-OpenData](https://github.com/qazybekb/AirDatakz-OpenData), `almaty/no2.csv.gz`, version of 8 December 2026 (commit `113235c`) | 11 Kazhydromet stations, 2021–2026 |
| Satellite NO₂ | Sentinel-5P TROPOMI, via Google Earth Engine | tropospheric NO₂ column |
| Boundary layer, temperature | ERA5 (Copernicus Climate Data Store) | boundary layer height, wind, 2 m temperature, temperature on pressure levels (for the inversion) |
| Daily bulletins | Kazhydromet daily air quality bulletins, 2023–2025 (collected by me) | cross-check only |

## Steps

| # | Step | Notebook | Notes |
|---|---|---|---|
| 1 | Quality check of the stations | `notebooks/01_station_qc.ipynb` | [docs/01_station_qc.md](docs/01_station_qc.md) |
| 2 | TROPOMI at the stations | `notebooks/02_tropomi_at_stations.ipynb` | [docs/02_tropomi_at_stations.md](docs/02_tropomi_at_stations.md) |
| 3 | ERA5 boundary layer | `notebooks/03_era5_boundary_layer.ipynb` | [docs/03_era5_boundary_layer.md](docs/03_era5_boundary_layer.md) |
| 4 | Satellite, stations and weather together | `notebooks/04_combine_and_analyse.ipynb` | [docs/04_combine_and_analyse.md](docs/04_combine_and_analyse.md) |
| 5 | Maps in QGIS | `notebooks/05a_blh_composites.ipynb`, `qgis/almaty_no2.qgz` | [docs/05_qgis_maps.md](docs/05_qgis_maps.md) |
| 5b | Size of the circle around the station (1, 3, 5 km) | `notebooks/05b_buffer_sensitivity.ipynb` | [docs/05b_buffer_sensitivity.md](docs/05b_buffer_sensitivity.md) |
| 6 | Summary and figure captions | | [docs/06_portfolio_text.md](docs/06_portfolio_text.md) |

## Folder structure

```
NO2 project/
├── README.md          this file
├── docs/              plain-language notes for each step
├── notebooks/         one notebook per step, run in order
├── data/raw/          downloaded files (the notebooks download them, only the three small satellite maps are on GitHub)
├── data/processed/    small result tables
├── figures/           plots and maps
├── qgis/              QGIS project and styles
└── environment.yml    Python packages
```

## How to run

You need three things first:

- a Google Earth Engine account and a Google Cloud project that is registered for Earth Engine
- a Copernicus Climate Data Store account (step 3 asks for the token and says how to get it)
- Python with conda

Then, in the terminal:

```
conda env create -f environment.yml
conda activate no2
export EE_PROJECT=name-of-your-google-cloud-project
jupyter lab
```

`export` sets a variable for this terminal window. The notebooks 02, 05a and 05b read the project name from it, so my own project name is not in the code. The first time, uncomment `ee.Authenticate()` in notebook 02 and log in.

Open the notebooks in order. Step 3 sends the ERA5 requests and saves their ids in `data/raw/era5/request_ids.json`. Copernicus can take hours to answer, so I run the download cell again later until all files are there.

The QGIS project also uses a terrain model of the area (`data/raw/dem_almaty.tif`, 48 MB) and a hillshade made from it. The hillshade (13 MB) is in the repo (`data/processed/hillshade_almaty.tif`). The terrain model is too big for GitHub. To make it again: download the Copernicus GLO-30 elevation model for the area around the city (the OpenTopography plugin in QGIS does this), save it as `data/raw/dem_almaty.tif` and make the hillshade with the QGIS hillshade tool (settings are in [docs/05](docs/05_qgis_maps.md)).

## License

The code is under the MIT license. The data belongs to its owners: Copernicus (Sentinel-5P, ERA5, GLO-30), Kazhydromet and AirDatakz, and OpenStreetMap contributors.
