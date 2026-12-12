# Step 6. Figure captions and project summary for the portfolio

## Short summary

I compared NO₂ from the TROPOMI satellite with NO₂ from ground stations in Almaty at the satellite overpass time (08 UTC), and I added ERA5 weather to see what explains the difference. The satellite measures the whole air column. A station measures the air at the ground. They do not have to move together.

My question was how much the boundary layer height explains of the mismatch between the satellite column and the stations. In winter it explains a lot of the station values. When the layer is shallow, the stations read much more NO₂ (about +71% in winter 2021/22 and +43% in winter 2023/24, comparing the shallowest third of days with the deepest third). The satellite column does not follow: the change is small and its sign is different in the two winters. In summer 2021, which I used as a control, the stations do not react to the layer height.

For one winter, the share of the station changes explained by the satellite alone was 12%. After I added boundary layer height it was 37%, and with wind, temperature and inversion it was 43%.

## Limits

- I have only two winters and 8 stations that passed my quality check in winter 2021/22 (5 to 7 in winter 2023/24).
- ERA5 cells are about 28 km wide, and Almaty lies at the foot of the mountains, so one number per day is rough.
- I compare seasons only within a season, because the satellite product version changes between them.
- I tested if the link between the satellite and the stations gets weaker on shallow days. The range of that effect includes zero in both winters, so I cannot say it does.
- This shows a link, not a proof of cause.

## Figure captions

**Figure 1. Cover map** (`01_cover_map_winter_2021_22.png`)
Mean tropospheric NO₂ column over Almaty, winter 2021/22. The pollution sits over the city and drops at the mountains. Pale areas have no valid satellite data (snow or cloud). Blue dots are the stations I used, grey dots are the ones that failed my quality check.

**Figure 2. Shallow days and deep days** (`blh_comparison.png`)
Mean satellite NO₂ on the 40 days with the shallowest boundary layer (a), on the 40 days with the deepest one (b), and the difference (c). The column over the city is not higher on shallow days.

**Figure 3. What the stations and the satellite do** (`05_shallow_vs_deep_three_seasons.png`)
Change in NO₂ on shallow days compared with deep days, for the stations and for the satellite, in three seasons. Bars show the change in the median and lines show the 95% range from resampling days. In both winters the stations are higher on shallow days. The satellite has no steady change. In summer the stations do not change.

**Figure 4. How much each model explains** (`04_explained_share_by_model.png`)
Share of the day-to-day changes at the stations that each model explains. The satellite alone explains little. Adding boundary layer height raises it a lot in winter. Wind, temperature and inversion add a bit more. In summer nothing helps.

**Figure 5. Satellite and stations by layer depth** (`05_scatter_by_layer.png`)
Each dot is one station on one day. Colour shows shallow, middle or deep boundary layer. The shallow days sit higher at the stations, and the satellite value does not move with them in the same way.

## About the pictures on the page

The pictures in `portfolio/figures/` are copies of the ones in `figures/`, only smaller (the big maps are JPG). One is different: `station-quality.png` is the same heatmap as `01_station_qc_heatmap.png`, but with an English legend.
