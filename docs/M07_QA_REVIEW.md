# M07 - Random Forest QA Review
Tanggal audit: 2026-12-12

Status: Technical review completed.

HASIL PEMERIKSAAN
Training donors: 231
Testing donors: 58
Sample overlap: 0
Donor overlap: 0
OOF fold agreement: 231/231
Frozen split seed: 2026
Normalization: per-sample logCPM
Feature selection: training fold only
Random Forest: 1000 trees
Test evaluation: after model freeze

HASIL TESTING
Accuracy: 0.8103448
Balanced accuracy: 0.6314935
Sensitivity: 0.9772727
Specificity: 0.2857143
ROC-AUC: 0.8327922
PR-AUC: 0.9381659

LIMITATIONS
Low specificity and imbalanced classes.
AgeSex baseline fallback not independently verified.
No external cohort validation.
Exploratory model, not clinical diagnosis.
Formal team QA approval pending.
