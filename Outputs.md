Data from the model is send to output writers, defined by a [routing configuration](https://github.com/metno/bris-inference/wiki/Configuration-file#routing):

```yaml
routing
  - decoder_name: data
    domain_index: 0
    outputs:
      - <output type1>:
          <options>
      - <output type2>:
          <options>
```

Each routing entry specifies the outputs that will produced for a single decoder and output domain. As models can have multiple decoders, `decoder_name` specified the name into this dict of decoders. In many cases, this is just "data".

If you have a stretched-grid model, you will have 2 (or possibly more) domains. `domain_index` specifies which index into this list you are writing outputs for. If this is omitted, then all gridpoints are written to the output file.


Forecast fields can be written as [[NetCDF]], [[Zarr]] or [[Grib]]. NetCDF and Grib files are written through a Zarr store, which can also be the output itself and converted later with `bris-convert` (see [[Converting Zarr stores]]). The other outputs are [[Verification files]] and [[Spatial Metrics]].