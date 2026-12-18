# Step 5. Maps in QGIS

This note covers the two maps I made in QGIS: the cover map and the shallow-against-deep comparison.

## Map 1. Cover map: NO₂ over Almaty, winter 2021/22

File: `figures/01_cover_map_winter_2021_22.png`
QGIS project: `qgis/almaty_no2.qgz`, print layout "Cover map"

### What I wanted to show

The satellite NO₂ column over the city and the foothills, with the ground stations on top. I want a reader to see two things at a glance: the pollution sits over the city, and it stops at the mountains. I also wanted to show which stations I used and which ones I dropped.

### What is on the map (bottom to top)

1. **Basemap:** Esri Light Gray. I first tried Carto Positron, but Carto now asks for an API key for its tiles, so I switched.
2. **Hillshade:** made from the Copernicus GLO-30 elevation model, which I downloaded with the OpenTopography plugin in QGIS. The elevation model is in degrees, so I set the hillshade scale to 111120 (metres in one degree) and the z-factor to 2, which makes the relief easier to see. It is blended with the layers below in "Multiply" mode, so the mountains look shaded but the colours stay readable.
3. **TROPOMI NO₂:** the winter 2021/22 mean map from step 2 (tropospheric column, quality filter of Earth Engine, see step 2). I used the Magma colour ramp, stretched from 3 to 20 × 10¹⁵ molecules/cm². The style is saved in `qgis/styles/tropomi_no2_winter.qml`.
4. **Districts and city boundary:** from OpenStreetMap, downloaded with the QuickOSM plugin (`boundary=administrative` in Almaty). The thick line is the city, the thin lines are the eight districts. The small square inside the north-east is Nizhnyaya Pyatiletka, a small area that OpenStreetMap draws as its own polygon. I saved the districts as `data/processed/almaty_districts.gpkg` for later, when I want the average NO₂ per district. The file also holds the city polygon and Nizhnyaya Pyatiletka, so I have to filter by `admin_level` (6 = district) before I use it.
5. **Stations:** from `data/processed/stations_qc_2021_22.csv`. Dark blue are the 8 stations that passed my quality check in winter 2021/22, grey are the 3 that failed.

### Choices I made

- **Projection.** The print layout uses UTM zone 43N (EPSG:32643). My first version used plain latitude/longitude (EPSG:4326), and the city came out too wide, because at 43°N a degree of longitude is about 1.4 times shorter than a degree of latitude. In UTM the shape is right, and the scale bar shows real kilometres.
- **Scale.** Around 1:230,000 on an A4 landscape page. At 1:100,000 the city was cut off, and at 1:250,000 it looked too small. This one fits the whole city and a good part of the mountains.
- **Export.** PNG, 300 dpi.
- **City boundary.** I tried a smoother area around the stations (convex hull plus a buffer), but it looked worse than the real city outline, so I kept the OpenStreetMap boundary.

### Things to keep in mind

- **One station is just outside the city.** PCP #2 (43.357° N, 76.875° E) sits at the north-west edge, a little outside the OpenStreetMap city and district polygons. I kept it, because it has good data and its satellite circle overlaps the city. Later I will also run the analysis without it.
- **Pale areas have no valid data.** Where the picture turns pale or grey (mostly in the mountains, east of the city) the satellite value was removed by the quality filter, because of snow or cloud. It does not mean the air is clean there. Over the mountains the NO₂ really is low too, because there are almost no sources, but I cannot tell the two cases apart on this map.
- **The map looks smooth, but the satellite data is coarse.** One TROPOMI pixel is about 5.5 × 3.5 km, and Earth Engine resamples it to a 1.1 km grid. The small shapes in the colours are not real details.
- **The city polygon includes mountains.** The official city boundary reaches far south into the mountains. For any statistics per area I will have to cut it to the built-up part.
- **Processing version.** The NO₂ layer is the original processing version of that winter (2.2 and 2.3, see step 2), not the reprocessed record.

### Data and credits

Satellite: Copernicus Sentinel-5P TROPOMI. Elevation: Copernicus GLO-30. Stations: Kazhydromet, collected in the AirDatakz-OpenData repository. Basemap: Esri, HERE, Garmin, © OpenStreetMap contributors. Boundaries: © OpenStreetMap contributors.

## Map 2. NO₂ on shallow and deep boundary layer days, winter 2021/22

File: `figures/blh_comparison.png`
QGIS project: `qgis/almaty_no2.qgz`, print layout "BLH comparison"

### What I wanted to show

Does the satellite NO₂ column over the city look different on days with a shallow boundary layer than on days with a deep one? I put three panels side by side: (a) shallow days, (b) deep days, (c) the difference between them.

### How I made the data

In notebook 05a I took the winter 2021/22 days at 08 UTC and sorted them by ERA5 boundary layer height. Shallow days are the ones at or below 284 m, deep days are the ones at or above 398 m. There are 40 days in each group, but the satellite does not see the city on all of them. Over the stations it has a valid value on 26 of the 40 shallow days and on 22 of the 40 deep days. For each group I averaged the TROPOMI NO₂ day by day (the mean of all passes of a day), and a pixel needed at least 5 valid days, so each pixel is a mean of its own clear days, not of all 40. The limits of 284 and 398 m are the thirds of all 120 winter days. In step 4 the thirds are taken only from the days with a satellite value and a station value, so the two splits are not exactly the same days. The difference is shallow minus deep. The three GeoTIFFs are in `data/raw/`.

### Choices I made

- **Same colour scale for (a) and (b).** Magma, 3 to 20 × 10¹⁵ molecules/cm². With the same scale the two panels can be compared by eye.
- **Diverging scale for (c).** Blue to red, from -6 to +6, so that zero is the middle.
- **No stations.** They hide the colours and this map is about the satellite column only.
- **Layout.** A4 landscape, UTM 43N (EPSG:32643), three frames at 1:500,000. The scale bar and north arrow sit inside panel (c).
- **Locked layers.** QGIS map themes did not work for me in the layout: every frame followed the main window. In each frame I ticked "Lock layers" while the right layers were on. I checked the exported PNG afterwards.

### What I see

Over the city the satellite column is not higher on shallow days. The average over a box around the city (76.75–77.05 E, 43.15–43.42 N, only cells with a value in both maps) is 12.8 on shallow days and 15.1 on deep days, and only 13% of the cells are higher on shallow days. The code is at the end of `notebooks/05a_blh_composites.ipynb`. With the official city border instead of the box it is 10.2 and 12.3, and 16% of the cells, so the picture is the same. This is the opposite of what the stations show (see step 4). The grey areas have no valid satellite data.

### Things to keep in mind

- The panels show the column, and the stations measure the ground. They do not have to agree.
- Season and boundary layer height are mixed. Of the shallow days with a satellite value, 15 of 26 are in December. Of the deep days, 9 of 22 are in February and 7 in November, only 1 in December. So the map compares mostly December with February and November, and part of the difference can come from the time of the winter, not from the layer.
- The ERA5 cell is about 28 km wide, so the boundary layer height is one number for the whole city.

### Data and credits

Same as map 1, plus ERA5 (Copernicus Climate Change Service).
