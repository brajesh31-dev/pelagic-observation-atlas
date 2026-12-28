# Pelagic Observation Atlas

An original, dependency-free ocean-observation explorer by Brajesh Kumar. Compare stations and dates, inspect a chart and ledger, switch Celsius/Fahrenheit, validate a local CSV, and export filtered observations. No account, server, upload or runtime dependencies.

**Data notice:** the included 36 teaching observations are synthetic examples. They are not NASA, NOAA, satellite or buoy measurements. The independent project is inspired by the public NASA Space Apps 2025 challenge *Deep Dive: Immersive Data Stories from Ocean to Sky*, not an official entry or affiliated product.

## Live demo

[Open Pelagic Observation Atlas](https://brajesh31-dev.github.io/pelagic-observation-atlas/) · [Actions](https://github.com/brajesh31-dev/pelagic-observation-atlas/actions) · [Test evidence](docs/TESTING.md)

## Run locally

Serve the folder with any static HTTP server (for example `python -m http.server 8000`), then open the local address. Node's built-in assertions run with `node tests/model.test.mjs`. No npm installation is needed.

## CSV schema

`station,date,latitude,longitude,temperature_c,source` — ISO date, valid coordinates, Celsius and an explicit provenance label. One station/date per record. Up to 20,000 rows or 5 MB. Quoted CSV supported, including quoted commas and double quotes. Invalid imports do not replace current data. Export uses the original Celsius values and provenance, with formula injection safety for spreadsheet text fields.

## Sources and limitations

- [NASA Space Apps 2025 challenge catalog](https://www.spaceappschallenge.org/2025/challenges/)
- [NASA/JPL MUR sea-surface temperature](https://podaac.jpl.nasa.gov/dataset/MUR-JPL-L4-GLOB-v4.1)
- [NASA Earth Observations](https://science.nasa.gov/earth/earth-observatory/nasa-earth-observations-neo-7424/)

Official data may require external conversion to this CSV schema. Measured values and imported source labels must be independently verified before scientific use. Means are observation-weighted, not area-weighted; first-to-last difference is not a climate trend.

## Architecture

Native HTML/CSS, a browser module `app.mjs`, pure data module `model.mjs`, an explicitly labeled teaching CSV and deterministic tests. Public Pages deployment is independent of local source checks. See [Method](docs/METHOD.md).

## License

MIT for original code. Data source links preserve their own provenance; no NASA datasets or third-party images are redistributed.
