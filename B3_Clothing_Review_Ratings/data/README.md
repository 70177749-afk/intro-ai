# Dataset: Women's E-Commerce Clothing Reviews (Task B3)

- **Source:** Kaggle (`nicapotato/womens-ecommerce-clothing-reviews`)
- **URL:** https://www.kaggle.com/datasets/nicapotato/womens-ecommerce-clothing-reviews
- **Shape:** 23,486 reviews × 10 columns; target: `Rating` (1–5)
- **File:** `Womens Clothing E-Commerce Reviews.csv`

## How to Download

Via Kaggle CLI (requires `~/.kaggle/kaggle.json`):
```bash
kaggle datasets download -d nicapotato/womens-ecommerce-clothing-reviews --unzip -p data/
```

Or via `kagglehub` in Python:
```python
import kagglehub
path = kagglehub.dataset_download("nicapotato/womens-ecommerce-clothing-reviews")
```
