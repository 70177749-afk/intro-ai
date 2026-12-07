# Dataset: OPUS-100 English–Urdu (`en-ur`) (Task C1)

- **Source:** Hugging Face Datasets (`Helsinki-NLP/opus-100`, config `en-ur`)
- **URL:** https://huggingface.co/datasets/Helsinki-NLP/opus-100
- **Pretrained Model Reference:** https://huggingface.co/Helsinki-NLP/opus-mt-en-ur
- **Size:** ~753,913 training pairs, 2,000 validation pairs, 2,000 test pairs (cleaned 50k–100k subset used for training Model 1)

## How to Load

```python
from datasets import load_dataset
en_ur = load_dataset("Helsinki-NLP/opus-100", "en-ur")
```
