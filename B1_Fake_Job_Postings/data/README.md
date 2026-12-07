# Dataset: Real or Fake Job Posting Prediction (EMSCAD) (Task B1)

- **Source:** Kaggle (`shivamb/real-or-fake-fake-jobposting-prediction`)
- **URL:** https://www.kaggle.com/datasets/shivamb/real-or-fake-fake-jobposting-prediction
- **Shape:** 17,880 job postings, 17 input columns, binary target `fraudulent` (866 fraudulent, ~4.84%)
- **File:** `fake_job_postings.csv`

## How to Download

Via Kaggle CLI (requires `~/.kaggle/kaggle.json`):
```bash
kaggle datasets download -d shivamb/real-or-fake-fake-jobposting-prediction --unzip -p data/
```

Or via `kagglehub` in Python:
```python
import kagglehub
path = kagglehub.dataset_download("shivamb/real-or-fake-fake-jobposting-prediction")
```
