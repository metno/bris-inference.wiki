## Requirements

Before you can [train](Training) a model you will need

- a dataset

Before you can [run bris-inference](Running-inference) you will need

- a dataset
- a checkpoint
- modules matching what the checkpoint was created with. See [[Checkpoints]].

## Dependencies

To run checkpoints created by the Anemoi repositories (anemoi-training, anemoi-models, anemoi-graphs) install bris-inference using instructions in [Readme](https://github.com/metno/bris-inference/blob/main/README.md).

### Legacy

To run checkpoints created by the older source code (aifs-mono), install as above but add these commands to overwrite anemoi-models and to install the aifs package:

```shell
pip install git+https://github.com/metno/anemoi-models.git@feature/fix-memory-inference-chunking
pip install git+ssh://git@github.com/metno/aifs-mono.git@production```
```

You will need access to the internal repo [aifs-mono](https://github.com/metno/aifs-mono).
