# NFL Fourth-Down Decision Strategy

## Project Overview
A fourth-down decision analysis using historical NFL play-by-play data to determine whether teams should go for it, punt or attempt a field goal based on field position and yards to gain.

## Professional Context
An NFL coaching staff can use the decision chart as a framework for neutral game situations. The objective is to maximize expected points while identifying situations where small differences in expected value warrant coaching discretion.

## Data
The dataset contains 155,579 plays from the 2022–2025 NFL seasons, including 16,301 fourth-down plays and 16,287 eligible fourth-down decisions after filtering. The source is [nflverse/nflverse-data](https://github.com/nflverse/nflverse-data) play-by-play releases.

Required file: `Week8_fourth_down_pbp.csv`. The analysis uses the season, game and play identifiers, down, distance, field position, play type, EPA and field-goal or conversion outcomes. If the original course extract is not included, obtain an authorized copy or reconstruct matching inputs using the source; the public release is not necessarily identical to the supplied extract.

## Methodology
Fourth-down situations are grouped into nine field-position categories and six distance categories. Historical conversion probabilities are pooled by distance, and conditional EPA estimates are smoothed using 30 pseudo-observations to stabilize estimates in sparse situations. Expected points added (EPA) is compared across going for it, punting and kicking a field goal, with a maximum feasible field-goal distance of 65 yards. Break-even conversion probabilities and sensitivity to changes of ±2 percentage points are also evaluated.

## Key Findings
The decision chart contains 53 valid situations: 17 go-for-it recommendations, 12 punts, 18 field-goal attempts and six Coach's Call situations. The two-percentage-point decrease in conversion probability changes five modeled decisions, while an equivalent increase changes one. These results identify where conservative or aggressive decisions are most sensitive to uncertainty.

The chart uses pooled historical estimates and does not explicitly account for personnel, time remaining or score differential. Sparse samples and field-goal assumptions remain important limitations. EPA optimization is not equivalent to maximizing win probability.

## Reproducibility
1. Before running the notebook, extract `nfl_fourth_down_pbp.csv.zip` into the `Data/` folder and verify that the extracted file is named `nfl_fourth_down_pbp.csv`.
2. Place `nfl_fourth_down_pbp.csv` in `Data/` or upload it in Google Colab. The notebook also accepts the original download-suffix filenames.
3. Install `numpy`, `pandas`, `matplotlib` and `ipython`.
4. Open `Code/NFL_Fourth_Down_Optimization.ipynb` and run all cells in order from the project directory or `Code/`. The notebook detects the header automatically.
5. Verify the 53 valid chart situations and six Coach's Call recommendations. The notebook saves `fourth_down_coach_chart.png`, `fourth_down_decision_table.csv` and `conversion_sensitivity.csv` to `Outputs/`.

## AI Use
I used AI to assist with Python coding, expected-value calculations, troubleshooting, interpretation and visualization, as well as proofreading and organizing the README. The notebook includes numerical validity, decision consistency and historical sample coverage checks.
