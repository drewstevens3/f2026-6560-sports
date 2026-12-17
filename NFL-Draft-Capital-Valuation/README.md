# NFL Draft Capital Valuation

## Project Overview
An analysis of whether an NFL franchise should trade down, trade up or retain the 15th overall draft pick. Historical draft outcomes are used to estimate the expected career value of draft capital.

## Professional Context
The illustrative franchise has a two- to three-season championship window. The front office must balance immediate roster needs against the value of future draft selections, rather than evaluating trades solely by their current draft positions.

## Data
The dataset consists of 5,350 players drafted from 2000 through 2020. Career production is measured by Pro-Football-Reference's weighted career Approximate Value (wAV), sourced through the [nflverse draft picks release](https://github.com/nflverse/nflverse-data/releases/tag/draft_picks), frozen August 25, 2026.

Required file: `historical_draft_outcomes.csv`. The analysis replaces 514 missing wAV observations with zero and models picks 1–255. Replacing missing values is an assumption, and recent draft classes may have incomplete careers. Use an authorized copy of the frozen extract if it is not included; the upstream release may differ from the version used here.

## Methodology
Average wAV is calculated for each draft position. An exponential decay curve is fitted using nonlinear least squares to smooth pick-level estimates and capture diminishing marginal draft value. Future selections are discounted by 50% annually in the baseline scenario. Trade values are compared with holding the original pick, with break-even and sensitivity analyses varying the future-pick discount and projected pick position.

## Key Findings

| Alternative | Expected net wAV vs. hold |
| --- | ---: |
| Hold pick 15 | 0.0 |
| Trade down to pick 26 and receive a future second-round pick | +6.9 |
| Trade up to pick 9 and surrender additional draft capital | -22.4 |

Trading down provides the highest expected return under the baseline assumptions. At the projected future pick 55, the trade-down offer breaks even at a 76.28% discount. Trading up remains unfavorable across the modeled 0%–100% discount range. wAV is a proxy for career production, not precise roster value, and the results depend on future pick positions and valuation assumptions.

## Reproducibility
1. Place `historical_draft_outcomes.csv` in `Data/` or upload it to Google Colab.
2. Install `numpy`, `pandas`, `matplotlib`, `scipy` and `ipython`.
3. Open `Code/NFL_Draft_Capital_Valuation.ipynb` and run all cells from the project folder or `Code/`. CSV headers are automatically detected.
4. Verify the +6.9 and -22.4 wAV results and 76.28% break-even discount. The valuation curve, trade comparison and sensitivity figures and tables are saved to `Outputs/`.

## References
- Massey and Thaler (2013), [The Loser's Curse: Decision Making and Market Efficiency in the National Football League Draft](https://doi.org/10.1287/mnsc.1120.1657).
- Hobbs et al. (2026), [Now for Later: Trading Up in Time across NFL Drafts](https://doi.org/10.1080/00036846.2026.2632716).

## AI Use
I used AI assistance to develop and troubleshoot Python code, structure the valuation and sensitivity calculations, interpret results, proofread and organize the README. I verified the monotonicity and validity of pick values and the direction of the trade sensitivity results.
