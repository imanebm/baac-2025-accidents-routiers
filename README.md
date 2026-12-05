# Road Accidents in France 2022-2025: a KDD study of the BAAC database

Final project for **Programming for Data Science** (ESILV, Hugo Alatrista-Salas).

**Team:** Samia ARHAB (team leader), Imane BOUNA MOCTAR, Meriam BOUMEDIENE

**Repository:** https://github.com/imanebm/baac-2025-accidents-routiers

## Dataset

**BAAC 2022-2025**: *Bases de données annuelles des accidents corporels de la circulation routière* (ONISR, data.gouv.fr).
It covers every road accident in France that injured at least one person, over 4 years. Each year has 4 linked files:

| Table | Rows 2022-2025 | One row = |
|---|---|---|
| `caract-YYYY.csv` (`carcteristiques-2022.csv`) | 219,619 | accident: date, time, GPS, département, light, weather, collision type |
| `lieux-YYYY.csv` | 267,526 | road segment: road category, speed limit, surface |
| `vehicules-YYYY.csv` | 374,621 | vehicle: category, obstacle hit, manoeuvre |
| `usagers-YYYY.csv` | 504,014 | road user: injury severity, age, sex |

It is a **multidimensional** dataset with three dimensions: temporal (date, hour, 1,461 consecutive days), spatial (lat/long, département) and analytical (conditions, vehicles, injuries).

All 16 BAAC files are stored gzip-compressed (`.csv.gz`) to stay well under GitHub's upload limit. pandas reads them directly, so there is no need to unzip them. The file names are kept exactly as published. The 2022 accident file is named `carcteristiques-2022.csv` and uses the key `Accident_Id`; the loader handles both.

**External data** (counts toward the +1 bonus):
- `pop_dep.csv`: INSEE population estimates per département (mirror: 3liz/lizmap-web-client-demo)
- `departements.geojson`: simplified boundaries of the metropolitan départements (gregoiredavid/france-geojson)
- French public holidays (Python `holidays` package, loaded through Prophet)

## What the notebook does (KDD process)

| Step | Content |
|---|---|
| Selection | Load the 16 BAAC files and stack the 4 years, despite the format differences between years |
| Pre-processing | Convert missing-value codes to NaN, cast types, profile every column (types, missing values, ranges), run data-quality checks per year, document each cleaning decision |
| Transformation | Build one analytical record per accident: worst injury, killed/hospitalised counts, vehicles involved, time features |
| **Q1: Grouping** | Indicators per département (lethality, deaths per 100k inhabitants per year), change 2022 to 2025, share of users killed per age band |
| **Q2: Frequent patterns** | FP-Growth + association rules `{circumstances} to Fatal` (support, confidence, lift), then the lift of each rule measured year by year to test its stability |
| **Q3: Time series** | Daily series, monthly comparison by year, hour × weekday cycles, then a Prophet decomposition (trend, yearly and weekly seasonality, holidays). Prophet is trained on 2022-2024, **tested on every day of 2025** against 3 seasonal baselines, then used to forecast 2026 |
| **Q4: Spatial** | **DBSCAN** with haversine distance (eps = 150 m, minPts = 30) on the 4 years pooled to find black spots, and a check of whether each one persists every year |
| Dashboard | **Dash** app with 4 tabs and interactive controls, plus a static HTML export |

Every technique is a documented function (name, input, output). `main()` at the end of the notebook calls them all and launches the dashboard.

## Key results

- **Q1:** road safety has plateaued at about 55,000 accidents and 3,500 deaths per year. An accident is about 20 times deadlier in rural départements than in Paris, and mortality per inhabitant is highest overseas and in rural départements.
- **Q2:** driving at night without street lighting on departmental roads, trucks outside built-up areas, and head-on collisions on 80 km/h roads each multiply the risk of death by about 3. These rules hold every year from 2022 to 2025.
- **Q3:** the trend is flat and the seasonality is very regular: February is the lowest month, June the highest, August dips, and Friday has the most accidents. Prophet's error on 2025 is 10.5% (MAE 15.7 accidents/day), compared with 11.6% for the 3-year average, 13.2% for the yearly naive and 16.4% for the weekly naive. The same test on 2024 gives the same ranking (11.8% vs 12.4%). The 2026 forecast is about 54,700 accidents.
- **Q4:** DBSCAN finds 205 black spots, mostly in Paris and its inner suburbs, and 80% of them are present every year. Accidents inside them fell by 19% between 2022 and 2025. The choice of eps = 150 m is backed by a sensitivity table, and a second run on severe accidents only shows that rural danger is spread out rather than concentrated in spots.

## How to run

```bash
pip install -r requirements.txt
jupyter notebook ARHAB_notebook.ipynb      # Run All (about 3 minutes)
```
The last cell runs `main()`. It saves the result tables to `outputs/`, writes `outputs/ARHAB_dashboard.html` and starts the Dash app at **http://127.0.0.1:8050**.
To run the notebook without starting the app, set the environment variable `LAUNCH_DASHBOARD=0`.

The maps are drawn from the GeoJSON as SVG, so **the dashboard works without internet**. Only the optional "Street map" view in the hotspot tab needs internet to load map tiles.

## Repository structure

All files sit at the root of the repository:

```
ARHAB_notebook.ipynb      main deliverable (executed, with outputs)
README.md
requirements.txt
*-2022.csv.gz … *-2025.csv.gz   16 BAAC files (4 tables x 4 years, gzip-compressed)
pop_dep.csv               external: INSEE population per département
departements.geojson      external: département boundaries
```
Running the notebook creates an `outputs/` folder containing `ARHAB_dashboard.html` and the result tables.
The notebook also works if the data files are placed in a `data/` folder (with `data/external/`).
