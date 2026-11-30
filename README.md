# SpaceX Falcon 9 First-Stage Landing Prediction

> Predicting whether a Falcon 9 first stage will land successfully, using public SpaceX launch data, to estimate launch cost for a competing provider.

**[Live dashboard](#) · [Final presentation (PDF)](presentation/final_presentation.pdf)**

<!-- TODO: put a hero image here, e.g. a dashboard screenshot or the launch-site map -->
<!-- ![Dashboard](images/dashboard.png) -->

---

## The problem

SpaceX advertises Falcon 9 launches at around **$62M**, while other providers charge **$165M+**. Most of that gap comes from reusing the first stage. If we can predict whether the first stage will land, we can estimate the cost of a launch, which helps a competitor bidding against SpaceX.

**Question:** given a launch's parameters (payload mass, orbit, launch site, booster version, etc.), will the first stage land successfully?

## Results at a glance

<!-- TODO: fill in once module 8 is done -->

| Model | Test accuracy | Notes |
|---|---|---|
| Logistic Regression | – | |
| SVM | – | |
| Decision Tree | – | |
| KNN | – | |

**Best model:** _TBD_, at _xx%_ test accuracy.

**Key findings:**
- _e.g. Landing success rate rose sharply after 2013_
- _e.g. Orbits X and Y have the highest success rates_
- _e.g. Launch site KSC LC-39A has the highest success rate_
- _e.g. Heavier payloads are associated with..._

## Approach

| # | Stage | Notebook | What it does |
|---|---|---|---|
| 1 | Data collection (API) | [01_data_collection_api.ipynb](notebooks/01_data_collection_api.ipynb) | Pulls launch data from the SpaceX REST API, filtered to Falcon 9 |
| 2 | Data collection (scraping) | [02_web_scraping.ipynb](notebooks/02_web_scraping.ipynb) | Scrapes historical launch records from Wikipedia with BeautifulSoup |
| 3 | Data wrangling | [03_data_wrangling.ipynb](notebooks/03_data_wrangling.ipynb) | Cleans the data, handles missing values, creates the binary landing label |
| 4 | EDA with SQL | [04_eda_sql.ipynb](notebooks/04_eda_sql.ipynb) | Queries payloads, sites, outcomes and boosters with SQL |
| 5 | EDA with visualisation | [05_eda_visualization.ipynb](notebooks/05_eda_visualization.ipynb) | Explores relationships between features and outcome; feature engineering |
| 6 | Geospatial analysis | [06_launch_sites_folium.ipynb](notebooks/06_launch_sites_folium.ipynb) | Maps launch sites, outcomes and proximity to coastlines/railways/cities |
| 7 | Interactive dashboard | [dashboard/app.py](dashboard/app.py) | Plotly Dash app: success by site, payload vs. outcome |
| 8 | Predictive modelling | [08_predictive_analysis.ipynb](notebooks/08_predictive_analysis.ipynb) | Trains and tunes 4 classifiers with GridSearchCV, compares accuracy |

> **Note:** GitHub doesn't render the interactive Folium/Plotly outputs. View them through [nbviewer](https://nbviewer.org/) or see the screenshots in [`images/`](images/).

## Beyond the course

<!-- This is the section that makes it yours. Delete what you don't do. -->
- _e.g. Added XGBoost / Random Forest and compared against the course models_
- _e.g. Used cross-validation instead of one small test split (the test set is only ~18 rows)_
- _e.g. Deployed the dashboard to Render_
- _e.g. Feature importance analysis_

## Limitations & next steps

- Small dataset (~90 Falcon 9 launches): accuracy on a tiny test set is noisy
- _TBD_

## Tech stack

Python · pandas · NumPy · requests · BeautifulSoup · SQLite · Matplotlib · Seaborn · Folium · Plotly Dash · scikit-learn

## Run it locally

```bash
git clone https://github.com/<your-username>/falcon9-landing-prediction.git
cd falcon9-landing-prediction
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt

# Notebooks: open the notebooks/ folder in VS Code or run `jupyter lab`
# Dashboard:
python dashboard/app.py          # then open http://127.0.0.1:8050
```

## Repo structure

```
├── data/
│   ├── raw/              # untouched API / scraped data
│   └── processed/        # cleaned datasets used for EDA & modelling
├── notebooks/            # numbered in pipeline order
├── dashboard/
│   └── app.py            # Plotly Dash app
├── images/               # screenshots for this README
├── presentation/         # final capstone slides (PDF)
├── requirements.txt
└── README.md
```

---

Built as the capstone of the [IBM Data Science Professional Certificate](https://www.coursera.org/professional-certificates/ibm-data-science), then extended. Made by **Mazen**: [LinkedIn](#) · [Portfolio](#)
