# Configuration

halo reads its settings from environment variables when it starts. In development they
come from `backend/.env`. [Setting up halo](setup.md) explains when you need which.

## Settings

### Server and storage

| Variable | Default | Meaning |
| --- | --- | --- |
| `PORT` | `3000` | port to listen on, on all interfaces |
| `STATIC_DIR` | `./dist` | folder with the built frontend |
| `HALO_DB_PATH` | `halo.db` in the working directory | SQLite database; `/data/halo.db` in `docker-compose.yml` |
| `HALO_HISTORY_RETENTION_DAYS` | `0` | days of history to keep; `0` turns recording off |
| `RUST_LOG` | `info` | log level |

### Hue

| Variable | Default | Meaning |
| --- | --- | --- |
| `HUE_BRIDGE_ADDRESS` | discovered through meethue.com | IP address of the bridge |
| `HUE_BRIDGE_USER` | none | key that the bridge issues when you pair |
| `HUE_ROOM_TYPES` | `{}` | JSON lists of room names under `inside`, `inside_cold` and `outside`; other rooms count as `inside` |

### Solar

| Variable | Default | Meaning |
| --- | --- | --- |
| `SOLIS_KEY_ID`, `SOLIS_KEY_SECRET` | none | SolisCloud API key |
| `SOLIS_STATION_ID` | none | station to show |
| `SOLIS_BASE_URL` | `https://www.soliscloud.com:13333` | SolisCloud API address |
| `PV_TILT` | none | panel tilt from horizontal, 0–90 degrees |
| `PV_AZIMUTH` | none | direction the panels face, 0–360 degrees; 180 is south |
| `PV_KW` | none | nominal power of the system in kW, above 0 |
| `RESERVE_PROVIDER` | `reserve` | provider whose rows the reserve-market chart shows |

### Upstream services

| Variable | Default | Meaning |
| --- | --- | --- |
| `TOMORROW_IO_API_KEY` | none | key for `GET /api/weather/tomorrow`; no view uses it |
| `TOMORROW_IO_BASE_URL` | `https://api.tomorrow.io` | Tomorrow.io address |
| `FMI_BASE_URL` | `https://opendata.fmi.fi/wfs` | FMI observations and forecasts |
| `FMI_WMS_BASE_URL` | `https://openwms.fmi.fi/geoserver/wms` | FMI radar images |
| `FMI_DOWNLOAD_BASE_URL` | `https://opendata.fmi.fi/download` | FMI rain forecast grid |
| `SPOT_BASE_URL` | `https://dashboard.elering.ee` | spot prices |

### Build argument

`HALO_IMAGE_TAG` is an argument of the Docker build, not a setting of the running
container. The settings view shows it as the version. An open dashboard also compares it
with the server's once a minute and reloads when a new version has been deployed.

## What is stored

Everything is in one SQLite database. In Docker Compose it lives in the `halo-data`
volume.

| Data | Recorded | Kept for |
| --- | --- | --- |
| temperature of each enabled, connected sensor | every 5 minutes | `HALO_HISTORY_RETENTION_DAYS` |
| solar, grid and battery power, battery charge, today's energy | every 5 minutes, except while the inverter is offline | `HALO_HISTORY_RETENTION_DAYS` |
| solar forecast, by the hour | every 3 hours | 36 hours after the hour has passed |
| house location | when you save it | until you change it |
| reserve-market income | by a separate program | not removed by halo |

Old readings are removed once a day.

## HTTP API

A running halo documents its API at `/docs/`, with the parameters and responses of nearly
every endpoint. For example, this returns the last two days of every sensor, thinned to
about 200 points per sensor:

```sh
curl 'http://localhost:3000/api/history/sensors?hours=48&max_points=200'
```

`/api/history/solis` takes the same two parameters for the solar readings. Both return at
most 720 hours, and 24 if you don't say.

`GET /status` tells whether the Hue bridge answers and whether any weather data has been
fetched yet.
