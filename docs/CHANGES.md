# What changed

1. Results sync: Exp 2 and 3 numbers in README, report and slides did not match the notebook. The notebook output (and a re-run) gives Exp 2 [[100,10],[4,16]] acc 0.892 / P 0.615 / R 0.800 / F1 0.696 and Exp 3 [[104,6],[14,6]] acc 0.846 / P 0.500 / R 0.300 / F1 0.375. Exp 1 matched. All docs now use these. Narrative changed accordingly (SC1 met by LR and RF; Exp 3 accuracy equals the all-PASS baseline).
2. X shapes (649,58) / (649,58) / (649,56) added to notebook (new cell), README, report, audit.
3. Typos: ">=31 tests" and "n_estimators z=100" are not present in the uploaded PDFs (they read ">= 3 tests" and "n_estimators=100"); verified, kept correct.
4. [VERIFY/INSERT] filled from the run: class counts, duplicates, ranges, outliers, EDA readings, CV, threshold sweep, group recall, edge-case output, sha256, licence (CC BY 4.0), DOI, candidate dataset sizes.
5. Remaining [USER_INPUT] tags: access date, library versions (pip freeze), team split/contributions, git log/commits, milestone dates, SC3 target confirmation, AI tool disclosure.
6. PDFs were regenerated from editable .docx files (same folder).
7. `_gitignore` renamed to `.gitignore`.
