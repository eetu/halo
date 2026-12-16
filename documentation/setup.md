# Setting up halo

This guide takes you from an empty configuration to a dashboard with your own rooms and
solar panels. Every step except the first is optional, and
[Configuration](configuration.md) lists all the settings.

## Create the settings file

halo reads its settings from environment variables. For development they go in
`backend/.env`, which you copy from `backend/.env.example`. If you use Docker Compose,
put them in a file called `.env` next to `docker-compose.yml`.

After every change, restart halo so that it reads the file again. `just dev` does that for
you.

## Run it in a container

CI publishes `ghcr.io/eetu/halo:main` for 64-bit ARM only, such as a Raspberry Pi with a
64-bit system. On other machines, build the image from the `Dockerfile`.

```sh
docker compose up -d
```

The dashboard is then on port 3000 of that machine. Before you start it, check three
things in `docker-compose.yml`:

- **Missing settings.** The file passes on only the Hue, Tomorrow.io and language
  settings. Add the `SOLIS_*` and `PV_*` variables under `environment:` if you use them.
- **Automatic updates.** The file also starts Watchtower, which checks for a new halo
  image every 15 minutes and installs it. Watchtower gets access to the Docker socket,
  which amounts to root access on the machine. Remove the service if you would rather
  update by hand.
- **The database volume.** halo runs as user 1000, so that user must be able to write to
  `/data`. If the log says `Failed to open SQLite database`, change the owner of the
  volume. Its name starts with the name of the folder you run Compose in:

  ```sh
  docker run --rm -v halo_halo-data:/data alpine chown 1000:1000 /data
  ```

## Set the house location

Open the settings view and search for your address, or let the browser find your position.
The location is stored in halo's database. The weather, the radar, the sunrise times and
the solar forecast all use it, so you set it only once.

## Connect the Hue bridge

1. Find the bridge's IP address. <https://discovery.meethue.com> lists the bridges on
   your network.
2. Press the link button on the bridge.
3. Ask halo to pair, with the bridge's address in place of the example:

   ```sh
   curl --json '{"bridgeIp": "192.168.1.10"}' http://localhost:3000/api/hue/pair
   ```

4. Copy `HUE_BRIDGE_ADDRESS` and `HUE_BRIDGE_USER` from the answer into the settings file
   and restart halo.

`HUE_BRIDGE_USER` works like a password for the bridge, so keep it private. If you leave
`HUE_BRIDGE_ADDRESS` empty, halo asks meethue.com for the address instead.

### Sort the rooms

The main view has a card for outdoor, indoor and porch temperatures. `HUE_ROOM_TYPES`
says which room belongs to which card, using the room names from the Hue app:

```sh
HUE_ROOM_TYPES='{"inside": ["Keittiö", "Olohuone"], "inside_cold": ["Kuisti"], "outside": ["Ulkona"]}'
```

Keep the single quotes. Without them the line can't be read, and halo then ignores every
setting after it. A room you leave out counts as `inside`.

### Name the sensors

halo shows the device names from the Hue app. If a room has several sensors, for example
one in the sun and one in the shade, rename the devices in the app to tell them apart.

## Keep a history

halo records nothing until you say how many days to keep:

```sh
HALO_HISTORY_RETENTION_DAYS=90
```

The setting covers both the room temperatures and the solar readings, and
`docker-compose.yml` already sets it to 90. Without a history, the history view is empty
and the energy view can't tell where the day's solar power went.

## Connect SolisCloud

The energy view needs an API key from SolisCloud and the ID of your station:

```sh
SOLIS_KEY_ID=
SOLIS_KEY_SECRET=
SOLIS_STATION_ID=
```

halo shows one station. [The SolisCloud notes](soliscloud-api.md) explain how to find its
ID through the API.

## Forecast the solar production

Describe how the panels are mounted, and set the house location if you haven't yet:

```sh
PV_TILT=25       # degrees from horizontal, 0-90
PV_AZIMUTH=180   # compass direction the panels face, 0-360; 180 is south
PV_KW=5          # nominal power of the system, in kW
```

The forecast needs all three. If one is missing, the log names it and the forecast stays
off. The expected production then appears as bars in the weather chart.
[Solar forecast](pv-forecast.md) describes the model.
