# Premier League Monte Carlo Simulation

## Project Overview
A Monte Carlo simulation of the remaining 2018–19 Premier League season, estimating Manchester United's finishing-position probabilities as of January 2, 2019.

## Professional Context
From a sporting director's perspective, a distribution of potential finishing positions provides more useful information than a single projected league position. The analysis evaluates the likelihood of Champions League qualification and supports planning under uncertainty.

## Data
The analysis uses 200 completed matches and 180 remaining fixtures from the 2018–19 season, frozen on January 2, 2019. The original source is [footballcsv/england](https://github.com/footballcsv/england).

Required files: `epl_played.csv` and `epl_remaining.csv`. The played file contains dates, teams and final scores; the remaining file contains scheduled dates and teams. The original course extracts should only be redistributed if permission is confirmed. If the CSVs are not included, obtain an authorized extract or reconstruct the same frozen inputs from the source.

## Methodology
- Estimate attacking and defensive strengths using goals scored and conceded relative to the league average.
- Simulate remaining match scores using Poisson distributions, incorporating home-field advantage and a 10% adjustment for promoted clubs.
- Combine simulated scores with completed matches to generate final standings across 5,000 seasons.
- Test convergence at 10,000 simulations and sensitivity to home-field advantage, promoted-team adjustments and regression toward league-average team strength.

## Key Findings
Manchester United's most likely finish was sixth (69.0%), with a 3.08% probability of finishing in the top four. Increasing the simulation count to 10,000 produced a top-four probability of 2.78%, a difference of 0.30 percentage points. Regressing team strengths toward the league average had the largest effect among the tested assumptions, but sixth remained the most likely finish.

The model assumes that historical team performance is informative about future performance and does not explicitly incorporate injuries, transfers or managerial changes. The results are conditional estimates, not guaranteed outcomes.

## Reproducibility
1. Place the two CSVs in `Data/` or upload them to the same working directory as the notebook in Google Colab.
2. Install the dependencies: `numpy`, `pandas`, `matplotlib` and `ipython`.
3. Open `Code/Premier_League_Monte_Carlo.ipynb` in Jupyter or Google Colab, and run all cells in order from the project folder or `Code/`.
4. The notebook automatically detects the CSV headers and uses random seed 42. No manual removal of introductory metadata rows is required.
5. Verify that the top-four probability is 3.08% in the 5,000-simulation baseline. The notebook saves the finishing-position chart, probability table and sensitivity tables to `Outputs/`.

## AI Use
I used Gemini in Google Colab and ChatGPT to assist with coding, simulation and sensitivity checks, troubleshooting and proofreading. I checked the convergence and sensitivity results before interpreting the findings.
