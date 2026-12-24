# Plan: Chalkboard (Expected Goals Football Model)

## Objective

**Given:** Shot context.

**Produce:** probability of scoring.

## Success criteria

- The targets under Evaluation below are met, or the shortfall is explained.
- A working deliverable: an interactive shot-map app.
- Another person can reproduce the results from a clean clone.

## Phases

### Phase 0: Setup and data

- Create the environment and pin dependencies.
- Obtain the data from the sources in [info.md](info.md), read the licence terms and record versions.
- Note the known issues before modelling: StatsBomb Open Data (attribution required by its terms) and a Kaggle European soccer database.
- Fix the evaluation split and random seeds before training anything.

### Phase 1: Extract shots

Location, body part, pattern of play, pressure and goalkeeper position.

### Phase 2: Geometry

Distance and visible goal angle.

### Phase 3: Model

Logistic regression and gradient boosting.

### Phase 4: Calibrate

Reliability curves and comparison with StatsBomb xG.

### Phase 5: Visualise

Shot maps and player over-performance.

### Phase 6: Package and write up

- Build the deliverable: an interactive shot-map app.
- Add tests for data processing and evaluation code.
- Write up results, failure cases and limitations, and update the README with run instructions.

## Models to compare

Average conversion, distance-angle logistic regression, gradient boosting.

Start with the simplest option and keep each added piece of complexity only if it measurably helps.

## Evaluation

Log loss, Brier score and calibration, grouped by match.

## Risks and mitigations

| Risk | Mitigation |
|---|---|
| Player over-performance is mostly noise on small samples | Show intervals |
| Penalties distort the model | Handle separately |

## Tools

Python, statsbombpy, scikit-learn, mplsoccer, Streamlit

## Progress

- [ ] Phase 0: Setup and data
- [ ] Phase 1: Extract shots
- [ ] Phase 2: Geometry
- [ ] Phase 3: Model
- [ ] Phase 4: Calibrate
- [ ] Phase 5: Visualise
- [ ] Phase 6: Package and write up
