# H-2A Adverse Effect Wage Rates (AEWR) by State, 2026–2027

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24858114.svg)](https://doi.org/10.5281/zenodo.24858114)

The H-2A Adverse Effect Wage Rates published by the U.S. Department of Labor for the 2026–2027 wage year, in clean, machine-readable CSV files: one row per state for field and livestock workers, and one row per state and occupation.

- **Coverage:** 50 states, the District of Columbia, Guam, Puerto Rico and the U.S. Virgin Islands (54 areas)
- **Files:** field and livestock workers (54 rows); all published occupations (972 rows, 18 SOC codes)
- **Unit:** US dollars per hour
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) for this compilation. The underlying rates are U.S. government data.
- **Publisher:** Visa Wage Data (https://visawagedata.com)
- **Also on:** [Zenodo](https://doi.org/10.5281/zenodo.24858114) · [Kaggle](https://www.kaggle.com/datasets/prevailingwagedata/h-2a-wage-rates-aewr-by-state-2026-2027) · [Hugging Face](https://huggingface.co/datasets/prevailingwagedata/h2a-aewr-by-state-and-occupation)

## Files

| File | Rows | Description |
|---|---|---|
| `h2a-aewr-field-livestock-2026-2027.csv` | 54 | AEWR for field and livestock workers (combined), by state |
| `h2a-aewr-by-occupation-2026-2027.csv` | 972 | AEWR by state and occupation (SOC code) |
| `datapackage.json` | | Machine-readable schema ([Frictionless Data](https://specs.frictionlessdata.io/data-package/)) |
| `CITATION.cff` | | Citation metadata |

## Columns

| Column | Description |
|---|---|
| `state` | State or territory name |
| `state_code` | Two-digit state FIPS code |
| `soc_code`, `occupation` | Standard Occupational Classification code and title (occupation file only) |
| `us_worker_aewr_skill_level_1` | AEWR owed to U.S. workers in corresponding employment, Skill Level I |
| `us_worker_aewr_skill_level_2` | AEWR owed to U.S. workers in corresponding employment, Skill Level II |
| `h2a_aewr_skill_level_1` | AEWR for H-2A workers, Skill Level I (after the housing adjustment) |
| `h2a_aewr_skill_level_2` | AEWR for H-2A workers, Skill Level II (after the housing adjustment) |
| `housing_adjustment` | Hourly adverse compensation adjustment for employer-provided housing that DOL subtracts from the H-2A rates (field and livestock file only) |

## Source

U.S. Department of Labor, Employment and Training Administration, Office of Foreign Labor Certification (OFLC). *2026–2027 AEWRs*, file `DOL-OFLC_2026-2027_AEWRs_FINAL_valuesonly.xlsx`, published August 3, 2026, based on May 2025 OEWS data.
https://flag.dol.gov/wage-data/adverse-effect-wage-rates

Values are copied as published. The only processing is reshaping to CSV; we checked that the U.S. worker rate minus the housing adjustment equals the H-2A rate in every state.

## Status: a new rule is expected

Following a court order, DOL must issue new AEWR rules by December 30, 2026, and workers may be owed back pay from September 2, 2026. This dataset will get a new version when DOL publishes the new rates. Current rates and a back-pay calculator are at https://visawagedata.com.

## Limitations

- The applicable H-2A wage is the highest of the AEWR, the prevailing wage, the agreed collective bargaining wage, and the federal, state or local minimum wage. In some states the minimum wage is higher than the AEWR.
- Range occupations (herding and livestock production on the range) have a separate monthly AEWR and are not included.
- This dataset is not legal advice and is not an official government publication.

## Citation

> Visa Wage Data (2026). *H-2A Adverse Effect Wage Rates (AEWR) by State, 2026–2027* [Data set]. Zenodo. https://doi.org/10.5281/zenodo.24858114

Questions or corrections: contact@visawagedata.com
