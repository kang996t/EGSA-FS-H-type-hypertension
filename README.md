# EGSA-FS: H-type hypertension classification without homocysteine as an input

Supplementary source code for the manuscript **Explanation-Guided Surrogate-Assisted Feature Selection for H-Type Hypertension Classification Without Homocysteine as an Input**.

This package contains the implementation used for the reported feature selection and classification experiments, its supporting preprocessing and ranking modules, and aggregate experimental results. The clinical data are not publicly distributed because of patient privacy and confidentiality restrictions. The package contains neither patient-level data nor fitted clinical models, per-patient predictions, or individual explanation values.

## Contents

| Analysis | Source |
| --- | --- |
| Input construction and feature grouping | `support/data_support/prepare_stacking_data.py` |
| Fold-specific SHAP/LIME ranking and shared splits | `support/ranking/nested_ranking/run_experiment.py` |
| Fixed-five ranking reference and inner scoring | `support/ranking/top5_reference/run_top5.py`, `experiments/run_fixed_five.py` |
| Initial search and candidates outside the top-15 pool | `experiments/ranked_search.py`, `experiments/open_swap.py` |
| EGSA-FS and search-module comparisons | `experiments/guided_swap.py` |
| Seven optimization methods | `experiments/optimizer_comparison.py` |
| Hcy input control, classifiers and conventional feature selection | `experiments/paper_checks.py` |
| Variable-size search and frequency aggregation | `experiments/sparse_frequency.py` |
| Feature count and training sample size | `experiments/paper_sensitivity.py` |
| SHAP, partial dependence, logistic regression and statistical checks | `experiments/paper_interpretation.py`, `experiments/check_statistics.py` |
| Experiment-based plots | `experiments/paper_figures.py`, `experiments/plot_search_comparison*.py` |

The implementation label `guided_diverse_starts` denotes EGSA-FS; `Proposed` denotes the same method in the seven-optimizer comparison. The ranking and fixed-five reference stages are supporting stages for regenerating the original shared evaluations; their earlier experimental arms are not additional claims of the manuscript. The same cohort was used in method development; these experiments are internal comparisons, not an external validation.

## Environment

The recorded environment used Python 3.12 and CPU inference. Install the recorded direct dependencies in a separate environment:

```bash
python3.12 -m venv .venv
# Activate the environment (Windows: .venv\Scripts\activate)
source .venv/bin/activate
python -m pip install -r requirements-egsa-fs.txt
```

Versions in the requirements file are those recorded in the original archive. A compatible environment and the exact checkpoint are needed for numerical reproduction. Availability of all packages across operating systems has not been verified.

Obtain the TabPFN v2.5 classifier checkpoint independently from the official TabPFN distribution, subject to its access and license terms. Place it at:

```text
experiments/models/tabpfn-v2.5-classifier-v2.5_default.ckpt
```

Required SHA-256:

```text
5d7170e2d3af01f9c501bb09ec3bd12e9944f8604de18002c647873c6ec04a12
```

The model weights are not included. Third-party libraries are installed through their respective distributions and remain subject to their own licenses. The continuous PSO, GWO, WOA and SSA update implementations retain their methodological attribution in `support/data_support/optimizers/optimizers.py`.

## Private inputs (required for full reproduction)

Only researchers with appropriate authorization to access the original clinical data should run the clinical pipeline. Place the two original workbooks in the following locations, using these file names:

```text
support/data_support/inputs/raw_clinical.xlsx       # sheet: all_info
support/data_support/inputs/processed_clinical.xlsx # sheet: Sheet1
```

The preparation script expects the original workbook columns and row alignment. It reconstructs the candidate matrix (300 rows, 52 encoded predictors plus target, 47 feature groups) from the raw measurements and the processed workbook's column ordering. The original feature/group layout is recorded in `support/data_support/clinical/feature_schema_reference.json`, which contains names and group membership only. Training-set imputation, clipping, scaling, and model fitting are performed by the subsequent experiment code.

All files generated from clinical inputs, including fold checkpoints, source-row mapping, prediction tables, fitted-model artifacts, and SHAP or transformed/raw value arrays, must remain private unless separately authorized for disclosure. Do not share the complete working directory after running the experiments.

## Reproduce the experiments

From the package root, after installing dependencies and placing the authorized workbooks and checkpoint:

```bash
python run_experiments.py --jobs 2
```

The entry point runs the following stages in order. They may also be executed individually in a fresh working copy:

```bash
python support/data_support/prepare_stacking_data.py --raw support/data_support/inputs/raw_clinical.xlsx --processed support/data_support/inputs/processed_clinical.xlsx --output support/data_support/clinical/data
python support/ranking/nested_ranking/run_experiment.py
python support/ranking/nested_ranking/finalize_parallel_run.py
python support/ranking/nested_ranking/analyze_results.py
python support/ranking/top5_reference/run_top5.py
python experiments/run_fixed_five.py --output experiments/fixed_five_results --jobs 2
python experiments/analyze_results.py experiments/fixed_five_results --fixed
python experiments/ranked_search.py --jobs 2
python experiments/open_swap.py --jobs 2
python experiments/guided_swap.py --jobs 2
python experiments/optimizer_comparison.py --jobs 2
python experiments/paper_checks.py
python experiments/sparse_frequency.py
python experiments/paper_sensitivity.py
python experiments/paper_interpretation.py
python experiments/check_statistics.py
```

To regenerate experiment-based plots after the analyses complete, run:

```bash
python experiments/paper_figures.py
python experiments/plot_search_comparison.py --compute
python experiments/plot_search_comparison_montage.py --compute --seven-optimizers
```

These scripts write outputs to local experiment directories. The saved manuscript results in `reported_results/` are separate from working outputs and are not used for fitting or search. Several scripts check the input, model and source hashes and support checkpoint-based continuation. Because the distribution uses portable paths and a reduced set of supporting files, regenerate manifests and checkpoints in the public directory rather than copying the original private run manifests into it.

The full workflow is computationally demanding. The original nested ranking stage and fixed-five reference stages may require substantially more time than the final surrogate-assisted search.

## Results included

`reported_results/` contains the archived fold-level and aggregate scores, selection frequencies, and regression and global importance summaries. These are unchanged numerical exports from the original experiments. The EGSA-FS mean outer-fold AUROC is 0.9620 (SD 0.0235), matching the manuscript. No per-patient records are included.

The empirical background examples and individual model explanations are generated locally from the authorized cohort and are not distributed here.
