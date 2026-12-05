# Un Chi Kit — Data Science Portfolio

## About Me

I am a Data Science student at the University of Macau (CISC7204, Class G, Team 03).
My work focuses on turning a research question into a clear, reproducible analysis:
from acquiring public data and cleaning it, through validation and visualisation, to
documentation that lets anyone re-run the result.

## Technical Skills

- Python and pandas for data cleaning and transformation
- Exploratory data analysis (200+ countries, 33 years)
- Matplotlib and Plotly — including an interactive, offline dashboard
- Git version control and project documentation
- Reproducible pipelines with validation and sensitivity checks

## Featured Project: The Power-Hungry World

### Research Question

How has electricity consumption changed across the world's countries and regions
between 1990 and 2022, and which countries and sectors account for the largest
shares of that consumption?

### Approach

I built an eight-step Python pipeline that downloads the UN Energy Balance data in a
single request, parses it into a cleaned table, and maps each country to a region and
a map polygon. It then produces country-by-year and region-by-year tables, applies
documented data decisions with explicit flags, runs four layers of validation, and
generates eighteen figures plus an interactive dashboard. Window, unit and sector
definitions were fixed before the first figure was drawn.

### Visualization

![Global electricity consumption, 1990–2022](images/output_1_global_trend.png)

![World final electricity consumption by country, 2022](images/output_7_map_2022.png)

![World electricity consumption by sector, 1990 vs 2022](images/output_4_sector_structure.png)

### Findings

World final electricity consumption grew from 8,275 TWh in 1990 to 24,936 TWh in
2022 — a rise of 201 per cent. The top 30 countries hold 88.6 per cent of the 2022
total, and China alone accounts for 8,200 TWh, about a third of the world. Industry
is the largest end-use sector (44 per cent), followed by services/other (27 per cent)
and residential (27 per cent), with transport small (2 per cent). The four sectors
sum exactly to the reported total in every one of the 6,932 country-years.

### Limitation

The results describe reported, country-level final consumption; they do not establish
causal drivers. Coverage is uneven — some countries have gaps (for example Germany
has no 1990 row, and Pakistan omits industry in 1990–92), which are handled with
documented, flagged estimates. Generation is a separate quantity from consumption and
is not mixed into the sector shares.

### Project Repository

[View the code and full documentation](https://github.com/UNCHIKIT/CISC7204-GroupG-SemesterProject-Team03)

### Status

Completed — December 2026.
