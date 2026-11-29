# Viva Q&A (numbers from the notebook run)

## Metrics
**Q: Why is FAIL the positive class and why recall first?**
A missed at-risk student gets no help; a false alarm costs a short check-in. So we rank recall first, then precision, with F1 as the balance.

**Q: Define precision, recall, F1 on your Experiment 1.**
TP 17, FP 9, FN 3, TN 101. Precision 17/26 = 0.654, recall 17/20 = 0.850, F1 = 2PR/(P+R) = 0.739.

**Q: Why not just report accuracy?**
549 of 649 students pass (84.6%). Predicting PASS for everyone scores 110/130 = 0.846. Experiment 3 scores 0.846 too (104 + 6 correct), so its accuracy shows no skill.

**Q: Did you meet your targets?**
Recall >= 0.80: yes for LR (0.850) and RF (0.800, exactly at target). F1 >= 0.75: no (LR 0.739, RF 0.696). 5-fold CV for LR gives F1 0.675 +/- 0.040, so we do not claim the F1 target.

**Q: One more false alarm fewer and LR would pass F1. Does that matter?**
With 8 false alarms F1 = 0.756, so the single-split gap is noise. But CV mean 0.675 says 0.739 was a good draw. One FAIL student moves recall by 0.05.

**Q: Why class_weight='balanced'? Why a 0.5 threshold?**
FAIL is 15% of the data; balanced weights stop the model ignoring it. 0.5 is the default and is too strict for a minority class: for Exp 3, threshold 0.3 raises recall from 0.300 to 0.800 but flags 42 of 130 (precision 0.381). That sweep ran on the test set, so it illustrates the trade-off only; the threshold should be chosen by CV.

## Leakage and G1 / G2
**Q: Where could leakage happen and what did you do?**
(1) G3 defines the target, so it is dropped from X. (2) StandardScaler is fitted on X_train only. (3) `get_dummies` runs before the split but uses only feature values, not y, so no label leakage. (4) Stratified split with `random_state=42`.

**Q: Are G1 and G2 leakage?**
Not strictly: they exist before G3. But they make the task easy (correlation with at_risk: G2 -0.592, G1 -0.563), so Exp 1 and 2 mostly show that earlier grades predict final grades. Exp 3 drops them to test early warning.

**Q: What does Experiment 3 show?**
Recall 0.300 (6 of 20), precision 0.500, F1 0.375, 14 FAIL students missed. CV recall 0.430 +/- 0.133. Without G1/G2 the remaining columns carry weak signal; best single non-grade signal is past failures (fail rate 0.093 at 0 vs 0.643 at 3, r = 0.380).

**Q: Why does RF not beat Logistic Regression?**
With G1/G2 present the problem is nearly linear ("last term's grade carries over"); we did not tune the forest. On this split LR is at least as good on every FAIL metric (F1 0.739 vs 0.696).

## Limitations
**Q: Biggest weakness of the evaluation?**
One 80/20 split with 20 FAIL students; one school context; no tuning; no ROC-AUC. CV and per-group checks are extras, not the headline.

**Q: Fairness result?**
LR recall: F 0.900 vs M 0.800; rural 1.000 vs urban 0.727. All 3 missed FAIL students are urban. Groups have 9 to 11 FAIL students, so it is a warning, not proof. Sensitive/proxy columns (sex, address, parental education, alcohol, family) are still in the model; removing them is future work.

**Q: Privacy and licence?**
CC BY 4.0 (UCI, DOI 10.24432/C5TG7T). No names or IDs, but age/sex/address/school can single out a minor, so the CSV is gitignored and the notebook runs privately.

**Q: Would you deploy it?**
No. At most, LR output is one input to a human conversation. Needed first: separate-cohort validation, CV-chosen threshold, per-group results, data-protection approval. Never for grading, ranking or discipline.

**Q: What bug did you find in testing?**
pandas raised `EmptyDataError` before our own empty-file check, so the message was not ours. `load_data` now catches it and raises `ValueError`; 9 of 9 edge-case tests pass.
