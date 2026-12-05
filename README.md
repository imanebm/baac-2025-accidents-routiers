# Road Accidents in France 2025: a KDD study of the BAAC database

Final project for **Programming for Data Science** (ESILV, Hugo Alatrista-Salas).

**Team:** Samia ARHAB (team head), Imane BOUNA MOCTAR, Meriam BOUMEDIENE

## Dataset

**BAAC 2025**: *Bases de données annuelles des accidents corporels de la circulation routière* (ONISR, data.gouv.fr).
Every road accident in France in 2025 that injured at least one person, split across 4 linked files:

| File | Rows | One row = |
|---|---|---|
| `data/caract-2025.csv` | 55,093 | accident: date, time, GPS, département, light, weather, collision type |
| `data/lieux-2025.csv` | 71,116 | road segment: road category, speed limit, surface |
| `data/vehicules-2025.csv` | 93,865 | vehicle: category, obstacle hit, manoeuvre |
| `data/usagers-2025.csv` | 126,376 | road user: injury severity, age, sex |

It is a **multidimensional** dataset with three dimensions: temporal (date, hour), spatial (lat/long, département) and analytical (conditions, vehicles, injuries).

**External data** (counts toward the +1 bonus):
- `data/external/pop_dep.csv`: INSEE population estimates per département (mirror: 3liz/lizmap-web-client-demo)
- `data/external/departements.geojson`: simplified boundaries of the metropolitan départements (gregoiredavid/france-geojson)
- French public holidays (Python `holidays` package, loaded through Prophet)

## What the notebook does (KDD process)

| Step | Content |
|---|---|
| Selection | Load the 4 BAAC tables and the external data |
| Pre-processing | Convert the missing-value codes (`-1`, `N/A`) to NaN, cast types, profile every column (types, missing values, ranges), document each cleaning decision |
| Transformation | Build one analytical record per accident: worst injury, killed/hospitalised counts, vehicles involved, time features |
| **Q1: Grouping** | Indicators per département: lethality, deaths per 100k inhabitants; share of users killed per age band |
| **Q2: Frequent patterns** | FP-Growth + association rules `{circumstances} → Fatal` (support, confidence, lift), with redundant rules pruned |
| **Q3: Temporal** | Hour × weekday heatmaps, then a **Prophet** forecast (weekly seasonality + French holidays), evaluated on a Nov–Dec hold-out against naive baselines, with a Q1-2026 forecast |
| **Q4: Spatial** | **DBSCAN** with haversine distance (eps = 200 m, minPts = 10) to find accident hotspots (black spots), ranked by number of severe accidents |
| Dashboard | **Dash** app with 4 tabs and interactive controls, plus a static HTML export |

Every technique is a documented function (name, input, output). `main()` at the end of the notebook calls them all and launches the dashboard.

## Key results

- **Q1:** cities concentrate the accidents, while rural and overseas départements concentrate the deaths. About 1 person is killed per 100 accidents in Paris, compared with around 20 per 100 in Haute-Marne or Vienne.
- **Q2:** a heavy goods vehicle on a departmental road makes an accident **4.4×** more likely to be fatal. Night driving without street lighting, single-vehicle crashes and head-on collisions on 80 km/h roads multiply the risk by about 3.
- **Q3:** Friday 17:00 is the busiest hour of the year. Night accidents (0–6h) are twice as deadly. Prophet's MAE is 20.9 accidents/day, compared with 24.7 for the seasonal-naive baseline (about 16% better).
- **Q4:** 220 hotspots, mostly in Paris and its inner suburbs. 92% of accidents are isolated.

## How to run

```bash
pip install -r requirements.txt
jupyter notebook ARHAB_notebook.ipynb      # Run All
```
The last cell runs `main()`. It saves the result tables to `outputs/`, writes `outputs/ARHAB_dashboard.html` and starts the Dash app at **http://127.0.0.1:8050**.
To run the notebook without starting the app, set the environment variable `LAUNCH_DASHBOARD=0`.

The maps are drawn from the GeoJSON as SVG, so **the dashboard works without internet**. Only the optional "Street map" view in the hotspot tab needs internet to load map tiles.

## Repository structure

```
ARHAB_notebook.ipynb   main deliverable (executed, with outputs)
requirements.txt
data/                     BAAC 2025 csv files + external/
outputs/
  ARHAB_dashboard.html          static, self-contained dashboard (evidence it works)
  q1_*.csv … q4_*.csv     result tables
```
