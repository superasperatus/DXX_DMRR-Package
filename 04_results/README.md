# 04 - Processed results

Pre-generated results are intentionally not shipped in this repository; full
study results are reported in the published article
([https://doi.org/10.1016/j.ipm.2026.105290](https://doi.org/10.1016/j.ipm.2026.105290)).
Generate all local outputs with
[03_processing/main.py](../03_processing/main.py).

From the package root, `python 03_processing\main.py --input 02_output`
creates the archive outputs below in this folder. Selecting an individual
collection run instead creates a separate `04_results/<run-folder>` containing
its core metrics, derived data, quality/exclusions, and report. Archive files
are not substituted for the selected run.

- `REPLICATION_REPORT.md`: generated summary of checks and limitations.
- `tables/`: commercial results, paper comparisons, and robustness CSVs.
- `figures/`: four visualizations from the calculated metrics.
- `derived/`: selected valid trials and complete item metrics.
- `logs/`: input-hash audit, environment versions, and run metadata.

All generated outputs in this directory are Git-ignored and recreated from the
selected inputs. Processing prints commands for checking a result CSV of your
choice. Next: [05_tests](../05_tests/README.md).
