# halo

A home dashboard for a touch screen on the wall. halo shows the weather, the temperature
in each room, the lights and the electricity on one page, and the readings update on
their own. The interface is in Finnish.

![halo's main view: the clock, a weather card with a seven-day chart and solar forecast bars, and cards for the outdoor, indoor and porch temperatures and the current solar power](documentation/screenshots/main.png)

## What it shows

- **Weather** from the Finnish Meteorological Institute, with a seven-day forecast and a
  rain radar.
- **Rooms** from a Philips Hue bridge. You can follow temperatures, control the lights
  and adjust the motion sensors.
- **Electricity**, starting with Finnish spot prices. With a SolisCloud inverter you
  also get live solar, battery and grid power, and a forecast of what the panels will
  produce.

[A tour of the views](documentation/views.md) has a screenshot of most of them. The
weather data covers Finland, Scandinavia and the Baltic countries, so halo is of little
use elsewhere.

## Keep it on your home network

halo has no login. Anyone who can open the page can read everything on it and control
the lights, so never expose it to the internet. [SECURITY.md](SECURITY.md) explains why
it works this way.

## Try it

You need Rust, the Node version in `frontend/.node-version`,
[just](https://github.com/casey/just) and [bacon](https://github.com/Canop/bacon). Yarn
is included in the repository.

```sh
cp backend/.env.example backend/.env
just install
just dev
```

Open <http://localhost:5173> and set your location. The weather, the radar and the spot
prices work straight away, because none of them needs an account.

[Setting up halo](documentation/setup.md) covers the rest: connecting the Hue bridge and
SolisCloud, keeping a history, and running halo in a container.

## Documentation

- [Views](documentation/views.md): what each view shows and how to use it
- [Setup](documentation/setup.md): step by step, from the Hue bridge to the container
- [Configuration](documentation/configuration.md): every setting, what is stored, and
  the HTTP API
- [Solar forecast](documentation/pv-forecast.md): how the model works and how to check it
- Notes on the upstream APIs: [FMI](documentation/fmi-open-data-api.md) and
  [SolisCloud](documentation/soliscloud-api.md)

## Develop

```sh
just lint           # frontend and backend
just format         # Rust formatting check
just test           # unit tests; the frontend's run in Chromium
./install-hooks.sh  # run the linters before each commit
```

The frontend tests need a browser, which [its README](frontend/README.md) shows how to
install. [CLAUDE.md](CLAUDE.md) describes how the code is organised.
