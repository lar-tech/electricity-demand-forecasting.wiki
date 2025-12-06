This dataset contains information on energy consumption in the 50Hertz region (primarily East Germany), energy generation by source, weather data from various weather stations and market data.

## Power Consumption and Production
Power consumption (demand) data in the 50Hertz region from 2015 to the present is available via the Federal Network Agency (Bundesnetzagentur), which also provides additional information on electricity consumption, energy generation by source, and market data. All datasets can be downloaded as `.csv` files and are freely available under the CC BY 4.0 license on the [SMARD Website](https://www.smard.de/home). They can also be retrieved via the `bundesAPI/smard-api`, although this API is unfortunately not very smart designed, as it only allows retrieval of one week of data per category at a time. Since we require many different variables over a span of ten years, this becomes time-consuming (~20 minutes). Therefore, we generally recommend using the dataset provided in this repository.

For power consumption, we use the variables `Grid Load`, `Pumped Storage` and `Residual Load`. The most important variable is Grid Load, as it represents the demand we aim to forecast. For power production, we include the following generation types:
`Biomass Generation`, `Hydro Generation`, `Wind Offshore Generation`,   `Wind Onshore Generation`, `Solar Generation`, `Other Renewables Generation`,   `Lignite Generation`, `Hard Coal Generation`, `Natural Gas Generation`,   `Pumped Storage Generation`, `Other Conventional Generation`.
At this stage, we do not yet know which of these features will be most relevant for our analysis or how strongly they correlate with the weather data. However, we include all of them for completeness and exploratory analysis.

## Market Data
We also incorporate market data into our dataset via the [Energy-Charts API](https://api.energy-charts.info). For our analysis, we focus on the DE/LU (Germany/Luxembourg) price zone. Until October 2018, Germany, Austria, and Luxembourg formed a joint electricity market zone (DE/AT/LU). In 2018, this configuration changed: Austria was separated into its own bidding zone, while Germany and Luxembourg remained combined as DE/LU.

This means that before October 2018, the relevant price column is `Price DE/AT/LU`, and after October 2018, it is Price `DE/LU`. To create a consistent time series across the entire period, we merged both columns into a single column called `Day-ahead Price`.

## Public Holidays
To identify public holidays within this period, we use the [Holiday API](https://digidates.de/germanpublicholidays)￼ in the `fetch_holiday_data()` function. Since public holidays often differ between federal states (Bundesländer), we apply the following strategy: we fetch the holiday data for every region in a given year and sum them up. For example, if five Bundesländer have a public holiday on the same date, the resulting value stored in Holiday Count is 5.

We also implemented a small scraper to retrieve Berlin school holidays and “bridge days” (Brückentage) from https://www.schulferien.org/deutschland/ferien/, following the same logic as for the public holidays.

These school holiday periods typically occur around the following times (with variations across Bundesländer):
- Winter break: early February, usually 1 week
- Easter break: late March to mid-April, around 1–2 weeks
- Pentecost break: late May to early June, usually a few days to one week
- Summer break: late June to early August, around 6 weeks
- Autumn break: mid-October, roughly 1–2 weeks
- Christmas break: late December to early January, around 1–2 weeks

All values are stored in the `School Holidays` column.

Additionally, we use several built-in Pandas datetime functions to extract temporal features such as the hour of the day, day of the week, month, and whether the day falls on a weekend. These values are stored in separate columns as shown below:
```
df['Hour'] = df['Datetime'].dt.hour
df['DayOfWeek'] = df['Datetime'].dt.dayofweek
df['Month'] = df['Datetime'].dt.month
df['IsWeekend'] = df['DayOfWeek'].isin([5,6]).astype(int)
```

## Weather Data
Weather data from the nearest weather station is retrieved using the [Meteostat Python library](https://dev.meteostat.net/python/)￼within the `fetch_weather_data()` function.
We use several weather stations across the 50Hertz region to ensure broad spatial coverage.
- 10091: Arkona (north-east)
- 10131: Cuxhaven (north-west)
- 10384: Berlin/Tempelhof (center)
- 10488: Dresden/Klotzsche (south-east)
- 10554: Erfurt/Bindersleben (south-west)

## Data Preprocessing
During data analysis, we noticed around 40 duplicate timestamps and about 10 missing hours. At first glance, this seemed strange. However, upon closer inspection, it became clear that this is caused by daylight saving time (DST) adjustments. For our international colleagues, in Germany (and several other EU countries), the clock is changed twice per year. In autumn, one hour is repeated and in spring, one hour is skipped. This leads to missing or duplicate timestamps, which is problematic since we expect unique time indices. To avoid these inconsistencies, all timestamps are converted to UTC as follows:               
```
df['Datetime']
    .dt.tz_localize('Europe/Berlin', ambiguous='infer', nonexistent='shift_forward')
    .dt.tz_convert('UTC')
```
It is important to use `resample('1h', closed="left", label="right")` to avoid data leakage. By closing the interval on the left and labeling it on the right, each hourly value is computed strictly from data that occurred before the timestamp of the resampled period. This prevents future information from influencing past values and ensures that the aggregated time series remains suitable for forecasting tasks.

In the end, we exported the complete dataset as a `.csv` file using the Pandas `to_csv()` function.