# Step 6. Figure captions and project summary for the portfolio

## Short summary

I compared NO₂ from the TROPOMI satellite with NO₂ from ground stations in Almaty at the satellite overpass time (08 UTC), and I added ERA5 weather to see what explains the difference. The satellite measures the tropospheric NO₂ column (from the ground up to about 10 km). A station measures the air at the ground. They do not have to move together.

My question was: does adding the height of the boundary layer help to explain ground-level NO₂ from the satellite NO₂ column in Almaty, a city at the foot of the mountains? In winter it helps a lot. When the layer is shallow, the stations read much more NO₂ (about +71% in winter 2021/22 and +43% in winter 2023/24, comparing the shallowest third of days with the deepest third). The satellite column does not follow: the change is small and its sign is different in the two winters. In summer 2021, which I used as a control, I found no clear reaction of the stations to the layer height.

For one winter, the share of the station changes explained by the satellite alone was 12%. After I added boundary layer height it was 37%, and with wind, temperature and inversion it was 43%. When I predict weeks that were left out of the fit, the satellite alone explains 1% and with boundary layer height 30%.

## Limits

- I have only two winters and 8 stations that passed my quality check in winter 2021/22 (5 to 7 in winter 2023/24).
- ERA5 cells are about 28 km wide, and Almaty lies at the foot of the mountains, so one number per day is rough.
- I compare seasons only within a season, because the satellite product version changes between them.
- I tested if the link between the satellite and the stations gets weaker on shallow days. The range of that effect includes zero in both winters, so I cannot say it does.
- The satellite only sees clear days, and on these days the stations read more NO₂ than on the others. My results are about clear days.
- The TROPOMI column is calculated with an NO₂ profile from a coarse global model, and snow makes it harder. Part of the gap between the column and the stations may come from this.
- Neighbouring days have similar weather. When I resample whole weeks, winter 2023/24 is close to zero, so I trust winter 2021/22 much more.
- This shows a link, not a proof of cause.

## Figure captions

**Figure 1. Cover map** (`01_cover_map_winter_2021_22.png`)
Mean tropospheric NO₂ column over Almaty, winter 2021/22. The pollution sits over the city and drops at the mountains. Pale areas have no valid satellite data (snow or cloud). Blue dots are the stations I used, grey dots are the ones that failed my quality check.

**Figure 2. Shallow days and deep days** (`blh_comparison.png`)
Mean satellite NO₂ on the shallowest third of winter days (a), on the deepest third (b), and the difference (c). Each group has 40 days, but the satellite sees the city on only about 26 shallow and 22 deep days, and each pixel is a mean of its own clear days. The column over the city is not higher on shallow days. Shallow days are mostly in December and deep days mostly in February and November, so the time of the winter is mixed in.

**Figure 3. What the stations and the satellite do** (`05_shallow_vs_deep_three_seasons.png`)
Change in NO₂ on shallow days compared with deep days, for the stations and for the satellite, in three seasons. Bars show the change in the median and lines show the 95% range from resampling days. In both winters the stations are higher on shallow days. The satellite has no steady change. In summer the stations show no clear change.

**Figure 4. How much each model explains** (`04_explained_share_by_model.png`)
Share of the day-to-day changes at the stations that each model explains. The satellite alone explains little. Adding boundary layer height raises it a lot in winter. Wind, temperature and inversion add a bit more. In summer none of the models helps.

**Figure 5. Satellite and stations by layer depth** (`05_scatter_by_layer.png`)
Each dot is one station on one day. Colour shows shallow, middle or deep boundary layer. The shallow days sit higher at the stations, and the satellite value does not move with them in the same way.

## About the pictures on the page

The pictures in `portfolio/figures/` are copies of the ones in `figures/`, only smaller (the big maps are JPG).
