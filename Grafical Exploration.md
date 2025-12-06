In this section, we explore our dataset visually to gain an intuitive understanding of the data and its temporal patterns. This helps us later interpret what our predictive model learns and assess whether its forecasts are plausible. Our main objective is to predict the energy demand, so we begin by examining the Grid Load feature in detail.

### Power Plant Generation
![](./plots/power_consumption_over_time.svg)
We observe a clear seasonal pattern across multiple years: grid load (electricity demand) is significantly higher during the winter months and lower in the summer. This is consistent with heating and lighting needs, which increase in colder and darker periods of the year. The overall yearly structure appears stable, indicating persistent and recurring demand patterns in the 50Hertz region over time.
![](./plots/load_distribution_by_year.svg)
The yearly distributions reveal two prominent modes, one corresponding roughly to the winter months (higher grid load) and one to the summer months (lower grid load). The overall shape of the distributions remains remarkably stable across the years, indicating that the fundamental demand patterns in the 50Hertz region have not undergone major structural changes during the observed period.
![](./plots/average_annual_course.svg)
Averaging across all years highlights the typical annual cycle of electricity demand. Grid load reaches its highest levels during the winter months and declines throughout spring, reaching its minimum in June and July. This pattern reflects general seasonal demand dynamics, such as increased indoor activity and lighting needs in winter. A notable feature is the pronounced dip around the Christmas and New Year period, where industrial activity slows down significantly, leading to a temporary reduction in demand.
![](./plots/average_load_by_day_and_season.svg)
Daily patterns also follow well-known demand dynamics. Across all seasons, grid load is higher on weekdays and decreases noticeably toward the weekend, reflecting reduced industrial and commercial activity. Within weekdays, demand is typically highest during daytime hours and lower during the night. These patterns are smoother in summer, when overall demand is lower and more stable, and more pronounced in winter, when daily routines and heating-related usage lead to stronger fluctuations.

![](./plots/average_load_by_hour_and_season.svg)
Daily load patterns show the typical intraday cycle of electricity demand. In all seasons, grid load increases sharply in the early morning as households and workplaces become active, reaches its peak around late morning to early afternoon, and then gradually declines into the evening and night. The overall pattern is smoother in summer, when total demand is lower and more stable, whereas winter shows stronger fluctuations and higher peaks due to increased heating, lighting, and general activity during colder months.

### Power Generation
In our [Dataset](https://github.com/lar-tech/electricity-demand-forecasting/wiki/Dataset), we explained that the power generation data represents the entire 50Hertz region, not only our local CHP plant. To better understand the broader context in which our power plant operates, we analyze how energy generation, grid demand, and weather conditions interact.
![](./plots/power_generation_by_source.png)
The composition of power generation in the 50Hertz region shows that lignite (brown coal) and wind energy form the backbone of electricity production, while solar energy contributes mainly during daylight hours. This stacked area plot illustrates short-term fluctuations (here for a single week) that follow daily and weather-dependent cycles. Solar generation peaks sharply during midday, whereas wind and lignite provide the more stable base load.

### Power Consumption
The grid load represents total electricity demand, while the residual load describes the remaining demand after subtracting renewable generation (i.e., the portion that must be met by conventional power plants).
![](./plots/grid_and_residual_load_over_time.svg)
We can observe: A strong seasonal pattern, with higher loads in winter and lower loads in summer. Increasing volatility in residual load over time, which reflects the growing share of variable renewables in the grid. These fluctuations directly influence how often and how strongly power plants must react to balance demand and supply.

### Weather
It is immediately evident that grid load and temperature are inversely related. During colder periods, electricity demand rises sharply, particularly in winter, whereas warmer months are associated with considerably lower load levels. This negative correlation reflects typical seasonal demand drivers: colder temperatures increase heating, lighting, and indoor activity, while warm periods reduce these needs. Overall, temperature appears to be one of the strongest predictors of large-scale consumption patterns.
![](./plots/load_and_temperature_over_time.svg)
To capture these relationships quantitatively, we computed the correlation matrix between power generation, grid variables, and weather indicators.

![](./plots/correlation_heatmap.svg)

Several relationships stand out clearly. Grid load and temperature show a negative correlation, consistent with the observation that colder periods lead to higher electricity demand. Wind onshore generation correlates positively with average wind speed, and solar generation correlates strongly with sunshine duration. These relationships behave as expected.

For this correlation matrix, we used data from a single weather station to illustrate the general dependencies. In the full dataset, however, multiple weather stations across the region are included. Because of this, correlations between weather variables and generation types can vary spatially, e.g., wind speeds at northern stations tend to correlate more strongly with offshore wind generation than weather conditions in Berlin.

This means that while a single station helps visualize the core relationships, the broader dataset captures regional differences more accurately and reflects the geographically distributed nature of energy generation in the 50Hertz area.