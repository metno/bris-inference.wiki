## Installation

To run checkpoints created by the Anemoi repositories (anemoi-training, anemoi-models, anemoi-graphs) install bris-inference using instructions in [Readme](https://github.com/metno/bris-inference/blob/main/README.md).

To run checkpoints created by the older source code (aifs-mono), change install command to:

```python
pip install ".[legacy]"
```

You will need access to the internal repo [aifs-mono](https://github.com/metno/aifs-mono).

## Run an example inference

```python
bris --config config_example.yaml
```
