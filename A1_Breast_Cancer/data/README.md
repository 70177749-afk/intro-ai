# Dataset: Breast Cancer Wisconsin (Diagnostic) (Task A1)

- **Source:** UCI Machine Learning Repository (ID: 17) / scikit-learn built-in dataset
- **URL:** https://archive.ics.uci.edu/dataset/17/breast+cancer+wisconsin+diagnostic
- **Shape:** 569 samples, 30 numeric features, binary target (`malignant` vs. `benign`)
- **Licence:** CC BY 4.0

## How to Load / Download

Option 1 (built-in via `scikit-learn`):
```python
from sklearn.datasets import load_breast_cancer
data = load_breast_cancer(as_frame=True)
```

Option 2 (via `ucimlrepo`):
```python
from ucimlrepo import fetch_ucirepo
dataset = fetch_ucirepo(id=17)
X = dataset.data.features
y = dataset.data.targets
```
