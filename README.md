# Chalkboard: Expected Goals Football Model

Build an xG model from event-level match data with shot geometry, pressure and body-part features, then calibrate it and validate against public xG benchmarks. Includes interactive shot-map visualizations.

> **Status: planning.** This repository currently holds the project documentation. There is no code and there are no results yet.

## What it does

Goals are rare, so shot quality says more about performance than the scoreline.

| | |
|---|---|
| **Input** | Shot context |
| **Output** | probability of scoring |
| **Category** | Sports Analytics |
| **Difficulty** | Advanced |

## Planned work

1. **Extract shots**
2. **Geometry**
3. **Model**
4. **Calibrate**
5. **Visualise**

The end product: an interactive shot-map app.

## Data

StatsBomb Open Data (attribution required by its terms) and a Kaggle European soccer database.

- <https://github.com/statsbomb/open-data>
- <https://www.kaggle.com/datasets/hugomathien/soccer>

Data is not stored in this repository. Download it into `data/` (git-ignored) and follow each source's licence and terms.

## Getting started

```bash
git clone <this-repository-url>
cd chalkboard-expected-goals-football-model
python -m venv .venv
source .venv/bin/activate    # Windows: .venv\Scripts\activate
```

Run instructions will be added as the code is written.

**Planned stack:** Python, statsbombpy, scikit-learn, mplsoccer, Streamlit

## Planned layout

```text
data/        raw and processed data (not committed)
notebooks/   exploration
src/         pipeline, training and evaluation code
tests/       unit tests
reports/     figures and written results
```

## Documentation

- [plan.md](plan.md): how the work will be done
- [info.md](info.md): full project description
