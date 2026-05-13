# Interpretable machine learning for forecasting well-integrity events

This repository contains the computational workflow accompanying the manuscript:

**Interpretable Machine Learning for Forecasting Well-Integrity Events**

The notebook reproduces the machine-learning analysis of well-level sustained casing pressure (SCP) and casing-vent flow (CVF) occurrence using the public tri-state well-integrity dataset of Lackey et al. (2021). The workflow benchmarks logistic regression, random forest, multilayer perceptron, XGBoost, LightGBM, and a physics-informed gray-box hybrid; evaluates discrimination, calibration, uncertainty, subgroup robustness, and sample efficiency; and generates the tables and figures reported in the manuscript.
The notebook writes all generated artefacts to `outputs/`, with subfolders for figures, tables, and intermediate data products.

## Data

The analysis uses the cleaned public tri-state well-integrity dataset released as supplementary data to:

Lackey, G., Rajaram, H., Bolander, J., Sherwood, O. A., Ryan, J. N., Shih, C. Y., Bromhal, G. S., & Dilmore, R. M. (2021). Public data from three US states provide new insights into well integrity. *Proceedings of the National Academy of Sciences of the United States of America*, 118(14), e2013894118.

Expected input filename:

```text
pnas.2013894118.sd01.csv
```

The raw dataset is not bundled in this repository. Place the CSV locally and update `INPUT_PATH` in the first code cell of the notebook, or use the Kaggle path shown in the notebook if running in Kaggle.

## Environment

Recommended: Python 3.10 or 3.11.

## Reproducing the analysis

1. Download the public CSV file `pnas.2013894118.sd01.csv` from the supplementary data of Lackey et al. (2021).
2. Open `interpretable-ml-for-forecasting-well-integrity.ipynb`.
3. In the first code cell, set `INPUT_PATH` to the local path of the CSV file.
4. Run the notebook from top to bottom.
5. Check the generated files under:

```text
outputs/figures/
outputs/tables/
outputs/data/
```

For Kaggle execution, attach the dataset to the notebook and make sure that `INPUT_PATH` points to the attached CSV file.

## Main outputs

The workflow generates manuscript-ready PDF/PNG figures, CSV tables, out-of-fold predictions, permutation-importance results, SHAP summaries, partial-dependence data, gray-box decomposition outputs, conformal-prediction diagnostics, and learning-curve summaries. 

## License

The repository code and documentation are released under the MIT License. The license does not apply to the third-party input dataset, which remains governed by its own publisher or repository terms.

## Citation

Please cite the accompanying manuscript and the original Lackey et al. (2021) dataset when using this repository. 

