# NO₂ over Almaty: satellite vs. ground stations

Almaty sits in a basin at the foot of the Ile-Alatau mountains. In winter, temperature inversions trap air near the ground, and pollution builds up. I want to see how well the TROPOMI satellite (Sentinel-5P) tracks NO₂ measured at ground stations, and how inversions break that link.

**Question:** does the link between the satellite NO₂ column and ground NO₂ get weaker when the boundary layer is shallow?

**Status:** work in progress. In winter 2021/22, the boundary layer height raises the share of day-to-day change at the stations that I can explain from 12% (satellite alone) to 37%. On days with a shallow boundary layer the stations read more NO₂ in both winters, but the satellite column does not follow. In summer the layer makes no difference to the stations.

## Main results

![Shallow and deep boundary layer days](figures/blh_comparison.png)

![Stations and satellite on shallow and deep days](figures/05_shallow_vs_deep_three_seasons.png)

The short version and the captions are in [docs/06_portfolio_text.md](docs/06_portfolio_text.md).

## Data

| Data | Source | What I use |
|---|---|---|
| Ground NO₂, hourly | [AirDatakz-OpenData](https://github.com/qazybekb/AirDatakz-OpenData), `almaty/no2.csv.gz` | 11 Kazhydromet stations, 2021–2026 |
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
| 5 | Maps in QGIS | `qgis/almaty_no2.qgz` | [docs/05_qgis_maps.md](docs/05_qgis_maps.md) |
| 6 | Summary and figure captions | | [docs/06_portfolio_text.md](docs/06_portfolio_text.md) |

## Folder structure

```
NO2 project/
├── README.md          this file
├── docs/              plain-language notes for each step
├── notebooks/         one notebook per step, run in order
├── data/raw/          downloaded files (not on GitHub, the notebooks download them)
├── data/processed/    small result tables
├── figures/           plots and maps
├── qgis/              QGIS project and styles
└── environment.yml    Python packages
```

## How to run

```
conda env create -f environment.yml
conda activate no2
jupyter lab
```

Then open the notebooks in order.

## License

The code is under the MIT license. The data belongs to its owners: Copernicus (Sentinel-5P, ERA5, GLO-30), Kazhydromet and AirDatakz, and OpenStreetMap contributors.
