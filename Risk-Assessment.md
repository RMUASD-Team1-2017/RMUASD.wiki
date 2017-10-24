The risk assessment is our metric-generation method for the overall risk facing the drone delivery of the AED. At present, it has the following parameters:

## 1. Weather conditions:
We use a python wrapper around OpenWeatherMap (see https://github.com/csparpa/pyowm). This takes into account the current wind speed and the maximum wind speed that it is possible for the drone to fly in.

        wind_conditions = max_operating_wind_speed - current_wind_speed
        rain_conditions = max_operating_rain_intensity - current_rain_intensity
        weather_conditions = 100 - 100*((wind_conditions/max_operating_wind_speed) + (rain_conditions/max_operating_rain_intensity))/2

`weather_conditions` will return a value between 0-100, indicative of the percentage proximity to ideal operating conditions. In ideal conditions (i.e. no wind and no rain), it will return 100.

If it is too windy for the drone to fly (i.e. `current_wind_speed > max_operating_wind_speed`), `weather_conditions` is set to a prohibitively high value.

## 2. Obstacle conditions:
This takes into account the number of trees, the number of golfers, and the number of any other random obstacles (e.g. big flags/pylons) that may be around. As we have no way (yet, or maybe ever) of getting a live update on the number of golfers, it is set to zero.

The overall concept for the risk metric is to add these two conditions together, and use the sum to assess flight risk. Therefore:

    risk_metric = weather_conditions + obstacle_conditions

## 3. Current Parameter Settings:
The current value for `max_operating_rain_intensity` is set to `13`mm