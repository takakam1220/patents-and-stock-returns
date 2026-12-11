# Corporate Innovation and Stock Returns

*ACCT3112 final group project · December 2026 · Public portfolio adaptation*

## Research question

Do patent quantity, early observable patent influence and R&D intensity provide information about future stock returns among publicly listed U.S. firms?

## Data and methodology

The group combined U.S. patent records, Compustat financial information and CRSP stock and market returns through WRDS. The patent coverage period is 2011–2019. H1 includes 60,845 firm-year observations across 10,674 firms, including observations with zero matched patents. We matched grants to actual fiscal periods, linked firm identifiers across databases, and constructed 12-month cumulative abnormal returns (CAR) as the sum of monthly stock returns minus CRSP value-weighted market returns. H1 evaluates both one- and four-month formation lags; H2, H3 and the joint analysis use the four-month lag. Methods include descriptive statistics, portfolio sorting, regressions and robustness checks.

## Main findings

- **H1 — Patent quantity:** The highest patent-count portfolio (Q5) outperformed the zero-patent portfolio (D0) by 8.59 and 8.48 percentage points in immediate and lagged CAR respectively. The positive association persisted in the reported regressions with firm size, year effects and additional controls.
- **H2 — Patent quality:** Early observable forward citations per patent provided limited incremental explanatory power. The regression evidence did not support H2 under the measurement framework used.
- **H3 — R&D intensity:** The positive interaction between patent activity and R&D intensity provided preliminary support for the hypothesis that R&D intensity strengthens the patent–return association.

## Portfolio results (H1)

| Portfolio | Mean CAR (+1M), % | Mean CAR (+4M), % |
|:---|---:|---:|
| D0 | -3.77 | -3.02 |
| Q1 | -0.89 | 0.90 |
| Q2 | 0.74 | 0.84 |
| Q3 | 3.17 | 5.11 |
| Q4 | 4.29 | 4.47 |
| Q5 | 4.82 | 5.46 |

Source: submitted group report, Table 3. D0 denotes zero matched patents; Q1–Q5 rank positive-patent observations within fiscal years. Returns are averaged across years with equal year weights.

## Limitations

Sample selection, a short citation observation window, sensitivity to extreme observations, limited regression explanatory power and potential dependence across firm-period observations warrant caution. The results are associations, not causal evidence or proof of market inefficiency.

## Full report and reproducibility

[Read the full group report (PDF, member details removed)](report.pdf) or [view the original analysis source (R Markdown, privacy-safe and format-adapted)](analysis.Rmd). The public landing page is the HTML knitted from the original analysis, with member details removed. Ten tables that did not render in HTML were reproduced as images from the submitted PDF, without recalculation. No licensed source data are included.


### Reproducibility and HTML rendering

- `analysis.Rmd` contains the submitted H1–H3, combined analysis and data-cleaning appendix. Member details were removed, WRDS credential placeholders were replaced with environment variables, and table output format was made conditional on PDF/HTML. Research calculations, model specifications and data-cleaning logic were not intentionally changed.
- `index.html` is the updated knitted report, with ten missing tables reproduced from the submitted PDF for HTML compatibility. `portfolio-summary.Rmd` is an optional standalone research summary, not the source of the updated landing page. The full submitted output is available as `report.pdf`.
- To rerun the original analysis, use a local RStudio environment with authorized access to the required WRDS data and the original derived files (`master_filtered.rds`, `patent_pool.rds`, `patentscitations.rds`). The data-cleaning appendix is disabled for execution in the submitted source; run the appropriate preparation steps separately if required. The code also uses tidyverse, DBI, RPostgres, dbplyr, lubridate, zoo, stargazer, knitr, kableExtra and broom.
- With the data and packages available locally, attempt `rmarkdown::render("analysis.Rmd", output_format = "html_document", output_file = "index.html")` in a separate local folder. Review the rendered tables and charts before replacing the public `index.html`. HTML compatibility changes have not been executed or verified against the licensed data. Do not upload any source or derived licensed datasets, credentials, or local caches.

