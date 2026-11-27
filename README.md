# Makemore Study

A character-level language modeling project in Python and PyTorch. The models learn character transitions from a dataset of names and use those probabilities to generate new names one letter at a time.

## Notebook

[Bigram language model](01-bigram.ipynb) explores the simplest setup, where the next-character distribution depends on a single preceding character.

## Run locally

From the repository root, create a Python 3.12 environment with [uv](https://docs.astral.sh/uv/) and start JupyterLab.

```sh
uv venv --python 3.12
uv pip install -r requirements.txt
uv run --no-project jupyter lab
```
