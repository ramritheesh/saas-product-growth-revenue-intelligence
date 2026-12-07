# SaaS Product Growth & Revenue Intelligence

An end-to-end B2B SaaS product analytics, DuckDB SQL data-mart, experimentation, temporal churn-prediction, and revenue-risk Streamlit platform forked from [`supreetha9/saas-growth-analytics`](https://github.com/supreetha9/saas-growth-analytics) and extended with customer intelligence, revenue-risk modeling, six Streamlit dashboard pages, and expanded pipeline tests.

![Python](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white)
![DuckDB](https://img.shields.io/badge/DuckDB-SQL%20Marts-FFF000?logo=duckdb&logoColor=black)
![scikit-learn](https://img.shields.io/badge/scikit--learn-LogisticRegression-F7931E?logo=scikitlearn&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-6%20Pages-FF4B4B?logo=streamlit&logoColor=white)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

---

## Upstream Attribution & Fork Contributions

This repository is a **fork of [`supreetha9/saas-growth-analytics`](https://github.com/supreetha9/saas-growth-analytics)** by **Vijaya Supreetha Gurrala** (original project scaffold and [MIT License](LICENSE)).

### Upstream Foundation (`supreetha9/saas-growth-analytics`)
- Project configuration (`pyproject.toml`, `Makefile`, `.python-version`, `LICENSE`)
- Synthetic data generator (`python/src/generate_data.py`), sample CSVs (`data/sample/`), and KPI helpers (`python/src/metrics.py`)
- DuckDB staging views (`sql/staging/*.sql`), initial SQL runner (`run_sql_models.py`), and four core marts (`mart_funnel`, `mart_cohort_retention`, `mart_experiment_results`, `mart_product_growth_daily`)
- Initial `analysis.py` pipeline, 4-page Streamlit app + `data_loader.py`, Sphinx documentation (`docs/*.rst`), and initial Pytest modules

### Contributions Added in This Fork (Ram Ritheesh)
- **Added SQL Marts:** `sql/marts/mart_customer_intelligence.sql` and `sql/marts/mart_revenue_risk.sql`, integrated into `python/src/run_sql_models.py`
- **Expanded Analysis & ML Modeling (`python/src/analysis.py`):** Customer segmentation, temporal 180-day Logistic Regression churn prediction (`cutoff = 2025-07-01`), top-decile risk capture, and modeled MRR revenue-at-risk scoring
- **Expanded Streamlit Dashboard:** Added `streamlit_app/pages/05_revenue_risk.py` and `streamlit_app/pages/06_customer_intelligence.py`, and expanded `streamlit_app/pages/01`–`04`
- **Architecture & Tests:** Added `docs/architecture.md` and `docs/architecture.png`, and expanded `tests/test_data_quality.py` and `tests/test_sql_pipeline.py`
- **Fork `main` vs. Open Upstream PR History:**
  - **Fork `main` (`ramritheesh/saas-product-growth-revenue-intelligence`):** Commit `4c5df44` (the 17-file expansion above) was merged into `ramritheesh:main` via fork [PR #1](https://github.com/ramritheesh/saas-product-growth-revenue-intelligence/pull/1) at `91d5b2e`.
  - **Fork Branch `ram-saas-growth-intelligence`:** Holds one additional unmerged commit `0cfd569` (`Fix Poetry package mode for deployment`, adding `package-mode = false` in `pyproject.toml`), which is **not** in fork `main`.
  - **Upstream Repository (`supreetha9/saas-growth-analytics`):** Upstream [PR #1](https://github.com/supreetha9/saas-growth-analytics/pull/1) (`ramritheesh:ram-saas-growth-intelligence` → `supreetha9:main`, commits `4c5df44` + `0cfd569`, `18` changed files) remains **Open** and has **not** been merged upstream.

---

## Business Problem

A subscription B2B SaaS product needs unified analytics linking acquisition funnel drop-offs, weekly cohort retention, onboarding experimentation (`onboarding_v2`), customer behavioral segmentation, temporal churn prediction, and MRR-weighted retention prioritization.

---

## Architecture

![System Architecture](docs/architecture.png)

```mermaid
flowchart LR
    Gen["generate_data.py (SEED=42, 100K users)"] --> Raw["data/raw/*.parquet (local/gitignored)"]
    Raw --> Duck["run_sql_models.py (DuckDB Staging + 6 Marts)"]
    Duck --> Proc["data/processed/*.parquet (local/gitignored)"]
    Proc --> Py["analysis.py (Funnel, Cohorts, Z-Test, LogisticRegression)"]
    Proc --> UI["Streamlit App (6 Pages)"]
    Py --> UI
```

See [docs/architecture.md](docs/architecture.md) for the data flow summary.

---

## Analytics & ML Implementation (Verified in Source)

- **Synthetic Data Generation (`python/src/generate_data.py`):** Deterministic (`SEED = 42`) simulation of `100,000` users (`2024-01-01` to `2025-06-30`) across industries, company sizes, acquisition channels, plan types (`free`, `trial`, `pro`, `enterprise`), funnel events, subscriptions, and `onboarding_v2` experiments. Outputs are written to `data/raw/` (gitignored), with small CSV previews in `data/sample/`.
- **DuckDB SQL Staging & Marts (`sql/staging/`, `sql/marts/`, `python/src/run_sql_models.py`):** Runs `4` staging views and `6` analytical marts (`mart_funnel`, `mart_cohort_retention`, `mart_experiment_results`, `mart_product_growth_daily`, `mart_customer_intelligence`, `mart_revenue_risk`), exporting Parquet tables to `data/processed/`.
- **A/B Experimentation (`python/src/analysis.py`):** Evaluates `onboarding_v2` activation rates using `statsmodels.stats.proportion.proportions_ztest`.
- **Temporal Churn Prediction (`python/src/analysis.py`):**
  - Prediction cutoff: `2025-07-01`; behavior window: `2025-04-02` → `2025-07-01`; prediction horizon: `2025-07-01` → `2025-12-28` (`180` days).
  - Features (`5` pre-cutoff behavioral signals; MRR, cancel date, and segmentation fields explicitly excluded): `days_since_last_event`, `total_events`, `distinct_events`, `active_days`, `customer_tenure_days`.
  - Model: `StandardScaler` (fit strictly on training split) + `LogisticRegression(max_iter=1000, class_weight="balanced", random_state=42)` on a stratified `75% / 25%` split (`test_size=0.25`).
  - Risk Tiers & Revenue Exposure: Splits scored active paying customers into `Low` (`0–70%`), `Medium` (`70–90%`), and `High` (`90–100%`) quantiles, estimating `revenue_at_risk = mrr * churn_probability`.

### Author-Reported Seeded Pipeline Figures (`SEED = 42`)

*(Because `data/raw/` and `data/processed/` are gitignored until `make pipeline` is executed locally, these numbers reflect the author's previously recorded run of the deterministic synthetic pipeline rather than re-execution during this audit.)*

| Area | Author-Reported Result |
|---|---|
| Synthetic Population | `100,000` customers, `1,453,089` product events |
| Funnel Conversion (`Signup → Paid`) | `15.67%` overall (`15,674 / 100,000`); `52.88%` drop-off (`Project → Paid`) |
| Experiment (`onboarding_v2`) | `70.31%` treatment (`9,905`) vs. `67.27%` control (`10,095`); `+3.04` pp lift (`z = 4.6339`, `p = 0.000004`) |
| Temporal Churn Test Set (`LogisticRegression`) | `0.8902` ROC-AUC, `0.1747` PR-AUC, `11.45%` Precision, `91.07%` Recall, `0.2034` F1 (`13,167` eligible, `448` future churners / `3.40%` rate) |
| Top-Decile Risk Capture | `44.64%` of test churners (`50 / 112`) in top `10%` (`15.15%` churn rate) |
| Modeled Revenue Exposure | `$250,758.97` across `$1,055,651` current MRR (`13,167` active paying customers) |

> **Modeling Note:** Synthetic experiment outcomes and `revenue_at_risk = mrr × churn_probability` are expected-risk modeling estimates, not guaranteed real-world revenue losses.

---

## Technology Stack & Project Structure

- **Language & Analytics:** Python `3.13` (`>=3.13,<3.14`), NumPy, pandas, DuckDB, PyArrow, scikit-learn, `statsmodels` *(Note: `faker>=26.0` is listed in `pyproject.toml`, but `python/src/generate_data.py` uses NumPy/pandas/`uuid` and does not import `faker`)*
- **Dashboard & Tooling:** Streamlit, Plotly, Pytest, Ruff, Mypy, Sphinx (`docs/`), Make, `pyenv`

```text
saas-product-growth-revenue-intelligence/
├── LICENSE                         # MIT License (Copyright (c) 2026 Supreetha Gurrala)
├── Makefile                        # pyenv-aware bootstrap, pipeline, app, docs, test, lint targets
├── pyproject.toml                  # Hatchling build config + core/dev/streamlit/docs extras + Ruff/Pytest config
├── .python-version
├── data/
│   └── sample/                     # Sample CSV previews (raw/ and processed/ generated locally by pipeline)
├── docs/                           # architecture.md, architecture.png, and Sphinx .rst documentation
├── python/src/
│   ├── generate_data.py            # Deterministic SEED=42 synthetic data generator
│   ├── run_sql_models.py           # DuckDB staging + mart execution and Parquet export
│   ├── analysis.py                 # Funnel, cohort, A/B test, temporal churn & revenue exposure
│   └── metrics.py                  # Core KPI calculation helpers
├── sql/
│   ├── staging/                    # 4 DuckDB staging SQL views
│   └── marts/                      # 6 DuckDB mart SQL tables
├── streamlit_app/
│   ├── app.py                      # Entry point (intro text lists original 4 pages; sidebar exposes all 6)
│   ├── pages/                      # 01_executive_summary .. 06_customer_intelligence
│   └── utils/data_loader.py        # Cached Parquet loaders
└── tests/                          # 5 test modules (74 test functions)
```

---

## Setup, Pipeline Execution & Testing

### Option 1: Upstream `pyenv` + `Makefile` Workflow (Requires `pyenv` + `pyenv-virtualenv`)
```bash
git clone https://github.com/ramritheesh/saas-product-growth-revenue-intelligence.git
cd saas-product-growth-revenue-intelligence

pyenv install -s 3.13.3
pyenv virtualenv 3.13.3 saas_env
pyenv local saas_env

make all-env      # Installs core, dev, streamlit, and docs extras
make pipeline     # Generates data/raw/, builds DuckDB marts in data/processed/, runs analysis
make app          # Launches Streamlit on http://localhost:8501
```

### Option 2: Standard Python 3.13 Virtual Environment
```bash
python3.13 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install -e ".[dev,streamlit]"

python -m python.src.generate_data
python -m python.src.run_sql_models
python -m python.src.analysis
streamlit run streamlit_app/app.py --server.port 8501
```

### Testing, Linting & Documentation
`tests/` contains **74 test functions** across `test_analysis.py`, `test_data_quality.py`, `test_generate_data.py`, `test_metrics.py`, and `test_sql_pipeline.py`:
```bash
pytest            # Or: make test
ruff check .      # Or: make lint
make docs-build   # Builds Sphinx HTML docs into docs/_build/html
```
*(Note: GitHub Actions CI is not configured, and this test suite was not executed locally during documentation review due to missing offline `duckdb`/`pytest` packages; run locally after installing dependencies.)*

---

## Limitations & Known Issues

- **Gitignored Data Requirement:** `data/raw/` and `data/processed/` are not committed; `make pipeline` (or the three `python -m python.src.*` commands) must be run before launching Streamlit.
- **No Automated CI:** `.github/workflows/` is absent.
- **Minor Code/Docs Drift:** `streamlit_app/app.py` overview copy mentions the original 4 pages even though `streamlit_app/pages/` contains 6 pages; `pyproject.toml` lists unused `faker>=26.0`; `sql/marts/mart_customer_intelligence.sql` uses column name `distinct_event_types` while `python/src/analysis.py` computes `distinct_events`; `Makefile` enforces `pyenv` virtualenv `saas_env`.
- **Synthetic Data Only:** All product, funnel, experiment, churn, and revenue metrics are simulated.

---

## License & Attribution

Licensed under the [MIT License](LICENSE) (`Copyright (c) 2026 Supreetha Gurrala`). Extended by **Ram Ritheesh** ([github.com/ramritheesh](https://github.com/ramritheesh)).
