<p align="center">
  <img src="assets/banner.svg" alt="Who should be screened first? Prioritising cardiovascular screening outreach with CDC BRFSS 2023" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.12%2B-1565D8?logo=python&logoColor=white" alt="Python 3.12+">
  <img src="https://img.shields.io/badge/data-CDC%20BRFSS%202023-0B1B33" alt="CDC BRFSS 2023">
  <img src="https://img.shields.io/badge/method-survey--weighted-0B1B33" alt="survey-weighted">
  <img src="https://img.shields.io/badge/notebooks-run%20end%20to%20end-2E7D32" alt="notebooks run end to end">
  <img src="https://img.shields.io/badge/D4-submitted-2E7D32" alt="D4 submitted">
</p>

<p align="center">
  <a href="#abstract"><b>Abstract</b></a> ·
  <a href="#key-results"><b>Results</b></a> ·
  <a href="#pipeline"><b>Pipeline</b></a> ·
  <a href="#reproduce"><b>Reproduce</b></a> ·
  <a href="#team"><b>Team</b></a> ·
  <a href="#citation"><b>Citation</b></a>
</p>

<p align="center">
  <img src="assets/kpi.svg" alt="76.4% of reported CVD in 37.5% of adults; CVD rises from 2% to 40% with risk factors; same five groups in 9 of 9 threshold settings" width="100%">
</p>

> [!IMPORTANT]
> **Recommendation.** Contact **adults 65+ first**, then **adults 55–64 with two or more risk factors**.

## Abstract

A screening programme that can contact only some adults first needs a rule for choosing whom. Using the CDC Behavioral Risk Factor Surveillance System 2023 (321,978 complete-case adults, survey-weighted), we split adults into 15 groups by age band and number of major cardiovascular risk factors, and kept a group only if it passed four tests: enough cases, a stable estimate, a prevalence clearly above the overall 9.90%, and at least 5% of the total burden. Five groups pass. Together they make up **37.5% of adults but 76.4% of reported cardiovascular disease**, and the same five groups are selected under all nine threshold settings tested. The findings are descriptive associations, not causes.

<p align="center">
  <img src="figures/fig3_pareto_burden.png" alt="Share of reported-CVD burden by group, with cumulative share" width="92%">
  <br><sub><b>Figure 3.</b> Five priority groups (orange) hold 76.4% of reported-CVD burden from 37.5% of the weighted sample.</sub>
</p>

## Key results

| Question | Result |
|---|---|
| How common is reported CVD? | **9.90%** of adults (95% CI 9.68–10.12), weighted |
| Does it rise with risk factors? | **2.2% → 39.7%** from 0 to 6 risk factors |
| By how much per factor? | odds × **1.84** crude, × **1.61** adjusted for age and sex |
| Which groups first? | **5 of 15**: all adults 65+, and 55–64 with 2–3 or 4–6 factors |
| How concentrated? | **76.4%** of reported CVD in **37.5%** of adults |
| Is the list stable? | same five groups in **9 / 9** threshold settings |
| Can a model pick individuals? | ROC-AUC **0.79**, but recall **3.1%** at 0.50: it confirms age as the strongest signal, but cannot flag individuals |

> [!NOTE]
> BRFSS is a self-reported, cross-sectional survey: results show where diagnosed CVD sits, not what causes it. See [Limitations](#limitations).

<details>
<summary><b>More figures</b></summary>
<br>

| | |
|---|---|
| ![Prevalence by number of risk factors](figures/fig1_prevalence_by_riskcount.png) | ![Prevalence within each age band](figures/fig2_age_by_risk_dot_forest.png) |
| ![Prioritisation matrix](figures/fig4_priority_matrix.png) | ![ML interpretation](figures/ml_interpretation.png) |

</details>

## Pipeline

```mermaid
flowchart LR
    A[("CDC BRFSS 2023<br/>LLCP2023.XPT<br/>433,323 × 350")] --> B["01 · Data preparation<br/>keep 29 columns"]
    B --> C["02 · Profiling & cleaning<br/>unknowns never coded No"]
    C --> D[("brfss2023_clean.parquet<br/>tracked in repo")]
    D --> E["03 · Priority analysis<br/>weighted prevalence, 4 tests"]
    E --> F["Tables & 4 charts<br/>docs/d3_outputs · figures"]
    E -. optional .-> G["04 · ML bonus<br/>logistic regression, random forest"]
    style D fill:#EEF4FC,stroke:#1565D8
    style E fill:#1565D8,color:#ffffff,stroke:#1565D8
    style G stroke-dasharray: 4 3
```

## How the analysis works

**D2 (data).**

* The working file has 433,323 respondents; 8,217 from Guam, Puerto Rico and the U.S. Virgin Islands are removed, leaving 425,106 in 48 states and DC (Kentucky and Pennsylvania were not released by CDC for 2023).
* Unknown answers are never coded as "No". Requiring all six risk factors and the outcome to be known leaves an analysis sample of 321,978 (74.3% of the working file); the loss is driven by unknown cholesterol, BMI and smoking status.
* Respondents dropped by that rule are younger (mean age 40.4 against 51.0) and report less CVD (5.7% against 9.9%, weighted), so results describe the complete-case population, and D3 compares groups within age bands.

**D3 (analysis).** Reported CVD means a heart attack, angina or coronary heart disease, or stroke, ever diagnosed; risk factors are hypertension, high cholesterol, diabetes, obesity, smoking and physical inactivity.

* Weighted prevalence of reported CVD rises with the number of risk factors: 2.2%, 5.4%, 10.9%, 18.6%, 25.6%, 33.3% and 39.7% for 0 to 6 factors; overall 9.90% (95% CI 9.68–10.12).
* Each additional risk factor multiplies the odds of reported CVD by 1.84 (crude) and 1.61 after adjusting for age band and sex.
* The candidate table cuts the sample into 15 groups (5 age bands × 3 risk bands) and marks a group as a priority candidate when it has at least 100 respondents with reported CVD, a confidence-interval half-width of at most 25% of its own prevalence, a lower confidence limit above the overall prevalence, and at least 5% of the total weighted CVD burden. Five groups qualify: age 65+ with 2–3 factors, 65+ with 4–6, 65+ with 0–1, 55–64 with 2–3 and 55–64 with 4–6. Together they are 37.5% of the weighted population and 76.4% of the reported CVD burden. The list does not change when the case minimum (50, 100, 200) and the interval-width limit (20%, 25%, 30%) are varied (`d3_sensitivity_priority_groups.csv`); the 5% burden floor was not varied.
* The thresholds were proposed by the analyst and confirmed by the product owner on 11 Nov 2026: all five groups stay on the list, including the 65+ group with 0–1 factors (G13), which is on the list because of age rather than risk-factor count.

## Reproduce

> [!TIP]
> **Fastest route:** the clean dataset is already in the repository, so `pip install -r requirements.txt` and then **Restart kernel → Run All** on `notebooks/03_priority_analysis.ipynb` reproduces every table and chart. No download needed.

Python 3.12 or newer. Run every command from the project root.

1. `python -m pip install -r requirements.txt`
2. **Fastest route (D3 only).** `data/processed/brfss2023_clean.parquet` is already in the repository. Open `notebooks/03_priority_analysis.ipynb` and choose **Restart kernel → Run All**. It rewrites `docs/d3_outputs/`, redraws the four charts in `figures/` and creates the git-ignored ML file.
3. **Optional ML extension.** After notebook 03, run `notebooks/04_ml_bonus.ipynb`. It stops if the frozen file's SHA-256 differs from `docs/d3_outputs/ml_data_contract.md` (see step 5). It is separate from the required D3 analysis.
4. **Full route.** Download the CDC file as described in `data/README.md` (sections 2 and 7), run `notebooks/01_data_preparation.ipynb` (about 1.2 GB read), then notebook 02, then notebook 03.
5. Check any rebuilt file against the SHA-256 values in `data/README.md`. A different pyarrow version can change the hash without changing the data; compare the shape and the key totals in `docs/d2_outputs/d2_sample_flow.csv` in that case.

The seed is fixed at 42 in every notebook; D2 and D3 use no randomness except the 1,000-row sample written by notebook 01.

## Team

| Member | Student ID | Role | GitHub |
|---|---|---|---|
| Vũ Tiến Dũng | ITDSIU25011 | Product Owner | [@harryvu9310](https://github.com/harryvu9310) |
| Mai Hoàng Gia Bảo | ITDSIU25005 | Data Engineer | [@Sleepzcalors](https://github.com/Sleepzcalors) |
| Lê Nguyễn Trúc Phương | ITDSIU25029 | Data Analyst | [@wwllpp](https://github.com/wwllpp) |
| Nguyễn Trần Phước Lộc | ITDSIU25020 | Visualisation Lead | [@LocDS2007](https://github.com/LocDS2007) |
| Huỳnh Bá Dũng | ITDSIU25012 | Reproducibility Lead | [@Alanriouss](https://github.com/Alanriouss) |
| Dương Minh Chính | ITDSIU25007 | Ethics and Privacy Officer; Machine Learning extension (optional bonus) | [@Uknow120](https://github.com/Uknow120) |

Some scripts and notebooks refer to roles by the proposal's codes: M1 Product Owner, M2 Data Engineer, M3 Data Analyst, M4 Visualisation Lead, M5 Reproducibility Lead, M6 Ethics and Privacy Officer (same order as the table above).

## Data

CDC Behavioral Risk Factor Surveillance System (BRFSS) 2023, combined landline and cell phone file: 433,323 adult respondents, 350 columns, of which 29 are kept.

| File | In the repository? | Why |
|---|---|---|
| Raw CDC file `LLCP2023.XPT` (1.2 GB) | No | Too large and public; download it and check the SHA-256 in `data/README.md` |
| `brfss2023_working.parquet` (8 MB, 433,323 × 29, raw CDC codes) | No | Rebuilt from the raw file by notebook 01 or `scripts/` |
| `brfss2023_clean.parquet` (9 MB, 425,106 × 47, written by notebook 02) | **Yes** | Input of notebook 03, so D3 and the charts run without the 1.2 GB download; SHA-256 in `data/README.md`, section 8 |
| `brfss2023_ml_frozen.parquet` (321,978 × 13) | No | Written by notebook 03 for the later machine-learning step; contract in `docs/d3_outputs/ml_data_contract.md` |

> Data source: Centers for Disease Control and Prevention (CDC), Behavioral Risk Factor Surveillance System (BRFSS) 2023.
> This analysis was produced by students of International University, VNU-HCM and has not been reviewed or endorsed by CDC, HHS or the U.S. Government.

## Limitations

Self-reported telephone survey; cross-sectional, so associations are not causes; "reported CVD" means already diagnosed, so it does not measure undiagnosed disease; complete-case selection; results describe adults in the 48 states and DC of the 2023 public file only.

## Responsible use and AI

The public BRFSS file has no names or direct identifiers; no attempt was made to identify respondents. Claude (Anthropic) was used as a coding and writing assistant; how, and how its output was checked, is recorded in [`docs/ai_use_note.md`](docs/ai_use_note.md).

<details>
<summary><b>Repository layout</b></summary>
<br>

```
README.md                    this file
LICENSE                      MIT for the team's code; CDC data stay under CDC's terms
CITATION.cff                 citation metadata (GitHub: "Cite this repository")
assets/                      README banner and key-result cards
requirements.txt             Python packages used (see the header of the file for the Python versions)
data/README.md               source, retrieval record, checksums, terms of use, decisions handed to analysis
data/lookup/                 state_lookup.csv: state FIPS -> name, USPS code, Census region (used in the D2 merge)
data/processed/              brfss2023_clean.parquet (tracked); other generated files are git-ignored
docs/                        variable dictionary, source verification, manifest, data profile; index in docs/README.md
docs/cdc/                    CDC calculated-variable documentation (PDF)
docs/d2_outputs/             D2 tables: data profile, cleaning log, sample flow, prevalence tables, integrity checks
docs/d3_outputs/             D3 tables: prevalence by risk count, logistic models, candidate table, sensitivity, ML data contract
figures/                     fig1 to fig4: the four D3 charts (written by notebook 03, section 6.2); ml_*: the ML figures (written by notebook 04)
docs/ai_use_note.md          how AI assistance was used (final, reviewed by the Ethics and Privacy Officer)
notebooks/01_data_preparation.ipynb       builds the working dataset from the CDC file (Data Engineer)
notebooks/02_d2_data_profiling_cleaning.ipynb   D2: profiling, cleaning log and five data manipulations; writes the clean dataset
notebooks/03_priority_analysis.ipynb      D3: survey-weighted prevalence, models, priority-group candidates, four charts
notebooks/04_ml_bonus.ipynb               optional ML extension (Logistic Regression, Random Forest); writes docs/ml_notes.md and figures/ml_confusion_matrix.*
scripts/                     01_verify_source.py, 02_build_working_dataset.py (used by notebook 01); make_d2_zip.py and make_d3_zip.py (pack the D2 and D3 submissions)
```

</details>

<details>
<summary><b>Deliverable status</b></summary>
<br>

| Step | Content | Where | Status |
|---|---|---|---|
| D1 | Proposal | Blackboard | submitted |
| D2 | Data and profiling: load and merge, data profile, cleaning log, five data manipulations | `notebooks/02_d2_data_profiling_cleaning.ipynb`, outputs in `docs/d2_outputs/` | submitted |
| D3 | Statistical relationship (risk factors and reported CVD), priority-group candidates, at least three charts, reproducibility package | `notebooks/03_priority_analysis.ipynb` (charts in section 6.2), outputs in `docs/d3_outputs/`, charts in `figures/` | submitted |
| D4 | Final report (PDF) and slides (PPTX) | Blackboard (not in this repository) | submitted on Blackboard (deadline 29 Nov 2026) |

</details>

## Citation

GitHub's **Cite this repository** button (from `CITATION.cff`) gives APA and BibTeX. BibTeX:


```bibtex
@misc{it135iu_topic15_2026,
  title        = {Prioritizing Cardiovascular Screening Outreach: A Survey-Weighted Analysis of CDC BRFSS 2023},
  author       = {Vũ, Tiến Dũng and Mai, Hoàng Gia Bảo and Lê, Nguyễn Trúc Phương and Nguyễn, Trần Phước Lộc and Huỳnh, Bá Dũng and Dương, Minh Chính},
  year         = {2026},
  howpublished = {IT135IU Introduction to Data Science, International University, VNU-HCM},
  url          = {https://github.com/Alanriouss/Intro_ds}
}
```

## License

Code and documentation: [MIT](LICENSE). The BRFSS data and the CDC documents in `docs/cdc/` remain under CDC's terms of use (`data/README.md`, section 4).
