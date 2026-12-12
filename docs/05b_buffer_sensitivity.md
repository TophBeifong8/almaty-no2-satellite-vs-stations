# Step 5b. Size of the circle around the station

## What I did

In step 2 I took the mean of the satellite pixels inside a circle with a 3 km radius around each station. That was my own choice. Here I repeat it with 1 km and 5 km, and run the same analysis as in step 4 for each radius.

Notebook: `notebooks/05b_buffer_sensitivity.ipynb`

## How

1. For every station I drew three circles (1, 3 and 5 km) and took the mean of the satellite pixels inside, for every day of the three seasons. The same steps as in step 2.
2. I checked that the 3 km values are the same as in step 2.
3. For each radius I replaced the satellite value in the table from step 4 and calculated two things: the share of the day-to-day change at the stations that the satellite explains (alone and together with the boundary layer height), and the change of the satellite column on shallow days compared with deep days, with the 95% range from resampling days.

The Earth Engine copy of TROPOMI has a grid of about 1.1 km, so a 1 km circle holds only one or two grid cells and a 5 km circle holds a few dozen.

## Results

The full table is in `data/processed/buffer_sensitivity.csv`. "Satellite on shallow days" is the change of the median satellite column on shallow days compared with deep days, with the 95% range from resampling days.

| Radius | Season | Rows | R², satellite only | R², with boundary layer height | Satellite on shallow days |
|---|---|---|---|---|---|
| 1 km | Winter 2021/22 | 254 | 0.11 | 0.40 | −9% (−38 to +26) |
| 1 km | Winter 2023/24 | 196 | 0.25 | 0.32 | +16% (−17 to +83) |
| 1 km | Summer 2021 | 331 | 0.03 | 0.04 | +47% (+16 to +73) |
| 3 km | Winter 2021/22 | 310 | 0.12 | 0.37 | −14% (−40 to +12) |
| 3 km | Winter 2023/24 | 215 | 0.28 | 0.34 | +29% (−13 to +108) |
| 3 km | Summer 2021 | 346 | 0.04 | 0.04 | +44% (+16 to +82) |
| 5 km | Winter 2021/22 | 310 | 0.12 | 0.37 | −18% (−43 to +11) |
| 5 km | Winter 2023/24 | 215 | 0.27 | 0.34 | +31% (−11 to +112) |
| 5 km | Summer 2021 | 346 | 0.04 | 0.04 | +40% (+11 to +76) |

What I see:

- The size of the circle does not change the picture. In winter 2021/22 the satellite alone explains 11% to 12% and the model with the boundary layer height 37% to 40%, for all three radii. In winter 2023/24 it is 25% to 28% and 32% to 34%. In summer nothing is explained.
- On shallow days the satellite column goes down in winter 2021/22 (−9% to −18%) and up in winter 2023/24 (+16% to +31%). The ranges include zero for every radius. In summer it goes up (+40% to +47%) and the ranges do not include zero. This is the same as with 3 km.
- The 1 km circle has fewer rows in the winters (254 and 196 instead of 310 and 215), because a small circle often has no valid pixel on a cloudy or snowy day. So its numbers are from a smaller set of days and I cannot compare them one to one with the others.
- The 3 km numbers are a bit different from step 4 in the ranges (for example +16 to +82 in summer, not +13 to +81), because the days are resampled again and the random draws are not the same. The medians are the same.

## Things to keep in mind

- The data is the same as in step 4, only the circle changes, so the three radii are not independent checks.
- The original TROPOMI pixel is about 5.5 × 3.5 km. The 1.1 km grid in Earth Engine is a resampled version, so a 1 km circle does not mean that the satellite sees the area at 1 km detail.
