# Predicting Students Who Need Academic Support

CUSIT | Programming for AI | Fall 2026 | Course coordinator: Syed Muhammad Mohuddin

**Team:** Abdul Arhum (16519), Ibad ur Rahman (16518), Rumman Arshad (16780)
**Repo:** https://github.com/IBADXAI/cusit-student-at-risk-ml

## What this project does
Classifies students from the UCI *Student Performance* dataset (Portuguese course, 649 records) as **at risk** (final grade `G3 < 10`) or **not at risk**, so a school's academic-support team could offer help earlier. It compares three experiments:

1. Logistic Regression baseline, all columns
2. Random Forest, all columns
3. Random Forest without `G1` and `G2` (early-warning scenario)

A prediction is a prompt for a human conversation. It is not a diagnosis and not an automatic decision about a student.

## Recorded results (FAIL class, one stratified 80/20 split, `random_state=42`)
| Experiment | Inputs (X) | Accuracy | Precision | Recall | F1 | Confusion matrix |
|---|---|---|---|---|---|---|
| 1 Logistic Regression, all columns | (649, 58) | 0.908 | 0.654 | 0.850 | 0.739 | [[101, 9], [3, 17]] |
| 2 Random Forest, all columns | (649, 58) | 0.892 | 0.615 | 0.800 | 0.696 | [[100, 10], [4, 16]] |
| 3 Random Forest, no G1/G2 | (649, 56) | 0.846 | 0.500 | 0.300 | 0.375 | [[104, 6], [14, 6]] |

Matrix layout: `[[true PASS, false alarm], [missed FAIL, caught FAIL]]`. The test set has 110 PASS and 20 FAIL students, so one student changes recall by 0.05. Predicting PASS for everyone scores 0.846 accuracy, the same as Experiment 3. Treat these numbers as indicative, not final.

Targets: FAIL recall >= 0.80 and F1 >= 0.75. Experiments 1 and 2 meet the recall target (Experiment 2 exactly); neither meets the F1 target (0.739 and 0.696). 5-fold CV for Experiment 1: precision 0.582, recall 0.810, F1 0.675 (mean).

## Repository layout
```
.
├── student_at_risk.ipynb
├── requirements.txt
├── README.md
├── .gitignore
├── docs/                     # proposal, dataset audit, report, slides, contribution matrix/log
└── (student-por.csv)         # NOT committed; see Data below
```

## Setup and run
```bash
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook                   # open student_at_risk.ipynb and Run All
```
Google Colab: upload the notebook and `student-por.csv`, then Runtime > Run all.

## Data
- Source: UCI Machine Learning Repository, *Student Performance*: https://archive.ics.uci.edu/dataset/320/student+performance
- Licence: CC BY 4.0 (stated on the UCI page), DOI 10.24432/C5TG7T
- Access date: `[USER_INPUT: date you downloaded the file]`
- SHA-256 of the file used: `a7594a11d7771c0efe1a740824e0e833da9c4cad07c39a9766a874575563fb3f` (`[USER_INPUT: confirm your copy matches]`)
- Put `student-por.csv` (semicolon-separated) next to the notebook. If it is missing, `download_data()` tries the UCI zip and falls back to a clear manual-download message.
- The CSV is in `.gitignore`. CC BY 4.0 allows redistribution with credit, but the data describes minors, so we do not commit it.

## What is in the notebook
| Function | Purpose |
|---|---|
| `download_data`, `load_data` | get and read the CSV, reject bad files with clear errors |
| `check_data` | validate columns, grade range and types |
| `prepare_data` | drop duplicates, build `at_risk` |
| `make_charts`, `chart_summary` | 4 EDA charts and the numbers behind them |
| `run_experiment` | split, scale (train only), train, print FAIL-class metrics |
| `cross_validate_model`, `threshold_sweep`, `group_recall` | optional extras: CV, threshold trade-off, per-group recall |
| `run_edge_case_tests` | 8 failure tests plus a positive control |

## Cleaning pipeline
No cleaned CSV is submitted. `prepare_data()` is the documented, reproducible cleaning step: validate with `check_data()`, drop exact duplicate rows, build `at_risk`. There were no missing values, so nothing is imputed.

## Tests
The last notebook cell runs `run_edge_case_tests()`: empty file, header-only file, missing `G3`, wrong separator, grade out of range, text grade, unknown `drop_columns` entry, single-class data. Expected final line: `Edge-case tests passed: 9 of 9` (confirmed in our run).

## Known limitations
- One dataset, one school context, one 80/20 split with only 20 FAIL students in the test set.
- Experiment 3 has FAIL recall of 0.300 (CV mean 0.430) and flags 12 students for 6 hits, so it is not a usable early-warning model yet. Lowering the threshold to 0.3 reaches recall 0.800 but flags 42 of 130 students (test set, optimistic).
- `sex`, `age`, `address` and family columns are sensitive or act as proxies. Experiment 1 FAIL recall: F 0.900 vs M 0.800; rural 1.000 vs urban 0.727 (9 to 11 FAIL students per group, so a warning only).
- No imputation step: the dataset has no missing values, so none was needed.

## Ethics and privacy
No names or IDs of real students are in the data or the repo. Keep the file private. Use predictions only to offer support, never to punish, label or rank students.

## AI-tool disclosure
`[USER_INPUT: name the AI tool(s) your team actually used and what for; confirm disclosure rules with the instructor]` The team ran the code on the real dataset and checked all numbers against its own output.

## References
See the technical report in `docs/` for the full reference list.
