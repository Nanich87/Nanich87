## Hi, I'm Nanko 👋

.NET / Xamarin / MAUI (Android / iOS) developer, certified JavaScript developer and GIS consultant / land surveyor (full designer's license) from Sofia, Bulgaria.

Most of my projects sit where software meets surveying: GNSS and RTK positioning with low-cost receivers, mobile apps, tools for surveying and GIS data, and DIY electronics.

📱 Apps and downloads: [nanich87.github.io](https://nanich87.github.io/en/) ([на български](https://nanich87.github.io/))

📝 Blog: [gnnmobile.eu](https://gnnmobile.eu/) (in Bulgarian)

<p><img src="https://img.shields.io/badge/C%23-512bd4?logo=dotnet&logoColor=white" alt="C#" /> <img src="https://img.shields.io/badge/.NET%20MAUI-512bd4?logo=dotnet&logoColor=white" alt=".NET MAUI" /> <img src="https://img.shields.io/badge/JavaScript-f7df1e?logo=javascript&logoColor=black" alt="JavaScript" /> <img src="https://img.shields.io/badge/TypeScript-3178c6?logo=typescript&logoColor=white" alt="TypeScript" /> <img src="https://img.shields.io/badge/Kotlin-7f52ff?logo=kotlin&logoColor=white" alt="Kotlin" /> <img src="https://img.shields.io/badge/Python-3776ab?logo=python&logoColor=white" alt="Python" /> <img src="https://img.shields.io/badge/ESP32-e7352c?logo=espressif&logoColor=white" alt="ESP32" /> <img src="https://img.shields.io/badge/Raspberry%20Pi-a22846?logo=raspberrypi&logoColor=white" alt="Raspberry Pi" /></p>

### GNSS and RTK

| Project | Description |
|---|---|
| [rtk-lora](https://github.com/Nanich87/rtk-lora) | Centimetre-level RTK positioning with two cheap LilyGO T-Beam v1.1 boards: ESP32 firmware and an Android app |
| [RTCMLogger](https://github.com/Nanich87/RTCMLogger) | Android app that turns the phone's raw GNSS measurements into an RTCM 3 stream and file, with on-phone DGNSS/RTK using RTKLIB and NTRIP corrections (C#, .NET 9 for Android) |
| [raspberry-pi-zero-base-station](https://github.com/Nanich87/raspberry-pi-zero-base-station) | One-button GNSS base station: logs raw u-blox ZED-F9P data to the microSD card with RTKLIB, 3D-printable enclosure |
| [gnss-antenna-pcb](https://github.com/Nanich87/gnss-antenna-pcb) | Round PCB that fits a ZED-F9P, a Raspberry Pi Pico, HC-05 Bluetooth and a LiPo battery inside a GNSS antenna enclosure |
| [u-blox-neo-m8n](https://github.com/Nanich87/u-blox-neo-m8n) | How to enable raw GNSS data in u-blox NEO-M8N receivers (firmware 2.01) |
| [u-blox-neo-m8t](https://github.com/Nanich87/u-blox-neo-m8t) | u-blox NEO-M8T as an RTK base and rover with RTKLIB: settings, receiver commands and sample raw data |
| [raspberry-zero-gnss-logger](https://github.com/Nanich87/raspberry-zero-gnss-logger) | GNSS logger and RTK rover on a Raspberry Pi Zero, with a web control panel, RTKLIB and NTRIP corrections |
| [raspberry-pico-gnss-logger](https://github.com/Nanich87/raspberry-pico-gnss-logger) | Raw GNSS data logger with a Raspberry Pi Pico, a ZED-F9P and a microSD card, with photo marks from a drone camera (MicroPython) |
| [esp32-cam-gnss-logger](https://github.com/Nanich87/esp32-cam-gnss-logger) | Tiny raw GNSS data logger: an ESP32-CAM writes ZED-F9P data to its microSD card slot, no other parts needed (Arduino) |
| [ttgo-twatch-ublox-gps-bt](https://github.com/Nanich87/ttgo-twatch-ublox-gps-bt) | Custom firmware for TTGO T-Watch 2019 with a u-blox NEO-M8N GPS |

### Mobile apps

| Project | Description |
|---|---|
| [geomap-android](https://github.com/Nanich87/geomap-android) | Android app for surveyors and GIS specialists: RTK GNSS over Bluetooth (u-blox, Unicore), NTRIP, CCS2005, site calibration, stakeout, WMS/WFS and offline maps (.NET MAUI, Mapsui) |
| [dashcam-live](https://github.com/Nanich87/dashcam-live) | Live view and recording for UCarDVR USB dashcams on Android and Linux, without the vendor app; read-only, no network (Kotlin, Python) |
| [my-car](https://github.com/Nanich87/my-car) | Car costs, servicing and the expiry dates of the vignette, liability insurance and technical inspection (NativeScript) |
| [my-expenses](https://github.com/Nanich87/my-expenses) | Household utility bills: water, electricity, heating and hot water (NativeScript) |
| [sds011-bluetooth-app](https://github.com/Nanich87/sds011-bluetooth-app) | Air quality monitor: PM2.5, PM10, temperature and humidity over Bluetooth, with AQI (C#, .NET 10 for Android) |

### Surveying and GIS tools

| Project | Description |
|---|---|
| [SurfaceDesigner](https://github.com/Nanich87/SurfaceDesigner) | Creating and editing TIN surfaces and grading design (C#, .NET 9, WPF) |
| [ngis](https://github.com/Nanich87/ngis) | Small web GIS for survey and design data organised by project: GeoJSON layers on a map, access rights, Bulgarian coordinate systems (Python, SQLite, OpenLayers) |
| [Map-Grid-Crosses-Generator](https://github.com/Nanich87/Map-Grid-Crosses-Generator) | Autodesk AutoCAD add-in for creating grid crosses in a drawing |
| [BGS-2005-Map-Sheets-Generator](https://github.com/Nanich87/BGS-2005-Map-Sheets-Generator) | Map sheet generator for the Bulgarian BGS 2005 coordinate system |
| [land-surveying-observations-generator](https://github.com/Nanich87/land-surveying-observations-generator) | Land surveying observations generator in plain JavaScript |
| [csv-to-gpx-converter](https://github.com/Nanich87/csv-to-gpx-converter) | CSV to GPX converter in plain JavaScript |
| [javascript-kml-generator](https://github.com/Nanich87/javascript-kml-generator) | KML generator in plain JavaScript |

### DIY electronics

| Project | Description |
|---|---|
| [diy-sds011-air-quality-station](https://github.com/Nanich87/diy-sds011-air-quality-station) | Home air quality station: PM2.5, PM10, temperature and humidity sent over Bluetooth to the Android app above (Arduino, 3D-printable enclosure) |
| [ttgo-twatch-2021](https://github.com/Nanich87/ttgo-twatch-2021) | Firmware for the LilyGO T-Watch 2021: watch faces, step counter, stopwatch, timer, alarm and compass (ESP32, PlatformIO) |
| [pi-omx-player](https://github.com/Nanich87/pi-omx-player) | Web remote for playing videos on a TV through a Raspberry Pi and OMXPlayer, from a phone browser (Python, Flask) |
