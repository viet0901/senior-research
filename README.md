# DA 401 Senior Research - Viet Nguyen

## Project Title

AI Exposure or Post-Pandemic Employment Adjustment? The Role of Pre-COVID Employment Trends

## Research Question

What question are you trying to answer?

- Working Project Question: After accounting for employment above its pre-COVID predicted trend, is greater industry exposure to generative AI associated with lower hiring among workers ages 22 to 24 after 2022?

This is an observational study, so the results are interpreted as associations rather than causal effects.

## Data Sources

Where is your data coming from?

- [U.S. Census Bureau Quarterly Workforce Indicators (QWI)](https://www.census.gov/data/developers/data-sets/qwi.html)
- [2015-2019 American Community Survey Public Use Microdata Sample (ACS PUMS)](https://www.census.gov/programs-surveys/acs/microdata/documentation/2019.html)
- [Census industry and occupation code lists and crosswalks](https://www.census.gov/topics/employment/industry-occupation/guidance/code-lists.html)
- [GPT-4 occupation-level AI exposure scores](https://github.com/openai/GPTs-are-GPTs/blob/main/data/occ_level.csv) from [Eloundou et al.](https://doi.org/10.1126/science.adj0998)

## Related Research

- [Tucker (2026), *You're (Not) Hired: Artificial Intelligence and Early Career Hiring in the Quarterly Workforce Indicators*](https://www2.census.gov/library/working-papers/2026/adrm/ces/CES-WP-26-27.pdf)
- [Brynjolfsson, Chandar, and Chen (2025, revised 2026), *Canaries in the Coal Mine? Six Facts about the Recent Employment Effects of Artificial Intelligence*](https://digitaleconomy.stanford.edu/publication/canaries-in-the-coal-mine-six-facts-about-the-recent-employment-effects-of-artificial-intelligence/)
- [Crane and Soto (2026), *AI and Coder Employment: Compiling the Evidence*](https://doi.org/10.17016/FEDS.2026.018)
- [Eloundou et al. (2024), *GPTs are GPTs: Labor Market Impact Potential of LLMs*](https://doi.org/10.1126/science.adj0998)

## Methods

Which methods or models will you use?

- Descriptive statistics and visualizations
- Log-linear pre-COVID employment trends for each state-industry group
- Fixed-effects Poisson pseudo-maximum-likelihood models with state-industry and quarter fixed effects
- Hiring-rate and hire-count models estimated with and without the employment-trend adjustment on the same sample
- Log average employment among workers ages 22 to 24 as the hiring-rate model offset
- Industry-clustered standard errors
- Quarter-specific AI-exposure interactions relative to 2022 Q3 and matched-quarter comparisons
- Linear and logged-outcome sensitivity analyses
- Poisson convergence, separation, dispersion, and calibration checks
- Small-cell, fixed-weight, exposure-coverage, trend-window, and clustering checks

## Current Status

- QWI and ACS PUMS data-preparation programs are complete
- The three-digit industry AI-exposure measure and final analysis panel are complete
- The final panel contains 148,053 observations, 3,719 state-industry groups, 81 industries, 49 jurisdictions, and 42 quarters
- The comparison period is 2015 Q1-2022 Q3, the post period is 2023 Q1-2025 Q3, and the transition quarter 2022 Q4 is excluded
- Outcome-distribution checks and fixed-effects Poisson GLMs are complete
- The primary rate model uses hire counts with log average employment as an offset; the count model uses the same outcome without the offset
- Hire-count, event-study, and industry-seasonality analyses are complete
- Small-cell, employment-trend-validation, exposure-coverage, clustering, and industry-influence checks are complete
- The same-quarter timing comparison and rate-count-employment decomposition are complete
- The 35-page research paper, including technical appendices, is complete and maintained outside the repository
- The [DA 401 research poster](writing/research_poster.pdf) summarizes the main findings
- The repository workflow, executed notebook results, figures, and documented findings align with the final paper

## Expected Timeline

What do you expect to produce every week?

- Weeks 1-2: Finalize the research design and prepare the QWI data pipeline
- Weeks 3-4: Construct the industry AI-exposure measure and final analysis panel
- Week 5: Complete descriptive analysis and preliminary fixed-effects models
- Week 6: Estimate hire-count and event-study models
- Week 7: Complete sensitivity checks and finalize figures and tables
- Week 8: Write, revise, and complete the final research paper

## Repository Structure

- `code/`: Data collection and preparation programs
- `notebooks/`: Final data preparation, analysis, and an optional age comparison
- `writing/`: Proposal, literature review, research design, and research poster
- `figures/`: Research plots and visualizations
- `data/raw/`: Unchanged source data
- `data/interim/`: Prepared inputs for the notebook
- `data/processed/`: Final analysis data
- `tests/`: Unit tests for the data-preparation programs

Research data files are stored locally and excluded from Git; `data/README.md` is tracked to document the folder structure. The researcher verifies the notebooks. Each completed repository change is validated and committed separately; pushes occur only at the researcher's direction.

## Project Workflow

The main workflow uses two data-preparation programs and two notebooks:

1. `code/qwi_pipeline.py` downloads and validates the Census QWI data.
2. `code/prepare_ai_exposure.py` constructs the three-digit industry AI-exposure measure.
3. `notebooks/01_data_preparation.ipynb` constructs, checks, and saves the final analysis panel.
4. `notebooks/02_research_analysis.ipynb` loads that panel and contains the descriptive analysis, figures, models, diagnostics, and sensitivity checks.

An optional `notebooks/03_age_group_comparison.ipynb` compares the main ages
22–24 results with ages 35–44 on matching state-industry quarters. It uses a
separate QWI extract and leaves the primary analysis panel unchanged.

Python files are used only for API requests and large-data preparation. The notebooks keep final data construction separate from the research analysis so that each decision and result can be reviewed clearly.

## Reproduce the Project

The project requires Python 3.11 or newer. The manuscript results and executed
notebooks use Python 3.11.15.

Create and activate the environment:

```bash
python --version
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Copy `.env.template` to `.env` and add a valid Census API key. The QWI program
downloads its own source data. Before running the exposure program after a
fresh clone, download the five ACS and AI source files listed in
[data/README.md](data/README.md).

Then run the preparation programs:

```bash
python code/qwi_pipeline.py
python code/prepare_ai_exposure.py
jupyter lab
```

See [code/README.md](code/README.md) for program details. Then run
`notebooks/01_data_preparation.ipynb` followed by
`notebooks/02_research_analysis.ipynb`. Large source data, generated data,
credentials, and local research context are not committed to Git.

To run the optional age comparison, use
`python code/qwi_pipeline.py --older-age-audit` and then run
`notebooks/03_age_group_comparison.ipynb`.

## Important Research Notes

- The analysis uses three-digit industries because the ACS, occupation-exposure, and QWI classifications cannot always be linked defensibly at a more detailed level.
- The AI-exposure measure represents potential task exposure, not actual AI adoption or worker replacement.
- Approximately 50.8% of eligible ACS worker weight can be linked jointly to a usable industry and occupation exposure score.
- Missing and Census-suppressed observations remain missing rather than being replaced with zero.
- The primary estimates are interpreted as associations, not causal effects.
- The hiring rate is a quarterly labor-flow rate: `HirAEnd` divided by average young-worker employment, `(Emp + EmpEnd) / 2`. It is not an individual hiring probability and can exceed 100%.
- The primary pooled Poisson estimate is -0.38% for the hiring rate (`p = 0.569`) and -1.19% for hire counts (`p = 0.450`) per 0.10 increase in AI exposure; neither relationship is statistically clear.
- Employment being 10 percentage points further above its predicted trend is associated with a 1.32% lower hiring rate (`p = 0.009`), while its hire-count association is statistically unclear (`p = 0.173`).
- Comparing the same Poisson sample with and without the all-age employment-above-trend adjustment changes the hiring-rate estimate from -0.76% to -0.38% and the hire-count estimate from -0.54% to -1.19%; all four estimates remain statistically unclear.
- Quarter-specific Poisson estimates show that the hiring-rate difference changes from -3.29% in 2023 Q3 to 0.19% in 2025 Q3, while the statistically significant hire-count difference remains near -5% in both quarters.
- Earlier quarter-specific coefficients are jointly nonzero, so the post-2022 patterns cannot be attributed specifically to ChatGPT.
- The earlier positive-count log-linear decomposition remains a sensitivity analysis rather than the primary model.
- The initial research-design PDF proposed four-digit industries and a linear primary employment trend. Data diagnostics led to the documented use of three-digit industries and a log-linear primary trend.

## Code Checks

```bash
pip install -r requirements-dev.txt
ruff check code tests
ruff format --check code tests
pytest -q
```

The tests use synthetic inputs and do not require local research data or a Census API key.
