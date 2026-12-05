# Raspberry Pi weather station installation

**[🇬🇧 English](INSTALL.en.md) · [🇫🇷 Français](INSTALL.md)**

This guide covers the Raspberry Pi weather station with a DHT11/DHT22 and optional BMP280. The dashboard displays forecasts, charts, sun information and air quality. See the [complete tutorial](README.md) for photos and details.

## Hardware

| Component | Purpose | Approximate cost in the original build guide |
|---|---|---|
| Raspberry Pi 2/3/4/5/Zero | Server | €35–80 |
| DHT22 | Temperature and humidity | €5–10 |
| Optional BMP280 | I²C barometer | €5–10 |
| microSD card | Storage (8 GB minimum) | €5–10 |
| USB-C or micro-USB power supply | Depends on Pi model | €10–15 |

## Wiring

### DHT22 module

| Sensor marking | Raspberry Pi physical pin |
|---|---|
| VCC | Pin 1 (3.3 V) |
| DATA | Pin 7 (GPIO 4) |
| GND | Pin 6 (ground) |

> Add a 4.7 kΩ pull-up resistor between DATA and VCC if the module does not have one. Use the module’s printed labels to identify its pins.

### Optional BMP280

| Sensor marking | Raspberry Pi physical pin |
|---|---|
| VCC | Pin 1 (3.3 V) |
| GND | Pin 6 (ground) |
| SCL | Pin 5 (GPIO 3 / SCL) |
| SDA | Pin 3 (GPIO 2 / SDA) |

## Quick installation

```bash
git clone https://github.com/jpparein/raspberry-pi-station-meteo.git station-meteo
cd station-meteo
bash install.sh
```

The interactive installer detects sensors or offers manual selection, installs dependencies such as Apache and Python, configures systemd and starts the station.

## Manual sensor selection

If automatic detection fails, run `bash install.sh` again from the checkout. Select DHT11 or DHT22 and enter the GPIO number in BCM numbering. The installer writes `config/sensor.conf` in the installation directory. Example:

```
SENSOR_TYPE=DHT22
GPIO_PIN=4
HAS_BAROMETER=true
BARO_I2C_ADDR=0x76
BARO_I2C_BUS=1
INSTALL_DIR=/home/rpi/meteo-v2
```

## Enable I²C for the BMP280

Use the configuration menu or enable it manually:

```bash
# Option 1: configuration menu
sudo raspi-config
# Interface Options → I2C → Enable
sudo reboot

# Option 2: edit the boot configuration
echo "dtparam=i2c_arm=on" | sudo tee -a /boot/firmware/config.txt
sudo reboot
```

Check the bus and look for the BMP280 at `0x76` or `0x77`:

```bash
ls /dev/i2c-*
i2cdetect -y 1
```

## Use the station

Open `http://<PI-IP-ADDRESS>/meteo-v2` in a browser. To check the service or run sensor diagnostics:

```bash
sudo systemctl status meteo-v2
sudo journalctl -u meteo-v2 -f
sudo systemctl restart meteo-v2
python3 scripts/live_read.py
python3 scripts/bmp280_read.py
```

## Uninstall

Run from the repository checkout:

```bash
bash uninstall.sh
```

## Troubleshooting

- **Sensor does not respond:** Check VCC, GND, DATA, the configured GPIO and the pull-up resistor. Test with `python3 scripts/live_read.py`.
- **Barometer does not respond:** Check that I²C is enabled with `ls /dev/i2c-*`, run `i2cdetect -y 1` and check SDA/SCL.
- **Service fails to start:** Run `sudo journalctl -u meteo-v2 -n 50` and `sudo systemctl status meteo-v2`.
- **Apache fails:** Run `sudo systemctl status apache2` and `sudo apache2ctl configtest`.

## License and credits

The source code is under the [MIT license](LICENSE). Forecast data comes from [Open-Meteo](https://open-meteo.com/) without an API key. Weather icons are custom SVGs.

**Jean-Philippe Parein**
