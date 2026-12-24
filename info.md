# Expected Goals Football Model

**Project name:** Chalkboard
**Category:** Sports Analytics
**Difficulty:** Advanced

## Overview

Build an xG model from event-level match data with shot geometry, pressure and body-part features, then calibrate it and validate against public xG benchmarks. Includes interactive shot-map visualizations.

## Motivation

Goals are rare, so shot quality says more about performance than the scoreline.

## Problem definition

- **Input:** Shot context
- **Output:** probability of scoring

## Data

StatsBomb Open Data (attribution required by its terms) and a Kaggle European soccer database.

- <https://github.com/statsbomb/open-data>
- <https://www.kaggle.com/datasets/hugomathien/soccer>

## Approach

- **Extract shots:** Location, body part, pattern of play, pressure and goalkeeper position.
- **Geometry:** Distance and visible goal angle.
- **Model:** Logistic regression and gradient boosting.
- **Calibrate:** Reliability curves and comparison with StatsBomb xG.
- **Visualise:** Shot maps and player over-performance.

**Models compared:** Average conversion, distance-angle logistic regression, gradient boosting.

## How success is measured

Log loss, Brier score and calibration, grouped by match.

## Challenges

- Player over-performance is mostly noise on small samples.
- Penalties distort the model.

## Deliverable

An interactive shot-map app.

## Technology

Python, statsbombpy, scikit-learn, mplsoccer, Streamlit

## Possible extensions

- Expected threat for passes and carries.
