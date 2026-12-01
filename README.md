# Convex Optimization

Jupyter notebooks implementing convex optimization models in Python using **CVXPY**.

## Notebooks

- **[soft-marigin-svm.ipynb](./soft-marigin-svm.ipynb)** — Primal Soft-Margin SVM formulated as a convex quadratic program in CVXPY, benchmarked against scikit-learn's linear `SVC` on the Breast Cancer Wisconsin dataset (with convergence checks, `C` hyperparameter sweep, and 2D PCA decision boundary plots).
- **[Markowitz Mean-Variance.ipynb](./Markowitz%20Mean-Variance.ipynb)** — Markowitz mean-variance portfolio optimization in CVXPY using the OR-Library Hang Seng dataset (`data/port1.txt`), enforcing exact budget (`sum(w) = 1`) and long-only (`w >= 0`) constraints, with an efficient frontier and asset allocation trade-off analysis.

## Setup

Create a virtual environment and install dependencies:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Open either notebook in VS Code or Jupyter and select the `.venv` kernel.
