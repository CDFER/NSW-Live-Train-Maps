# NSW Live Train Maps (Sydney)

[![Hardware, Software and Documentation License: GPL-3.0-or-later](https://img.shields.io/badge/License-GPL3+-yellow.svg)](LICENSE)
[![Made with KiCad](https://img.shields.io/badge/Made%20with-KiCad-blue?logo=kicad)](https://kicad.org/)

**You can support my work by buying the Sydney Live Train Map through my store:** [**https://keastudios.co.nz/store/syd-ltm/**](https://keastudios.co.nz/store/syd-ltm/)

A modular, physical, real-time LED circuit board map of the Sydney Trains network, powered by an ESP32-C3 microcontroller. Train movements are displayed using 789 addressable RGB LEDs, with live data fetched over Wi-Fi every 30 seconds or played back offline from a built-in weekday timetable.

![Sydney Live Train Map overview on matte black stands](Images/SYD_Overview.avif)

## Features

- **Real-time Train Tracking:** Connects to Wi-Fi to display live Sydney train positions, refreshing every 30 seconds.
- **Core Network Coverage:** Covers the core Sydney Trains network extending out to Hornsby, Seven Hills, Campbelltown, and Mortdale on a 20 × 20 cm PCB.
- **789 Addressable RGB LEDs:** Compact 1.6 × 1.5 mm (`CT-1615URGBC/HW-P6`) RGB LEDs show live train locations and which track or line each train is on.
- **Modular Expansion:** Includes three 8-pin JST SH (1 mm) connectors for future Northern, Western, and Southern expansion boards.
- **Offline Timetable & Playback Modes:** Built-in weekday timetable storage lets the map run without an internet connection or server, with support for Live, Timetable, and Fast Forward modes.
- **No App Required:** Browser-based Wi-Fi configuration and firmware updates via a web page (using Web Serial-compatible browsers such as Chrome or Edge).
- **Controls & Adaptive Brightness:** Four onboard tactile buttons control power, mode switching, and manual brightness, paired with an `LTR-303ALS-01` ambient light sensor for automatic brightness adjustment.
- **Dual USB-C Ports:** USB-C ports on both the left and right sides make cable routing flexible, and the map can be powered by a standard USB wall supply or a portable USB battery bank.
- **Open Source:** Hardware, firmware, and documentation are released under GPL-3.0-or-later.

![Close-up of the Lidcombe and Granville junctions](Images/Lidcombe_Granville_Close_Up.avif)

## Repository Structure & Expansion Boards

This repository contains the core Sydney board (`SYD`) and is structured to hold future modular expansion boards:

| Folder | Description | Status |
| :--- | :--- | :--- |
| [`/SYD`](SYD) | Core Sydney Live Train Map PCB (Hornsby / Seven Hills / Campbelltown / Mortdale) | Available |
| `/CCN` | Northern expansion board | Planned |
| `/BMT` | Western expansion board | Planned |
| `/STH` | Southern expansion board | Planned |
| [`/Extras`](Extras) | 3D-printable stand file (`Stand.step`) | Available |
| [`/Images`](Images) | Product and close-up hardware photos | Available |

![Close-up of the Liverpool, Casula, and Glenfield lines](Images/Liverpool_Glenfield_Close_Up.avif)

## PCB Design

- **KiCad Version:** Designed in **KiCad V10.0** (current revision: `1.0.2`) using [my JLCPCB KiCad Library](https://github.com/CDFER/jlcpcb-kicad-library)
- **Key Components:** `ESP32-C3FH4` microcontroller, 789 × `CT-1615URGBC/HW-P6` addressable RGB LEDs, `LTR-303ALS-01` ambient light sensor, `AW9523B` I/O expander, dual USB-C connectors, and 3 × 8-pin JST SH expansion connectors
- **View Online:** [Interactive PCB Layout (KiCanvas)](https://kicanvas.org/?github=https%3A%2F%2Fgithub.com%2FCDFER%2FNSW-Live-Train-Maps%2Ftree%2Fmain%2FSYD)
- **Source Files:** [`/SYD`](SYD) directory (schematics, PCB layout, `BOM.csv`, and custom libraries)

![Close-up of the Redfern and City Circle area](Images/Redfern_City_Close_Up.avif)

## Software / Firmware

The ESP32-C3 firmware is maintained in a separate repository: [LED-Rails-Firmware](https://github.com/CDFER/LED-Rails-Firmware)

The backend service is available at: [LED-Rails-Backend](https://github.com/CDFER/LED-Rails-Backend)

## 3D-Printed Stands

3D-printable stand file for displaying the 20 × 20 cm board is available in the [`/Extras`](Extras) folder:

- [`Extras/Stand.step`](Extras/Stand.step) — CAD model

![Close-up of the Glenfield and Leppington junction](Images/Glenfield_Leppington_Close_Up.avif)

## Contributing

Contributions are welcome! Open an issue or submit a pull request for improvements, bug fixes, or feature suggestions.

## License

This project is released under the [GPL-3.0-or-later](LICENSE) license.

© 2026 Chris Dirks
