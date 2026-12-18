<p align="center">
  <img src="docs/assets/brand/banner.png" alt="TERRA FD-1: offline-first field navigation. FERRITE // TERRA" width="100%">
</p>

<p align="center">
  Offline-first field navigation ecosystem.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/C%23-111111?style=flat-square&logo=dotnet&logoColor=white" alt="C#">
  <img src="https://img.shields.io/badge/ASP.NET_Core-111111?style=flat-square&logo=dotnet&logoColor=white" alt="ASP.NET Core">
  <img src="https://img.shields.io/badge/EF_Core-111111?style=flat-square&logo=dotnet&logoColor=white" alt="Entity Framework Core">
  <img src="https://img.shields.io/badge/PostgreSQL_%2B_PostGIS-111111?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL + PostGIS">
  <img src="https://img.shields.io/badge/xUnit-111111?style=flat-square" alt="xUnit">
  <img src="https://img.shields.io/badge/React-111111?style=flat-square&logo=react&logoColor=white" alt="React">
  <img src="https://img.shields.io/badge/C%2B%2B-111111?style=flat-square&logo=cplusplus&logoColor=white" alt="C++">
  <img src="https://img.shields.io/badge/Qt_6_%2F_QML-111111?style=flat-square&logo=qt&logoColor=white" alt="Qt 6 / QML">
  <img src="https://img.shields.io/badge/CMake-111111?style=flat-square&logo=cmake&logoColor=white" alt="CMake">
  <img src="https://img.shields.io/badge/MapLibre-111111?style=flat-square&logo=maplibre&logoColor=white" alt="MapLibre">
  <img src="https://img.shields.io/badge/OpenStreetMap-111111?style=flat-square&logo=openstreetmap&logoColor=white" alt="OpenStreetMap">
  <img src="https://img.shields.io/badge/Raspberry_Pi_5-111111?style=flat-square&logo=raspberrypi&logoColor=white" alt="Raspberry Pi 5">
  <img src="https://img.shields.io/badge/Linux-111111?style=flat-square&logo=linux&logoColor=white" alt="Linux">
  <img src="https://img.shields.io/badge/License-GPL_v3-111111?style=flat-square&logo=gnu&logoColor=white" alt="License: GPL v3">
</p>

<p align="center">
  <a href="#the-prototype">Prototype</a> ·
  <a href="#system-overview">Architecture</a> ·
  <a href="#tech-stack">Tech stack</a> ·
  <a href="#hardware">Hardware</a> ·
  <a href="#embedded-software">Software</a> ·
  <a href="#web-application">Backend</a> ·
  <a href="#roadmap">Roadmap</a>
</p>

## About

**TERRA** is navigation software that runs on its own handheld device and syncs with a cloud backend. The device handles the map, position, waypoints, routes, notes and route planning by itself. It goes online for two things: downloading map data and syncing. The cloud holds your account, keeps the device and the website in sync, and hosts a public library of shared routes.

> [!NOTE]
> TERRA is in active development. The hardware is a working prototype, and the web application is still being designed.

## Why TERRA

Phone navigation assumes you have signal and a charged battery. In the field you often have neither.

| Problem with a phone | What TERRA does |
| --- | --- |
| GPS and the screen drain the battery fast, and you need the phone for calls. | The device has its own battery and UPS, so the phone stays charged for emergencies. |
| "Offline maps" usually means cached tiles, while search and routing still need a connection. | Every core function uses only data stored on the device. |
| Apps, updates and notifications get in the way. | It runs one program, starts the same way every time, and has its own GNSS receiver. |
| Small touch targets are hard to hit in cold, rain, gloves or sunlight. | The interface is monochrome and high contrast, with large touch targets. |
| Routing follows roads only. | Routes can cross paths, tracks and open ground, and go around buildings, fences, walls and rivers. |

It is meant for hikers, mountaineers, field workers such as surveyors, foresters, rangers and site crews, and anyone else who works or travels where coverage ends.

## The prototype

<p align="center">
  <img src="docs/assets/pictures/fd-1.png" alt="TERRA FD-1 prototype: Raspberry Pi 5 with a 5-inch touch screen, UPS board and GNSS receiver" width="80%">
</p>

<p align="center"><sub>FD-1 prototype, December 2026</sub></p>

The current FD-1 prototype. The parts are listed under [Hardware](#hardware).

<!-- > Placeholder: more photos and a short video of the device in the field will go here. -->

## System overview

<p align="center">
  <img src="docs/assets/diagrams/architecture.png" alt="TERRA system architecture: the FD-1 device with its embedded software and hardware, the cloud backend and web front end, and public data sources." width="100%">
</p>

TERRA has three components.

| Component | Role | Repository |
| --- | --- | --- |
| Embedded software | The device application: map, planning, routing, notes and the sync client | [`terra-embedded`](https://github.com/ncpast/terra-embedded), linked as [`embedded/`](https://github.com/ncpast/terra-embedded) |
| Web application | Cloud backend and web front end: accounts, sync and public route sharing | `terra-web` (planned), linked as `web/` |
| Hardware | The TERRA FD-1 handheld that runs the software | this repository |

### Tech stack

| Layer | Technologies |
| --- | --- |
| Backend | Modular monolith: ASP.NET Core REST API (C#), Entity Framework Core, PostgreSQL + PostGIS, xUnit |
| Auth and sync | OAuth 2.0 Device Authorization Grant (RFC 8628), automatic two-way sync |
| Web front end | React |
| Device app | C++, Qt 6 (QML / Qt Quick), Qt Test, CMake |
| Maps and routing | MapLibre Native Qt, MBTiles, OpenStreetMap, grid A* route planner |
| Platform | Raspberry Pi 5, Debian Linux, EGLFS, GNSS over UART (NMEA) |

### What syncs

Everything the user creates on the device syncs: waypoints, routes, workspace definitions and notes. Map data does not. Each device downloads it again from public sources, using the workspace definition.

Users can publish their routes to a public library, where other users can browse them and save them to their own account.

## Hardware

TERRA FD-1 is a prototype built from off-the-shelf parts. The project is mainly about the software, so the hardware stays simple and easy to swap.

| Part | Model | Role |
| --- | --- | --- |
| Computer | Raspberry Pi 5, 8 GB | Runs the OS, the interface and the route planner |
| Power | Geekworm X1200 UPS HAT, 2 × 18650 | Battery power without interruption; reports charge to the Pi |
| Positioning | NEO-M8N | Multi-constellation GNSS over UART (NMEA) |
| Display | 5" LCD touch screen, 1024 × 600 | The only input and output |
| Cooling | Geekworm H510 | Brass heatsink with a PWM fan, so clocks stay stable under load |

There is no enclosure and there are no physical buttons yet.

## Embedded software

The device application lives in [`terra-embedded`](https://github.com/ncpast/terra-embedded). It is written in C++ and Qt 6: QML describes the interface, and C++ holds the data and does the heavy computation. Qt runs on EGLFS and draws straight to the display, with no compositor or display server, so the device boots straight into TERRA without a desktop. MapLibre Native renders vector and raster maps on the GPU and reads offline MBTiles.

Routing is custom. The planner builds a cost grid from OpenStreetMap data, runs A* on it, refines the result from 5 m to 1 m cells and smooths the path. It runs on a worker thread, entirely on the device. The project builds with CMake, and the routing code has Qt Test tests.

The shell has a status bar and six tabs:

| Tab | Purpose |
| --- | --- |
| `[1] MAP` | Map with GPS position, compass, coordinates, scale, street/satellite/topo layers and hillshade |
| `[2] SYNC` | Account pairing and sync with the cloud |
| `[3] ANNOTATIONS` | Markdown notes that link to, and are tagged with, workspaces, waypoints and routes |
| `[4] PLAN` | Create and edit workspaces, waypoints and routes, and calculate routes |
| `[5] WEATHER` | Forecasts from public sources, plus avalanche danger level where a regional service publishes it |
| `[6] SYSTEM` | Device settings |

Workspaces drive the offline data pipeline. The user draws a box of 1 to 30 km per side on the map, and while the device is online it downloads the map tiles and OpenStreetMap data inside that box. After that, the map, the router and planning all work offline within it.

## Web application

The backend and web front end will get their own repository, `terra-web`. The plan is a modular monolith: one ASP.NET Core REST API, split internally into modules such as accounts, sync and the route library. It uses Entity Framework Core, PostgreSQL with PostGIS for spatial queries and xUnit for tests, with a React front end.

On the website a user will be able to:

- create an account and sign in
- see everything synced from their device: waypoints, routes, workspaces and notes
- browse and search routes other users have shared
- publish their own routes and save other users' routes to their account

Once paired, the device syncs with the account automatically. A route saved on the website shows up on the device at the next sync, so there is no manual "send to device" step.

Accounts are created on the website. A device is linked to an account with a pairing code, following the OAuth 2.0 Device Authorization Grant ([RFC 8628](https://datatracker.ietf.org/doc/html/rfc8628)). The device shows a short code, the user enters it on the website, and the device receives a token, so nobody has to type a password on a 5" touch screen.

FERRITE runs the cloud as a single central service.

## Repository layout

This umbrella repository holds the product documentation and links the component repositories as git submodules.

```
ferrite-terra/
├── README.md        system concept and stack (this file)
├── docs/            images and diagrams
├── hardware/        parts list and wiring (planned)
├── embedded/   →    submodule: ncpast/terra-embedded
└── web/        →    submodule: terra-web (planned)
```

To clone everything:

```sh
git clone --recursive https://github.com/ncpast/ferrite-terra.git
```

Each component has its own README with build and run instructions.

## Roadmap

### v1.0

Version 1.0 is the whole system working end to end: the complete device software on TERRA FD-1 and a deployed backend with its own web front end, with cloud sync, authentication with device pairing, and public route sharing.

### After v1.0

- Elevation profiles for routes
- Elevation in routing costs
- Track recording (the path actually walked)
- Teams and shared workspaces

The detailed roadmap is in GitHub issues.

## License

TERRA is free software, released under the [GNU General Public License v3.0](LICENSE).
