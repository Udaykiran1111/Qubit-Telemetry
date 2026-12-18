# QubitTelemetry

Can historical calibration data predict which physical qubits on IBM Heron
processors will be good at the next calibration, and does choosing qubits this way help real circuits?

**Status:** the data and analysis for the v1 paper are frozen at the state described in
[`docs/EVIDENCE_LEDGER.md`](docs/EVIDENCE_LEDGER.md). A second data-collection period (Jan - Mar 2027) is planned.

Read these first:

- [`docs/EVIDENCE_LEDGER.md`](docs/EVIDENCE_LEDGER.md) - every result, its value, the file it comes from, and what is *not* claimed
- [`docs/PREREGISTRATION.md`](docs/PREREGISTRATION.md) - the hardware test plan, committed before any job was submitted, with the list of deviations
- [`docs/KNOWN_ISSUES.md`](docs/KNOWN_ISSUES.md) - mistakes and weak points found in the earlier write-ups
- [`docs/DATA_GAPS.md`](docs/DATA_GAPS.md) - what was lost when the Railway database trial expired (calibration data 12 Aug - 7 Sep 2026)

## Main findings (short)

- An early model scored AUC 0.9993 because of leakage and duplicated rows; with a time-ordered split the score is about 0.90.
- In a 14-day walk-forward test, a random forest beats "same as last session" by 0.07 - 0.08 AUC, but beats a simple
  "share of past viable sessions" rule by only 0.006 - 0.015 on chips it has seen, and is worse on a chip it has not seen.
- In the pre-registered hardware test (3-qubit GHZ, 6 units over 2 dates) the Model B chain beat the median random chain by
  +0.029, and matched the chain chosen from IBM's same-day errors.

## What is in the repository

| Part | Where |
|---|---|
| Audited ML evaluation, saved results | `results/`, `analysis/notebooks/` (canonical notebooks listed in its README; older ones in `analysis/notebooks/archive/`) |
| Walk-forward comparison script (re-runnable) | `analysis/scripts/10_rolling_prospective_baselines.py` |
| Hardware analysis script (re-runnable) | `analysis/scripts/20_hardware_analysis.py` |
| Frozen models A (XGBoost), B and C (Random Forest), temporal 1/3/7/30-day models | `models/` |
| Hardware pilots 0 / 1 / 2 (exploratory) | `hardware/` |
| Confirmatory round: daily data, rankings, raw hardware results | `data/daily/`, `predictions/daily/`, `hardware/confirmatory_7day/` |
| Superseded code and files (kept, never deleted) | `archive/` |

## Re-running the paper's numbers

Tested with Python 3.13 (versions are pinned in `requirements.txt`).

```bash
pip install -r requirements.txt

# Hardware analysis (writes to a new folder; compare with results/hardware_confirmatory/)
python analysis/scripts/20_hardware_analysis.py --out-dir /tmp/hw_rerun

# Walk-forward comparison with baselines (about 2 minutes; compare with results/reproduction/)
python analysis/scripts/10_rolling_prospective_baselines.py --out /tmp/roll_rerun
```

On our re-run, `summary.txt` and `unit_table.csv` (hardware) and `rolling_summary.txt`, `rolling_summary.csv`
and `rolling_per_date_auc.csv` (walk-forward) were byte-identical to the committed files. The older Sep 4-6 and
temporal-window results cannot be re-run from raw data (it was lost); they are kept as saved result files.

Model A (XGBoost) and some archived notebooks also need `pip install -r requirements-modelA.txt`.

## Daily pipeline (no database)

`.github/workflows/collect_daily.yml` is scheduled for 06:00 UTC (GitHub may start scheduled runs late; observed
runs were between about 14:45 and 16:00 UTC). It needs the repository secrets `IBM_QUANTUM_TOKEN` and `IBM_INSTANCE`.

1. `src/collect_daily.py` reads IBM's calibration data and writes plain CSV files (write-once), with a SHA-256 in a meta file.
2. `src/rank_daily.py` ranks qubits with the frozen Models B and C using **only earlier days**.
3. The new files are committed to this repository, so the git history is the audit trail.

Hardware rounds run only by hand, from `.github/workflows/hardware_round.yml` (modes `dry-run`, `submit`, `collect`).
The selection file is committed before any job is submitted.

## Tests

```bash
pip install -r requirements.txt     # includes qiskit-ibm-runtime, which the collector imports even with --fake
python tests/test_features_equivalence.py   # live features == training features
python tests/test_hardware_select.py        # hardware chain selection
python tests/test_hardware_analysis.py      # hardware statistics
python tests/test_pipeline_offline.py       # collector + ranking on simulated backends (no IBM account needed)
```

## Integrity files

`docs/FILE_MAP.csv` lists the original path, the new path and a SHA-256 for every file from the two original
project folders. `MANIFEST.sha256` covers the static files (code, models, docs, results, raw backups, hardware
rounds), not the daily files, which have their own meta files. Text files are stored with LF line endings
(`.gitattributes`), so `sha256sum -c MANIFEST.sha256` works on Linux, macOS and Windows (Git Bash).

## How to cite

See `CITATION.cff`. A tagged release with a DOI will be added with the v1 preprint.

MIT License.
