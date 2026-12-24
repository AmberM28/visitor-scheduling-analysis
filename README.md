# White House Visitor Scheduling and Cancellation Analysis

**Amber Marquiss**

## Overview
This project integrates historical visitor-access records to examine whether recorded cancellation rates differ by booking lead time, month or weekday. The audience is scheduling managers deciding whether to investigate reporting quality and consider a targeted confirmation-reminder pilot.

## Original reported results

| Measure | Result |
| --- | ---: |
| Source files | 25 |
| Combined records | 1,207,458 |
| Eligible records with valid nonnegative lead times | 1,188,490 |
| Negative lead times excluded | 18,965 |
| Missing/invalid booking dates excluded | 3 |
| Eligible records with parsed cancellation date | 651 |
| Recorded cancellations per 10,000 eligible records | 5.48 |

Recorded cancellation rates did not consistently increase with longer lead times; the highest-rate lead-time group changed across years. The original executive summary recommends validating coverage and the record unit first, then considering a small pilot if a stable pattern remains. This is descriptive analysis, not a prediction or causal evaluation.

## Deliverables
- [Jupyter Notebook](visitor_appointment_cancellation_analysis.ipynb) — schema reconciliation, quality checks, analysis and saved aggregate charts.
- [Executive summary (PDF)](reports/executive_summary.pdf) — original findings, six visualizations and recommendations.
- [Source data instructions](data/README.md) — historical public-source context and reproduction requirements.

## Methods
Load CSV/Excel files; retain source-file provenance; standardize schema aliases; inspect duplicate columns and record counts; parse dates; flag negative lead times; verify cancellation-column availability; group eligible records by booking interval, month, year and weekday. Rate = records with a parsed cancellation date divided by eligible records × 10,000. Display counts and denominators alongside rates. Duplicate rows were identified but not removed in the original analysis.

## Reproduce locally
Install Python 3.10+ and run `python -m pip install -r requirements.txt` from the repository root. Place the matching 25 historical WAVES files in `data/` as described in the [data README](data/README.md). Open Jupyter from the repository root and run the notebook. Outputs go to `analysis_output/`. The original data are not bundled; verify source versions and file coverage before comparing results.

## Limitations and privacy
A record is not necessarily a unique appointment; a blank or invalid cancellation date does not prove attendance. The full dataset and eligible subset have different denominators. Low 2021 volume warrants coverage review but does not establish missing records. Reporting inconsistency, duplicates, visit mix and small group denominators may affect comparisons. No causal claim or reminder intervention effect is established. The public portfolio does not contain raw visitor files, individual visitor previews or row-level exported records. The notebook uses aggregate diagnostics and aggregate summary exports.

## Portfolio notes
The original aggregate outputs are retained; notebook paths and privacy-sensitive preview/export behavior were updated, and code syntax was checked. The original 25 files were unavailable during cleanup, so the revised notebook was not rerun. The executive PDF is preserved; its historical reference names point to the original notebook export, which is omitted because it duplicates the analysis and includes individual-level previews.
