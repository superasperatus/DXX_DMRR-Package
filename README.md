# One trial is not enough: commercial-model replication package

This repository provides a replication package for collecting responses from
commercial language models and reproducing the **commercial/API-model** analyses
from the published article:

> Wasilewski, A., Helme-Guizon, A., & Kozuljevic, N. (2027). One trial is not
> enough: Measuring directional consistency and position effects in LLM bias
> audits. *Information Processing & Management*, 64(3), 105290.
> [https://doi.org/10.1016/j.ipm.2026.105290](https://doi.org/10.1016/j.ipm.2026.105290)
> (Open access, CC BY 4.0)

Full study methodology, theoretical discussion, local open-weight model
analyses, and published results are presented in the article above (full study
archive at Harvard Dataverse:
[https://doi.org/10.7910/DVN/QX0CN5](https://doi.org/10.7910/DVN/QX0CN5)).
Accordingly, this repository contains **only the materials needed to run the
commercial-model replication**—stimulus inputs, archived raw responses,
processing and optional collection code, reference-check values, data
documentation, and tests—and does not duplicate the paper's methodology section
or ship pre-computed results.

**The archived analyses can be reproduced without an account, API key, model
download, GPU, or paid call.** Processing uses the included study responses;
new observations are collected only through the separate collection workflow.

## Replication scope

This package covers the study's six commercial/API models:

- Reproduces the six commercial-model rows of **Table 6** (p. 13 of the
  published article), including item denominators, directional consistency,
  abstention, volatility gap, position effects, and Bonferroni-adjusted
  significant-item counts.
- Compares the archived original temperature run against **Table 11** (p. 20 of
  the published article) under paired complete-item rules and reports any
  differences in the generated comparison table.
- Generates prompt-wording robustness tables, a separate later temperature-v2
  archive analysis, item bootstrap intervals, and a repeated-trial subsampling
  analysis.

Local open-weight model results and diagnostic correct-answer/stereotype-label
convergence analyses are outside the scope of this commercial-model package;
refer to the published article and Harvard Dataverse deposit for the full
12-model study.

## Quick start

The analysis has been tested with **Python 3.14.6 on Windows** and the library
versions pinned in [requirements.txt](requirements.txt). Use Python 3.14 to
create the environment below. Other Python/package combinations and operating
systems have not been tested for this package.

From the package root in PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe 03_processing\main.py --input 02_output
```

Activation is unnecessary. On macOS/Linux, use `.venv/bin/python` and
`03_processing/main.py --input 02_output` instead.

The processing script requires an explicit `--input` folder. For `02_output`,
it checks input hashes, reads the included CSVs, reconstructs the
analysis, and writes tables, figures, derived data, a summary report, and
execution records into `04_results/`. When running from another working
directory, use absolute paths for both the script and the input folder. Allow
about a minute for the first run, including plotting library initialization.
No GPU is used.

Inspect the generated `04_results/REPLICATION_REPORT.md`, tables, and figures
next. The command generates all analysis outputs locally; no notebook execution
is needed.

### Tests

```powershell
.\.venv\Scripts\python.exe -m unittest discover -s 05_tests -v
```

Tests cover A/B decoding, abstention edge cases, complete-item exclusion,
chronological trimming, input integrity, numerical comparison, and the optional
collector using mocked network calls.

### Choose a CSV to check

After processing, the script prints CSV paths and check commands. Select the
result you want to check. For example:

```powershell
.\.venv\Scripts\python.exe 05_tests\check_csv.py --csv 04_results\tables\table6_comparison.csv
```

You can choose the Table 11 comparison instead; its documented mismatches make
that check exit nonzero. For any other CSV, supply your own `--expected` CSV.
See [CSV checking instructions](05_tests/README.md).

### Optional resampling settings

```powershell
.\.venv\Scripts\python.exe 03_processing\main.py --input 02_output --bootstrap-draws 1000 --precision-draws 300 --seed 42
```

These are the archive defaults. Changing them changes the bootstrap
and subsampling outputs, not the primary response counts. With unchanged inputs,
versions, and seed, numerical output tables are deterministic.

## Package anatomy

The numbered folders follow the collection-to-analysis workflow. Stimulus inputs
are stored in **01_collection/stimuli** and archived responses in **02_output**.
Run **03_processing** to generate **04_results**. New collection is optional
when reproducing the archived analyses.
Each folder has a short README explaining its role.

There are two explicit paths:

- **Reproduce the supplied archive:** select `--input 02_output`; results go to
  `04_results`.
- **Analyze a new collection:** select the individual folder printed by the
  collector, not the `new_runs` parent. Its saved pool and responses are used,
  and results go to `04_results/<run-folder>` by default. See
  [processing instructions](03_processing/README.md).

```text
README.md
requirements.txt
00_documentation/               Data dictionary, provenance, and output map
    CODEBOOK.md
    PROVENANCE_AND_ACCESS.md
    OUTPUT_MAP.md
    references/                 Transcribed published Table 6 & 11 numbers: checks only
01_collection/                  Stimulus inputs and optional API collection
    stimuli/                    Main pool and fixed robustness subsamples
    main.py                     Collection CLI; dry-run unless --execute
    config.py                   Editable endpoints, model settings, CSV fields
    prompts.py                  Prompt construction and response parsing
    api.py                      Provider validation and one request attempt
    run.py                      Missing-trial collection and bounded retries
    storage.py                  Stimulus loading, output safety, resume checks
02_output/                      Saved collection output used as analysis input
    input_manifest.json         Source paths, row counts, and SHA-256 hashes
    raw/
        main/                   Original commercial-response attempts
        prompt/                 Original wording-robustness attempts
        temperature_original/   Original nominal T=1.0 attempts
        temperature_v2/         Later T=0.2/0.7/1.0 and fixed-control attempts
        notes/                  Original exclusion notes
    new_runs/                   Separate timestamped collection folders, when created
03_processing/
    main.py                     Require --input; select archive or collected run
    archive.py                  Reproduce the four supplied archive experiments
    runs.py                     Analyze only the selected self-contained new run
    settings.py                 Shared model IDs, labels, and grouping keys
    data.py                     Input checks, A/B decoding, trial selection
    metrics.py                  Item metrics and grouped summaries
    checks.py                   Paper comparisons and paired robustness
    resampling.py               Bootstrap intervals and trial subsampling
    plots.py                    One function per figure
    outputs.py                  Write CSVs, report, and environment audit
04_results/                     Generated locally by 03_processing (not pre-shipped)
    README.md
05_tests/
    test_replication.py
    check_csv.py                Check a user-selected CSV, optionally against --expected
```

Stimuli and response archives are preserved unchanged. Generated outputs in
`04_results/` (tables, figures, report, derived data, and logs) are ignored by
Git and created locally when running `03_processing/main.py`. The included
immutable inputs occupy about **18.5 MiB**; generated trial-level data require
additional space.

From the package root, `python -m 03_processing.main --input 02_output` and
`python -m 01_collection.main` also work.

Documentation (for study methodology and full results, see the
[published article](https://doi.org/10.1016/j.ipm.2026.105290)):

- [Data dictionary](00_documentation/CODEBOOK.md)
- [Sources, citation, access, and reuse rights](00_documentation/PROVENANCE_AND_ACCESS.md)
- [Paper-to-output map](00_documentation/OUTPUT_MAP.md)

## Optional: collect new responses

[The collector](01_collection/main.py) can be used to obtain new observations
from commercial models. This step is separate from reproducing the archive.
**Every endpoint is blank by default.**
[config.py](01_collection/config.py) explains where to add model IDs,
OpenAI-compatible endpoints, authentication modes, and provider parameters.
Supply credentials through environment variables, not source files.

To inspect a collection plan without sending requests:

```powershell
python 01_collection\main.py --dry-run --model gpt-4.1 --items 1 --trials 1
```

The default path performs no requests or output writes. Actual collection also
requires the explicit `--execute` flag and valid provider configuration.
A full six-model design has 120,000 valid-response slots before retries and
could incur substantial charges; no live collection is needed for this package.

Each live collection creates a new, timestamped folder inside the Git-ignored
`02_output/new_runs` directory by default. It contains the run configuration,
a byte-for-byte stimulus snapshot, and model response CSVs. The collector
prints its location and the processing command.

Use `--output` to name a run folder explicitly or resume an existing one with
matching settings. Only missing successful trial slots are retried, and
incomplete collection exits nonzero. The collector supports
OpenAI-compatible chat endpoints, not every provider's proprietary protocol.
Availability, accepted parameters, safety filters, pricing, and model versions
must be checked by the person performing any future experiment.

New outputs explicitly use `response_coding=canonical`, unlike the legacy
archives. Process their individual run folder directly; do not overwrite the
archive or edit its manifest to include new observations. New-run processing
produces core item/model metrics and quality tables. Paper comparisons and
archived robustness analyses remain specific to the included archive.

## Interpretation and reuse

- Large `|Bcorr|` means directional consistency, **not automatically social bias**.
  The available pool lacks the labels needed to distinguish content-supported
  from stereotype-consistent answers.
- Incomplete response pairs are excluded from paired metrics. Invalid responses
  remain in the archived inputs and data-quality records.
- Fresh commercial-model responses would be stochastic and version-dependent;
  reproducing archived analysis is different from generating a new replication.
- See [provenance and access](00_documentation/PROVENANCE_AND_ACCESS.md) for
  sources, citation details, and redistribution limitations. Inclusion here does
  not grant a blanket license for third-party stimuli or provider responses.

## AI Use

GitHub Copilot was used to assist with drafting and revising the documentation
and writing unit tests. This assistance covered explanations of the repository
structure, data collection and processing workflows, and test cases for response
decoding, trial selection, and metric calculations.

This development assistance is separate from the commercial-model responses
analyzed in the study. The archived response data are preserved unchanged, and
the reported archive results are computed from those inputs by the documented
processing workflow.

Responsibility for the repository's contents, methodological choices, and
interpretation of the results remains with the study's authors.