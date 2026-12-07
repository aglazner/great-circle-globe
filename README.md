# great-circle-globe

This app illustrates great-circle routes between two airports denoted by their three-letter airport identifier codes (e.g., LAX).

**Live app:** https://aglazner.github.io/great-circle-globe/

Enter an origin and a destination on a spinnable 3D globe. The shortest path between them (a great circle) is drawn on the surface, with a small plane travelling along it.

## Using it

- **Pick airports** by typing an IATA code (`HKG`), an ICAO code (`VHHH`), a city, or an airport name into the From and To boxes, then press Enter or choose a suggestion. The ⇄ button swaps them.
- **Rotate** the globe by dragging. **Zoom** with the scroll wheel or by pinching.
- **Spin** turns on auto-rotation. **Fit route** re-centers and zooms to the current route.
- **Share a route** with a link such as `https://aglazner.github.io/great-circle-globe/#HKG-ORD`.

For each route the info panel shows:

| Item | Notes |
|---|---|
| Distance | km, statute miles and nautical miles (spherical Earth, R = 6371 km) |
| Initial and final heading | True bearing at departure and at arrival |
| Midpoint | Latitude and longitude halfway along the route |
| Max latitude | Farthest latitude from the equator actually reached along the route (N or S) |
| Est. flight time | Rough figure: cruise at 850 km/h plus 30 minutes |

## Running locally

It is a single self-contained file with no build step and no external libraries. Download `index.html` and open it in a browser, or serve the folder:

```
python3 -m http.server 8000
```

## Hosting your own copy

Fork or copy the repo, then go to **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, and save.

## Data and credits

- Airports: about 5,600 airports that have IATA codes, derived from OurAirports data (public domain).
- Coastlines: Natural Earth 1:110m land (public domain), simplified and embedded in the page.

Distances use a spherical Earth, so they can differ from ellipsoidal (WGS84) figures by up to about 0.5%. Coastlines are low resolution, so small islands are missing or approximate.

## Version

Current version: **v1.2** (2026-12-06). The version also appears at the bottom right of the app.

### Changelog

- **v1.2**: Fixed "highest latitude", which reported the peak of the whole great circle instead of the peak along the route (e.g. LHR to CPT now shows 51.5°N). Renamed to "Max latitude".
- **v1.1**: Fixed land fill when zoomed in or when the route is near the center of the view; added version label.
- **v1.0**: First release.
