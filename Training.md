## Overview

How to train a model for use with Bris-inference

## Test-only CPU training of a small, useless model

- Fetch sample dataset from https://github.com/metno/bris-test-data/
- Create a config pointing to dataset
- Install bris-inference as documented in [README.md](https://github.com/metno/bris-inference/blob/main/README.md)
- Run `SLURM_GPUS_PER_NODE=1 SLURM_NNODES=1 ANEMOI_BASE_SEED=1234 anemoi-training train --config-name train_minimal`
- Your output will be a graph `small_graph_20p0.pt` and a checkpoint `inference-last.ckpt` for use in bris-inference.