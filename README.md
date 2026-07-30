# "A First Course in Causal Inference" in python
Python implementation of code snippets in Peng Ding's "First Course in Causal Inference" open textbook. 
translates (and depends on, for data) https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/ZX3VEV. 

## Notebook variants

Each directory contains the complete set of chapter notebooks and its own
`utils.py` helper:

- [`statsmodels/`](statsmodels/) preserves the original native Statsmodels
  (and other package) implementations.
- [`pyfixest/`](pyfixest/) provides native [PyFixest](https://pyfixest.org/)
  implementations. Regression code uses named pandas DataFrames and PyFixest
  formulas directly; it does not use an array-adapter layer.

The PyFixest notebooks were validated with PyFixest 0.60.0; install
`pyfixest>=0.60.0` before running them.
