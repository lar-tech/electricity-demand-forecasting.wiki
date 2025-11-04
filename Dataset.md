

This is a detailed description of our dataset. It contains data on the energy production of a specific combined heat and power (CHP) plant, energy consumption in the 50Hertz region, energy generation by source, weather data from the nearest weather station, and regional grid load, among other variables.

Since we study at the Technische Universität Berlin, we are particularly interested in a power plant within this region. Therefore, we selected the [Heizkraftwerk Berlin-Mitte, Region 50Hertz](https://www.smard.de/home/ueberblick#!?mapAttributes=%7B%22state%22:%22plant%22,%22plantState%22:%22split%22,%22date%22:1761897600000,%22resolution%22:%22hour%22%7D&filterAttributes=%7B%22company%22:%22%22,%22region%22:%22%22,%22resource%22:%22%22,%22searchText%22:%22%22,%22state%22:%22%22,%22network%22:%22%22,%22commissioning%22:%5B1900,2025%5D,%22power%22:%5B0,3000%5D,%22radius%22:100,%22placeId%22:null,%22zoom%22:11,%22center%22:%5B52.47519539082483,13.448862944133161%5D,%22plant%22:%22KW-Name.Heizkraftwerk%20Berlin%20Mitte%22%7D). The generated power of this plant over the last 10 years (2015–present) can be found on the website of the Federal Network Agency (Bundesnetzagentur). On this platform, we also find additional data on electricity consumption, energy generation (by all sources), and market information. The data can be downloaded as `.csv` files and used freely under the CC BY 4.0 license. Since not all information in these datasets is relevant to our analysis, we performed some light data cleaning, mostly simple manual steps.

For our purposes, we are mainly interested in the generated `Power` values for the power plant. For our analysis, we focus on the DE/LU (Germany/Luxembourg) price zone.
Until October 2018, Germany, Austria, and Luxembourg formed a joint electricity market zone (DE/AT/LU). However, in 2018, this configuration was changed: Austria was separated into its own bidding zone, while Germany and Luxembourg remained combined as DE/LU. This means that before October 2018, the relevant price column is `Price DE/AT/LU`. After October 2018, it is Price `DE/LU`. To create a consistent time series across the entire period, we merged both columns into a single column called `Day-ahead Price`.

For power consumption, we use the variables `Grid Load`, `Pumped Storage` and `Residual Load`. For power production, we include the following generation types:
`Biomass Generation`, `Hydro Generation`, `Wind Offshore Generation`,   `Wind Onshore Generation`, `Solar Generation`, `Other Renewables Generation`,   `Lignite Generation`, `Hard Coal Generation`, `Natural Gas Generation`,   `Pumped Storage Generation`, `Other Conventional Generation`
At this stage, we do not yet know which of these features will be most relevant for our analysis or how strongly they correlate with the weather data.
However, we include all of them for the sake of completeness and exploratory analysis.

The `.csv` files can simply be copied into the data folder and then loaded using the `load_dataset()` function. All datasets downloaded from the Bundesnetzagentur have a 15-minute resolution. However, sometimes data is missing or left blank for unknown reasons. Therefore, it’s important to decide carefully how to handle these cases.

A straightforward approach would be to drop such rows using `dropna()` from pandas. However, this must be done with caution. The most important feature for our later analysis is energy production. If a value in this column is missing, we must drop the entire row, otherwise, the model could be trained on incomplete or misleading data. On the other hand, if a missing value occurs in a less critical column, this is less problematic, as other features can still be used for prediction.

During data analysis, we noticed around 40 duplicate timestamps and about 10 missing hours.
At first glance, this seemed strange. However, upon closer inspection, it became clear that this is caused by daylight saving time (DST) adjustments. For our international colleagues, in Germany (and several other EU countries), the clock is changed twice per year. In autumn, one hour is repeated and in spring, one hour is skipped. This leads to missing or duplicate timestamps, which is problematic since we expect unique time indices. To avoid these inconsistencies, all timestamps are converted to UTC as follows:
                      
```
df['Datetime']
    .dt.tz_localize('Europe/Berlin', ambiguous='infer', nonexistent='shift_forward')
    .dt.tz_convert('UTC')
```
To identify public holidays within this period, we use the Holiday [API](https://digidates.de/api/v1/germanpublicholidays?year={year}&region=de-be) in the `fetch_holiday_data()` function. Each date in the dataset is then labeled as `True` if it corresponds to a public holiday, and `False` otherwise.


Weather data from the nearest weather station is retrieved using the [Meteostat Python library](https://dev.meteostat.net/python/)￼ within the `fetch_weather_data()` function.
We used the Tempelhof weather station, as it provides data covering the full time range of our dataset. The only challenge was that the Meteostat data did not match the 15-minute resolution of our other datasets. To address this, we applied linear interpolation after resampling the data to 15-minute intervals

```
df_weather
    .set_index('Datetime')
    .sort_index()
    .resample('15min')
    .interpolate(method='linear')
    .reset_index()
```

In the end, we exported the complete dataset as a `.csv` file using the Pandas `to_csv()` function.