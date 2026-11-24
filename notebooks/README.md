# Notebooks Folder

The notebooks contain the final data preparation and research analysis. Run
them in numerical order from inside the project repository using Python 3.11
or newer. The saved results were produced with Python 3.11.15.

## Notebook Order

### `01_data_preparation.ipynb`

This notebook reads the prepared QWI and industry AI-exposure files from
`data/interim/`. It validates the inputs, estimates the state-industry
log-linear employment trends from 2015 Q1-2019 Q4, compares actual and
predicted all-age employment in 2022 Q1-Q3, constructs the research variables,
and saves:

- `data/processed/final_analysis_panel.csv`
- `figures/employment_trend_comparison.png`

It also reviews two-digit sector matching coverage, checks whether changing
seasonal patterns improve a held-out 2019 forecast, and constructs a
change-based employment forecast for sensitivity analysis.

### `02_research_analysis.ipynb`

This notebook loads the saved final panel. It contains the descriptive
analysis; fixed-effects Poisson hiring-rate and hire-count models with and
without the employment-trend adjustment; quarter-specific models; diagnostics;
and robustness checks. The rate model uses the hire count with log average
ages 22-24 employment as an offset, while the count model uses the same outcome
without the offset.

The robustness section compares the main employment trend with the
change-based forecast on the observations where both are available.

The full panel has 148,053 observations. Poisson separation removes 245
observations from 26 groups that report zero hires in every observed quarter,
leaving 147,808 observations for the four primary same-sample models. This
notebook also creates Figures 2-5 and Figures B.1-B.3 listed in
`figures/README.md`.

### `03_age_group_comparison.ipynb` (exploratory)

This optional notebook compares the ages 22-24 results with ages 35-44 on
matching state-industry quarters. It uses the final panel from notebook 01 and
the separate `data/interim/qwi/qwi_older_ind3.csv` extract. It checks source
validity, sample retention, outcome distributions, and small employment cells
before fitting the adjusted Poisson rate and count models for each age. It then
tests the difference between their AI-exposure associations, repeats the rate
comparison with a minimum 25-worker denominator, and checks a simple pre-period
trend.
It does not change the primary panel or the paper's main outcome.

## Running the Notebooks

Install the project requirements and start JupyterLab from the project root:

```bash
source .venv/bin/activate
jupyter lab
```

Run every cell in `01_data_preparation.ipynb` before running
`02_research_analysis.ipynb`. Both notebooks locate the project root
automatically, but they must be opened from somewhere inside this repository.

For the optional age comparison, first run
`python code/qwi_pipeline.py --older-age-audit`, then open notebook 03.

The notebooks are saved with executed outputs so the displayed sample counts,
estimates, tables, and figures can be checked against the final paper. Do not
manually change the processed panel; revise the preparation steps and rerun the
notebooks instead.

Large API requests and source-data processing remain in `code/`. The notebooks
are reserved for transparent research decisions, final panel construction,
analysis, and interpretation.
