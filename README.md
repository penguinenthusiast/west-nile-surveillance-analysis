# U.S. West Nile Virus Surveillance Trends

## Overview

This project analyzes annual reported human West Nile virus disease cases
across U.S. states using CDC surveillance data from 1999 through 2025.

The project demonstrates data collection, validation, cleaning, aggregation,
visualization, and interpretation using Python.

## Research Questions

- How have reported cases changed over time?
- Which years experienced the largest outbreaks?
- Which states reported the most cumulative cases?
- How did trends differ across U.S. Census regions?

## Tools

- Python
- pandas
- NumPy
- Matplotlib
- Jupyter Notebook
- Excel

## Data Source

Centers for Disease Control and Prevention, ArboNET West Nile virus
surveillance data.

Annual state-level CSV files were downloaded separately and combined into one
longitudinal dataset.

## Workflow

1. Downloaded one CDC CSV for each year.
2. Audited the files for consistent columns and year values.
3. Combined the annual files with pandas.
4. Cleaned column names and data types.
5. Checked missing values and duplicate state-year records.
6. Aggregated national, state, and regional trends.
7. Created and interpreted visualizations.

## Selected Findings


- The largest regional outbreak peak occurred in the Midwest during 2003,
   when approximately 4293 cases were reported.
- The states with the largest cumulative reported case totals were
   CA, CO, and TX.
- Regional patterns differed substantially. The West experienced several
   large outbreak years, while the Northeast generally reported lower annual totals.


## Visualizations

### National annual trends

![National annual trends](figures/annual_us_cases.png)

### Annual Cases (Rolling Average)

![Annual rolling average](figures/annual_cases_rolling_average.png)

### Top states by cumulative reported cases

![Top states by cumulative reported cases](figures/top_10_states_total_cases.png)

### Regional trends

![Regional trends](figures/regional_trends.png)

## Limitations

The analysis uses reported case counts rather than estimates of all infections.
Differences in population size, testing, reporting, and surveillance practices
may influence comparisons.

## Future Work

Future versions could include population-adjusted incidence, neuroinvasive
disease, mortality, monthly trends, county-level analysis, and environmental
variables.

## Repository Structure

```text
data/
figures/
notebooks/
README.md
requirements.txt