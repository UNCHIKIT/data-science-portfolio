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

## Assignment 1 — Income and happiness in America

Are higher-income Americans happier than their peers, and does that relationship also appear over time? For my individual proposal, I compared 64,848 General Social Survey respondents across 35 waves from 1972 to 2024. Ranking family income within each survey year let me compare people with their contemporaries. World Bank real GDP per capita supplied the national context.

| Share reporting “very happy” | Lower endpoint | Upper endpoint |
|---|---:|---:|
| Across income groups | Poorest fifth · 20.7% | Richest fifth · 39.7% |
| Across survey years | 1972 · 30.3% | 2024 · 19.8% |

The richest fifth was about twice as likely to report being very happy as the poorest fifth. Over the same period, US real GDP per person rose 2.49 times while the national share reporting high happiness fell. These observational comparisons answer different questions. Changes in how the survey was administered also complicate the comparison across decades.

**Status** · Completed individual assignment. [Python labs and assignment repository](https://github.com/UNCHIKIT/CISC7204-mc65308-2026GitHub) · [Analysis notebook with figures](https://github.com/UNCHIKIT/CISC7204-mc65308-2026GitHub/blob/main/Project_Proposal/CISC7204%20Assgn01%20-%20Project%20Ideation%20Validation.ipynb)

## Assignment 2 — Marriage and reported happiness

Does the happiness gap vary by marital status? For our paired proposal, we compared five marital-status groups across 72,087 usable GSS responses. We kept respondents who had skipped the income question because marital status was the variable under study.

![Percentage reporting high happiness by marital status](https://raw.githubusercontent.com/UNCHIKIT/CISC7204-Assgn-02/main/figures/mr_f1_gradient.png)

Across the pooled sample, 38.8% of married respondents and 19.6% of never-married respondents reported being very happy. The difference was 19.2 percentage points (bootstrap 95% interval, 18.5–20.0). The survey captures different people in each wave, so this gap cannot tell us how an individual's happiness changes after marriage.

**Status** · Completed pair assignment. [Assignment repository and visualization labs](https://github.com/UNCHIKIT/CISC7204-Assgn-02) · [Analysis notebook](https://github.com/UNCHIKIT/CISC7204-Assgn-02/blob/main/CISC7204%20Assgn02%20-%20Revised%20Ideation%20-%20Marriage.ipynb)

## Team project — The Power-Hungry World

How did final electricity consumption change between 1990 and 2022, and which countries and sectors accounted for the most use? Working with Class G, Team 03, I built a Python pipeline to clean UN Energy Balance records, convert terajoules to terawatt-hours (TWh), and aggregate consumption by country, region and sector. We flagged estimates so readers can trace where national sources filled gaps.

![Final electricity consumption across reporting areas from 1990 to 2022](images/output_1_global_trend.png)

Reported consumption rose from 8,275 to 24,936 TWh, an increase of 201%. Restricting the comparison to the same 179 areas observed every year gives a smaller increase of 185%. Changing coverage matters even when both series show strong growth.

![Map of final electricity consumption by country in 2022](images/output_7_map_2022.png)

The top 30 reporting countries accounted for 88.6% of the 2022 total. The map shows total use, so country size and population affect how comparisons should be read.

![Sector shares of final electricity consumption in 1990 and 2022](images/output_4_sector_structure.png)

Industry accounted for about 44% of consumption in the 2022 sector breakdown. These figures measure electricity delivered to end users. Explaining why industry uses more in one country than another would require additional data.

**Status** · Completed December 2026. [Team repository, data sources and reproduction instructions](https://github.com/UNCHIKIT/CISC7204-GroupG-SemesterProject-Team03) · [Results notebook](https://github.com/UNCHIKIT/CISC7204-GroupG-SemesterProject-Team03/blob/main/Notebooks/Project_Results_and_Visual_Storytelling.ipynb) · [Final report](https://github.com/UNCHIKIT/CISC7204-GroupG-SemesterProject-Team03/blob/main/Final_Submission/cisc7204-Class_G-Team_03-FinalReport.pdf)

## Reflection

Across these projects, the decision that most affected my interpretation was choosing who or what belongs in a comparison. In Assignment 1, ranking income within each survey year let me ask how people compared with their peers. Looking at national income over five decades answered a separate question and produced a different pattern. In Assignment 2, keeping people who skipped the income question gave us a larger sample for studying marital status. The confidence interval helped me communicate the size and precision of the gap while acknowledging how little a group average says about one person's experience.

The electricity project brought that lesson into the data pipeline. A chart of all reporting areas tells readers how much consumption the available records capture. Repeating the calculation for areas observed every year shows how much the answer depends on coverage. Connecting both figures to the notebook makes the comparison easier to inspect and reproduce.

My next improvement would be to show the two electricity trends together, indexed to 1990, with the number of reporting areas beneath each year. A reader could then see when coverage changed and judge how much that change affects the headline growth estimate.
