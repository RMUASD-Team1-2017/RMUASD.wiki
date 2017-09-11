# Concept
The risk assessment is our metric-generation method for the overall risk facing the drone delivery of the AED. At present, it has the following parameters:

1. weather_conditions:
We use a python wrapper around OpenWeatherMap (see https://github.com/csparpa/pyowm)

2. obstacle_conditions:
This takes into account the number of trees, the number of golfers, and the number of any other random obstacles (e.g. big flags/pylons) that may be around. As we have no way (yet, or maybe ever) of getting a live update on the number of golfers, it is set to zero.

The overall concept for the risk metric is to add these two conditions together, and use the sum to assess flight risk. Therefore:

    risk_metric = weather_conditions + obstacle_conditions