# Dataset: Dry Bean Dataset (Task A3)

- **Source:** UCI Machine Learning Repository (ID: 602)
- **URL:** https://archive.ics.uci.edu/dataset/602/dry+bean+dataset
- **Shape:** 13,611 samples, 16 numeric shape features, 7-class target (`Dermason`, `Sira`, `Seker`, `Horoz`, `Cali`, `Barbunya`, `Bombay`)
- **Licence:** CC BY 4.0

## How to Download

```python
from ucimlrepo import fetch_ucirepo
dry_bean = fetch_ucirepo(id=602)
X = dry_bean.data.features
y = dry_bean.data.targets
```
