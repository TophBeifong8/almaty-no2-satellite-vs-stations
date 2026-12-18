# Step 2. TROPOMI NO₂ at the stations

## What I did

I took the satellite NO₂ value above each station for every day the satellite could see it.

- Satellite: TROPOMI on Sentinel-5P. It passes over Almaty once a day, around 08:20 UTC (14:20 local time in my seasons, Almaty was on UTC+6 until 1 March 2024).
- What it measures: the tropospheric NO₂ column, the total amount of NO₂ between the ground and about 10 km. It is not the same as the concentration at the ground, which is exactly what this project is about.
- Data: the Google Earth Engine collection `COPERNICUS/S5P/OFFL/L3_NO2`. The Earth Engine catalog says it has already removed pixels with a quality value below 75% for this band (clouds, snow, bad retrievals). The example command on the same page uses a limit of 50, so I am not fully sure which limit was applied. I did not check it against the original TROPOMI files.
- Seasons: winter 2021/22 (main), winter 2023/24 (second check), summer 2021 (control).

Notebook: `notebooks/02_tropomi_at_stations.ipynb`

## How

1. Around each station I drew a circle with a 3 km radius. One TROPOMI pixel is about 5.5 × 3.5 km, so a smaller circle often hits no data.
2. For each satellite image I took the mean NO₂ inside each circle and counted the grid cells with data. Zero cells means clouds, and I dropped that station-day.
3. I converted mol/m² to 10¹⁵ molecules/cm² (multiply by 60221). This is the unit most papers use, and the numbers become easy to read (around 5–20 instead of 0.0001).
4. If two orbits covered a station on the same day, I kept the one closest to 08:20 UTC.
5. I requested the data one month at a time, so each request to Earth Engine stays small.

## Results

| Season | Days with a satellite value | Median NO₂ (10¹⁵ molec/cm²) |
|---|---|---|
| Summer 2021 | 76 of 92 | 4.9 |
| Winter 2021/22 | 72 of 120 | 13.1 |
| Winter 2023/24 | 48 of 91 | 16.5 |

Winter has fewer usable days because of clouds and snow, but 72 days is enough for my main season. Winter NO₂ is about three times higher than summer, which makes sense: more heating, and inversions keep the pollution near the city.

## Things to keep in mind

- **Processing versions.** Earth Engine stores the original processing of each period, not the later reprocessing. Summer 2021 is version 1.4 and 2.2, winter 2021/22 is 2.2 and 2.3 (the switch is in mid-November 2021), and winter 2023/24 is 2.6. KNMI, who make this product, say version 2.6 should be used with care because of a side effect in its cloud algorithm ([TEMIS version overview](https://www.temis.nl/airpollution/no2col/tropomi_no2_data_versions.php)). Because of this I compare things inside one season, and I do not compare absolute levels between seasons. A consistent reprocessed record (version 2.4) exists for 2018 to July 2022 at the Copernicus Data Space, which would be a good upgrade later.
- **Time of the image.** `time_utc` is the start time of the image in Earth Engine, which is the start of the whole orbit file. It falls between 06 and 08 UTC. It is not the moment the satellite is above the station, which is later. I use it only to choose one pass when two orbits cover Almaty on the same day. For matching with the stations I use the 08 UTC station hour, and the mean of 07 to 09 UTC as a check in step 4.
- **Grid cells, not real pixels.** Earth Engine resamples the data to a 1.1 km grid, so `n_pixels` counts grid cells (about 44 for a full circle), not original TROPOMI pixels.
- **Broken stations.** I downloaded the satellite value for all 11 stations, including the 3 that failed the quality check in step 1. I drop them in the analysis step, so it stays visible that they were checked and excluded.

## Output files

- `data/processed/tropomi_at_stations.csv`: one row per station and day, with the NO₂ column, the number of grid cells and the processing version.
- Google Drive, folder `NO2_project`: `tropomi_no2_winter_2021_22.tif`, the winter mean map for QGIS. I download it into `data/raw/`.
