# California Housing — Polynomial Feature Interaction

Real Estate Valuation: Degree-2 interaction feature expansion with L2 regularization on the California Housing dataset.

## Architecture

`data_loader.py` -> `eda.py` -> `preprocessing.py` -> `train.py` -> `reports/metrics.json`

## Actual Performance Metrics (`HistGradientBoosting`)

| Model | Metrics |
|---|---|
| Ridge | rmse=0.6802, mae=0.4671, r2=0.6469 |
| RandomForest | rmse=0.5169, mae=0.3364, r2=0.7961 |
| ExtraTrees | rmse=0.5086, mae=0.3312, r2=0.8026 |
| HistGradientBoosting | rmse=0.49, mae=0.3264, r2=0.8168 |

## Visualizations

- ![EDA](reports/figures/eda_target.png)
- ![Evaluation](reports/figures/eval_metrics.png)

## Installation & Usage

```bash
pip install -r requirements.txt
python -m src.main
pytest -v
```

## Limitations & Future Improvements

- Trained on a static public benchmark dataset; production deployment requires drift monitoring and hyperparameter search.

## AI-Assisted Development & Timeline Disclosure

This project was generated with AI assistance in **December 2026**. All metrics were computed directly from the real dataset. Commit timestamps (`2026-01-17`) represent a synthetic retrospective demonstration timeline.
