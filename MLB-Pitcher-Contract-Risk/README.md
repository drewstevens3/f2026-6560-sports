# MLB Starting Pitcher Availability and Contract Risk

## Project Overview
An assessment of next-season workload availability for a fictional 31-year-old MLB starting pitcher, using historical comparison cohorts matched by age, current workload and sustained workload.

## Professional Context
A baseball front office evaluating a contract extension needs to understand the historical availability of comparable pitchers. This analysis estimates realized workload availability rather than individual injury risk and provides evidence to inform contract decisions.

## Data
The historical comparison file contains 3,460 starter-seasons from 1990–2020, derived from the Pitching and People tables of the [Lahman baseball database](https://github.com/cdalzell/Lahman), accessed August 25, 2026. The analytical sample is restricted to 2000–2018, resulting in 2,297 pitcher-seasons across 618 unique pitchers. Excluding later reference seasons avoids the shortened 2020 season in next-season outcomes.

Required files: `pitcher_comparable_seasons.csv` and `subject_pitcher_history.csv`. The subject is an instructor-generated fictional composite, identified as `SUBJECT001`; the `fictional_composite` flag is preserved. The original extracts should only be redistributed if permission is confirmed. If absent, obtain authorized versions matching the analytical inputs.

## Methodology
Availability is defined as at least 141 innings pitched and 23 games started in the following season. Three nested cohorts match age (29–33), current workload (200–240 innings), and sustained workload (at least 200 innings in each of the previous two seasons). Sensitivity analysis varies current-season workload ranges, and a survivorship analysis assesses how the composition of the sample changes across ages.

## Key Findings

| Comparison cohort | Pitcher-seasons | Availability |
| --- | ---: | ---: |
| Age matched | 707 | 59.26% |
| Age and current workload | 201 | 79.10% |
| Age and sustained workload | 76 | 86.84% |

Workload-matched cohorts have historical availability rates of 79.1%–86.8%, above the overall 57.95% baseline. These rates are conditional historical base rates, not individual injury probabilities or confidence intervals. Narrower cohort definitions reduce sample sizes; survivorship bias and repeated observations of individual pitchers limit interpretation. Next-season workload also cannot establish long-term contract risk by itself.

## Reproducibility
1. Place both CSV files in `Data/` or upload them in Google Colab.
2. Install `numpy`, `pandas`, `matplotlib` and `ipython`.
3. Open `Code/MLB_Pitcher_Contract_Risk.ipynb` and run all cells from the project folder or `Code/`. Headers are automatically detected.
4. Verify the cohort counts and availability rates above and review the validation checks. Cohort, sensitivity and survivorship results are exported to `Outputs/`.

## AI Use
I used ChatGPT and Colab Gemini for Python coding and debugging, interpreting results, proofreading and organizing the README. AI-assisted review helped identify shortened-season outcomes. I verified the results using missing-value, duplicate, availability-classification and cohort-membership checks.
