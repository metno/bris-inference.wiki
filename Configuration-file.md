## Overview

Config file parsing is done using Facebooks [hydra](https://pypi.org/project/hydra-core/) library. Validation is done on start-up using a [json schema](https://github.com/metno/bris-inference/blob/main/bris/schema/schema.json).

## Sections

### Defaults - pre v0.1.1:

```
defaults:
  - override hydra/job_logging: none
  - override hydra/hydra_logging: none
  - _self_
```
Hydra logging options.

### Dates

```
start_date: 2023-11-24T12:00:00
end_date: 2023-11-24T18:00:00
```

### Checkpoint

```
checkpoint_path: /lustre/storeB/project/nwp/bris/aram/ckpt/new-ref-SG-reduced-grid.ckpt
```

Absolute path to checkpoint file.

### Leadtimes

```
leadtimes: 12
```

### Timestep

```
timestep: 6h
```

### Deterministic

```
deterministic: True
```

### Datasets - pre v0.1.1:

```
lam_dataset: ${hardware.paths.data}${hardware.files.lam_dataset}
global_dataset: ${hardware.paths.data}${hardware.files.global_dataset}
```

Variables to refer to dataset path in config. Name is not used by Bris.

### Datasets - Post v0.1.1:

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

#### Multi-encoder / decoder

TODO

## Hydra specifics

```
  datamodule:
    _target_: anemoi.training.data.dataset.NativeGridDataset
    _convert_: all
```

`_target_` refers directly to a function that should be called.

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

  read_group_size: 1 #Do not change this, not implemented properly

  predict:
    cutout:
      - dataset: ${lam_dataset}
        start: ${start_date}
        end: ${end_date} 
      - dataset: ${global_dataset}
        start: ${start_date}
        end: ${end_date} 
        rename: 
          q_600 : tp  # tp does not exist in the global dataset. tp is diagnostic, rename is sufficient
    min_distance_km: 0
    adjust: all 

  datamodule:
    _target_: anemoi.training.data.dataset.NativeGridDataset
    _convert_: all

hardware:
  paths:
    data: /lustre/storeB/project/nwp/bris/datasets/
  files:
    lam_dataset: aifs-meps-2.5km-2020-2024-6h-v6.zarr
    global_dataset: aifs-od-an-oper-0001-mars-n320-2023-2024-6h-v2.zarr
    dataset_obs: name_of_dataset

  num_gpus_per_node: 1
  num_gpus_per_model: 1
  num_nodes: 1

model:
  _target_: bris.model.BrisPredictor
  _convert_: all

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
