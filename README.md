# World Commuting OD Flows — Interactive Dashboard

🌍 **Live site:** https://hengkykurniawan.github.io/worldcommute/

An interactive map dashboard for exploring a global commuting origin–destination
(OD) flow dataset — **2,368 cities** across **163 countries / 6 continents**.

- **World overview** — every city as a bubble, sized & coloured by a chosen
  metric (total commuting flow, peak corridor, or region count). Filter by
  continent, country and dataset; search by name.
- **City drill-down** — click *Explore OD flows* on any city to load its region
  boundaries and the strongest origin→destination commuting arcs, with summary
  statistics. Deep-linkable via `#city=<id>`.

Built with plain HTML/CSS/JS + [Leaflet](https://leafletjs.com/) — no build
step, no framework. Basemap tiles © OpenStreetMap / CARTO.

## Repository layout

```
.
├── index.html        # dashboard shell
├── app.js            # Leaflet overview + city-detail logic
├── style.css
├── data/
│   ├── cities.json           # one summary record per city (overview map)
│   ├── meta.json             # aggregate counts for filters
│   └── cities/<idx>.json     # per-city: region centroids, outlines, top-K flows
└── tools/
    ├── build_data.py         # regenerates data/ from the raw dataset
    └── requirements.txt
```

## Data source & regeneration

The `data/` JSON is pre-generated from the raw shapefiles + `.npy` OD matrices of
the **Global Commuting OD Flow Dataset**
([tsinghua-fib-lab/WorldCommuting-OD](https://github.com/tsinghua-fib-lab/WorldCommuting-OD)).
Each city has region polygons (per-city UTM CRS) and an N×N OD matrix; the build
script reprojects to WGS84, computes centroids/outlines, and keeps the strongest
flows per city.

To regenerate against a local copy of the raw dataset:

```bash
pip install -r tools/requirements.txt
python tools/build_data.py   # run from the dataset root
```

## Local preview

```bash
python -m http.server 8000
# open http://localhost:8000
```

## Hosting

Served by GitHub Pages from the `main` branch root. Settings → Pages →
*Deploy from a branch* → `main` / `/ (root)`.
