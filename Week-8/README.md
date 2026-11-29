# Week 8: Scaled Dot-Product and Multi-Head Attention

This project demonstrates scaled dot-product attention and a simple
multi-head attention layer implemented with PyTorch. It creates random
query, key, value, and input tensors, runs both examples, and prints their
attention weights and output shapes.

## Requirements

- Python 3
- PyTorch, listed in `requirements.txt`

## Setup

From the `Week8` directory, install the dependency:

```powershell
python -m pip install -r requirements.txt
```

## Run

From the `Week8` directory:

```powershell
python main.py
```

Or, from the workspace root:

```powershell
python .\Week8\main.py
```

## What the script demonstrates

- `scaled_dot_product_attention(Q, K, V, causal=False)` computes scaled
  attention scores, applies softmax, and returns the output and attention
  weights. Set `causal=True` to mask future positions.
- `MultiHeadAttention(embed_dim, num_heads)` projects the input into query,
  key, and value tensors, applies attention across multiple heads, and
  projects the combined result.

The sample uses tensors shaped `(1, 3, 4)` for query, key, and value. The
multi-head example uses an embedding dimension of `8` and `2` heads. Because
the inputs and layer parameters are randomly initialized, printed values
vary between runs.
