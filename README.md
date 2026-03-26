# waybar-lux

A [Waybar](https://github.com/Alexays/Waybar) custom module that shows ambient light level from an IIO illuminance sensor. Common on laptops with built-in light sensors (Framework, ThinkPad, etc.).

## Features

- Reads raw lux value from `/sys/bus/iio/devices/`
- Monochromatic 🌣 icon (fits well with status bar themes)
- Tooltip with lux reading
- Configurable sensor path

## Dependencies

- `bash`
- An IIO illuminance sensor (check: `cat /sys/bus/iio/devices/iio:device0/in_illuminance_raw`)

## Install

```bash
cp waybar-lux ~/.local/bin/
chmod +x ~/.local/bin/waybar-lux
```

## Waybar config

```json
"custom/lux": {
    "format": "{}",
    "exec": "~/.local/bin/waybar-lux",
    "return-type": "json",
    "interval": 5
}
```

## Configuration

Set `LUX_SENSOR` to override the sensor path (default: `/sys/bus/iio/devices/iio:device0/in_illuminance_raw`):

```bash
LUX_SENSOR=/sys/bus/iio/devices/iio:device1/in_illuminance_raw waybar-lux
```

## Finding your sensor

```bash
# List IIO devices
ls /sys/bus/iio/devices/

# Check if a device has an illuminance sensor
cat /sys/bus/iio/devices/iio:device0/in_illuminance_raw
```

If the file exists and returns a number, that's your sensor.

## License

[MIT](LICENSE)
