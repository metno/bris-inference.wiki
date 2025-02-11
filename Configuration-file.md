## Overview

This documentation follows `main`.

Config file parsing is done using Facebooks [hydra](https://pypi.org/project/hydra-core/) library. Validation is done on start-up using a [json schema](https://github.com/metno/bris-inference/blob/main/bris/schema/schema.json).

## Sections

### Dates

```
start_date: 2023-11-24T12:00:00
end_date: 2023-11-24T18:00:00
```
Start and end date for the inference period. Will produce one forecast starting from each starting state in `[start_date : frequency : end_date]`, where `frequency` should match the time step of the model. `start_date` is optional and if not provided only one forecast from the starting state at `end_date` will be produced.

### Checkpoint

```
checkpoint_path: /lustre/storeB/project/nwp/bris/aram/ckpt/new-ref-SG-reduced-grid.ckpt
```

Absolute path to checkpoint file.

### Leadtimes

```
leadtimes: 12
```

Number of leadtimes (model time steps) in each forecast. Analysis is included in the forecast as leadtime 0. 

### Frequency

```
frequency: 6h
```
Frequency by which the inference dataset is sampled when sending data to the model. Useful for instance when using a 1h frequency dataset to run inference on a 6h time step model.

### Dataset
Anemoi-datasets recipe to open the inference dataset. Should match what was used to train the model. 'start', 'end' and 'frequency' will be adjusted using the above config options. Examples below:

#### Global input grid

```
dataset: /path/to/hres_2024120306.zarr
```

#### Stretched input grid

```
dataset:
  cutout:
    - dataset: /path/to/meps_2024120306.zarr
    - dataset: /path/to/hres_2024120306.zarr
  min_distance_km: 0
  adjust: all
```

- When using cutout the LAM dataset should always be first and the global dataset second.
- `min_distance_km` is not required. Should match configuration that was used to train model.
- `adjust: all` is required when combining two datasets with different length and variables.
- See https://anemoi.readthedocs.io/projects/datasets/en/latest/using/combining.html#combining-datasets for more info.

#### Multi-encoder / decoder
```
dataset:
  zip:
  - cutout:
    - dataset: /path/to/meps_2024120306.zarr
    - dataset: /path/to/hres_2024120306.zarr
    min_distance_km: 0
    adjust: all
  - dataset: /path/to/obs_2024120306.zarr
  adjust: ["start", "end"]    
```
`zip` is used to combine two datasets that do not match along the variable or coordinate dimensions along the time dimension. The example above combines a cutout dataset with an observation dataset.

## Hydra specifics

```
  datamodule:
    _target_: anemoi.training.data.dataset.NativeGridDataset
    _convert_: all
```

`_target_` refers directly to a function that should be called. `NativeGridDataset` is used for single encoder/decoder models. `ZipDataset` is used for multi-encoder/decoder models.

## Routing

```
routing:
  - decoder_index: 0
    domain_index: 0
    outputs:
      - netcdf:
          filename_pattern: meps_pred_%Y%m%dT%HZ.nc
          variables: [2t, 2d]
  - decoder_index: 0
    domain_index: 1
    outputs:
      - netcdf:
          filename_pattern: era_pred_%Y%m%dT%HZ.nc
          variables: [2t, 2d]
```

Where to route output. Domain_index refers to input dataset. In this example `domain_index: 1` refers to the global dataset.


### Undocumented

```
# If the user wants to release GPU cache and memory
# This option releases unused cached/memory used by torch
release_cache: True

# Determine how much the encoder and decoder is chunked
inference_num_chunks: 32

dataloader:
  batch_size: 1
  prefetch_factor: 2
  num_workers: 1
  pin_memory: True

hardware:
  num_gpus_per_node: 1
  num_gpus_per_model: 1
  num_nodes: 1
```
