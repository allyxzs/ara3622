# Coast & Harbors Bearing & Waypoint Calculator · ARA 3622

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="logo">

**Works bearings for coastal legs from your own north/east offsets: distance, true and magnetic bearing, pace count.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

Works bearings for coastal legs from your own north/east offsets: distance, true and magnetic bearing, pace count. The demo is offline and deterministic: same input, same output, every time.

- Bearing is measured clockwise from north: 0 north, 90 east, 180 south, 270 west.
- Magnetic bearing = true bearing minus declination (east declination positive).
- Declination changes with place and year: type the current local value from your map margin.
- Pace counting works when you calibrate your pace on known ground first.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:36220> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **North offset (km)** = `24.0`
- **East offset (km)** = `18.0`
- **Magnetic declination (deg, east +)** = `14.0`
- **Pace length (m)** = `0.75`

Outputs:

- **Straight-line distance (km)**: `30.0`
- **True bearing (deg)**: `36.87`
- **Magnetic bearing (deg)**: `22.87`
- **Paces to walk it**: `40000.0`

```console
$ ./bin/ara3622 demo
Coast & Harbors Bearing & Waypoint Calculator
{"agent": "ara3622", "name": "Coast & Harbors Bearing & Waypoint Calculator", "inputs": [24.0, 18.0, 14.0, 0.75], "result": [30.0, 36.87, 22.87, 40000.0]}
$ ./bin/ara3622 calculate 24.0 18.0 14.0 0.75 3
```

![Headline figure by variant](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3622","port":36220}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your numbers never leave this machine.

## Honest limits

Planning aid, not navigation: this agent has no external map, no GPS and no live data - every distance, scale, offset and declination is a number you type from your own map or plan. Route, bearing and effort math is exact for the stated model (flat local offsets, Naismith-style effort), but real terrain, weather, closures and your condition decide the day. Always carry a real map and compass and check official sources before going.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math, variant factor, validation, trilingual page, linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (36xx · Maps, Territories & Orientation).
