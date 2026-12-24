# Airline passenger satisfaction: full notebook and extended output

Supporting material for a practical report on passenger satisfaction (COM711, Assessment 1). The report cites this repository as Roche (2026).

## Contents

| File | What it is |
|---|---|
| `COM711_A1_Airline_Satisfaction_Logistic_v3.ipynb` | The full Python notebook, every cell with its output, run from cold on 24 December 2026 |
| `COM711_A1_Full_Appendices_and_Notebook_Output.pdf` | The full appendices (18 pages): dataset, regression output, model performance, distance test, every notebook cell and chart |

## Data

Klein, T.J. (2020) *Airline passenger satisfaction* [Data set]. Kaggle. https://www.kaggle.com/datasets/teejmahal20/airline-passenger-satisfaction

The data files are not included here. Download `train.csv` and `test.csv` from Kaggle.

## How to run

1. Python 3.11 or later with pandas, numpy, statsmodels, scikit-learn and matplotlib.
2. Put `train.csv` and `test.csv` beside the notebook, or run in Google Colab, where cell 1 downloads them with `kagglehub`.
3. Restart and Run All. The outputs should match the ones saved in the notebook.
