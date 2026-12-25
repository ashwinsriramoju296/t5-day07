# Observation brief: Dubai site, 22 to 25 December 2026 (UTC)

Site: Dubai, United Arab Emirates (25.20 N, 55.27 E). Window: 22 Dec to 25 Dec 2026, hourly, 96 hours. Readings come from two free public APIs with no key: Open-Meteo Air Quality and Open-Meteo Forecast. A third source, NASA POWER, was also pulled for cross-check.

What the readings show

Air quality over the window stayed in the moderate band. On 25 Dec, PM2.5 ranged from 18.9 to 45.6 micrograms per cubic metre, with a daily mean of 29.3. PM10 ranged from 24.1 to 66.1, mean 37.3. Nitrogen dioxide ranged from 18.5 to 68.0, mean 44.7. Ozone ranged from 14.0 to 97.0, mean 52.8. The European air quality index ranged from 42 to 64, mean 52.5. Daily mean PM2.5 rose across the four days: 20.2 on 22 Dec, 21.1 on 23 Dec, 26.4 on 24 Dec, and 29.3 on 25 Dec. This is an observed change inside this window only.

Weather on 25 Dec: air temperature from 15.4 to 23.4 degrees C, mean 19.6. Relative humidity from 33 to 72 percent, mean 49.5. Wind speed at 10 metres from 4.3 to 22.8 metres per second, mean 10.2. Shortwave solar radiation from 0 to 697 watts per square metre, mean 185. Peak radiation occurred around midday. All values are hourly model estimates for the grid point, not station measurements.

What the readings cannot show

The air quality values are model-based estimates for a grid point, not readings from a ground station at the site. The window is four days, so no seasonal or annual trend can be claimed. NASA POWER returned its fill value of minus 999 for solar radiation on all 96 hours, and for temperature, humidity and wind on 72 of 96 hours, so the cross-check is limited to 22 Dec for temperature, humidity and wind. The APIs do not provide forecasts beyond the window pulled, and the data cannot confirm equipment-level conditions on the ground.

One decision for this week

Schedule outdoor work and high-exposure tasks before 08:00 UTC, when PM2.5 and temperature are lower, and avoid midday, when ozone reaches up to 97.0 micrograms per cubic metre and solar radiation peaks near 697 watts per square metre. For solar assets, expect peak output around noon local time.

Exact pull command to re-check the numbers

curl -s "https://air-quality-api.open-meteo.com/v1/air-quality?latitude=25.2048&longitude=55.2708&hourly=pm10,pm2_5,nitrogen_dioxide,ozone,european_aqi&timezone=UTC&past_days=3&forecast_days=1" -o raw_openmeteo_airquality.json

Pulled at 2026-12-25T18:51:11Z. Raw response saved in data/raw_openmeteo_airquality.json. Cleaned data in data/readings_dubai_2026-12-22_to_2026-12-25.csv. Chart in out/dubai_observation_2026-12-22_to_25.png.
