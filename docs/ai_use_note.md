# AI use note

Status: final for D4 (29 Nov 2026). Reviewed by the Ethics and Privacy Officer (Dương Minh Chính).

## Tool

Claude (Anthropic) was used by team members as a coding and writing assistant. The BRFSS data are public CDC data with no direct identifiers. Nothing private (passwords, tokens, personal information) was pasted into the tool.

## What AI assistance was used for

| Area | Use | How it was checked |
|---|---|---|
| Scripts and dictionary (`scripts/`, `docs/variable_dictionary.*`) | Drafting the verification and build scripts and the variable dictionary | Compared with the CDC codebook and run locally; output in `docs/source_verification.json` |
| D2 notebook (`notebooks/02_...`) | Drafting code and wording for profiling, the cleaning log and the five data manipulations | Numbers re-checked against `docs/d2_outputs/` and the clean dataset |
| D3 notebook (`notebooks/03_...`) | Writing helper functions (`prevalence()`, `group_table()`, `svy_logit()`) for the survey-weighted estimates and the candidate table | Outputs reviewed against `docs/d3_outputs/`; no independent cross-check against a survey package was done (stated as a limit) |
| D3 charts (`figures/fig1_...` to `fig4_...`) | Brainstorming chart layouts, debugging and refining the plotting code, drafting captions, takeaways and footnotes | Code run; plotted values, 95% CIs, axis labels, units and group flags compared with the CSV files in `docs/d3_outputs/` |
| Optional ML notebook (`notebooks/04_ml_bonus.ipynb`, `docs/ml_notes.md`) | Drafting the model code and the notes | Run end to end; every number in `docs/ml_notes.md` is written by the notebook; checksum and leakage checks pass |
| Documentation, report and slides | Drafting and polishing English wording, consistency checks across files | Figures taken from the CSV outputs; reviewed by the team |

## What AI assistance was not used for

* Choosing the decision question, the risk-factor definitions or the priority thresholds: these were team decisions.
* Interpreting results as causal. All findings are descriptive.
* Handling personal data.

## Responsibility

Team members are responsible for every number and sentence they submit. AI-generated code and text were run, read and checked before use, and errors found were corrected by the team.
