# Raspberry Pi weather station with DHT22, BMP280 and Open-Meteo

**[🇬🇧 English](README.md) · [🇫🇷 Français](README.fr.md)**

![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi-2/3/4/5/C51A4A?logo=raspberrypi&logoColor=white)
![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-Apache-777BB4?logo=php&logoColor=white)
![SQLite](https://img.shields.io/badge/Database-SQLite-003B57?logo=sqlite&logoColor=white)
![Sensor](https://img.shields.io/badge/Sensor-DHT11/DHT22-43A047)
![Barometer](https://img.shields.io/badge/BMP280-optional-blue)
![Status](https://img.shields.io/badge/Status-Working-brightgreen)

I started with a **Raspberry Pi 2B**, an old **USB Wi-Fi adapter**, an **iPad Air on iOS 12.5.7**, an RJ11 telephone cable and a few parts lying around in drawers.

I turned them into a local weather station that measures temperature, humidity and pressure, keeps a history and displays forecasts, air quality, pollen and sun information. An old iPad or Android tablet becomes a permanent display.

The Pi has Ethernet, but I had already configured Wi-Fi and reserved its address in the router. My old TP-Link USB adapter was limited to 802.11n, which is plenty for collecting readings and serving a local web page.

It is a home project built mainly from things I already had, with a surprisingly complete dashboard.

![Raspberry Pi weather dashboard on a tablet](docs/images/interface%20v2.png)

**[Quick installation guide](INSTALL.en.md)** · **[Full setup tutorial](#part-1--wiring-and-hardware)**

## What's new in v2

- **BMP280 barometer** with live pressure, rising/falling/stable trends, 24-hour history and extremes, and pressure-based weather outlook (storms, rain or clearing).
- **Air-quality indicator** on the home page with European AQI and a color-coded level.
- **Rain details** distinguish measurable rain (over 0 mm) from a chance of rain (30% or higher without precipitation).
- **White SVG arrows** on the barometer, visible day and night.
- **Barometer page** with a 24-hour canvas chart, pressure deltas over 1, 3 and 24 hours, position within the min/max range and a color-coded outlook.
- **Auto-hide navigation** after 30 seconds idle, with a one-second fade.
- **Power-saving mode by default** disables animations at startup for older tablets.
- **Moon icons at night** in the hourly bar and forecasts.
- **PWA manifest** and SVG icon for home-screen installation.

## Demo

![Animated demo of the weather dashboard](docs/images/DemoV2.gif)

## Features

### Readings and data

- Local **temperature** and **humidity** from a DHT11 or DHT22.
- Optional **BMP280 barometer** for atmospheric pressure.
- Automatic sampling around every five minutes and storage in SQLite.
- **Instant readings** via **Mesurer** (Measure), without saving them.
- **Dew point**, humidity categories (dry, moderate, humid and very humid) and **Raspberry Pi CPU temperature**.

### Dashboard pages

- **Home:** temperature, humidity, dew point, barometer, air quality, hourly forecast and rain.
- **Statistics:** 24-hour minimum, mean and maximum, plus charts for 24 hours, seven days and 30 days.
- **Forecast:** seven days of hourly Open-Meteo forecasts.
- **Barometer:** pressure, trend, 24-hour chart and pressure-based outlook.
- **Air and pollen:** air quality and pollen indices.
- **Sun:** sunrise, sunset, daylight duration and sun position.

### Display modes

- Weather animations for sun, clouds, rain, snow and thunderstorms.
- Automatic night mode based on local sunrise and sunset, with a manual toggle.
- Power-saving mode disables browser animations and particles on older tablets.
- Background changes with temperature (hot, mild, cool or cold).

### Other features

- Search by place name during setup and reset the location when needed.
- Install to the home screen with the PWA manifest.
- Touch interface compatible with Safari on iOS 12.5.7.
- No online account or API key needed.

> The Pi stores your measurements and history locally. Open-Meteo forecasts, air-quality data and sunrise and sunset times require internet access.

## Compatible hardware

| Raspberry Pi | Compatibility |
|---|---|
| Raspberry Pi 2 Model B | Yes |
| Raspberry Pi 3 / 3B+ | Yes |
| Raspberry Pi 4 Model B | Yes |
| Raspberry Pi 5 | Yes |
| Raspberry Pi Zero / Zero 2 | Yes |
| Raspberry Pi 1 | Unsupported |

| Component | Purpose |
|---|---|
| DHT11 or DHT22 module | Temperature and humidity |
| BMP280 (optional) | I²C barometer |
| microSD card (8 GB minimum) | Operating system and SQLite database |
| USB-C or micro-USB supply | Power for the Raspberry Pi, depending on model |

## Where to buy parts

| Component | Amazon France search | French retailers |
|---|---|---|
| DHT22 / AM2302 three-pin module | [Amazon](https://www.amazon.fr/s?k=DHT22+AM2302+module+3+broches) | [Gotronic](https://www.gotronic.fr) |
| BMP280 module I2C | [Amazon](https://www.amazon.fr/s?k=BMP280+module+I2C) | [Gotronic](https://www.gotronic.fr) |
| Raspberry Pi 2B/3B/4/Zero 2 W | [Amazon](https://www.amazon.fr/s?k=Raspberry+Pi) | [Kubii](https://www.kubii.fr), [Gotronic](https://www.gotronic.fr) |
| 32 GB microSD card | [Amazon](https://www.amazon.fr/s?k=carte+microSD+32+Go+classe+10) | — |
| Four-wire RJ11 telephone cable | [Amazon](https://www.amazon.fr/s?k=cable+RJ11+4+fils) | — |
| Dupont leads and heat-shrink tubing | [Amazon](https://www.amazon.fr/s?k=fils+Dupont+gaine+thermoretractable) | [Gotronic](https://www.gotronic.fr) |
| USB Wi-Fi adapter (optional) | [Amazon](https://www.amazon.fr/s?k=clé+wifi+usb) | — |

> The Amazon links are searches. The Gotronic and Kubii links open the retailers’ home pages. Choose a well-rated seller or an official Raspberry Pi reseller.

## How it works

```mermaid
flowchart TD
    A["DHT11/DHT22 sensor"] --> B["collect.py"]
    F["BMP280 sensor (optional)"] --> B
    B --> C["SQLite database"]
    C --> D["PHP API"]
    E["Open-Meteo"] --> D
    D --> G["Web dashboard"]
    G --> H["PC, phone or older tablet"]
```

The `meteo-v2.service` systemd service keeps `collect.py` running. The script reads the GPIO sensor and writes a measurement to SQLite roughly every five minutes. Apache and PHP serve the data as JSON to the web interface.

With a BMP280 connected, pressure is stored alongside temperature and humidity. The `pressure` API reports trends by comparing the current pressure to the average about three hours earlier and produces an outlook based on the change.

The **Mesurer** button uses `live_read.py` to update the display immediately. Statistics still use only automatic readings because instant readings are never stored.

## Repository layout

```text
.
├── README.md
├── LICENSE
├── .gitignore
├── install.sh
├── uninstall.sh
├── requirements.txt
├── web/
│   ├── index.html          ← home page
│   ├── charts.html         ← statistics
│   ├── previsions.html     ← seven-day forecast
│   ├── barometre.html      ← barometer page
│   ├── air-pollens.html    ← air quality and pollen
│   ├── soleil.html         ← sunrise and sunset
│   ├── api.php             ← JSON API
│   ├── app.js              ← JavaScript
│   ├── manifest.json       ← PWA manifest
│   ├── icon.svg            ← PWA icon
│   └── .htaccess           ← disables caching
├── scripts/
│   ├── collect.py          ← DHT22 collector
│   ├── live_read.py        ← instant reading
│   └── bmp280_read.py      ← BMP280 reading over I²C
├── service/
│   └── meteo.service       ← systemd service template
├── database/
│   └── schema.sql          ← SQLite schema
├── config/
│   └── location.example.json
└── docs/
    └── images/
```

---

# Part 1 — Wiring and hardware

## Step 1 — Connect the DHT22 or DHT11

| Sensor | Raspberry Pi | Physical pin | Purpose |
|---|---|---|---|
| `+` / VCC | 3.3 V | 1 | Power |
| `OUT` / DATA | GPIO 4 | 7 | Data |
| `−` / GND | GND | 6 | Ground |

![DHT22 sensor pinout](docs/images/capteur%20dht22.png)

> Add a 4.7 kΩ pull-up resistor between DATA and VCC if the module lacks one. My blue-PCB DHT22 module already has one. Check the printed labels because pin order varies between modules.

## Step 2 — Connect the optional BMP280

| BMP280 | Raspberry Pi | Physical pin | Purpose |
|---|---|---|---|
| VCC | 3.3 V | 1 | Power |
| GND | GND | 6 | Ground |
| SCL | GPIO 3 (SCL) | 5 | I²C clock |
| SDA | GPIO 2 (SDA) | 3 | I²C data |

![BMP280 barometric pressure sensor](docs/images/CapteurBarometrique.jpg)

> The installer can enable I²C for the BMP280. The BMP280 can stay indoors beside the Pi, since normal air exchange keeps indoor and outdoor pressure close. Ordinary Dupont leads work for this connection.

## Step 3 — Prepare the reused cable

I already had an unused RJ11 telephone cable about five meters long. It has four conductors and the DHT22 needs only power, data and ground, so the fourth wire stays unused.

![Preparing the reused sensor cable](docs/images/03-preparation-cable-capteur.jpg)

I soldered the joints and insulated each conductor with heat-shrink tubing. The soldering may never win a prize, but the joints hold, conduct and are insulated.

![Soldering the DHT22 wires](docs/images/04-soudure-fils-dht22.jpg)

![Finished DHT22 and cable assembly](docs/images/05-capteur-cable-termine.jpg)

The `+`, `OUT` and `−` labels make it easy to check the connections.

![Final DHT22 connections](docs/images/09-raccordement-final-dht22.jpg)

## Step 4 — Connect the Pi end

![Sensor cable connected to the Raspberry Pi](docs/images/06-branchement-raspberry-pi.jpg)

## Step 5 — Mount the sensor outdoors

Place the sensor in shade, sheltered from direct rain, with ventilation and away from walls, roofs or equipment that store heat.

Mine is under an eave, held by a hook and some tape. It stays out of direct sun and rain and still gets airflow.

![Outdoor sensor mounted under an eave](docs/images/11-installation-capteur-exterieur.png)

The Raspberry Pi stays indoors near the router, on a brick. Ethernet was available, but the USB Wi-Fi adapter and DHCP reservation were already configured, and the old adapter handles the weather dashboard just fine.

![Finished installation with DHT22 and BMP280](docs/images/MontageFinal.jpg)

---

# Part 2 — Software installation

## Step 1 — Clone the repository and run the installer

```bash
sudo apt update
sudo apt install -y git
cd ~
git clone -b main https://github.com/jpparein/raspberry-pi-station-meteo.git station-meteo
cd station-meteo
bash install.sh
```

![Interactive weather station installer](docs/images/installeur.png)

## Step 2 — What the installer does

The installer is **interactive**. It shows what it will do, asks for confirmation and lets you cancel.

### 1/7 — Hardware detection

- Checks that it is running on a supported Raspberry Pi.
- Scans I²C for a BMP280 at `0x76` or `0x77`.
- Looks for an existing DHT configuration, defaulting to GPIO 4.
- Offers manual DHT11/DHT22 and GPIO selection if detection fails.
- Lets you confirm or change the settings, or repeat detection.

### 2/7 — Installation location

- Asks for an installation directory (default `~/meteo-v2`).
- Creates the required directories, including `scripts/`, `web/`, `data/`, `database/`, `config/` and `venv/`.

### 3/7 — System checks

- Confirms the device is a Raspberry Pi and checks its model.
- Checks for Python 3 and internet access. Offline access generates a warning.

### 4/7 — System packages

Installs missing packages with `apt`.

| Package | Purpose |
|---|---|
| `apache2` | Web server |
| `libapache2-mod-php` | PHP support in Apache |
| `php-sqlite3` | SQLite support in PHP |
| `python3-pip` | Python package installation |
| `python3-venv` | Isolated Python environment |
| `i2c-tools` | I²C sensor detection for BMP280 |
| `python3-smbus` | Python I²C support for BMP280 |

### 5/7 — I²C for the BMP280

- Offers to enable I²C if the barometer is needed and the bus is not active.
- Adds `dtparam=i2c_arm=on` to `/boot/firmware/config.txt` or `/boot/config.txt` where applicable.
- Reports when a reboot is needed.

### 6/7 — Python environment

- Creates a virtual environment and updates pip.
- Installs `adafruit-circuitpython-dht` for the DHT11/DHT22 and/or `smbus2` for the BMP280.

### 7/7 — Installation and configuration

- Generates `collect.py` for five-minute polling and `live_read.py` for instant readings.
- Copies the web files and BMP280 script.
- Updates the paths in `api.php`.
- Configures Apache with the `/meteo-v2` alias, disables caching and grants access to the web directory.
- Installs the `meteo-v2` systemd service with automatic startup and restart on failure.
- Checks sensor readings, service status and web access, then prints `http://<IP>/meteo-v2`.

The application installs under the chosen directory (default `~/meteo-v2`). The installer also configures the Apache alias, systemd service and optional I²C access. It leaves network settings and unrelated services alone.

## Reuse an older tablet or phone

1. Open the station’s URL in the device’s browser.
2. Open the share menu.
3. Choose **Add to Home Screen**.
4. Launch the new icon.

The interface uses `XMLHttpRequest`, `-webkit-` prefixes and syntax suitable for older browsers such as those on iOS 12 and older Android devices.

## Useful commands

```bash
# Service status
sudo systemctl status meteo-v2

# Follow logs
sudo journalctl -u meteo-v2 -f

# Restart the service
sudo systemctl restart meteo-v2

# Read the sensor immediately
python3 scripts/live_read.py

# Inspect the latest five database rows
sqlite3 data/meteo.db "SELECT * FROM mesures ORDER BY id DESC LIMIT 5;"

# Test the barometer
python3 scripts/bmp280_read.py
```

## Uninstall

From the repository checkout, run:

```bash
bash uninstall.sh
```

## Troubleshooting

### No readings appear

```bash
sudo systemctl status meteo-v2 --no-pager
sudo journalctl -u meteo-v2 -n 50 --no-pager
python3 scripts/live_read.py
```

Check the 3.3 V, ground and GPIO 4 wiring.

### The service fails to start

```bash
sudo journalctl -u meteo-v2 -n 50
```

### Apache does not work

```bash
sudo systemctl status apache2
sudo apache2ctl configtest
```

### Enable I²C for the BMP280

If the installer could not enable it, use Raspberry Pi’s configuration menu, or enable it manually.

```bash
# Option 1: configuration menu
sudo raspi-config
# Interface Options → I2C → Enable
sudo reboot

# Option 2: edit the boot configuration
echo "dtparam=i2c_arm=on" | sudo tee -a /boot/firmware/config.txt
sudo reboot
```

After reboot, check the I²C device and look for the BMP280 at `0x76` or `0x77`.

```bash
ls /dev/i2c-*
i2cdetect -y 1
```

### BMP280 is missing

Check that `ls /dev/i2c-*` lists the bus, then run `i2cdetect -y 1`. If neither `0x76` nor `0x77` appears, check SDA, SCL and the 3.3 V supply.

### BMP280 readings are implausible

If using your own driver, verify byte order. The repository’s `bmp280_read.py` already handles the BMP280 register formats. In particular, its calibration coefficients are little-endian.

### Forecasts are missing or wrong

Check internet access and the displayed location. Use the reset button to choose another town if needed.

### An older version of the page still appears

The app sends cache-prevention headers, but Safari may retain files. Close and reopen the app, then clear Safari website data if needed.

### Air quality is missing

The Open-Meteo air-quality indicator needs internet access and a configured location.

## API

| Action | Method | Description |
|---|---|---|
| `current` | GET | Most recent automatic measurement (temperature, humidity and timestamp) |
| `live` | GET | Instant DHT22 reading, without saving it |
| `forecast` | GET | Seven-day hourly Open-Meteo forecast |
| `stats_24h` | GET | 24-hour minimum, average and maximum |
| `chart_24h` | GET | 24-hour temperature and humidity data |
| `chart_7j` | GET | Seven-day chart data |
| `chart_30j` | GET | 30-day chart data |
| `sensor_status` | GET | Collector status and reading age |
| `cpu_temp` | GET | Raspberry Pi CPU temperature |
| `pressure` | GET | BMP280 pressure, trend and outlook |
| `air_quality` | GET | European AQI, PM2.5, PM10 and ozone |
| `location` | GET | Configured location |
| `location_search&q=...` | GET | Location search (geocoding) |
| `location_save` | POST | Save a location |
| `location_reset` | POST | Remove the configured location |

### `pressure` response

```json
{
  "ok": true,
  "hpa": 1017.4,
  "temp": 31.5,
  "trend": "up",
  "delta": 1.2,
  "delta1h": 0.8,
  "delta24h": -0.5,
  "note": "Amelioration probable",
  "forecast": "degage",
  "min24": 1015.2,
  "max24": 1018.1,
  "samples": 26,
  "history": [{"t": 1786875385, "h": 1017.57}]
}
```

- `trend`: `up` (rise of at least 1 hPa in three hours), `down` (fall of at least 1 hPa in three hours), `stable` or `na` (insufficient data).
- `forecast`: `orage` (storm), `pluie` (rain), `degage` (clear), `degradation` (deteriorating), or `stabilite` (stable).
- `history`: 24 hours of readings (timestamp and hPa) for the chart.

### `air_quality` response

```json
{
  "ok": true,
  "aqi": 24,
  "level": "Moyen",
  "cls": "aq-moy",
  "pm25": 4.2,
  "pm10": 7.5,
  "ozone": 61
}
```

### Examples

```bash
curl -s "http://localhost/meteo-v2/api.php?action=current"
curl -s "http://localhost/meteo-v2/api.php?action=pressure"
curl -s "http://localhost/meteo-v2/api.php?action=air_quality"
curl -s "http://localhost/meteo-v2/api.php?action=stats_24h"
```

## Credits

Built by **Jean-Philippe Parein** using salvaged parts, a few solder joints and a reasonable amount of “while I’m at it.”

- Forecasts and geocoding: [Open-Meteo](https://open-meteo.com/)
- Air quality: [Open-Meteo Air Quality API](https://open-meteo.com/en/docs/air-quality-api)
- Sensor driver: [Adafruit CircuitPython DHT](https://github.com/adafruit/Adafruit_CircuitPython_DHT)
- Platform: [Raspberry Pi](https://www.raspberrypi.com/)

## License

The source code is distributed under the MIT license. See [LICENSE](LICENSE).
