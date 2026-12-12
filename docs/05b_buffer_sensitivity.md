# Step 5b. Size of the circle around the station

## What I did

In step 2 I took the mean of the satellite pixels inside a circle with a 3 km radius around each station. That was my own choice. Here I repeat it with 1 km and 5 km, and run the same analysis as in step 4 for each radius.

Notebook: `notebooks/05b_buffer_sensitivity.ipynb`

## How

1. For every station I drew three circles (1, 3 and 5 km) and took the mean of the satellite pixels inside, for every day of the three seasons. The same steps as in step 2.
2. I checked that the 3 km values are the same as in step 2.
3. A small circle often has no valid pixel, so the radii would not have the same station-days. I kept only the station-days that have a valid value for all three radii, so that the three radii are compared on exactly the same observations.
4. For each radius I replaced the satellite value in the table from step 4 and calculated two things: the share of the day-to-day change at the stations that the satellite explains (alone and together with the boundary layer height), and the change of the satellite column on shallow days compared with deep days, with the 95% range from resampling days.

The Earth Engine copy of TROPOMI has a grid of about 1.1 km. It is resampled from the original pixels (about 5.5 × 3.5 km). The number of grid cells Earth Engine counts inside a circle is, in the median, 8 for 1 km, 41 to 44 for 3 km and 90 to 107 for 5 km (winter and summer).

## Results

The full table is in `data/processed/buffer_sensitivity.csv`. "Satellite on shallow days" is the change of the median satellite column on shallow days compared with deep days, with the 95% range from resampling days. Rows are the station-days that exist for all three radii.

| Radius | Season | Rows | R², satellite only | R², with boundary layer height | Satellite on shallow days |
|---|---|---|---|---|---|
| 1 km | Winter 2021/22 | 254 | 0.11 | 0.40 | −9% (−38 to +26) |
| 3 km | Winter 2021/22 | 254 | 0.11 | 0.40 | −8% (−35 to +27) |
| 5 km | Winter 2021/22 | 254 | 0.10 | 0.39 | −12% (−30 to +21) |
| 1 km | Winter 2023/24 | 196 | 0.25 | 0.32 | +16% (−17 to +83) |
| 3 km | Winter 2023/24 | 196 | 0.25 | 0.32 | +20% (−15 to +78) |
| 5 km | Winter 2023/24 | 196 | 0.25 | 0.32 | +17% (−18 to +86) |
| 1 km | Summer 2021 | 331 | 0.03 | 0.04 | +47% (+16 to +73) |
| 3 km | Summer 2021 | 331 | 0.03 | 0.04 | +43% (+13 to +79) |
| 5 km | Summer 2021 | 331 | 0.03 | 0.04 | +39% (+12 to +75) |

What I see:

- On the same observations the three radii give almost the same numbers. In winter 2021/22 the satellite alone explains 10% to 11% and the model with the boundary layer height 39% to 40%. In winter 2023/24 it is 25% and 32% for all three. In summer nothing is explained.
- On shallow days the satellite column goes down in winter 2021/22 (−8% to −12%) and up in winter 2023/24 (+16% to +20%). The ranges include zero for every radius. In summer it goes up (+39% to +47%) and the ranges do not include zero. This is the same as with the 3 km circle in step 4.
- My first run used all the days that each radius had. Then the 1 km circle had fewer rows in the winters (254 and 196 instead of 310 and 215) and the numbers could not be compared one to one. With the same station-days the radii agree, so the difference was only the sample.
- The 3 km numbers are a bit different from step 4 (R² 0.11 and 0.40 here, 0.12 and 0.37 there), because here only 254 of the 310 station-days are used.

## Things to keep in mind

- The data is the same as in step 4, only the circle changes, so the three radii are not independent checks.
- The original TROPOMI pixel is about 5.5 × 3.5 km. The 1.1 km grid in Earth Engine is a resampled version, so a 1 km circle does not mean that the satellite sees the area at 1 km detail. The three radii do not give three independent pieces of information.
