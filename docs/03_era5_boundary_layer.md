# Step 3. Weather at the satellite overpass (ERA5)

## What I did

I took the weather over Almaty at 08 UTC for every day of my three seasons. The satellite sees the tropospheric NO₂ column (from the ground up to about 10 km). A station only sees the air near the ground. The weather tells me how much of the column is close to the ground, so I need it to compare the two.

- Data: ERA5, the weather reanalysis from Copernicus (Climate Data Store). Grid cell about 28 km.
- Time: 08 UTC every day, close to the satellite pass.
- Seasons: summer 2021, winter 2021/22, winter 2023/24.

Notebook: `notebooks/03_era5_boundary_layer.ipynb`

## What I took and why

- **Boundary layer height (BLH).** The depth of the air layer near the ground that mixes. When it is low, the pollution is squeezed into a thin layer and the stations read high. This is the main variable.
- **Temperature at 2 m.** Needed for the inversion check.
- **Temperature above the ground.** An inversion means the air a few hundred meters up is warmer than the air at the ground. Cold air stays at the bottom and the pollution stays with it.
- **Wind at 10 m.** Strong wind blows the pollution away.
- **Surface pressure.** I use it to check that I picked the right place (see below).

## Problem with the grid cell

My first choice was the cell closest to the city center (43.25 N, 77.0 E). Its mean surface pressure was 850 hPa. That is about 1500 m above sea level, while the city lies at 600–1000 m. The cell covers the city and the mountains above it, so the model puts the ground too high.

This broke the inversion check. I first used the temperature at the 850 hPa level, but in this cell the surface pressure is below 850 hPa on about 4 winter days out of 10 (and on almost every summer day), so the 850 hPa level is under the ground on those days. On the other days it is only a little above the ground. In winter that gave an inversion on 88% and 96% of days, which is not realistic.

I printed the mean surface pressure of all cells around Almaty:

| lat \ lon | 76.25 | 76.50 | 76.75 | 77.00 | 77.25 | 77.50 |
|---|---|---|---|---|---|---|
| 43.75 | 937 | 935 | 940 | 944 | 962 | 964 |
| 43.50 | 940 | 942 | 947 | 938 | 933 | 918 |
| 43.25 | 901 | 894 | 859 | 850 | 797 | 783 |
| 43.00 | 799 | 783 | 748 | 736 | 693 | 688 |
| 42.75 | 758 | 737 | 725 | 730 | 733 | 752 |

The city sits on a steep slope, so no single cell fits it. The row at 43.50 N is the plain just north of the city, with pressure around 940 hPa (500–600 m).

## What I chose

- For BLH, wind and 2 m temperature I use the mean of two cells north of the city: (43.50 N, 76.75 E) and (43.50 N, 77.0 E).
- I keep the old cell (43.25 N, 77.0 E) as a check, to see if my results depend on this choice.

| Season | Days | BLH median, old cell (m) | BLH median, north cells (m) |
|---|---|---|---|
| Summer 2021 | 92 | 1370 | 2206 |
| Winter 2021/22 | 120 | 147 | 332 |
| Winter 2023/24 | 91 | 93 | 252 |

BLH is 2–3 times higher in the north cells. The city lies between the two, so I can not say which one is closer to the truth. I run the analysis with both.

I call the series from these two cells a regional proxy: it describes the weather on the plain just north of the city, not the air right above each station.

## Inversion

I do not use a fixed level like 850 hPa. For every day I take the temperature 35 hPa above the ground pressure in the cell, which is about 300 m above the ground. Then I subtract the temperature at 2 m. If the result is above zero, there is an inversion. This works in any cell, no matter how high the ground is.

To get the temperature at that level I downloaded the temperature at 10 pressure levels (950 to 700 hPa, every 25 hPa, except 725 hPa, which ERA5 does not have) and interpolated between them.

Results (cells north of the city, 92 / 120 / 91 days):

| Season | Median T at 2 m (°C) | Median T 300 m up (°C) | Days with an inversion |
|---|---|---|---|
| Summer 2021 | 32.1 | 26.8 | 0% |
| Winter 2021/22 | 3.4 | 2.7 | 26% |
| Winter 2023/24 | 0.7 | 0.2 | 44% |

In summer the air 300 m up is always colder than the air at the ground, so there is no inversion at all. That is what I expect. In winter, one day in four to one day in two has an inversion at 08 UTC (14:00 local time, in the middle of the day).

## Things to keep in mind

- **ERA5 is coarse.** One cell is 28 km. Almaty sits on a slope, so the weather in a cell is not exactly the weather in the city.
- **BLH may be biased.** Studies in other mountain areas found that ERA5 overestimates the daytime mixed layer in winter, for example [Wei et al. 2025](https://www.mdpi.com/2072-4292/17/3/393) on the Mongolian Plateau. I have no measurements of BLH in Almaty to check it.
- **Local time.** 08 UTC is 14:00 local time in all three seasons, because Almaty was on UTC+6 until 1 March 2024. A low BLH at that hour means a really stable winter day.
- **Data limit.** The Climate Data Store refuses requests that are too big, and many small requests make a long queue. I downloaded the data in a few big requests and the temperature levels in three small ones (one per season), and waited for the queue. The notebook sends the requests itself and writes the request ids to `data/raw/era5/request_ids.json`, so it can be run again from the start.
- **Inversion height.** I use 35 hPa above the ground, which is about 300 m. A different step (for example 20 or 50 hPa) would change the numbers a little. I did not test it.

## Output files

- `data/processed/era5_north_08utc.csv`: one row per day with BLH, 2 m temperature, wind speed and surface pressure, mean of the two cells north of the city. This is the weather I use in the analysis.
- `data/processed/era5_inversion_08utc.csv`: one row per day with the inversion value (temperature 300 m above the ground minus temperature at 2 m).
- `data/processed/era5_almaty_08utc.csv`: the same variables for the old cell (43.25 N, 77.0 E). I only keep it as a check. Its T850 and inversion columns are wrong (see above), do not use them.
- `figures/03_blh_by_season.png`: boxplot of BLH by season, mean of the two cells north of the city.
- `figures/03_era5_cells_map.png`: the ERA5 cells over the terrain of Almaty, with the cells I use and the first cell I tried.
