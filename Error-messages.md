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

### Output path exists and was not written by bris
`FileExistsError: ... exists and was not written by bris (it has no .bris.json), so it is not replaced`

The path of a [[Zarr]] store is taken by something else, e.g. a directory with other data. bris only replaces stores that it wrote itself. Remove it, or check that `filename_pattern` holds a file name and not only a directory.

### Store cannot be converted
`ValueError: ... is not a forecast as bris stores it, and cannot be converted: ...`

`bris-convert` was given a store that is not as bris writes it (see [[Zarr]] and [[Converting Zarr stores]]); the message lists what is wrong with it.

`ValueError: ... has format version ..., and this bris reads stores up to version ...`

The store was written by a later version of bris. Convert it with that version.

### Torch Out Of Memory error
Slurm might be assigning a GPU that is already in use. Check `nvidia-smi`: if the top GPU (gpu 0) does not have almost all of its memory available, someone else is currently using it. PyTorch automatically uses GPU 0 as a default, which gives an Out of Memory error if it's in use. 

#### Fix
Request two GPUs from slurm and run `export CUDA_VISIBLE_DEVICES=1` to select the second one, which should be unused.

To verify, 
```
python -c "import torch; free, total = torch.cuda.mem_get_info(0); print(torch.cuda.get_device_name(0)); print(f'Free: {free / 1024**3:.2f} GB | Total: {total / 1024**3:.2f} GB')"
``` 

should return something like:
```
NVIDIA H200 NVL
Free: 139.30 GB | Total: 139.81 GB
```