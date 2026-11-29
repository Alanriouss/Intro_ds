# Documentation index

Every file in `docs/`, what it holds, which step writes it and where it is used. Files written by a notebook should not be edited by hand: change the notebook and rerun it.

## Source and data dictionary

| File | Contents | Written by | Used in |
|---|---|---|---|
| [`cdc/`](cdc/) | CDC 2023 calculated-variable documentation (PDF, original CDC file names) | Downloaded from CDC | Variable definitions |
| [`source_verification.json`](source_verification.json) | Sizes and SHA-256 of the CDC download and documents | `scripts/01_verify_source.py` | `data/README.md`, section 2 |
| [`working_dataset_manifest.json`](working_dataset_manifest.json) | Rows, columns and SHA-256 of the working dataset | `scripts/02_build_working_dataset.py` | `data/README.md`, section 8 |
| [`variable_dictionary.md`](variable_dictionary.md) · [`.csv`](variable_dictionary.csv) | The 29 kept CDC variables: label, role, special codes | Data Engineer, from the CDC codebook | All notebooks |
| [`data_profile.csv`](data_profile.csv) | Profile of the **raw** working file (433,323 rows, raw CDC codes), before any cleaning | Notebook 01 | Starting point for D2 |

## D2 outputs: data and profiling ([`d2_outputs/`](d2_outputs/))

| File | Contents |
|---|---|
| `d2_data_profile.csv` | Profile of the working file with labels, roles and unusable shares; the D2 version of `data_profile.csv` |
| `d2_cleaning_log.csv` | Every cleaning step (C1–C16) and the rows it affects |
| `d2_derived_profile.csv` | Profile of the derived 0/1 risk flags, `CVD_ANY` and `RiskCount` |
| `d2_sample_flow.csv` | From 433,323 respondents to the 321,978 analytic sample, step by step |
| `d2_selection_check.csv` | Kept versus removed respondents (age, CVD), weighted |
| `d2_integrity_checks.csv` | 12 weighted shares compared with CDC's published figures |
| `d2_prevalence_by_riskcount.csv` · `d2_prevalence_by_age_and_risk.csv` | First weighted prevalence tables |

All written by `notebooks/02_d2_data_profiling_cleaning.ipynb`.

## D3 outputs: analysis ([`d3_outputs/`](d3_outputs/))

| File | Contents |
|---|---|
| `d3_prevalence_by_riskcount_ci.csv` | Weighted prevalence by number of risk factors, with 95% CI and burden |
| `d3_logit_riskcount.csv` | Logistic models: odds ratio per risk factor, crude and adjusted for age and sex |
| `d3_logit_within_age.csv` | Odds ratio per risk factor within each age band |
| `d3_candidate_table.csv` | The 15 age × risk groups with the four tests and the five priority groups |
| `d3_sensitivity_priority_groups.csv` | The priority list under nine threshold settings |
| `ml_data_contract.md` | Frozen input, target, features and SHA-256 for notebook 04 |

All written by `notebooks/03_priority_analysis.ipynb`.

## Notes

| File | Contents | Written by |
|---|---|---|
| [`ml_notes.md`](ml_notes.md) | Results and limits of the optional ML extension | `notebooks/04_ml_bonus.ipynb` |
| [`ai_use_note.md`](ai_use_note.md) | How AI assistance was used and checked | Team, reviewed by the Ethics and Privacy Officer |
