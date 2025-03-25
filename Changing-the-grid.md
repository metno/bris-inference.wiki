# Configuring Inference with a Different Graph Structure  

This page outlines the process for configuring inference when the graph structure in the model checkpoint differs from the dataset used.  

During inference, users have the flexibility to modify the internal graph/grid within the model. This functionality is supported because the model is graph-agnostic, allowing users to specify a separate configuration key, `switch_graph`, to enable this feature. The `switch_graph` key should contain the path to an alternative graph file. When the internal graph is changed, the model undergoes the following process:  

1. The model is rebuilt with the new graph structure.  
2. The checkpoint’s model weights are reassigned to the newly constructed model.  

## Example Configuration  

```yaml
start_date: YYYY-MM-DDTHH:MM:SS  
end_date: YY-MM-DDTHH:MM:SS  

checkpoints:
  forecaster:
    checkpoint_path: /foo/bar/baz/model-checkpoint.pt
    leadtimes: 12
    switch_graph: /foo/bar/baz/graphs/NEW-GRAPH.pt # <- this line will trigger update_graph

frequency: 6h  

global_land_dataset: ${datasets}/DATASET_NAME  
global_atm_dataset: ${datasets}/DATASET_NAME  

workdir: /foo/bar/baz/workdir  
datasets: /foo/bar/baz/datasets/  
output: /foo/bar/baz/output  

dataset:  
  cutout:  
    - dataset: ${lam_dataset}  
    - dataset: ${global_dataset}  
  adjust: "all"  

hardware:  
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
          filename_pattern: ${output}/predictions/pred_%Y%m%dT%HZ.nc  
          variables: [2t, 2d, msl, tp]  
          extra_variables: [10si]  
```


## Important Considerations
- This approach is applicable to both stretched-grid and global models.
- When modifying the model with a new graph, it is critical that the anemoi-models version used in the checkpoint matches the version installed with bris.
- A mismatch in versions may result in errors due to differences in model layer naming conventions, preventing proper weight reassignment.

## Future implementation:
A future enhancement will allow users to provide a graph configuration file containing instructions for constructing the graph dynamically.
This functionality will trigger AnemoiGraphs, enabling automatic graph generation on the fly during inference. 