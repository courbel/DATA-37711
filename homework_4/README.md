# Homework 4

Everything is in `homework_4.ipynb`. Problems 1 and 2 are answered. Problem 3 is not included.

- Problem 1: causal DAG explanations for the negative association between smoking and COVID-19 severity (collider bias from conditioning on hospitalization, confounding by age, measurement error in smoking status) and for the Berkeley admissions paradox (Simpson's paradox through department choice).
- Problem 2: why one might use the ATT instead of the ATE, a plug-in ATT estimator, the plug-in ATT on the LaLonde data with the tutorial's random forest outcome model, and a 95% bootstrap confidence interval, each compared with the AIPTW results in the [tutorial notebook](https://github.com/vveitch/causality-tutorials/blob/main/ATE_Estimation_with_Machine_Learning.ipynb).

The LaLonde data (NSW treated units and PSID controls, the same files the tutorial loads) are in `data/`.

## How to run

Requires Python 3.9+.

```bash
cd homework_4
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute homework_4.ipynb
```

The last command runs every cell from a fresh kernel (about two minutes on a laptop CPU, mostly the 300 bootstrap refits) and writes the executed notebook to `homework_4.nbconvert.ipynb`. To execute it in place instead, add `--inplace`. To work interactively, run `jupyter notebook homework_4.ipynb`.

A PDF copy of the notebook is in `homework_4.pdf`.
