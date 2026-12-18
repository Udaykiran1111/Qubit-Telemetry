# Evidence ledger

Status: **file** = read from a saved result file; **reproduced** = recomputed from raw data in the audit;
**audit** = computed in the Nov 2026 audit, reproduction script still to be added to `analysis/scripts/`.

## Machine learning

| Result | Value | Source | Status |
|---|---|---|---|
| First model (rejected: leakage + duplicate rows) | AUC 0.9993 | `docs/README_original_ibm_quantum.md` | author-reported |
| Model A leave-one-backend-out (XGBoost) | 0.8747 / 0.9435 / 0.8939, mean 0.9040 | `results/ml_evaluation/lobo_results.csv` | file |
| Model A future-date holdout (3 Jan 2026) | 0.8292 / 0.9159 / 0.8487 | `results/ml_evaluation/jan03_holdout_results.csv` | file |
| Model B / C leave-one-backend-out (Random Forest) | 0.8853 / 0.8838 | `results/ml_evaluation/model_b_c_mean_auc_comparison.csv` | file; C reproduced |
| Model B temporal holdout (Jul 20 - Aug 11) | AUC 0.8957 | `analysis/notebooks/01_model_b_7day_train_test.ipynb` | reproduced |
| Temporal windows 1/3/7/30 d, LOBO mean AUC | 0.8918 / 0.8766 / 0.8701 / 0.8939 | `results/temporal_sweet_spot/temporal_sweet_spot_selected_window_summary.csv` | file |
| Prospective AUC, Sep 4-6, windows 1/3/7/30 d | 0.888 / 0.895 / 0.899 / 0.900 | `results/temporal_sweet_spot/temporal_sweet_spot_all_prospective_predictions.csv` | audit |
| Top-10 precision on Sep 4-6 (base rate 0.62) | 0.91 - 0.96 | same file | audit |
| Persistence baseline (yesterday's label) | AUC 0.84 - 0.87 | `data/raw/railway_backups/` and the Sep 4-6 files | audit |
| Model A live, Jul 13-18 | AUC about 0.864 | `results/ml_evaluation/live_validation.csv` | audit |

## Hardware (IBM Quantum, 3-qubit GHZ circuits)

| Experiment | Design | Source | Status |
|---|---|---|---|
| Pilot 0 (Fez, Model A vs random) | 1 model run, 10 random | `hardware/pilot0_fez_model_a/` | file |
| Pilot 1 (Aug 23): Models A, B, C vs 3 random controls, 3 backends | 256 shots, one run per cell | `hardware/pilot1_abc_aug23/final_hardware_results.csv` | file |
| Pilot 2 (Sep 8-9): 30-day model chain vs 10 random chains, 3 backends | 11 circuits per backend, 256 shots | `hardware/pilot2_temporal_sep8/evaluation_original/hardware_all_loaded.csv` | file |
| Pilot 2 outcome | Sweet-spot ranked 3rd, 1st, 5th of 11 (Fez, Kingston, Marrakesh) | same file | audit |
| Predicted viability vs measured fidelity (33 circuits) | within-backend Spearman rho = +0.39, p = 0.025 (exploratory) | same file + Sep 6 predictions | audit |

## Walk-forward comparison with simple baselines (re-runnable)

Script: `analysis/scripts/10_rolling_prospective_baselines.py`. Data: `data/raw/railway_backups/backup_calibration_history_20260811_1706.csv`
(13,980 rows, 30 dates, 13 Jul - 11 Aug 2026). 14 test days (29 Jul - 11 Aug). Unit = test day; block bootstrap (block 3, 2,000 draws).
Outputs: `results/reproduction/rolling_summary.txt`, `rolling_summary.csv`, `rolling_per_date_auc.csv`. Status: **reproduced** (re-run gives byte-identical files).

| Result (mean AUC over 14 days) | Seen chips | Held-out chip |
|---|---|---|
| Random forest, 14-day window | 0.9143 [0.8955, 0.9333] | 0.8756 |
| Random forest, 7-day window | 0.9135 [0.8945, 0.9328] | 0.8725 |
| History mean (share of past viable sessions) | 0.8990 [0.8893, 0.9063] | 0.8866 |
| Recent-3 mean | 0.8834 | 0.8769 |
| Logistic regression, 7-day window | 0.8706 | about 0.83 - 0.84 |
| Persistence (previous session) | 0.8355 [0.7849, 0.8866] | 0.8338 |

Random forest minus history mean (computed from `rolling_per_date_auc.csv`, same block bootstrap; not saved as a file): seen chips +0.0057 / +0.0079 / +0.0145 / +0.0153
for windows 1 / 3 / 7 / 14 days; held-out chip -0.0138 / -0.0177 / -0.0142 / -0.0110. Status: **audit**.

## Confirmatory hardware round (pre-registered, `docs/PREREGISTRATION.md`)

Script: `analysis/scripts/20_hardware_analysis.py`. Outputs: `results/hardware_confirmatory/`. Status: **reproduced** (summary and unit table byte-identical on re-run).
Pre-registered units: 27 and 29 Nov 2026 x 3 chips = 6 units (the 28 Nov round was not run, see PREREGISTRATION section 9).

| Result | Value |
|---|---|
| H1: Model B chain minus median of 11 random chains, mean over 6 units | +0.0286, 95% interval +0.0145 to +0.0452, exact one-sided sign-flip p = 0.0156 (smallest possible for 6 units) |
| Same, at date level (2 dates) | +0.0286, interval +0.0234 to +0.0339, p = 0.25 (smallest possible for 2 dates) |
| H2: Model B minus chain chosen from today's errors | -0.0007, interval -0.0127 to +0.0117 (inside the -0.02 margin) |
| Model B minus yesterday's-errors chain / history-viable chain / Model C | +0.0057 / -0.0031 / -0.0026 |
| Sensitivity, adding the non-pre-registered 30 Nov round (9 units) | +0.0276, interval +0.0178 to +0.0394, p = 0.0020 |

## Not claimed

- That a trained model beats simple rules (history mean, yesterday's errors, today's errors). In the walk-forward test the gain over the history mean is small and
  negative on a held-out chip; on hardware the Model B chain only matched the error-based and history-based chains.
- That any training window is optimal.
- Anything from the September window experiments beyond the saved result files (the raw data for 12 Aug - 7 Sep was lost, `DATA_GAPS.md`).
- That the hardware result holds beyond 3 chips, 2 pre-registered dates and one 3-qubit GHZ circuit. The live feature history at hardware time was only 2-4 sessions.

See `KNOWN_ISSUES.md`.
