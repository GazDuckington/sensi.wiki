# Quickstart

1. Install
```sh
pip install sensi
```
2. Usage
```python
from sensi import read_log_likelihood, read_log_prior, predict_nbc

logprior = read_log_prior()
loglikelihood = read_log_likelihood()
text = "buruk"

print(predict_nbc(text, logprior, loglikelihood))
```