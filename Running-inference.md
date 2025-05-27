## Overview

What's needed to run bris-inference

## If you don't have enough memory on one GPU

... you can try model-sharding over two nodes.

```
num_gpus_per_node: 4
num_gpus_per_model: 8
num_nodes: 2
```

Might require `inference_num_chunks = 1` ?