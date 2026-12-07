# Dataset: Wine Reviews (WineEnthusiast) (Task B2)

- **Source:** Kaggle (`zynicide/wine-reviews`)
- **URL:** https://www.kaggle.com/datasets/zynicide/wine-reviews
- **Shape:** ~129,971 raw reviews × 14 columns (`winemag-data-130k-v2.csv`); target: `points` (80–100)
- **File:** `winemag-data-130k-v2.csv`

## How to Download

Via Kaggle CLI (requires `~/.kaggle/kaggle.json`):
```bash
kaggle datasets download -d zynicide/wine-reviews --unzip -p data/
```

Or via `kagglehub` in Python:
```python
import kagglehub
path = kagglehub.dataset_download("zynicide/wine-reviews")
```
