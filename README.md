# Makemore Study

A notebook study of character-level language modeling through Andrej Karpathy’s [Neural Networks: Zero to Hero](https://github.com/karpathy/nn-zero-to-hero) course. This picks up after [micrograd-study](https://github.com/eduardoescamillasal/micrograd-study), moving from scalar backpropagation to training and sampling models with PyTorch.

## Course progress

| Part | Topic | Notebook |
| --- | --- | --- |
| 1 | Bigram language models and sampling | [Ready to start](01-bigram.ipynb) |
| 2 | Multilayer perceptron and train/dev/test splits | Planned |
| 3 | Activations, gradients, and batch normalization | Planned |
| 4 | Manual backpropagation through an MLP | Planned |
| 5 | Hierarchical context with a WaveNet-style model | Planned |

## Run locally

From the repository root, use [uv](https://docs.astral.sh/uv/) to create a Python 3.12 environment and launch JupyterLab.

```sh
uv venv --python 3.12
uv pip install -r requirements.txt
uv run --no-project jupyter lab
```

Open `01-bigram.ipynb` and code along with the [first makemore lecture](https://www.youtube.com/watch?v=PaCmpygFfXo). The [names dataset](https://github.com/karpathy/makemore/blob/master/names.txt) is available from the course author.
