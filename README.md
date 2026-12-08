# French road injury accidents: KDD project

Programming for Data Science final project. We study 382,721 reported injury accidents from 2019–2025 using the official BAAC data.

**Leader:** Mary Mohanasundaram  
**Members:** Maram Lakhal, Cameron Prunet, Alexis Dinanga, Ahmet Bugday

## Deliverables

- [Executed notebook](Mohanasundaram_notebook.ipynb): data exploration, KDD decisions, functions, four indicators and results.
- [Dashboard](Mohanasundaram_dashboard.html): download and open locally in a browser. It works offline. GitHub's file preview does not execute the charts.
- [Presentation](Mohanasundaram_slides.pdf): seven slides for the five-minute presentation.
- `data/`: 21 original CSV tables compressed with gzip, source URLs and the official field dictionary.
- `results/`: column summaries, source hashes, cleaning audit and all indicator results.

## Run in VS Code

Tested with Python 3.14 on Windows. Open this repository folder in VS Code with the Python and Jupyter extensions.

```powershell
python -m venv .venv
.\.venv\Scripts\python -m pip install -r requirements.txt
```

Open `Mohanasundaram_notebook.ipynb`, select `.venv\Scripts\python.exe` as the kernel and choose **Run All**. Run from the repository root. The final cell calls `main()`, which runs every project function, displays the dashboard and regenerates the results, HTML and PDF slides. The included raw files allow offline execution. Missing raw files are downloaded using `data/sources.json`.

The notebook stores the executed outputs. If the editor blocks embedded JavaScript, trust the notebook after reviewing it or open the standalone dashboard. No web server is required.

## Data and methods

Source: [ONISR / Ministry of the Interior, BAAC annual data](https://www.data.gouv.fr/datasets/bases-de-donnees-annuelles-des-accidents-corporels-de-la-circulation-routiere-annees-de-2005-a-2025). Snapshot: 8 December 2026. Data are reused under the [Open Licence 2.0](https://www.etalab.gouv.fr/licence-ouverte-open-licence/). Exact file URLs are recorded in `data/sources.json`; SHA-256 hashes of the original uncompressed CSV bytes are in `results/source_inventory.csv`.

The characteristics, vehicles and users tables are linked by year and accident identifier. User outcomes are aggregated before the join to avoid multiplying accidents. The locations table is unnecessary for the selected queries because characteristics already contain GPS coordinates. The notebook documents all selection and cleaning decisions.

| Indicator | Calculation | Interpretation |
| --- | --- | --- |
| Fatal accidents by vehicle type | Distinct accidents per involved type with at least one `grav = 2` user | Involvement counts; categories can overlap |
| Apriori patterns | One transaction per eligible accident; support ≥ 0.5%, maximum four items, fatal consequence, lift > 1 | Exploratory fatality associations among injury accidents |
| Monthly forecast | Additive Holt-Winters, 12-month seasonality; train 2019–2024, test 2025, refit through 2025 | Monthly accident-count point forecasts for 2026 |
| Spatial hotspots | DBSCAN on 2025 metropolitan coordinates; haversine distance, 200 m radius, ten points minimum | Dense accident locations, not risk per traveller |

## Main results

- 22,021 accidents contain a recorded death. Passenger cars appear in 15,355 fatal accidents, the largest vehicle-type count.
- Apriori uses 382,289 accidents after excluding 432 with uncertain outcomes or missing selected conditions. It returns 22 rules. Outside built-up areas, unlit night and normal weather have 14.68% fatal confidence and 2.55 lift, compared with a 5.76% eligible-sample baseline.
- On the 2025 holdout, Holt-Winters MAE is 276.98 accidents and RMSE is 392.27. Seasonal-naive MAE is 165.92 and RMSE is 193.21. The seasonal-naive reference performs better; Holt-Winters is not claimed to improve on it.
- DBSCAN finds 197 clusters among 51,836 eligible metropolitan points. There are 48,031 noise points. It excludes 3,256 overseas/unknown-department records and one metropolitan record with implausible coordinates.

Reported accidents do not represent every road incident. Counts have no traffic-exposure denominator. Unknown severity, imperfect GPS, repeated locations and pandemic effects limit interpretation. Apriori associations do not prove causes. Forecasts have no uncertainty intervals.

## Verification and presentation

The complete notebook was executed successfully. Checks covered notebook validity, execution errors, accident totals, rule confidence/lift arithmetic and spatial count reconciliation. The dashboard rendered all four charts in headless Chrome with no JavaScript errors; chart zoom and a 390-pixel viewport were checked. The slides contain seven readable-text PDF pages.

The assignment requests code comments, but the supplied project instructions explicitly prohibit them. The notebook therefore documents function names, inputs, outputs and decisions in Markdown, with no code comments or docstrings. This does not meet the rubric's literal code-comment requirement.

For the demo, run all notebook cells, inspect the displayed results and open the dashboard. Each member should be able to explain accident-level joins, support/confidence/lift, chronological holdout evaluation and DBSCAN parameters. All members must attend the presentation. Upload the notebook, slides and dashboard to DVLC before the final lab; the live presentation and DVLC upload remain team actions.
