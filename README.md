# Home Fire Safety Organizer · ARA 5651

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara5651/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5651/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Home Fire Safety Organizer logo">

**home fire safety organizer with cards, collections, records and shared responsibilities.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

home fire safety organizer with cards, collections, records and shared responsibilities. The demo is offline and deterministic: same input, same output, every time.

- Everything in its place: kit, documents and contacts named once, and an emergency stops starting with a search through drawers.
- Home fire safety is rehearsed, not improvised: working smoke alarms, two ways out of every room, and a meeting point everyone can name in the dark.
- Progress is information, not pressure: a slower safety week is data for the plan, and rehearsing calmly comes before speed to the deadline. In an emergency, call your local emergency number first.
- Everything stays on this device: export a local JSON backup you control; nothing about your home, routines, health or you is sent anywhere.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:56510> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Items to organize (home fire safety checks)** = `16.0`
- **Already organized** = `4.0`
- **Organized per week** = `2.0`
- **Weeks available** = `6.0`

Outputs:

- **Still to organize**: `12.0`
- **Needed per week**: `2.0`
- **Projected organized**: `16.0`
- **Progress so far (%)**: `25.0`

```console
$ ./bin/ara5651 demo
Home Fire Safety Organizer
{"agent": "ara5651", "name": "Home Fire Safety Organizer", "inputs": [16.0, 4.0, 2.0, 6.0], "result": [12.0, 2.0, 16.0, 25.0]}
$ ./bin/ara5651 calculate 16.0 4.0 2.0 6.0 1
```

![Headline figure by pace](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara5651","port":56510}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your home, routines and notes never leave this machine; export and import are local JSON files you control.

## Honest limits

Educational, local-first tool: no accounts, no tracking, nothing leaves this device. It teaches prevention and preparedness only and does not replace emergency services or qualified professionals. In an emergency, call your local emergency number first. Home fire safety is rehearsed, not improvised: working smoke alarms, two ways out of every room, and a meeting point everyone can name in the dark.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math with a hand-checked case, pace factor, validation, educational limits in the three languages, local export/import, trilingual page, accessibility example - skip link, visible focus, aria-live, reduced motion, alt text - linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (56xx · Safety & First Aid, educational).
