The output fields form the model can be written to NetCDF with the following config:

```yaml
outputs:
  - netcdf:
      filename_pattern: %Y%m%dT%hZ.nc
      variables: [2t, 700_t]
      extra_variables: [10si]
```

A filename will be constructed by expanding time tokens in `filename_pattern`, and one will be produced for each forecast initialization time.

If `variables` are provided, a subset of the full variable list will be produced. If this is not provided, all variables will be produced.

`extra_variables` is a list of variables to derive. Currently 10si is the only variable supported, which computed wind speed from 10u and 10v. If this is not provided, no variables are derived.

If the domain that is being written is one on a rectangular domain (i.e. the anemoi dataset has a field shape), then a gridded NetCDF file (with x and y dimensions) will automatically be produced. Otherwise (e.g. an octahedral grid), a field with a single location dimension will be produced.

See more examples in [[Configuration-file]]