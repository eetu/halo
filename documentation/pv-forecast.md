# Solar forecast

halo estimates how much your panels will produce over the next two and a half days. It
starts from the radiation forecast of the Finnish Meteorological Institute (FMI), so it
works only where that forecast does: in Finland, Scandinavia and the Baltic countries. FMI
has [a map of the area](https://en.ilmatieteenlaitos.fi/numerical-weather-prediction).

[Setting up halo](setup.md#forecast-the-solar-production) shows how to turn it on.

## How it works

Every three hours halo fetches the Harmonie radiation forecast and calculates the output
for about 66 hours, one hour at a time:

1. Project the radiation onto the tilted panels (Perez-Driesse).
2. Subtract what the glass reflects (Martin & Ruiz).
3. Estimate the temperature of the modules (King).
4. Calculate the DC output from the radiation and the temperature (Huld).

The panels' position is the house location that you set in the dashboard. Until you have
set one, there is no forecast. An hour without radiation data is left out rather than
counted as zero.

`GET /api/pv/forecast` returns the result, and the weather chart shows it as kWh per day.

## See a forecast without the server

```sh
cd backend && cargo run --example pv_forecast
```

The command prints the forecast as JSON. It has no database to read the house location
from, so set `PV_LAT` and `PV_LON` in addition to the three `PV_*` settings.

## Compare with the Python model

The model is a port of
[fmi-pv-forecast-runner](https://github.com/eetu/fmi-pv-forecast-runner), which wraps the
[FMI open PV forecast](https://github.com/fmidev/fmi-open-pv-forecast-packaged) package. To
compare the two hour by hour, clone the runner next to halo and run this in halo's folder:

```sh
PV_ENV_FILE=../fmi-pv-forecast-runner/.env scripts/compare-pv-forecast.py
```

Both fetch live data from FMI, and neither touches halo's database. They agree to within a
few parts in a million. The rest of the difference comes from their two implementations of
the NREL solar position algorithm, which differ in the last digits.

The number of points can differ, because the runner reports 0 W for an hour whose radiation
is missing, and halo leaves that hour out.
