# Regularized Regression Comparison — Ridge vs. Lasso

Compares Ridge and Lasso regression against a plain linear regression baseline for predicting fuel economy from vehicle specs.

## Dataset

`mtcars.csv` — the classic mtcars dataset: mpg, cylinders, displacement, horsepower, weight, quarter-mile time, and other specs for 32 car models.

## Approach

- Fit a plain linear regression baseline.
- Compared Ridge and Lasso regression, tuning the regularization strength (`alpha`) via grid search to minimize mean squared error.
- Compared coefficient behavior across the three models — notably how Lasso drives some coefficients to zero for feature selection, while Ridge shrinks them without eliminating them.

## Files

| File | Description |
|---|---|
| `regression2.ipynb` | Full notebook — baseline, Ridge, Lasso, grid search tuning, comparison |
| `mtcars.csv` | mtcars dataset |

## Run it

```bash
pip install pandas numpy scikit-learn
jupyter notebook regression2.ipynb
```
