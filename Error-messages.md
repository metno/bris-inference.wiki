## Overview

Common errors and what they might mean.

## Errors

### Incompatible anemoi-graphs version
`Error locating target 'anemoi.training.losses.nodeweights.GraphNodeAttribute'`

See https://github.com/metno/bris-inference/issues/99

### Incompatible anemoi-models version

```
"/home/larsfp/src/bris-inference/.tox/inference/lib/python3.12/site-packages/torch/nn/modules/module.py", line 1931, in __getattr__
[rank0]:     raise AttributeError(
[rank0]: AttributeError: 'GraphTransformerMapperBlock' object has no attribute 'layer_norm1'. Did you mean: 'layer_norm_mlp'?
```

### Problems running on Apple ARM

See https://github.com/metno/bris-inference/issues/85
