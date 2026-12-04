# UCL geoBIM Building Condition Assessment (BCA) App

The published site is an interactive indoor–outdoor building condition assessment dashboard for the UCL East / One Pool Street pilot.

**Live app:** [https://bcaapp.github.io/](https://bcaapp.github.io/)

## What the app does

- Displays the site in a CesiumJS 3D view, with room selection, room-level information, and model metadata.
- Shows room condition scores and assessment details, charts, and sensor status.
- Connects to live sensor feeds over MQTT when the viewer chooses **Connect sensors**.
- Offers a schema crosswalk explorer for IFC and CityGML concepts in the app’s **Schema explorer** panel.
- Keeps assessment data in the browser by default; optional cloud history can be configured through the BCA Influx proxy.

The app remains usable for condition assessment if the 3D viewer cannot connect. Use its Cesium configuration prompt to provide an authorized ion token and asset ID when needed. The token is saved in browser storage, not in this repository.

## Run locally

Serve this folder over HTTP so that the app and its embedded schema explorer load from the same origin. From the repository root, for example:

```powershell
python -m http.server 8000
```

Then open `http://localhost:8000/`.

## Repository contents

- `index.html` — the published BCA dashboard.
- `schema-explorer.html` — the interactive schema crosswalk embedded by the dashboard.
- `.github/workflows/static.yml` — deploys the repository root to GitHub Pages when `main` is updated.

The dashboard loads CesiumJS, MQTT.js, and fonts from their public CDNs. Live sensor and optional cloud-sync features require their respective services to be reachable and configured.
