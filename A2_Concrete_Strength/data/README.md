# Dataset: Concrete Compressive Strength (Task A2)

- **Source:** UCI Machine Learning Repository (ID: 165)
- **URL:** https://archive.ics.uci.edu/dataset/165/concrete+compressive+strength
- **Shape:** 1,030 samples, 8 numeric features, continuous target (`Concrete compressive strength` in MPa)
- **Licence:** CC BY 4.0

## How to Download

```python
from ucimlrepo import fetch_ucirepo
concrete = fetch_ucirepo(id=165)
X = concrete.data.features
y = concrete.data.targets
```
