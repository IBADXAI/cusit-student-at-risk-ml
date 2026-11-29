# Predicting Students Who Need Academic Support

CUSIT | Programming for AI | Fall 2026 | Course coordinator: Syed Muhammad Mohuddin

**Team:** Abdul Arhum (16519), Ibad ur Rahman (16158), Rumman Arshad (16780)
**Repo:** `[INSERT GITHUB REPO URL]`

## What this project does
Classifies students from the UCI *Student Performance* dataset (Portuguese course, 649 records) as **at risk** (final grade `G3 < 10`) or **not at risk**, so a school's academic-support team could offer help earlier. It compares three experiments:

1. Logistic Regression baseline, all columns
2. Random Forest, all columns
3. Random Forest without `G1` and `G2` (early-warning scenario)

A prediction is a prompt for a human conversation. It is not a diagnosis and not an automatic decision about a student.

## Recorded results (FAIL class, one stratified 80/20 split, `random_state=42`)
| Experiment | Accuracy | Precision | Recall | F1 | Confusion matrix |
|---|---|---|---|---|---|
| 1 Logistic Regression, all columns | 0.908 | 0.654 | 0.850 | 0.739 | [[101, 9], [3, 17]] |
| 2 Random Forest, all columns | 0.892 | 0.750 | 0.450 | 0.562 | [[107, 3], [11, 9]] |
| 3 Random Forest, no G1/G2 | 0.854 | 0.667 | 0.100 | 0.174 | [[109, 1], [18, 2]] |

Matrix layout: `[[true PASS, false alarm], [missed FAIL, caught FAIL]]`. The test set has 20 FAIL students, so one student changes recall by 0.05. Treat these numbers as indicative, not final. Our targets were FAIL recall >= 0.80 and F1 >= 0.75: Experiment 1 meets the recall target and misses the F1 target (0.739).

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
- Licence: `[VERIFY / INSERT FROM UCI PAGE]`
- Access date: `[VERIFY / INSERT DATE YOU DOWNLOADED IT]`
- Put `student-por.csv` (semicolon-separated) next to the notebook. If it is missing, `download_data()` tries the UCI zip and falls back to a clear manual-download message.
- The CSV is in `.gitignore`. Only commit a copy if the licence allows redistribution.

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
The last notebook cell runs `run_edge_case_tests()`: empty file, header-only file, missing `G3`, wrong separator, grade out of range, text grade, unknown `drop_columns` entry, single-class data. Expected final line: `Edge-case tests passed: 9 of 9`.

## Known limitations
- One dataset, one school context, one 80/20 split with only 20 FAIL students in the test set.
- Experiment 3 has FAIL recall of 0.100, so it is not a usable early-warning model yet.
- `sex`, `age`, `address` and family columns are sensitive or act as proxies. Check per-group results before any real use.
- No imputation step: the dataset has no missing values, so none was needed.

## Ethics and privacy
No names or IDs of real students are in the data or the repo. Keep the file private. Use predictions only to offer support, never to punish, label or rank students.

## AI-tool disclosure
`[CONFIRM with course instructions, then edit]` An AI assistant (Claude, Anthropic) helped edit the documentation and suggest input checks and tests. The team ran the code on the real dataset and checked all numbers against its own output.

## References
See the technical report in `docs/` for the full reference list.
