# Audit Committees and Financial Reporting Quality

ACCT3112 (Accounting Data Management and Analytics) final group project, The University of Hong Kong, 2026.
Authors: Chan Yui Tung, Muskaan Kaur, Walia Priyanka K.

**Live report:** https://smeymh.github.io/audit-committees-reporting-quality/

## Question
Do audit committee characteristics (independence, tenure, busy members with several board seats, and gender) relate to financial reporting quality? And does the market react differently to restatements depending on who sits on the committee?

## Data
All data came from Wharton Research Data Services (WRDS) under a university licence, so **no data is included in this repository**:
- **ISS Directors (US):** audit committee membership, director independence, tenure, outside board seats and gender
- **Audit Analytics:** financial restatements and SOX 404 internal control opinions
- **Compustat North America:** annual fundamentals used for accruals and control variables
- **CRSP:** daily stock and market returns for the event study

Main sample: 12,179 firm-years for 1,596 large US firms (fiscal years 2006 to 2018), plus 6,879 restatement announcements.

## Methods
- Logit models for restatements and internal control weaknesses, and OLS for absolute discretionary accruals (modified Jones model), with industry and year fixed effects and firm-clustered standard errors
- Market-model event study of abnormal returns around restatement announcements
- Robustness checks: lagged measures, all years, large firms only, firm fixed effects, performance-matched accruals

## Main findings
- Independence, busy members and female representation show no significant link to restatements or internal control weaknesses. Nearly all committees are fully independent, so independence barely varies.
- Longer average committee tenure goes with significantly smaller absolute discretionary accruals: about 4% of the mean for a one standard deviation increase in tenure.
- Restatement announcements bring an average three-day abnormal return of -1.33%. The drop is larger when many committee members are busy (-0.83% vs -0.40%), but the difference is not statistically significant.

## Files
- `ACCT3112_Project.Rmd`: R Markdown source. It reads WRDS login details from environment variables (`WRDS_USER`, `WRDS_PW`); no credentials are stored in the code.
- `index.html`: knitted report

## Tools
R: tidyverse, fixest, modelsummary, ggplot2, patchwork, slider, DBI/RPostgres
