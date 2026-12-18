# Notebooks

**Canonical notebooks (cited by the paper and the evidence ledger):**

| Notebook | What it does |
|---|---|
| `01_model_b_7day_train_test.ipynb` | Trains Model B (13-19 Jul 2026) and tests it on 20 Jul - 11 Aug (AUC 0.8957) |
| `02_model_c_30_observed_dates_train.ipynb` | Trains Model C on all 30 observed dates |
| `train_models_B_C_RF_XGB_LOBO.ipynb` | Random forest vs XGBoost, leave-one-backend-out comparison for B and C |

The paper's walk-forward and hardware numbers do **not** come from notebooks. They come from the scripts
`analysis/scripts/10_rolling_prospective_baselines.py` and `analysis/scripts/20_hardware_analysis.py`,
which re-run from the raw files to byte-identical outputs.

**`archive/`** holds earlier, duplicated or superseded notebooks (exploratory work, the September
"sweet spot" experiments, the Level-2 hardware write-ups, and an empty scratch notebook). They are kept
for the record and are not used for any claim in the paper. Some need data that was lost
(see `docs/DATA_GAPS.md`).

**Known limitation:** several notebooks contain absolute local paths from the author's Windows computer
(for example `D:\Downloads\...`) in their code and saved outputs, so they will not run unchanged on
another machine. Change the path variables at the top of a notebook before running it. See
`docs/KNOWN_ISSUES.md`, issue 12.
