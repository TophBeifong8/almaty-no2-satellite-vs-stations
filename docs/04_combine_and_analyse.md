# Step 4. Satellite, stations and weather together

## What I did

I put the three tables from steps 1 to 3 together: one row is one station on one day. Then I asked two things. How much of the day-to-day change of NO₂ at a station can I explain with the satellite, and with the weather? And what happens to station NO₂ and to the satellite column on days with a shallow boundary layer compared with days with a deep one?

Notebook: `notebooks/04_combine_and_analyse.ipynb`

## How

1. From the station data I kept only the months that passed my quality check in step 1.
2. For each station and day I took the NO₂ value at 08 UTC, the hour closest to the satellite pass. As a check I also took the mean of 07, 08 and 09 UTC.
3. I joined it with the satellite value of the same day (step 2) and the weather of the same day (step 3: boundary layer height, wind, 2 m temperature, inversion).
4. Some stations show values close to 1 µg/m³ for many hours, which is not plausible for a city and probably comes from a faulty sensor (I have no record from Kazhydromet to confirm it). I dropped every station value below 3 µg/m³. This removed 12 readings in winter 2021/22, 12 in winter 2023/24 and 49 in summer 2021 (73 of 944). The limit of 3 µg/m³ is my choice, so I also tried 1, 2 and 5 µg/m³ (see Checks).
5. I took logarithms of NO₂, of the satellite value and of the boundary layer height. NO₂ changes by factors, not by fixed amounts, and the log makes this easier to handle.
6. Stations are very different from each other (near a road or not, near houses with coal stoves or not). I am interested in how a station changes from day to day, so I subtracted each station's own mean first.
7. I fitted simple linear models for each season, from only the satellite up to the satellite plus all the weather, and compared how much of the change each one explains.
8. To see how sure I am, I resampled the days 500 times and looked at the range of the coefficients. I resampled whole days, not single rows, because all stations share the same weather and the same satellite day.
9. As a test, I left one station out, fitted the model on the others and predicted the one left out. The station means are taken out before this (step 6), and the mean of the left-out station comes from its own data. So this tests if the model predicts the day-to-day change of a station I did not use for fitting, when the mean level of that station is known. It does not test if it can predict the NO₂ level of a completely new station. It is also a soft test, because all stations share the same weather on a day. A stricter test, where I leave out one week, is in Checks.
10. For the direct comparison I took the third of the days with the lowest boundary layer (shallow) and the third with the highest (deep), for each season, and compared the medians.

Table I used: `data/processed/combined_station_day.csv` (944 rows). After dropping values below 3 µg/m³ there are 871 rows: 346 in summer 2021 (75 days), 310 in winter 2021/22 (70 days) and 215 in winter 2023/24 (48 days).

## Results

Share of the day-to-day change that the model explains (R²):

| Season | Satellite only | + boundary layer height | + wind and temperature | + inversion |
|---|---|---|---|---|
| Winter 2021/22 | 0.12 | 0.37 | 0.42 | 0.43 |
| Winter 2023/24 | 0.28 | 0.34 | 0.49 | 0.50 |
| Summer 2021 | 0.04 | 0.04 | 0.05 | 0.05 |

The effect of the boundary layer height (coefficient on the log scale, with the 95% range from the resampling):

| Season | Days | Coefficient | 95% range |
|---|---|---|---|
| Winter 2021/22 | 70 | −0.65 | −0.87 to −0.48 |
| Winter 2023/24 | 48 | −0.30 | −0.59 to −0.07 |
| Summer 2021 | 75 | 0.14 | −0.13 to 0.36 |

Shallow days against deep days (change in the median, shallow compared with deep, with the 95% range from resampling days):

| Season | Days used | Stations | Satellite column |
|---|---|---|---|
| Winter 2021/22 | 48 | +71% (+35 to +140) | −14% (−37 to +15) |
| Winter 2023/24 | 32 | +43% (+10 to +131) | +29% (−13 to +107) |
| Summer 2021 | 50 | +13% (−32 to +44) | +44% (+13 to +81) |

What I see:

- In winter 2021/22 the satellite alone explains 12% of the change at a station. With the boundary layer height it is 37%, three times more. With wind and temperature it is 42%.
- The boundary layer coefficient in winter 2021/22 is −0.65. When the layer is half as deep, the station reads about 57% more NO₂ for the same satellite value. The simple physical picture (the same amount of NO₂ in a thinner layer) would give −1 for the layer and +1 for the satellite. I get −0.65 and only 0.38 for the satellite, so the simple picture explains only part of what I see.
- Winter 2023/24 is weaker. The coefficient is −0.30 and the satellite alone already explains 28%. This winter depends on the cleaning step: before I dropped these low readings, the coefficient was −0.61. I trust winter 2021/22 more.
- In both winters the stations read more NO₂ on shallow days (+71% and +43%), and the range does not include zero, also when I resample whole weeks instead of days (check H). In winter 2021/22 this is true for all eight stations.
- The satellite column does not follow the stations. On shallow days it is 14% lower in winter 2021/22 and 29% higher in winter 2023/24, and both ranges include zero. So I can only say that the column shows no clear change, not that it goes down.
- In summer I found no clear effect of the boundary layer on the stations: the range (−0.13 to 0.36) includes zero. This does not prove there is no effect at all. With 75 days a small effect could stay hidden. This is my control: in summer the layer is deep and should not limit much. The satellite column is higher on the days with a shallower layer in summer (+44%). I do not know why. It shows that the satellite value changes with the weather in other ways too.
- The inversion adds almost nothing once the boundary layer height is in the model. A low layer and an inversion are mostly the same thing seen in two ways.
- Leaving one station out gives 0.35 in winter 2021/22 and 0.33 in winter 2023/24 for the model with the boundary layer, close to the fit on all stations. The model is not tuned to single stations. This is about the day-to-day change, not about the level of a new station, and the mean of the left-out station comes from its own data. The stricter week test below gives lower but still clear numbers.

Figures:

- `figures/04_scatter_by_blh_winter_2021_22.png`
- `figures/04_explained_share_by_model.png`
- `figures/04_blh_effect.png`
- `figures/05_shallow_vs_deep_three_seasons.png`
- `figures/05_scatter_by_layer.png`
- `figures/05_per_station_shallow_vs_deep.png`
- `figures/05_time_series_winter_2021_22.png`

## Checks

I repeated the fit with other choices (model with satellite and boundary layer, R² in winter 2021/22 and in winter 2023/24):

- With the boundary layer height from the old cell (43.25 N, 77.0 E) the fit is worse in winter 2021/22 (0.27 instead of 0.37) and the same in winter 2023/24 (0.33 instead of 0.34).
- Without PCP #2 (the station that lies just outside the city boundary) the numbers are almost the same (0.36 and 0.34).
- With the mean of 07–09 UTC instead of the single hour 08 UTC the numbers are almost the same (0.36 and 0.35).
- With the month added to the model, the boundary layer coefficient stays negative in both winters: −0.62 instead of −0.65 in winter 2021/22, and −0.18 instead of −0.30 in winter 2023/24. In the second winter it gets smaller, so I treat that winter with more care.
- Permutation test: I mixed up the labels shallow and deep between the days 5000 times and counted how often a difference as large as the real one appears by chance. For the stations in winter 2021/22 this never happened (p below 0.001). For the stations in winter 2023/24 p is 0.002. For the satellite column p is 0.34 in winter 2021/22 and 0.12 in winter 2023/24, so I do not call it a real difference. In summer it is the other way round: stations p = 0.63, satellite p = 0.001.

- Does the link between the satellite and the stations change with the boundary layer height? I added the product of the satellite and the boundary layer height to the model. Its coefficient is −0.12 (−0.45 to 0.15) in winter 2021/22 and 0.29 (−0.07 to 0.66) in winter 2023/24. Both ranges include zero, and the sign is not the same in the two winters. So I cannot show that the link gets weaker on shallow days. What I can show is that the boundary layer height explains a large part of the station values.
- Other ERA5 cells for the boundary layer height. With the mean of the four cells around the city the numbers are the same as with the two cells north of the city: R² 0.37 and 0.34, coefficient −0.62 and −0.31. With the value interpolated to the city centre R² is 0.30 in winter 2021/22 and the coefficient is smaller (−0.46), and in winter 2023/24 it is 0.34 and −0.27. The negative link between the boundary layer height and the station values stays in all three versions, but its size changes (from −0.46 to −0.65 in winter 2021/22).
- Other limits for the broken sensor values. With the satellite and boundary layer model, R² is 0.32, 0.37, 0.37 and 0.37 in winter 2021/22 for the limits 1, 2, 3 and 5 µg/m³, and 0.20, 0.32, 0.34 and 0.35 in winter 2023/24. The boundary layer coefficient is −0.69, −0.65, −0.65, −0.65 and −0.61, −0.28, −0.30, −0.29. Winter 2021/22 is stable. In winter 2023/24 the jump between 1 and 2 µg/m³ comes from one station: PCP #1 reads between 0.94 and 1.08 µg/m³ on 10 days in a row in February 2024, at 14:00 local time. A city station does not read the same 1 µg/m³ for ten winter days, so It looks like a stuck sensor. Above 2 µg/m³ both winters are stable.
- Leave one week out. I left out one week at a time, fitted the model on the other weeks (station means also from the other weeks only) and predicted the week left out. Nothing from that week is used for the fit. R² of the day-to-day change: satellite alone 0.01 in winter 2021/22 and 0.18 in winter 2023/24, with the boundary layer 0.30 and 0.23, with wind and temperature too 0.31 and 0.37. In summer it is below zero for all models. So in winter the satellite alone predicts almost nothing on new days, and the boundary layer height is what makes the prediction work.
- Resampling whole weeks. Weather days next to each other are alike (the correlation of the boundary layer height between one day and the next is 0.66 in winter 2021/22), so single days are not independent and the ranges above are a bit too narrow. When I resample whole weeks, the boundary layer coefficient is −0.87 to −0.41 in winter 2021/22 and −0.59 to −0.01 in winter 2023/24. The first winter stays clear. In the second winter the range almost touches zero. The station change on shallow days stays clear in both winters (+32% to +166% and +7% to +124%). The satellite change still includes zero in both winters.
- Days with and without a satellite value. The satellite only sees clear days. On these days the stations read more NO₂ than on the other days: median 85 against 68 µg/m³ in winter 2021/22 and 61 against 52 µg/m³ in winter 2023/24. In summer there is no difference (15 and 15). So my results are about clear winter days, which are more polluted than an average winter day.
- The size of the circle around the station is checked in step 5b ([docs/05b_buffer_sensitivity.md](05b_buffer_sensitivity.md)).

All of these checks are in section 11 of the notebook (A to I).

## Things to keep in mind

- **A third of the change, not two thirds.** I did not test where the rest comes from. Possible reasons are what is right next to a station (a road, a boiler), the size of a satellite pixel (about 5 km), and the weather data being coarse.
- **The weather is a regional proxy.** I use ERA5 cells just north of the city as a regional proxy for the weather over Almaty. I did not measure the boundary layer height above the stations.
- **The weather is coarse.** An ERA5 cell is 28 km wide and Almaty lies on a slope between two cells. The boundary layer height in the city can be different from the one I use. Studies in other mountain areas say ERA5 gives too deep a layer in the daytime in winter, so the limits of 284 m and 398 m are only approximate. The order of the days (shallow or deep) should be more reliable. I do not have measurements to check it.
- **The days are not spread evenly over the months.** In winter 2021/22 most shallow days are in December and there are none in January, while the deep days are more in January and February. The month is in the model as a check and does not change the result, but the plain comparison of shallow and deep days is partly mixed with the calendar.
- **Only clear days.** The satellite needs a clear sky, so cloudy and snowy days are missing. On the days I use, the stations read more NO₂ than on the days I lose (check I). I cannot say if the same link holds on cloudy days.
- **The satellite column itself is not a direct measurement.** To turn what it sees into a column, TROPOMI uses a vertical NO₂ profile from a global model with cells of about 1°. That model does not know that the NO₂ in Almaty can sit in a very thin layer, and snow changes how much light the ground reflects. Validation studies found that TROPOMI shows too little NO₂ over polluted cities. So when I say that the column does not follow the stations, it means that the TROPOMI product does not follow them. Part of it may come from how the column is calculated, not from the air. I did not recalculate the column with a local profile.
- **08 UTC is the cleanest hour of the day at the stations.** At 14:00 local time the layer is at its deepest and station NO₂ is at its daily low. The effect of the layer is probably stronger in the morning and evening, but the satellite does not pass then.
- **Days are not independent.** Neighbouring days have similar weather. The ranges from resampling single days are a bit too narrow. Resampling whole weeks (check H) gives wider ranges, and the second winter then is close to zero.
- **The sample is small.** About 70 days per winter, and 32 to 48 days in the shallow and deep groups. Clouds and snow remove many days, so the ranges are wide. I have two winters only.
- **Winter 2023/24 is weaker.** The satellite product there is version 2.6, which its authors say should be used with care. I compare seasons only inside each season. The result of this winter also depends on how I clean the broken sensor values, and with whole weeks resampled its boundary layer range almost touches zero.
- **Not a cause.** The model says that days with a low layer have more NO₂ at the stations. It does not prove how much of this is the layer and how much is more heating or traffic on cold days. Temperature and wind are in the model, but they do not remove this fully.

## Output files

- `data/processed/combined_station_day.csv`: one row per station and day with satellite value, station value and weather (before dropping low values).
- `data/processed/combined_station_day_with_inversion.csv`: the same table without station values below 3 µg/m³, with the inversion, the log columns and the BLH of the old cell, used by the models.
