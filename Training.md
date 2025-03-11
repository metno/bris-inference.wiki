## Overview

How to train a model for use with Bris-inference using [anemoi-training](https://anemoi.readthedocs.io/projects/training/en/latest/)

## CPU training of a small test model

- Fetch sample dataset from https://github.com/metno/bris-test-data/
- Create a config pointing to dataset based on [train_cpu_test.yaml](https://github.com/metno/bris-inference/blob/main/config/train_cpu_test.yaml).
- Install [anemoi-training](https://pypi.org/project/anemoi-training/)
- Run `SLURM_GPUS_PER_NODE=1 SLURM_NNODES=1 ANEMOI_BASE_SEED=1234 anemoi-training train --config-name train_cpu_test`.
- Your output will be a graph `small_graph_20p0.pt` and a checkpoint `inference-last.ckpt` for use in bris-inference.

## Production training

See anemoi-training docs.