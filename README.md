# Coastline Map Lab

Small Leaflet-based map playground centered on:

- Latitude: `29.287410884011532`
- Longitude: `-94.84195721942535`

## Quick start (Windows-friendly)

If you downloaded this repo locally, **do not use** `/workspace/CodexSandbox` on Windows. That path exists only inside the Codex container.

Use your real local folder, for example:

```powershell
cd C:\Users\gavin\Downloads\CodexSandbox
```

Then start a static server with whichever Python command your machine supports:

```powershell
py -m http.server 8000
```

or

```powershell
python -m http.server 8000
```

or (Mac/Linux)

```bash
python3 -m http.server 8000
```

Open <http://localhost:8000> in your browser.

## No Python installed?

If Python is not installed yet, you can still do a quick check by opening `index.html` directly in your browser. For best reliability, install Python and use a local server as shown above.

## Included map options

- OpenStreetMap base layer
- Esri satellite imagery base layer
- OpenSeaMap seamark overlay
- Marker + 14 km watch radius around the provided location

## Good next features for coastal use

- NOAA tide/current station popups
- Weather radar tiles
- Wind/current vectors from marine forecast APIs
- Distance/bearing ruler tools for route checks
