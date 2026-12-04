## Overview

This documentation follows `main`. Full config examples for select cases can be found in the [config folder](https://github.com/metno/bris-inference/tree/main/config). 

Config file parsing is done using Facebooks [hydra](https://pypi.org/project/hydra-core/) library. Validation is done on start-up using a [json schema](https://github.com/metno/bris-inference/blob/main/bris/schema/schema.json).

Sections of the config follows.

## Dates

```
start_date: 2023-11-24T12:00:00
end_date: 2023-11-24T18:00:00
```
Start and end date for the inference period. One forecast will be produced from each starting state in `[start_date : frequency : end_date]`, where `frequency` should match the time step of the model. `start_date` is optional and if not provided only one forecast from the starting state at `end_date` will be produced.

## Checkpoints
Dictionairy of checkpoints to be used. For a regular auto-regressive forecasting checkpoint use `forecaster` like the example below:
```
checkpoints:
  forecaster:
    checkpoint_path: /path/to/forecaster.ckpt
    leadtimes: 12
    switch_graph: #Optional, full path to graph .pt file
```
Options:
- `checkpoint_path`: Required, full path to checkpoint
- `leadtimes`: Required, Number of leadtimes (model time steps) in each forecast. Analysis is included in the forecast as leadtime 0.
- `switch_graph`: Optional, used to change the graph during inference to produce forecasts for a different output grid than the one used during training.

**Combined forecaster interpolator**

To run the forecaster combined with an interpolator, where the interpolator uses output from the forecaster, the two checkpoints are specified in the config as follows:
```
checkpoints:
  forecaster:
    ... see above ...
  interpolator
    checkpoint_path: /path/to/interpolator.ckpt
    leadtimes: 5
    static_forcings_dataset: #Optional, anemoi-datasets open_dataset recipe; default: the inference dataset
    switch_graph: #Optional, full path to graph .pt file
```
The options for the interpolator are the same as for the forecaster, except leadtimes now specifies how many leadtime pairs in the forecasting model you wish to interpolate between. E.g: with a 6 hour forecasting model and a 1 hour interpolation model, using 12 forecaster leadtimes and 5 interpolator leadtimes will give hourly resolution out to hour 36 and 6 hour resolution to hour 66. Max `interpolator.leadtimes` is `forecaster.leadtimes - 1

`static_forcings_dataset` is optional for the interpolator: by default its static forcings (e.g. `z`, `lsm`) are read from the inference dataset at the start of each forecast. Set it when the inference dataset does not hold them.

**Interpolator only (from a dataset)**

The interpolator can also be run on its own, between boundary states read from the inference dataset instead of forecaster states, for instance to evaluate it from an analysis. Leave out the `forecaster` checkpoint and use `bris.model.InterpolatorOnly` as [model](#model):
```
checkpoints:
  interpolator:
    checkpoint_path: /path/to/interpolator.ckpt
    leadtimes: 5
    boundary_timestep_seconds: 21600  #Optional, time between the boundary states; default from the checkpoint
    static_forcings_dataset: #Optional, anemoi-datasets open_dataset recipe; default: the inference dataset
    switch_graph: #Optional, full path to graph .pt file
```
Options:
- `leadtimes`: Required, the number of boundary intervals interpolated in each forecast. With 6 hour boundary states and a 1 hour interpolator, `leadtimes: 5` gives hourly output out to hour 30.
- `boundary_timestep_seconds`: Optional, the time between the boundary states read from the dataset. Default: the checkpoint's `task.input_timestep` (task-based checkpoints) or its last explicit input time times the training data time step (checkpoints with `explicit_times`). The interpolator's input times must span exactly this step.

Each forecast reads `leadtimes + 1` boundary states from the dataset, starting at the initialisation time, so the dataset must extend `leadtimes` boundary steps beyond `end_date`. `frequency` is the time between boundary states (or a divisor of it), as for a forecaster time step. Lead time 0 is the first boundary state (variables the dataset does not hold, e.g. diagnostic ones, are NaN there); each interval then adds the interpolator's output and, unless the interpolator re-forecasts the right boundary, the dataset state at that boundary. The output lead times are the same as a combined forecaster + interpolator run with `leadtimes + 1` forecaster steps, so the outputs are configured identically.


## Frequency

```
frequency: 6h
```
Frequency by which the inference dataset is sampled when sending data to the model. Useful for instance when using a 1h frequency dataset to run inference on a 6h time step model.

## Datasets
Dictionary of Anemoi-datasets recipes to open the inference datasets. Datasets have names (`dataset_1`, `dataset_2` in the example below), which are defined when training the model and needed to route data correctly in the model. For single dataset models the default name is `data`, so that is a good first guess if you are unsure (this name can be found in the training config or in the checkpoint itself). `data` can also be used for backwards compatibility with models trained before the merge of multiple datasets in Anemoi-core.

The datasets must contain pronostic variables needed by the model. It does not need to provide diagnostic variables nor static forcings (such as insolation) as these can be computed on the fly. The order of variables in the dataset does also not need to match the expected order of the model, as bris-inference will automatically order the variables. Examples below:
```
datasets:
  dataset_1: ANEMOI_DATASET_CONFIG
  dataset_2: ANEMOI_DATASET_CONFIG
```

### Global input grid

```
datasets:
  data: # Name defined when training the model
    dataset: /path/to/hres_2024120306.zarr
```

### Stretched input grid

```
datasets:
  data: # Name defined when training the model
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

### Multi-encoder / decoder
```
datasets:
  dataset_sg: # Name defined when training the model
    cutout:
    - dataset: /path/to/meps_2024120306.zarr
    - dataset: /path/to/hres_2024120306.zarr
    min_distance_km: 0
    adjust: all
  dataset_obs: # Name defined when training the model
    dataset: /path/to/obs_2024120306.zarr
```
The example above combines a cutout dataset with a regular dataset. 

## Datamodule
The dataset class used by datamodule is specified in the format required by hydras instantiate functionality. Example:

```
dataloader:
  datamodule:
    _target_: bris.data.dataset.NativeGridDataset
    _convert_: all
```
`NativeGridDataset` has an option to sub-sample initialization dates using the kwarg `init_stride`. For instance `init_stride: 3` will initialize a forecast with every third starting state in the dataset. Default is all starting states, stride 1. 

## Model
The model wrapper class used is specified in the format required by hydras instantiate functionality. Example:
```
model:
  _target_: bris.model.BrisPredictor
  _convert_: all
```
There are currently three supported models:
- `bris.model.BrisPredictor` is used for a forecaster model (supports single and multiple dataset models). 
- `bris.model.Interpolator` is used for combined forecaster / interpolator. 
- `bris.model.InterpolatorOnly` is used for an interpolator run between boundary states read from the dataset, without a forecaster (see [Checkpoints](#checkpoints)).

The interpolator models take one option:
```
model:
  _target_: bris.model.Interpolator
  _convert_: all
  reforecast_last: false  #Optional
```
- `reforecast_last`: Whether the interpolator provides the right boundary of each interval it fills in. Default: it does when the checkpoint outputs the right boundary (its last input and output times coincide), otherwise the forecaster's output (or, for `InterpolatorOnly`, the dataset state) is written there. `false` writes the forecaster/dataset value at every boundary even when the interpolator re-forecasts it; `true` requires an interpolator that outputs the right boundary. An interpolator's output at the left boundary of an interval is never written, since that state is already provided.


## Routing

```
routing:
  - decoder_name: data # Name defined when training the model
    domain_index: 0
    outputs:
      - netcdf:
          filename_pattern: meps_pred_%Y%m%dT%HZ.nc
          variables: [2t, 2d]
  - decoder_name: data # Name defined when training the model
    domain_index: 1
    outputs:
      - netcdf:
          filename_pattern: era_pred_%Y%m%dT%HZ.nc
          variables: [2t, 2d]
```

Where to route output. Domain_index refers to [input dataset](https://github.com/metno/bris-inference/wiki/Configuration-file#dataset). In this example `domain_index: 0` refers to the LAM, while `domain_index: 1` refers to the global dataset. All gridpoints can be written to a single file by omitting `domain_index`.

`decoder_name` refers  to the particular decoder from which to output. The names are defined when training the model. The decoder names should match the names of the input data in `datasets`.

## Workdir

```
workdir: /path/to/workdir
```

Where intermediate files are written while the predictions run, e.g. the Zarr stores that [[NetCDF]] and [[Grib]] files are converted from. Each run uses a directory of its own here, named after the job, and removes it when it is done.

## Masking

```
routing:
  - outputs:
    ...
      - netcdf:
          ...
          mask_file: /path/to/surface_mask.nc
          mask_field: land_binary_mask
          domain_name: norkyst_v3
```

Example for masking away land in output.

## Hardware

```
hardware:
  num_gpus_per_node: 1
  num_gpus_per_model: 1
  num_nodes: 1
  num_members: 1
```

Setting these below 1 will fail. If you don't have any GPUs, it will fallback to CPU. We run this via singularity, and simply don't pass GPUs through if we don't want to use them (drop the `--nv` argument).

If you don't have enough memory on one GPU you can try model-sharding over two nodes:

```
num_gpus_per_node: 4
num_gpus_per_model: 8
num_nodes: 2
num_members: 1
```

Might require `inference_num_chunks = 1` ?

## Leadtimes per write
Configure the number of leadtimes to generate within a single forecast before sending data to cpu (default is at the end of a full forecast). This option enables running long forecasts without running out of gpu memory.
```
leadtimes_per_write: 4  
```

## Ensemble models
The number of ensemble members can be configured under hardware.
```
hardware: 
  ...
  num_members: 1
```
Other than using an ensemble trained checkpoint, the configuration setup is identical to the deterministic case. In the ensemble case `num_gpus_per_model` refers to model sharding for a single member. Ensemble members run in parallel if the number of gpus allow for this, and in sequence otherwise. However, the total number of samples (starting states * ensemble members) should be divisible by the number of ensemble members ran in parallel (num_gpus_per_node * num_nodes / num_gpus_per_model).

## release_cache: True

Will save some memory used by torch, but does nothing when using `MultiEncDecPredictor`.

## Dataloader

These are set by default, but can be overridden:

```
dataloader:
  batch_size: 1
  prefetch_factor: 2
  num_workers: 1
  pin_memory: True
```

## Undocumented

```
# Determine how much the encoder and decoder is chunked
inference_num_chunks: 32
```
