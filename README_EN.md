# NCWU SmartCity Wuhan

[简体中文](README.md) · **English** · [Deutsch](README_DE.md)

This is the public portfolio edition of a team WebGIS training prototype for Wuhan, not a live city monitoring service. The public dashboard uses **Vue 3, Vite, Leaflet and OpenStreetMap** for roads, bridges, event markers and example flight-route metrics from bundled GeoJSON. No Mapbox token is needed.

## Quick start

Use `npm run dev` for development, or follow the commands below to preview the production build. Open the local URL shown in the terminal. The dashboard does not require the mock API; fetching basemap tiles requires an internet connection.

```bash
npm ci --include=dev
npm run build
npm run preview
```

## Check that the sample data loaded

- Expect **44 event points, 4 bridge features and 48 example flight-route records**. Roads, bridges and events are toggleable map layers. Routes are counted, not drawn as 48 paths.
- Bridge popup text is illustrative. Some descriptions are duplicated and should not be cited as bridge facts.
- The outbound card shows **8920.1 $10k**, the sum of 48 destination values rounded to one decimal (8920.09 before rounding). No reporting period, financial source or real-world interpretation was verified. The toolbar year comes from the browser clock; the event file contains no event timestamps.
- If the card shows `0.0 $10k`, look for `Destinations failed to load` in **Data notice**. The road-limit notice does not confirm that destination data loaded. If needed, check the `fly_end` request and response in your browser’s Network panel. Check basemap tiles and local data separately.

## Architecture and stack

| Part | What the public build uses |
| --- | --- |
| UI and metrics | Vue 3 + Vite; [App.vue](src/App.vue) computes and renders the metrics |
| Map | Leaflet draws local GeoJSON; OpenStreetMap supplies online raster tiles |
| Data | The dashboard fetches [five GeoJSON files](GIS_DATA/) at runtime, without JSON Server |
| Optional mock API | [mock.js](mock.js) exposes sample resources through JSON Server / Mock.js; run `npm run mock` in another terminal when needed (port 8080) |
| Retained assets | Element Plus, AntV and Turf appear in the [dependencies](package.json); [3D assets](src/assets/models/) are retained. This does not imply they are active in the dashboard or that it has a 3D scene. |

```mermaid
flowchart LR
  Dashboard["Dashboard"] --> Data["Local GeoJSON"]
  Dashboard --> Map["Leaflet layers"]
  Map --> Tiles["Online OSM tiles"]
  Mock["Optional mock API"] -.-> Data
```

## Data and basemap notes

- The road file is about **12 MB uncompressed**. The browser fetches and reads the full file separately, then draws only the first **900** features. This is a display limit, not a representative sample; the counter can show the full total.
- Events are bundled examples with placeholder identifiers. Their original locations and data provenance have not been verified. Do not treat the examples as proven anonymized records or use them for planning, financial or operational decisions.
- Local secrets, database snapshots and the large buildings file are excluded; see [.gitignore](.gitignore) and the [environment example](.env.example). No repository-wide license file was found; public access does not automatically grant redistribution rights for all data and assets.
- The public edition credits OpenStreetMap. Tile availability is not guaranteed. Before hosting a public deployment, check the canonical tile URL, visible attribution and HTTP Referer against the [OSMF Tile Usage Policy](https://operations.osmfoundation.org/policies/tiles/). This guide does not certify the current implementation.

## Layout and contribution

- [GIS_DATA/](GIS_DATA/): sample files for the dashboard and mock API.
- [src/App.vue](src/App.vue), [src/main.js](src/main.js), [src/styles.css](src/styles.css): dashboard, entry point and styles.
- [mock.js](mock.js), [vite.config.js](vite.config.js): optional mock API and build configuration.
- The [public adaptation commit](https://github.com/roclee2692/NCWU-SmartCity-WuHan/commit/69e39e38668c9f6a8239b056bd0f4dff23079345) documents replacing the Mapbox entry point with Leaflet/OSM and connecting local data. The prototype came from a team training project; the commit does not establish individual roles in the original team.

A production version could tile or load the largest road data on demand, then add typed API contracts and a real event pipeline. This version is a local portfolio demonstration.
