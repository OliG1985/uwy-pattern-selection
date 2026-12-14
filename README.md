# UWY pattern selection

A demo of what a good development pattern selection tool for underwriting year (year of account) reserving could look like. It runs in the browser as a single HTML page.

**Live page:** https://olig1985.github.io/uwy-pattern-selection/

All data is made-up sample data: three classes, years of account 2015 to 2026, monthly development to September 2026 (switchable to quarterly).

## How it works

1. **Unsmoothed selection.** The triangle can be viewed as link ratios, cumulative or incremental values. Factors are only excluded for a known data anomaly, and each exclusion needs a logged cause. You then select a method for each development quarter: volume-weighted or simple averages over all, 7, 5 or 3 years, or a manual factor.
2. **Smoothing.** Parametric curves (loglogistic, Weibull, inverse power, exponential decay) are fitted to the unsmoothed selection, weighted by inverse variance. You choose a source for each quarter and for the tail. Each curve has its own fit range and tail truncation.
3. **Outputs.** The page shows the percent developed and link ratio charts, implied ultimates by year of account, the anomaly log and a written basis of selection.

Selections and exclusions are saved in your own browser only.
