Bris-inference can generate files suitable for verification. In particular, this output generates files with forecasts and observations in _Verif_ format (https://github.com/WFRT/verif).

This can be configured by adding a Verif output in the config file:

```yaml
outputs:
  - verif:
      filename: output_filename.nc
      variable: 2t
      obs_sources:
        - verif:
            filename: observation_file.nc
```

## Observations
Observations can be provided in a number of ways.

### From existing Verif files
Observations can be read from existing Verif NetCDF file. This file contains observations for a set of locations for a range of times. You can generate these files on your own, the standard is described here:

https://github.com/WFRT/verif/wiki/Arranging-my-own-data