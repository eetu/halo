# halo — repo overview

Wall-mounted home dashboard. Hue (room temp, lights, motion) + FMI weather &
7-day forecast + SolisCloud PV/battery/grid (live + history). Family origin;
siblings [chat](../chat), [scribe](../scribe), [ocular](../ocular),
[raspi-dashboard](../raspi-dashboard) share its design system.

## Layout

```
backend/         actix-web 4 — Hue/FMI/SolisCloud clients, SQLite (WAL), polling loops
frontend/        Vite + React 19 + Emotion; views are switched by App.tsx state,
                 not a router
justfile         task runner — `just dev` runs backend (bacon) + frontend together
scripts/         compare-pv-forecast.py (PV model cross-check) + misc
documentation/   user docs: setup, views, configuration, pv-forecast; notes on the
                 FMI and SolisCloud APIs
.claude/skills/  halo-app-design skill (visual language, brand)
```

Per-area instructions in `backend/CLAUDE.md` and `frontend/CLAUDE.md`.

## Conventions

- **No auth.** LAN-only dashboard — every route is public. No session, no
  forward-auth, no `DEV_AUTH`. Don't add per-user state; `user_settings` is a
  single global row (`id=1`).
- **SQLite + WAL, single `Mutex<Connection>`.** Tables: `sensor_readings`,
  `solis_readings`, `pv_forecast_points`, `user_settings`, and `reserve_profit` /
  `reserve_fee` / `reserve_meta`, which an external updater writes and halo only
  reads.
- **Background loops.** Sensor temps recorded every 5 min; SolisCloud polled
  every 5 min (offline `status=2` skipped so gaps stay visible); PV output
  modelled from the FMI radiation forecast every 3 h in `backend/src/pv/forecast/`
  (~66 hourly rows, off unless `PV_TILT`/`PV_AZIMUTH`/`PV_KW` are set). The
  array's mounting is env; its **position is the saved house position** in
  `user_settings`, shared with the weather and sunrise views — don't add a
  second one. The loop is the table's only writer.
  `scripts/compare-pv-forecast.py` diffs the model against
  [fmi-pv-forecast-runner](../fmi-pv-forecast-runner), the Python implementation
  it was ported from, without either touching the database.
- **History retention.** Pruned per `HALO_HISTORY_RETENTION_DAYS`. The default 0
  turns off the sensor and Solis recording loops altogether, not just pruning.
- **Hue events.** `GET /api/hue/events` is an SSE stream off a broadcast channel
  — live bridge-state pushes, not polling.
- **Motion units.** The motion tab lists what each motion automation listens
  to: a Hue `service_group` (sensors and MotionAware fixtures behind one
  `grouped_motion`), or a sensor or area on its own. Sensitivity belongs to each
  member; daylight is the automation's (`behavior_instance`) `dark_threshold`,
  so changing it rewrites that automation's whole configuration.
- **Installable + touch-first.** The SPA ships a web manifest and a full icon set
  (`frontend/scripts/gen-icons.sh` regenerates the PNGs from `favicon.svg` —
  rerun and commit after editing it). The layout assumes `viewport-fit=cover`:
  `#root` is the scroll container and pads off `env(safe-area-inset-*)`, and
  height is `100vh` when installed (`html.standalone`, set in `main.tsx`) vs
  `100dvh` in a tab — iOS resolves `100dvh` short at cold start in a PWA.
- **Stale-tab guard.** Frontend and backend ship in one image, so a deploy
  replaces both. `vite.config.ts` emits `version.json` holding the baked
  `VITE_HALO_IMAGE_TAG`; `useDeployReload` polls it every 60 s and reloads when
  it differs. Keyed off the image tag, not a semver — a `:main` rebuild never
  bumps a semver.

## Working on this repo

- `just dev` runs both halves together (backend headless under bacon + Vite) and
  tears them down on one Ctrl-C. `just --list` for the rest.
- Backend `:3000` (`PORT`); needs `backend/.env` with at least
  `HUE_BRIDGE_ADDRESS` / `HUE_BRIDGE_USER` (pair via `POST /api/hue/pair`).
  Alone: `cd backend && bacon` (or `cargo run`).
- Frontend dev `:5173` (`yarn dev`); Vite proxies `/api` to `:3000`.
- Env: `documentation/configuration.md` lists it all; `backend/src/settings.rs`
  is the source. JSON values such as `HUE_ROOM_TYPES` need single quotes in
  `.env`: dotenvy stops at the first line it can't parse, and the error is
  dropped, so every later variable silently stays unset.
- `frontend/src/components/TomorrowWeatherBox.tsx` and `/api/weather/tomorrow`
  exist, but no view mounts the component.
- The flow diagram's full-brightness levels (`PV_NAMEPLATE_KW`, `BATTERY_MAX_KW`
  in `Energy/Flow.tsx`) are this house's, hardcoded.
- Screenshots in `documentation/screenshots/` are taken with `?demo=1`, which
  replaces sensor, room and device names but not the radar map's position.

## Not built yet

- Per-light counts on the light groups (`4 / 4`)
- More than one SolisCloud station
- Push notifications for low batteries and inverter alarms

## Out of scope (for now)

- Authentication / per-user data
- Shared/team dashboards, admin UI
- A native app — but the web UI is touch-first and installable (see
  "Installable + touch-first"); phones are a supported target, not an
  afterthought
- Non-Hue smart-home integrations

If a feature crosses into those areas, raise it before implementing.
