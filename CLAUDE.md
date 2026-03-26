# waybar-lux

Ambient light sensor Waybar widget for Linux laptops.

## Project structure

- `waybar-lux` — single bash script, outputs JSON for Waybar

## How it works

1. Reads raw lux value from an IIO illuminance sensor
2. Outputs JSON with lux value + 🌣 icon for Waybar

## Key details

- Sensor path configurable via `LUX_SENSOR` env var
- Default: `/sys/bus/iio/devices/iio:device0/in_illuminance_raw`
- No dependencies beyond bash
- Gracefully handles missing sensor (shows N/A)

## Guidelines

- Keep it simple — it's a tiny script
- No python or other dependencies — bash only
