The output fields form the model can be written to NetCDF.


```yaml
outputs:
  - netcdf:
      filename: output_filename.nc
      variables: [2t, 700_t]
```