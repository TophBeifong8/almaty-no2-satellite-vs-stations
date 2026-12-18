# Step 1. Quality check of the stations

## Why I did this

Before I compare the satellite with the stations, I need to know the stations measure something real. If a sensor is broken and shows 1 µg/m³ all day, the comparison is meaningless, and I would wrongly blame the satellite.

AirDatakz says its data passed quality checks. Those checks remove obvious junk, like negative numbers. They do not catch a broken sensor that reads "1, 1, 1, 1" all day, because each number looks fine on its own.

## Data

File: `almaty/no2.csv.gz` from AirDatakz-OpenData. One row is one station for one hour.

- `datetime_utc`: start of the hour in UTC. Almaty was on UTC+6 until 1 March 2024 and on UTC+5 after that, so 08:00 UTC is 14:00 local time in all my seasons.
- `station_id`, `station_name`: the station.
- `value_ugm3`: NO₂ in µg/m³. Kazhydromet reports mg/m³ and AirDatakz multiplies by 1000.

I kept only the 11 Kazhydromet stations. I dropped the WAQI stations because they are not reference instruments, and some of their values were converted from an AQI index rather than measured.

## First look: the daily cycle

Real city NO₂ has a rhythm: traffic peaks in the morning and evening, and in winter inversions trap it at night. So values should change a lot during the day.

When I plotted the median value for each hour of the day in winter 2024/25, I found three kinds of stations:

- PCP #6 works normally. Its values move through the day.
- PCP #2 sits at about 200 µg/m³ all day and never drops below 199.5. 200 µg/m³ is exactly the Kazakh one-time limit for NO₂, so this looks like a stuck or filled-in value.
- PCP #3 sits at about 1 µg/m³ all day. That is very low and almost never changes, so I take it as a faulty sensor (my reading of the data, not confirmed by Kazhydromet).

Both PCP #2 and PCP #3 have data for almost every hour. **Complete data is not the same as good data.**

## Rules

I checked every station-month pair, because a sensor can work for months, break, and get fixed. Judging a whole station at once would either throw away good months or keep bad ones. There are 596 station-month pairs.

A month is bad if any of these rules fires. I check them in this order and record the first one that fires.

1. **Fewer than 300 hours of data.** A month has 720–744 hours, so 300 is about 40%. With less, the month might only cover windy days or holidays.
2. **Median below 5 µg/m³.** The median is the middle value: half the hours are below it, half above. I use it instead of the mean because rare spikes up to 999 pull the mean but hardly move the median. A median of 1 that hardly moves is not believable for a city of two million in winter, so I take it as a faulty sensor (my reading of the data, not confirmed by Kazhydromet). Example: PCP #3 in winter 2024/25 had a median of 0.9.
3. **Interquartile range (IQR) below 5 µg/m³.** If I sort all hours of a month, the 25th percentile has a quarter of the hours below it and the 75th has three quarters below it. The IQR is the gap between them, the width of the middle half of the data. A working sensor has an IQR of tens of µg/m³: PCP #6 went from 106 to 256 (width 150). PCP #5 went from 10.2 to 11.5 (width 1.3). Its median of 10.8 looks fine, so rule 2 misses it, but the flat line gives it away.
4. **More than 20% of values between 199.4 and 200.6.** This catches the "stuck at 200" pattern. In practice most stuck months are already caught by rule 3, since a stuck line is also flat. Only one month was caught by this rule alone.

## How I chose the thresholds

I set them by hand after looking at the daily-cycle plots, so that they separate working stations from implausible ones with a clear margin. They are my judgement, not an official standard. To check this, I changed the limit of 5 µg/m³ in rules 2 and 3 to 3 and to 10 µg/m³. In my three seasons, 3 gives exactly the same good months as 5. With 10, all winter months stay the same, and only three summer months are lost (one station in each summer month). So my choice of winters does not depend on this limit.

## What this check cannot catch

A sensor that works but is badly calibrated, for example one that reads twice too high. Its daily cycle looks normal and it passes all four rules. Only a comparison with nearby stations could catch that.

## Results

- 317 good months, 228 flat or dead, 50 with too little data, 1 stuck at 200.
- Good stations per winter month (Nov–Feb): 8 in every month of 2021/22, 2–7 in 2023/24, 1–3 in 2024/25.

So my main season is **winter 2021/22**, with 2023/24 as a second check. A side bonus: a consistent reprocessed TROPOMI record (version 2.4) exists up to July 2022 at the Copernicus Data Space, so 2021/22 could be redone with it later. In this project I use the original versions from Earth Engine (see step 2).

![Station quality heatmap](../figures/01_station_qc_heatmap.png)

## A trap I fell into

Station names like "PCP #1" exist in other cities too. When I first joined my results with the station list by name, Almaty stations got coordinates from other cities. I now always join on `station_id` (for example `kgmt_56`).

## Output files

- `data/processed/qc_station_month.csv`: status of every station-month. Later I only use OK pairs.
- `data/processed/stations_qc_2021_22.csv`: the 11 stations with coordinates and the share of good months in winter 2021/22. I will load this into QGIS for the station map.
- `figures/01_station_qc_heatmap.png`

## Data version

I load the station data from a fixed version of the AirDatakz repository (commit `113235c`, 8 December 2026). The newer version only adds rows from December 2026. Everything from 2021 to 2024 is the same, so the results do not change.
