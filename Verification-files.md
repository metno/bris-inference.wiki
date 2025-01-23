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

```bash

   netcdf format {
   dimensions:
      time = UNLIMITED;
      leadtime  = 48;
      location = 10;
      ensemble = 21;
      threshold = 11;
      quantile = 11;
      ensemble_member = 5;
   variables:
      int time(time);                                   // Valid time of forecast initialization in
                                                        // number of seconds since 1970-01-01 00:00:00 +00:00
      float leadtime(leadtime);                         // Number of hours since forecast init
      int location(location);                           // Id for each station location
      float threshold(threshold);
      float quantile(quantile);                         // Numbers between 0 and 1
      int ensemble_member(ensemble_member);             // Ensemble member number
      float lat(location);                              // Decimal degrees latitude
      float lon(location);                              // Decimal degrees longitude
      float altitude(location);                         // Altitude in meters
      float obs(time, leadtime, location);              // Observations
      float fcst(time, leadtime, location);             // Deterministic forecast
      float cdf(time, leadtime, location, threshold);   // Accumulated prob at threshold
      float pdf(time, leadtime, location, threshold);   // Probability density at threshold
      float x(time, leadtime, location, quantile);      // Threshold corresponding to quantile
      float pit(time, leadtime, location);              // CDF for threshold=observation
      float ensemble(time, leadtime, location, ensemble_member); // Ensemble forecasts

   // global attributes:
      : long_name = "Precipitation";                    // Used to label axes in plots
      : standard_name = "precipitation_amount";         // NetCDF/CF standard name of the forecast variable
      : x0 = 0;                                         // Discrete mass at lower boundary (e.g. 0 mm for precipitation). Omit otherwise.
      : x1 = 100;                                       // Discrete mass at upper boundary (e.g. 100% for relative humidity). Omit otherwise.
      : verif_version = "1.0.0";                        // Not required, but will be parsed in the future if format changes
      }
```