<div align="center">

# DXI Mini 4 Pro Mission Planner

**[简体中文](README.md) | [English](README.en.md)**

An unofficial browser-based tool for planning rectangular survey missions and exporting DJI WPML/KMZ files.

</div>

> [!WARNING]
> This is not an official DJI product and is not affiliated with, authorized by, or endorsed by DJI. Review every generated mission before flight and comply with local airspace, altitude, privacy, and data-collection rules.

## Features

- Draw a rectangular survey area or define it using a WGS84 northwest corner and side lengths.
- Convert GCJ-02 coordinates shown by Ovital Map to WGS84.
- Calculate forward and side photo spacing from flight height and overlap settings.
- Generate rotated, full-coverage scan lines with serpentine waypoint connections.
- Add the site's elevation relative to the takeoff point to the waypoint execution height.
- Use fixed-time photo intervals.
- Load frontend libraries from `vendor/`; coordinate-based planning and export remain available offline in “No basemap” mode.

## Quick Start

1. Download or clone the repository.
2. Open `indexV2.html`, preferably through a local static server.
3. Draw a rectangle on the map or enter a WGS84 northwest corner and side lengths.
4. If coordinates come from Ovital Map with GCJ-02 enabled, convert them with the built-in tool first.
5. Set above-ground flight height, site elevation relative to takeoff, overlap, photo interval, and heading.
6. Select “Calculate Mission” and review waypoints, execution height, speed, route length, and duration.
7. Select “Export KMZ”.

Using a local server avoids browser restrictions on local downloads:

```powershell
Set-Location -LiteralPath "C:\path\to\github-web-upload"
python -m http.server 8765 --bind 127.0.0.1
```
Then open `http://127.0.0.1:8765/`.

## Route and Coordinate Rules

- Exported WPML uses WGS84 coordinates.
- Amap tiles use GCJ-02, so WGS84 overlays may appear shifted. Use the satellite basemap to verify standard coordinates.
- Waypoint execution height = above-ground flight height + site elevation relative to takeoff.
- Safety warnings are advisory and do not replace an on-site risk assessment.

## Known Limitations

- Only rectangular flight areas are supported; arbitrary polygons are not supported.
- Amap and satellite map tiles require an internet connection; when completely offline, only ‘No Basemap’ can be used.
- Compatibility with DJI Fly, firmware and aircraft models cannot be guaranteed by static files alone; a low-risk test flight should be carried out before first use.
- Flight path calculations, speed limits and alerts are not a substitute for judgements regarding legality, safety or airworthiness.

## Privacy and Data

The web application runs locally in your browser and does not actively upload waypoints or mission files. Map tile requests will still access the selected map service. Do not submit real mission KMZ files, precise waypoints, flight logs or other sensitive location data to public repositories.

## Third-Party Components

Leaflet 1.9.4, Leaflet Draw 1.0.4, JSZip 3.10.1 and FileSaver.js 2.0.5 are included with the project in the `vendor/` directory. For copyright and licence information, see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).