# Dataset: XSum (Extreme Summarisation) (Task C2)

- **Source:** Hugging Face Datasets (`EdinburghNLP/xsum`)
- **URL:** https://huggingface.co/datasets/EdinburghNLP/xsum
- **Size:** 226,711 BBC articles with one-sentence summaries (204k train / 11k validation / 11k test). This task samples 20,000 train, 1,000 validation, and 1,000 test articles with a fixed random seed.

## How to Load

```python
from datasets import load_dataset
xsum = load_dataset("EdinburghNLP/xsum")
```
