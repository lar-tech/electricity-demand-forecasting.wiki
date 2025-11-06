In this section, we explore our dataset visually to gain an intuitive understanding of the data and its temporal patterns. This helps us later interpret what our predictive model learns and assess whether its forecasts are plausible. Our main objective is to predict the required power output of the CHP plant, so we begin by examining the Power feature in detail.

### Power Plant Generation
![](./plots/power_over_time.svg)
We observe a clear seasonal pattern across multiple years: power generation is significantly higher during the winter months and lower in the summer. This aligns with heating demand, which increases in colder months. Moreover, the overall yearly structure appears consistent, indicating stable long-term operation of the plant.
![](./plots/power_distribution_by_year.svg)
The yearly distributions show two prominent modes, one corresponding roughly to the winter months (high generation) and one to the summer (low generation). Interestingly, the shape remains stable over time, suggesting that no major structural or operational changes occurred in the plant’s behavior across the examined years.
![](./plots/average_annual_course_of_power.svg)
Averaging across all years highlights the typical annual cycle of power generation. Power production peaks in winter and drops sharply in summer, reaching its minimum around June and July. This confirms that the main driving factor is seasonal heating demand, not random fluctuations.
![](./plots/average_power_by_day_and_season.svg)
Breaking the data down by season and day of the week reveals another clear pattern: power generation decreases during weekends, regardless of season. At first, this might seem counterintuitive, but it becomes reasonable once we consider industrial activity, many factories and offices reduce operations on weekends, leading to lower overall energy demand. Public holidays show similar behavior.

![](./plots/average_power_by_hour_and_season.svg)
Daily patterns are also in line with expectations. During working hours, especially in the morning and early afternoon, power generation tends to be higher. In contrast, during late-night or early-morning hours, production slightly decreases. These variations are smoother in the summer (where total power output is generally low) and more pronounced in winter, when both demand and operational flexibility are higher.

### Power Generation
In our [Dataset](https://github.com/lar-tech/electricity-demand-forecasting/wiki/Dataset), we explained that the power generation data represents the entire 50Hertz region, not only our local CHP plant. To better understand the broader context in which our power plant operates, we analyze how energy generation, grid demand, and weather conditions interact.
![](./plots/power_generation_by_source.png)
The composition of power generation in the 50Hertz region shows that lignite (brown coal) and wind energy form the backbone of electricity production, while solar energy contributes mainly during daylight hours. This stacked area plot illustrates short-term fluctuations (here for a single week) that follow daily and weather-dependent cycles. Solar generation peaks sharply during midday, whereas wind and lignite provide the more stable base load.

### Power Consumption
The grid load represents total electricity demand, while the residual load describes the remaining demand after subtracting renewable generation (i.e., the portion that must be met by conventional power plants).
![](./plots/grid_and_residual_load_over_time.svg)
We can observe: A strong seasonal pattern, with higher loads in winter and lower loads in summer. Increasing volatility in residual load over time, which reflects the growing share of variable renewables in the grid. These fluctuations directly influence how often and how strongly the CHP plant must react to balance demand and supply.

### Weather
It is immediately evident that power generation and temperature are inversely related. During colder periods, power demand and generation rise sharply, especially in winter, while they drop during warm months. This negative correlation is expected, as the plant’s output is closely tied to heating demand and general energy consumption.
![](./plots/power_and_temperature_over_time.svg)
To capture these relationships quantitatively, we computed the correlation matrix between power generation, grid variables, and weather indicators.

![](./plots/correlation_heatmap.svg)

Now to some key observations. Power and temperature show a strong negative correlation ($\approx −0.77$), confirming that colder weather drives higher production. Wind Onshore Generation correlates moderately with average wind speed, as expected. Solar Generation correlates positively with sunshine duration, but not perfectly. This weaker correlation can be explained by spatial differences. Our local weather data stem from a single weather station near the CHP plant. eneration data, however, cover the entire 50Hertz control area, which is geographically much larger. Thus, sunny conditions in Berlin do not necessarily mean sunshine across the whole region.


We considered extending the dataset by including weather data for the entire 50Hertz area. However, this approach would introduce several challenges. Averaging over such a large region would blur local weather effects. Spatially matching solar and wind data with corresponding generation sites would be complex and somewhat arbitrary. Fortunately, the generation data itself already implicitly contain regional weather information, for instance, high solar generation can only occur under high sunshine duration. Therefore, our current setup already captures the essential dynamics without unnecessary data complexity.